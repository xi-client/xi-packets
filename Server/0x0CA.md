# 0x0CA — Inspect comment and title

Checked against the December 2026 client.

## What it is for

Supplies an inspected character’s bazaar comment and title. The comment popup shows the supplied lines, and the chat log announces the character’s title.

## Layout

The packet is 148 bytes (`0x94`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct InspectComment {
    std::uint8_t header[4]; // +0x00
    char comment[120]; // +0x04
    std::uint8_t unusedCommentTail[3]; // +0x7C
    std::uint8_t flagsAndRace; // +0x7F
    char characterName[16]; // +0x80
    std::uint32_t title; // +0x90
};
#pragma pack(pop)
static_assert(sizeof(InspectComment) == 0x94);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | comment | char[120] | Three consecutive comment lines of 40 bytes each. | Client Shift-JIS based text; lines are space-padded and trailing spaces are trimmed. |
| +0x7C | unusedCommentTail | uint8_t[3] | The client never reads these bytes. | No defined value. |
| +0x7F | flagsAndRace | uint8_t | Comment option flag and packed race number. | See bit tables below. |
| +0x80 | characterName | char[16] | Character whose title is announced. A name equal to the local player’s suppresses that announcement. | Client text encoding (Shift-JIS based); up to 15 bytes followed by NUL in a 16-byte field. |
| +0x90 | title | uint32_t | Row in the localized [title text table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). | 0–4294967295 in storage. Examples: 0 N/A, 1 Fodderchief Flayer, 2 Warchief Wrecker. |

### Flags and race at +0x7F

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x01` | The client never reads this bit. Bazaar availability comes from the inspected actor’s state. |
| 1 | `0x02` | Also store the comment in the popup’s enabled option group and mark it loaded. |

| Bit range | Mask | Shift | Meaning |
|---|---|---|---|
| 2–7 | `0xFC` | 2 | Race, 0–63; chooses the gender form of localized title text. |

| Race | Name | Text form |
|---|---|---|
| 1 | Hume male | Masculine |
| 2 | Hume female | Feminine |
| 3 | Elvaan male | Masculine |
| 4 | Elvaan female | Feminine |
| 5 | Tarutaru male | Masculine |
| 6 | Tarutaru female | Feminine |
| 7 | Mithra | Feminine |
| 8 | Galka | Masculine |

Other race values have no defined title-text form. For a made-up example, `0x1E = (7 << 2) + 0x02` selects Mithra and sets the comment option flag.

The title text comes from the title row, not from a title number embedded in the comment. German and French title tables hold gender-dependent variants; Japanese and English use one form.

## What the client does with it

The client always stores the three comment lines for the comment popup. When bit 1 is set, it also stores them for the enabled option and its saved copy. It marks the inspect reply received, then enables bazaar access according to the inspected actor’s bazaar state. Separately, it formats the supplied name and localized title into the chat log.
