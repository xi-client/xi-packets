# 0x01F — Request the character list

Checked against the December 2026 client.

## What it is for

Asks the server for the account’s character slots. The reply is [Server 0x020](../Lobby/Server-0x020.md).

## Layout

The packet is 44 bytes (`0x2C`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct RequestCharacterList {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint8_t credential[16]; // +0x1C
};
#pragma pack(pop)
static_assert(sizeof(RequestCharacterList) == 0x2C);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 44 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x01F`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | credential | uint8_t[16] | Login credential bytes. | 16 binary bytes. |

## What the client does with it

The request carries a credential and no slot number. The client waits for the complete character list, stores it, and rebuilds the character-selection rows from it.
