# 0x00B — Game and search destinations

Checked against the December 2026 client.

## What it is for

Answers [character selection](../Lobby/Client-0x007.md) with the addresses and ports used to enter the game and open the search connection.

## Layout

The packet is 72 bytes (`0x48`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GameDestinations {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t unusedCharacterId; // +0x1C
    std::uint32_t unusedWorldCharacterId; // +0x20
    char unusedName[16]; // +0x24
    std::uint32_t unusedServerId; // +0x34
    std::uint32_t gameAddress; // +0x38
    std::uint32_t gamePort; // +0x3C
    std::uint32_t searchAddress; // +0x40
    std::uint32_t searchPort; // +0x44
};
#pragma pack(pop)
static_assert(sizeof(GameDestinations) == 0x48);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 72 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x00B`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | unusedCharacterId | uint32_t | The client does not read this word. | No client-defined value. |
| +0x20 | unusedWorldCharacterId | uint32_t | The client does not read this word. | No client-defined value. |
| +0x24 | unusedName | char[16] | The client does not read these bytes. | 16 bytes. |
| +0x34 | unusedServerId | uint32_t | The client does not read this word. | No client-defined value. |
| +0x38 | gameAddress | uint32_t | IPv4 address used to open the game session. | Four address bytes in network order. |
| +0x3C | gamePort | uint32_t | Destination port for the game session. | Port number; low 16 bits become the network port (0–65535). |
| +0x40 | searchAddress | uint32_t | IPv4 address for the search connection. | Four address bytes in network order. |
| +0x44 | searchPort | uint32_t | Destination port for the search connection. | Port number; low 16 bits become the network port (0–65535). |

## What the client does with it

The client stores all four destination fields, copies them into the session settings and opens the game and search connections. It keeps the selected character’s name and IDs from the character list, rather than using the unused identity fields in this reply.
