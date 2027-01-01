# 0x0DD — Group member status

Checked against the December 2026 client.

## What it is for

Refreshes an existing party or group member’s name, HP, MP, TP, zone, and job information. The roster comes from [0x0C8](../Server/0x0C8.md); this reply fills in one member’s status for the party and alliance displays.

## Layout

The common header supplies the length. The fixed prefix is 40 bytes; the member name and trailing alignment follow. Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GroupMemberStatusPrefix {
    std::uint8_t header[4]; // +0x00
    std::uint32_t characterId; // +0x04
    std::int32_t hp; // +0x08
    std::int32_t mp; // +0x0C
    std::int32_t tp; // +0x10
    std::uint32_t attributes; // +0x14
    std::uint16_t actorIndex; // +0x18
    std::uint8_t memberNumber; // +0x1A
    std::uint8_t inMogHouse; // +0x1B
    std::uint8_t kind; // +0x1C
    std::uint8_t hpPercent; // +0x1D
    std::uint8_t mpPercent; // +0x1E
    std::uint8_t unused1F; // +0x1F
    std::uint16_t zone; // +0x20
    std::uint8_t mainJob; // +0x22
    std::uint8_t mainLevel; // +0x23
    std::uint8_t supportJob; // +0x24
    std::uint8_t supportLevel; // +0x25
    std::uint8_t masterLevel; // +0x26
    std::uint8_t storedFlags; // +0x27
};
#pragma pack(pop)
static_assert(sizeof(GroupMemberStatusPrefix) == 0x28);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | characterId | uint32_t | Member whose stored record is updated. | 0–4294967295; server-assigned identity. |
| +0x08 | hp | int32_t | Current HP, used by member status displays. | -2147483648–2147483647 HP in storage; ordinary amounts are nonnegative. |
| +0x0C | mp | int32_t | Current MP, used by member status displays. | -2147483648–2147483647 MP in storage; ordinary amounts are nonnegative. |
| +0x10 | tp | int32_t | Current TP. | -2147483648–2147483647 TP in storage; ordinary TP is 0–3000. The display changes color at 1000 TP. |
| +0x14 | attributes | uint32_t | Party number and group roles. | Bit tables below. |
| +0x18 | actorIndex | uint16_t | Member entity in the zone. | 16-bit storage; ordinary zone entity indexes are 0–2303. |
| +0x1A | memberNumber | uint8_t | Member number used to resolve event-script member references. | 0–255; reference 0 selects the local player instead of comparing this number. |
| +0x1B | inMogHouse | uint8_t | Whether to store a Mog House zone for this member. | 0 no; 1–255 yes. |
| +0x1C | kind | uint8_t | Table containing the member. | Same group-kind mapping as 0x0C8. |
| +0x1D | hpPercent | uint8_t | HP percentage for the gauge. | 0–100 percent in ordinary use; byte storage 0–255. |
| +0x1E | mpPercent | uint8_t | MP percentage for the gauge. | 0–100 percent in ordinary use; byte storage 0–255. |
| +0x1F | unused1F | uint8_t | The client never reads these bytes. | No defined value. |
| +0x20 | zone | uint16_t | Zone for a remote member and for Mog House location. | 0–65535. With inMogHouse nonzero, zone 0 uses the local player’s zone. |
| +0x22 | mainJob | uint8_t | Main job. | See job-number table. |
| +0x23 | mainLevel | uint8_t | Main-job level. | 0–255 levels in storage. |
| +0x24 | supportJob | uint8_t | Support job. | See job-number table. |
| +0x25 | supportLevel | uint8_t | Support-job level. | 0–255 levels in storage. |
| +0x26 | masterLevel | uint8_t | Master Level stored with the job profile; not used by the party-row job display. | 0–255 levels in storage. |
| +0x27 | storedFlags | uint8_t | Two stored flags; remaining bits are unused. | See table below. |
| +0x28 | name | char[] | Member name copied for party and alliance displays. | Up to 15 bytes; copy-length formula below. |

### Party number and roles

The low two bits are a packed party number: `(attributes & 0x03) >> 0`, range 0–3. Members with the same number belong to the same party within the alliance. The client compares it with the local player's number when drawing party and alliance lists. Value 0 selects standalone-party handling. Values 1, 2, and 3 distinguish the three parties of an alliance; the local player’s party is displayed first regardless of its number.

| Bit range | Mask | Shift | Meaning |
|---|---|---|---|
| 0–1 | `0x03` | 0 | Party number, 0–3. |

The other low-byte bits are independent flags. Each set bit contributes its mask.

| Bit | Mask | Meaning |
|---|---|---|
| 2 | `0x04` | Party leader. |
| 3 | `0x08` | Alliance leader. |
| 4 | `0x10` | Party quartermaster, the selected recipient for treasure. |
| 5 | `0x20` | Alliance quartermaster. |
| 6 | `0x40` | Linkshell owner; also enables the owner's linkshell-breakup request. |
| 7 | `0x80` | Going by the paired linkshell-owner role, this records sackholder status; stored without a separate client action. |

For a made-up example, `0x15 = 1 + 0x04 + 0x10` puts the member in party 1 and marks that member as its leader and quartermaster.

The attribute word extends the low-byte roles with:

| Bit | Mask | Meaning |
|---|---|---|
| 8 | `0x00000100` | Level Sync target; the party menu marks this member and uses it when ending or changing Level Sync. |
| 9 | `0x00000200` | Stored with the member; no separate client behavior. |
| 10 | `0x00000400` | Stored with the member; no separate client behavior. |
| 11 | `0x00000800` | Stored with the member; no separate client behavior. |
| 12 | `0x00001000` | Stored with the member; no separate client behavior. |
| 13 | `0x00002000` | Stored with the member; no separate client behavior. |
| 14 | `0x00004000` | Stored with the member; no separate client behavior. |
| 15 | `0x00008000` | Stored with the member; no separate client behavior. |
| 16 | `0x00010000` | Stored with the member; no separate client behavior. |
| 17 | `0x00020000` | Stored with the member; no separate client behavior. |
| 18 | `0x00040000` | Stored with the member; no separate client behavior. |
| 19 | `0x00080000` | Stored with the member; no separate client behavior. |
| 20 | `0x00100000` | Stored with the member; no separate client behavior. |
| 21 | `0x00200000` | Stored with the member; no separate client behavior. |
| 22 | `0x00400000` | Stored with the member; no separate client behavior. |
| 23 | `0x00800000` | Stored with the member; no separate client behavior. |
| 24 | `0x01000000` | Stored with the member; no separate client behavior. |
| 25 | `0x02000000` | Stored with the member; no separate client behavior. |
| 26 | `0x04000000` | Stored with the member; no separate client behavior. |
| 27 | `0x08000000` | Stored with the member; no separate client behavior. |
| 28 | `0x10000000` | Stored with the member; no separate client behavior. |
| 29 | `0x20000000` | Stored with the member; no separate client behavior. |
| 30 | `0x40000000` | Stored with the member; no separate client behavior. |
| 31 | `0x80000000` | Stored with the member; no separate client behavior. |

For a made-up example, `attributes = 0x105 = 1 + 0x04 + 0x100` selects party 1, party leader, and Level Sync.

### Stored flags at +0x27

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x01` | Stored with the member; not used by the client. |
| 1 | `0x02` | Stored with the member; not used by the client. |
| 2 | `0x04` | The client never reads this bit. |
| 3 | `0x08` | The client never reads this bit. |
| 4 | `0x10` | The client never reads this bit. |
| 5 | `0x20` | The client never reads this bit. |
| 6 | `0x40` | The client never reads this bit. |
| 7 | `0x80` | The client never reads this bit. |

For a made-up example, `storedFlags = 3 = 0x01 + 0x02` stores both flags without changing the display.

### Name and zone

The member name starts at `+0x28`. The client copies at most `min(15, packetBytes - 44)` bytes and adds a NUL; a zero-length name leaves the member unchanged. Allow four bytes after the used name bytes when choosing the packet length, then round up to four bytes. Name bytes use the client’s Shift-JIS based text encoding.

The group kind follows the [roster’s mapping](../Server/0x0C8.md#group-kind). Zone numbers select the [zone-name text table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md); for example, 230 is Southern San d’Oria and 231 is Northern San d’Oria. A nonzero zone is kept as the member’s remote location. With inMogHouse zero, the stored Mog House location is cleared.

### Job numbers

These select names in the [job-name text table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). Byte storage allows 0–255; the named jobs are:

| Value | Job | Value | Job |
|---|---|---|---|
| 0 | None | 12 | Samurai |
| 1 | Warrior | 13 | Ninja |
| 2 | Monk | 14 | Dragoon |
| 3 | White Mage | 15 | Summoner |
| 4 | Black Mage | 16 | Blue Mage |
| 5 | Red Mage | 17 | Corsair |
| 6 | Thief | 18 | Puppetmaster |
| 7 | Paladin | 19 | Dancer |
| 8 | Dark Knight | 20 | Scholar |
| 9 | Beastmaster | 21 | Geomancer |
| 10 | Bard | 22 | Rune Fencer |
| 11 | Ranger | 23 | Monstrosity |

Values 24–255 have no named job. The job-name table displays a placeholder for 23; the client uses this job number for Monstrosity.


## What the client does with it

The client finds an existing record by group kind and character ID, replaces its status, and refreshes its display order. It also copies the attributes to the local player’s group state when the IDs match. It does not add a previously absent member; [0x0E2](../Server/0x0E2.md) can add one.
