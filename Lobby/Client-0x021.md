# 0x021 — Create a character

Checked against the December 2026 client.

## What it is for

Creates a character in the available Content ID checked by [Client 0x022](../Lobby/Client-0x022.md). Carries the appearance, starting job and nation; the name and requested world were supplied by that earlier request.

## Layout

The packet is 144 bytes (`0x90`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct CreateCharacter {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t characterId; // +0x1C
    std::uint8_t credential[16]; // +0x20
    std::uint16_t race; // +0x30
    std::uint8_t mainJob; // +0x32
    std::uint8_t unusedSupportJob; // +0x33
    std::uint16_t face; // +0x34
    std::uint8_t nation; // +0x36
    std::uint8_t unused07; // +0x37
    std::uint8_t hair; // +0x38
    std::uint8_t bodySize; // +0x39
    std::uint16_t unusedWorld; // +0x3A
    std::uint16_t models[8]; // +0x3C
    std::uint8_t zoneLow; // +0x4C
    std::uint8_t mainLevel; // +0x4D
    std::uint8_t unused1E[5]; // +0x4E
    std::uint8_t zoneHighBits; // +0x53
    std::uint8_t unusedTail[60]; // +0x54
};
#pragma pack(pop)
static_assert(sizeof(CreateCharacter) == 0x90);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 144 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x021`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | characterId | uint32_t | Content ID of the selected character slot, copied from [the character list](../Lobby/Server-0x020.md). | 0–4294967295; an identifier, not a count. |
| +0x20 | credential | uint8_t[16] | Login credential bytes. | 16 binary bytes. |
| +0x30 | race | uint16_t | Race and sex used to build the character preview. | 1 Hume male; 2 Hume female; 3 Elvaan male; 4 Elvaan female; 5 Tarutaru male; 6 Tarutaru female; 7 Mithra; 8 Galka. Storage 0–65535. |
| +0x32 | mainJob | uint8_t | Main job displayed beside the level. | Job numbers below; storage 0–255. |
| +0x33 | unusedSupportJob | uint8_t | Stored with the record; not read by the character-selection screen. | 0 when creating a character. |
| +0x34 | face | uint16_t | Face selected during creation. Also copied into the selection row; the preview itself uses models[0]. | Creation choices 0–7 (faces 1–8); storage 0–65535. |
| +0x36 | nation | uint8_t | Starting nation chosen during creation. Copied into the selection row; no later selection-screen use. | 0 San d’Oria; 1 Bastok; 2 Windurst; storage 0–255. |
| +0x37 | unused07 | uint8_t | Stored with the record; the client does not interpret this byte. | 0 when creating a character. |
| +0x38 | hair | uint8_t | Hair selected during creation. Also copied into the selection row; the preview itself uses models[0]. | Creation choices 0 and 1 (the two hair choices); storage 0–255. |
| +0x39 | bodySize | uint8_t | Body-size choice for the preview. | Low two bits: 0 small; 1 medium; 2 large; 3 uses the fourth size entry in the model’s [appearance settings](https://github.com/xi-client/xi-dats/blob/master/Formats/Chunk_45.md). Upper six bits have no preview effect; storage 0–255. |
| +0x3A | unusedWorld | uint16_t | Stored with the record; not used for world selection. | 0 when creating a character; world selection uses the enclosing slot and world list. |
| +0x3C | models | uint16_t[8] | Eight model words for face, head, body, hands, legs, feet, main hand and off hand, in that order. | 0–65535 each; model resources decide the appearance. |
| +0x4C | zoneLow | uint8_t | Low eight bits of the character’s last zone, used for the selection-screen location label. | 0–255; combine with zoneHighBits. |
| +0x4D | mainLevel | uint8_t | Displayed main-job level. | 0–255 levels; 0 is shown as level 1. |
| +0x4E | unused1E | uint8_t[5] | Stored with the record; the client does not interpret these bytes. | Zero when creating a character. |
| +0x53 | zoneHighBits | uint8_t | Bit 0 supplies zone-number bit 8. Other bits are not read. | Packed fields below. |
| +0x54 | unusedTail | uint8_t[60] | Stored with the record; not interpreted by the lobby menus. | Zero when creating a character. |

The record is also used by [Server 0x020](../Lobby/Server-0x020.md). The unused spans remain part of the record; they are copied with it but do not supply additional lobby displays.

### Jobs

| Value | Meaning |
|---|---|
| 0 | No job |
| 1 | Warrior |
| 2 | Monk |
| 3 | White Mage |
| 4 | Black Mage |
| 5 | Red Mage |
| 6 | Thief |
| 7 | Paladin |
| 8 | Dark Knight |
| 9 | Beastmaster |
| 10 | Bard |
| 11 | Ranger |
| 12 | Samurai |
| 13 | Ninja |
| 14 | Dragoon |
| 15 | Summoner |
| 16 | Blue Mage |
| 17 | Corsair |
| 18 | Puppetmaster |
| 19 | Dancer |
| 20 | Scholar |
| 21 | Geomancer |
| 22 | Rune Fencer |
| 23–255 | No named job in the character-selection job list |

Creation offers jobs 1–6. Names and zone labels come from [DMsg text tables](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). The last zone is `zoneLow + ((zoneHighBits & 1) << 8)`, range 0–511. For example, 230 names Southern San d’Oria, 234 Bastok Mines, and 238 Windurst Waters; the selection screen uses the short English labels.

### Packed appearance values

The face word `models[0]` is built as `(race << 8) | (face << 1) | hair` when creating a character. The seven remaining creation words are `0x1000`, `0x2008`, `0x3008`, `0x4008`, `0x5008`, `0x6000`, `0x7000`.

| Word | Bits | Mask | Shift | Meaning |
|---|---|---|---|---|
| models[0] | 0 | `0x0001` | 0 | Hair choice |
| models[0] | 1–7 | `0x00FE` | 1 | Face choice |
| models[0] | 8–15 | `0xFF00` | 8 | Race |
| models[1]–models[7] | 0–11 | `0x0FFF` | 0 | Model number within the equipment category |
| models[1]–models[7] | 12–15 | `0xF000` | 12 | Equipment category, 1 head through 7 off hand |
| bodySize | 0–1 | `0x03` | 0 | Model size class, 0–3 |
| bodySize | 2–7 | `0xFC` | 2 | Not used by the selection preview |
| zoneHighBits | 0 | `0x01` | 0 | Zone bit 8 |
| zoneHighBits | 1–7 | `0xFE` | 1 | Not read |

The selection preview uses the separate race field and only the low byte of models[0]. Equipment categories 1–7 select head, body, hands, legs, feet, main hand and off hand; the slot position supplies the category when the word differs. Model numbers range from 0 to 4095 within a category. The selected character [model resources](https://github.com/xi-client/xi-dats/blob/master/Formats/Chunk_2A.md) decide the visible appearance; these are model numbers, not item IDs.

## What the client does with it

The client starts with a zeroed 96-byte record. The creation menus set race, main job, face, hair, body size and nation. The client builds the initial model words and sets the main level to 1, then copies the record into the packet. Other record bytes remain zero. On success it refreshes the character list.
