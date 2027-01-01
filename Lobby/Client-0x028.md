# 0x028 — Rename a character

Checked against the December 2026 client.

## What it is for

Submits a replacement name for the selected character when the character-selection flow requires renaming. The server answers with [success](../Lobby/Server-0x003.md) or an [error](../Lobby/Server-0x004.md).

## Layout

The packet is 68 bytes (`0x44`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct RenameCharacter {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t characterId; // +0x1C
    std::uint32_t worldCharacterId; // +0x20
    char newName[16]; // +0x24
    std::uint8_t credential[16]; // +0x34
};
#pragma pack(pop)
static_assert(sizeof(RenameCharacter) == 0x44);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 68 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x028`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | characterId | uint32_t | Content ID of the selected character slot, copied from [the character list](../Lobby/Server-0x020.md). | 0–4294967295; an identifier, not a count. |
| +0x20 | worldCharacterId | uint32_t | World character ID copied from the selected slot’s low 16-bit ID. | 0–65535, widened to 32 bits. The extra ID byte in the list is not included here. |
| +0x24 | newName | char[16] | Proposed replacement character name. | Up to 15 single-byte characters followed by NUL; 16-byte field. |
| +0x34 | credential | uint8_t[16] | Login credential bytes. | 16 binary bytes. |

## What the client does with it

The client changes the selected slot’s local name to the proposed name before building the request. It copies that name and the slot’s IDs into the packet, then refreshes the character list after success.
