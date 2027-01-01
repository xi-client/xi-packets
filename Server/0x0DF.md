# 0x0DF — Party member vitals and jobs

Checked against the December 2026 client.

## What it is for

Refreshes a known member’s HP, MP, TP, jobs and Monstrosity name. The party and alliance rows use these values for numbers, gauges, name color and job details. Membership itself comes from [0x0C8](../Server/0x0C8.md) or [0x0E2](../Server/0x0E2.md).

## Layout

The packet is 40 bytes (`0x28`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct Packet0DF {
    std::uint8_t header[4];                     // +0x00
    std::uint32_t serverId;                     // +0x04
    std::int32_t hp;                            // +0x08
    std::int32_t mp;                            // +0x0C
    std::int32_t tp;                            // +0x10
    std::uint16_t actorIndex;                   // +0x14
    std::uint8_t hpPercent;                     // +0x16
    std::uint8_t mpPercent;                     // +0x17
    std::uint8_t kind;                          // +0x18
    std::uint8_t inMogHouse;                    // +0x19
    std::uint16_t zone;                         // +0x1A
    std::uint16_t nameIndex;                    // +0x1C
    std::uint8_t namePrefixes[2];               // +0x1E
    std::uint8_t mainJob;                       // +0x20
    std::uint8_t mainLevel;                     // +0x21
    std::uint8_t supportJob;                    // +0x22
    std::uint8_t supportLevel;                  // +0x23
    std::uint8_t masterLevel;                   // +0x24
    std::uint8_t masterBits;                    // +0x25
    std::uint8_t unused26[2];                   // +0x26
};
#pragma pack(pop)
static_assert(sizeof(Packet0DF) == 0x28);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | serverId | uint32_t | Identifies the existing member record to refresh. | 1–4294967295 identities; 0 makes no update. |
| +0x08 | hp | int32_t | Current HP printed in the member row. | −2147483648–2147483647 HP in storage; ordinary HP is nonnegative. |
| +0x0C | mp | int32_t | Current MP printed in the member row. | −2147483648–2147483647 MP in storage; ordinary MP is nonnegative. |
| +0x10 | tp | int32_t | TP printed when party TP display is enabled; values at least 1000 use the ready color. | −2147483648–2147483647 TP in storage; 1000 = one weapon skill’s normal minimum. |
| +0x14 | actorIndex | uint16_t | Zone actor index used to target or request updates for this member. | 0–65535. |
| +0x16 | hpPercent | uint8_t | HP gauge fill and name-color thresholds. | 0–255 percent in storage; normal gauge 0–100%. Color bands: below 25, 25–49, 50–74, at least 75. |
| +0x17 | mpPercent | uint8_t | MP gauge fill. | 0–255 percent in storage; normal gauge 0–100%. |
| +0x18 | kind | uint8_t | Member table to search. | Kinds 0–6 below; 5 shares table 0. |
| +0x19 | inMogHouse | uint8_t | Whether to keep zone as this member’s Mog House zone. | 0 clears it; 1–255 store the supplied zone. |
| +0x1A | zone | uint16_t | Mog House zone; its nonzero presence makes the member available to Mog House party-member event queries. | 0–65535 zone IDs; 0 supplies no Mog House presence. See [message tables](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md) for zone names, for example 230 Southern San d’Oria and 234 Bastok Mines. |
| +0x1C | nameIndex | uint16_t | Monstrosity short-name lookup, combined with the two prefix bytes. | 0 ordinary character name; 36864 also produces no short-name lookup; other values use the lookup below. |
| +0x1E | namePrefixes | uint8_t[2] | Initials prepended to the Monstrosity name. | 0–255 each; complete display mapping below. |
| +0x20 | mainJob | uint8_t | Main job shown in member-selection rows. | Job IDs below; storage 0–255. |
| +0x21 | mainLevel | uint8_t | Main-job level shown beside the job. | 0–255 levels. |
| +0x22 | supportJob | uint8_t | Support job shown in member-selection rows. | Same job IDs; 0 no support job. |
| +0x23 | supportLevel | uint8_t | Support-job level shown beside the job. | 0–255 levels. |
| +0x24 | masterLevel | uint8_t | Copied into the member record; the party display does not read it. | 0–255 levels in storage. |
| +0x25 | masterBits | uint8_t | Two stored bits, without a display effect. | Bit table below. |
| +0x26 | unused26 | uint8_t[2] | The client never reads these bytes. | No defined value. |

### Group kinds

The client has seven member-table slots. Kind 5 uses slot 0; every other kind uses its own slot.

| Kind | Meaning |
|---|---|
| 0 | Party/alliance member table. |
| 1 | Linkshell member table. |
| 2 | Separate member table 2; no distinct menu use. |
| 3 | Separate member table 3; no distinct menu use. |
| 4 | Separate member table 4; no distinct menu use. |
| 5 | Party/alliance member table, same storage as 0. |
| 6 | Separate member table 6; no distinct menu use. |

### Jobs

Job values are the [job IDs](../Server/0x061.md#jobs): 0 no job; 1 Warrior; 2 Monk; 3 White Mage; 4 Black Mage; 5 Red Mage; 6 Thief; 7 Paladin; 8 Dark Knight; 9 Beastmaster; 10 Bard; 11 Ranger; 12 Samurai; 13 Ninja; 14 Dragoon; 15 Summoner; 16 Blue Mage; 17 Corsair; 18 Puppetmaster; 19 Dancer; 20 Scholar; 21 Geomancer; 22 Rune Fencer; 23 Monstrosity. Values 24–255 have no named job in this list. The localized job-name table labels 23 “???”.

### Stored Master Level bits

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x01` | Copied into the member record; no later client interpretation. |
| 1 | `0x02` | Copied into the member record; no later client interpretation. |
| 2 | `0x04` | The client never reads this bit. |
| 3 | `0x08` | The client never reads this bit. |
| 4 | `0x10` | The client never reads this bit. |
| 5 | `0x20` | The client never reads this bit. |
| 6 | `0x40` | The client never reads this bit. |
| 7 | `0x80` | The client never reads this bit. |

For a made-up example, `3 = 0x01 + 0x02` copies both bits into the member record. Neither bit changes the party display.

### Monstrosity name

For nonzero nameIndex, load item `(nameIndex + 0x7000) & 0xFFFF` from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md) and use its short display text. For example, 32769 (`0x8001`) selects Rabbit (`0xF001`); 32770 selects Behemoth (`0xF002`). NameIndex 0 keeps the ordinary character name. NameIndex 36864 (`0x9000`) wraps the computed item number to 0, so no short name is loaded and the ordinary name is displayed. The two prefix bytes each select a name word, but this display uses only its first letter followed by a period. For example, prefix 1 is Abashed and displays `A.`; prefix 2 is Abdicant and also displays `A.`. Both slots use the same mapping:

| Prefix IDs | Displayed prefix |
|---|---|
| 0 | Omit this prefix. |
| 1–13 | A. |
| 14–25 | B. |
| 26–40 | C. |
| 41–51 | D. |
| 52–63 | E. |
| 64–76 | F. |
| 77–87 | G. |
| 88–99 | H. |
| 100–107 | I. |
| 108–112 | J. |
| 113–116 | K. |
| 117–123 | L. |
| 124–138 | M. |
| 139–146 | N. |
| 147–153 | O. |
| 154–168 | P. |
| 169–172 | Q. |
| 173–181 | R. |
| 182–202 | S. |
| 203–215 | T. |
| 216–224 | U. |
| 225–230 | V. |
| 231–236 | W. |
| 237–239 | X. |
| 240–241 | Y. |
| 242–248 | Z. |
| 249–255 | Empty prefix text; terminates the formatted name at this prefix. |

Nonempty prefixes are separated from the short monster name by a space. A made-up combination of prefixes 1 and 2 with nameIndex 32769 displays `A.A. Rabbit`.

## What the client does with it

The client finds an existing record by kind and serverId; this packet does not add a new member. It replaces vitals, jobs and name settings, then refreshes the party’s displayed slot order. A Monstrosity update clears the previously formatted short name so it can be rebuilt. Mog House event queries use whether the saved Mog House zone is nonzero to list other party members who are in a Mog House. Master Level and its two bits are stored without changing these rows.
