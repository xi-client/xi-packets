# Common game-packet header

Checked against the December 2026 client.

## What it is for

Every game-session packet starts with four bytes that identify its kind, its length, and its first transmission. The same header is used in both directions. It lets a receiver find the next packet and avoid applying a repeated packet twice.

## Layout

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct PacketHeader {
    std::uint16_t numberAndSize;           // +0x00
    std::uint16_t counter;                 // +0x02
};
#pragma pack(pop)
static_assert(sizeof(PacketHeader) == 0x4);
```


## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | numberAndSize | uint16_t | Packet number in bits 0–8; total packet size in bits 9–15. | Number 0–511; size 1–127 units of four bytes, including this header. |
| +0x02 | counter | uint16_t | Datagram counter of the first transmission of this packet. | 16-bit storage. Client transmissions use 1–65535 and wrap from 65535 to 1; 0 marks an outgoing packet that has not yet been sent. |

### Number and size

Read the first word as little-endian. `number = word & 0x1FF`; `bytes = (word >> 9) * 4`. The next packet starts `bytes` bytes after this one's start. The size includes any trailing bytes used to round the packet up to a multiple of four. A zero size ends the client's walk through the packet group.

For example, the made-up word `0x0E1A` describes packet `0x01A`, 7 four-byte units long: 28 bytes including its header. The word contains two packed numbers:

| Bits | Mask | Shift | Meaning |
|---|---|---|---|
| 0–8 | `0x01FF` | 0 | Packet number |
| 9–15 | `0xFE00` | 9 | Total length in four-byte units |

### Counter

The counter belongs to the datagram sequence, not to the packet number. Several packets first sent together can have the same counter. A packet sent again keeps its original counter even when it is placed in a later datagram.

The client advances its datagram counter when it submits an assembled datagram and skips zero when it wraps. The seven-bit size field can represent up to 508 bytes; this client's outgoing queue supports individual packets up to 260 bytes. A packet number of 0 or a size of 0 makes an outgoing queue entry empty.

The sender keeps queued client packets until the server acknowledges their first-send counter or a later counter. On receipt, the client compares both the datagram counter and each contained packet's counter with the last accepted server datagram counter. Equal or older packet counters are skipped. Comparisons use 16-bit subtraction so the sequence can wrap: a forward difference from 1 through 32768 is accepted as newer.

### Grouping packets into a datagram

A datagram is one UDP message. The game places several packets, each with this four-byte header, one after another inside it. An outer header holds the datagram's own counter, the counter being acknowledged in the other direction, and time information. The client assembles a group from its send queue until the next packet would exceed its size budget; remaining packets wait for another datagram.

The grouped contents also use compression and encryption. Once those have been removed, receipt walks the contained packets by their individual size fields. There is no extra separator between packets. The outer datagram header is separate from the header shown here. Lobby messages use their own layouts; this page describes the game-session packets.

## What the client does with it

The client writes the packet number when it creates a queued packet. It rounds the completed length up to four bytes, fills in the counter on the first send, and copies the packet into a datagram. The receiver uses the number to choose the packet handler and the size to move to the next packet.
