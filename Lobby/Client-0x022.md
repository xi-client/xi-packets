# 0x022 — Check a new character name and world

Checked against the December 2026 client.

## What it is for

Sent before creating a character to check the proposed name and world choice. It is also used while checking a name before the player finishes the creation menus. Success is [Server 0x003](../Lobby/Server-0x003.md).

## Layout

The packet is 96 bytes (`0x60`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct CheckCharacterName {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t characterId; // +0x1C
    char characterName[16]; // +0x20
    std::uint8_t credential[16]; // +0x30
    char worldName[16]; // +0x40
    char worldPass[16]; // +0x50
};
#pragma pack(pop)
static_assert(sizeof(CheckCharacterName) == 0x60);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 96 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x022`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | characterId | uint32_t | Content ID of the selected character slot, copied from [the character list](../Lobby/Server-0x020.md). | 0–4294967295; an identifier, not a count. |
| +0x20 | characterName | char[16] | Proposed new character name. | Up to 15 single-byte characters followed by NUL; 16-byte field. |
| +0x30 | credential | uint8_t[16] | Login credential bytes. | 16 binary bytes. |
| +0x40 | worldName | char[16] | Requested world, as a name rather than a numeric world ID. | Up to 15 single-byte characters followed by NUL; 16-byte field. |
| +0x50 | worldPass | char[16] | Gold World Pass credential bytes. | 16-byte field; up to 15 characters followed by NUL. Empty when none was entered. |

## What the client does with it

The client chooses an available Content ID, copies the entered name and chosen world name, and submits them. On success creation can proceed to [Client 0x021](../Lobby/Client-0x021.md). Name and world errors return the player to the corresponding choices.
