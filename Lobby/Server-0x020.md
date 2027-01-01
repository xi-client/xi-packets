# 0x020 — Character slots and previews

Checked against the December 2026 client.

## What it is for

Answers [Client 0x01F](../Lobby/Client-0x01F.md). Supplies the account’s Content IDs, character names, worlds, availability and selection-screen previews. Empty purchased slots are included so the client can offer character creation.

## Layout

The total length is `0x20 + 0x8C*characterCount` bytes, recorded by packetSize. A 32-byte prefix is followed by that many 140-byte slot records. Integers are little-endian; offsets include the 28-byte lobby header. The [game-packet header](../Basics/Header.md) is separate.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct CharacterListPrefix {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t characterCount; // +0x1C
};
#pragma pack(pop)
static_assert(sizeof(CharacterListPrefix) == 0x20);
```

Each slot has this layout (comments use B as its packet-relative base):

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct CharacterSlot {
    std::uint32_t characterId; // B + 0x00
    std::uint16_t worldCharacterIdLow; // B + 0x04
    std::uint16_t world; // B + 0x06
    std::uint16_t status; // B + 0x08
    std::uint8_t selectionFlags; // B + 0x0A
    std::uint8_t worldCharacterIdHigh; // B + 0x0B
    char characterName[16]; // B + 0x0C
    char worldName[16]; // B + 0x1C
    std::uint8_t appearance[96]; // B + 0x2C
};
#pragma pack(pop)
static_assert(sizeof(CharacterSlot) == 0x8C);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | Length in bytes; the body follows at +0x1C. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x020`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | characterCount | uint32_t | Number of 140-byte character-slot records after the prefix. | 0–16 slots used by the lobby menus; includes available empty Content IDs. |

### Character-slot records

Record `i` begins at `B = 0x20 + 0x8C*i`. All offsets in this table are relative to B. The appearance record starts at `B + 0x2C` and has the same fields as [Client 0x021](../Lobby/Client-0x021.md), where its field offsets start at +0x30 instead.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| B + 0x00 | characterId | uint32_t | Content ID used for selection, deletion, creation, renaming and local character-file lookup. | 0–4294967295; identifies a slot. |
| B + 0x04 | worldCharacterIdLow | uint16_t | Low 16 bits of the world character ID. | Combine with worldCharacterIdHigh for the game login; lobby requests copy only this low word. |
| B + 0x06 | world | uint16_t | World number shown in the character-selection row and used when matching worlds. | 0–65535; names supplied by [Server 0x023](../Lobby/Server-0x023.md). |
| B + 0x08 | status | uint16_t | Whether the slot can supply a character or an empty Content ID. | 0 ignored; 1 available; 2 restricted; 3–65535 ignored. |
| B + 0x0A | selectionFlags | uint8_t | Requires renaming or adds a status mark beside the character’s name. | Bit table below. |
| B + 0x0B | worldCharacterIdHigh | uint8_t | High eight bits of the world character ID used to enter the game. | 0–255; combined ID is 0–16777215. |
| B + 0x0C | characterName | char[16] | Character name displayed in the selection row. | 16-byte NUL-terminated single-byte text; a single space followed by NUL means an empty Content ID. |
| B + 0x1C | worldName | char[16] | World name displayed beside the character. | Up to 15 single-byte characters followed by NUL; 16-byte field. |
| B + 0x2C | appearance | uint8_t[96] | 96-byte appearance record. Same as Client 0x021 from +0x30 onward; Its packet offset is B + (the Client 0x021 field offset) − 0x04. | See [the appearance fields](../Lobby/Client-0x021.md#fields); incoming unused spans are stored unchanged. |

The world character ID for [Client 0x00A](../Client/0x00A.md) is `worldCharacterIdLow + (worldCharacterIdHigh << 16)`. It is separate from the Content ID and world number.

### Selection flags

Bit flags: each value is the sum of the masks that are on.

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x01` | Require a replacement name before entering the game. |
| 1 | `0x02` | Draw status mark 235 from the lobby image set `menu    lobbywin` beside the name; the artwork is defined by the [menu image set](https://github.com/xi-client/xi-dats/blob/master/Formats/Chunk_31.md). |
| 2 | `0x04` | The client does not read this bit. |
| 3 | `0x08` | The client does not read this bit. |
| 4 | `0x10` | The client does not read this bit. |
| 5 | `0x20` | The client does not read this bit. |
| 6 | `0x40` | The client does not read this bit. |
| 7 | `0x80` | The client does not read this bit. |

For a made-up example, `3 = 0x1 + 0x2` requires a new name and displays the status mark. Status 2 restricts selection separately from these bits.

## What the client does with it

The client stores the list, then scans the sixteen lobby slots. Only status 1 or 2 contributes to the menus. A status-1 slot named with a single space offers character creation. Other named slots become selection rows; status 2 restricts the row. Names, job and level, location and model words fill the displayed row and preview. The record’s unused spans are stored with it but do not supply further displays.
