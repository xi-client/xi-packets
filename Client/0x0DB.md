# 0x0DB — Save chat filters and party languages

Checked against the December 2026 client.

## What it is for

Sends the saved player configuration along with a language update. Message-filter and anonymity changes use kind 0. The party-language menu uses kind 1.

## Layout

The packet is 40 bytes (`0x28`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct PlayerConfigurationUpdate {
    std::uint8_t header[4];                   // +0x00
    std::uint8_t unused04;                    // +0x04
    std::uint8_t unused05;                    // +0x05
    std::uint8_t kind;                        // +0x06
    std::uint8_t unused07;                    // +0x07
    std::uint8_t playerFlags;                 // +0x08
    std::uint8_t behaviorFlags;               // +0x09
    std::uint8_t unusedConfiguration;         // +0x0A
    std::uint8_t statusFlags;                 // +0x0B
    std::uint32_t messageFilter;              // +0x0C
    std::uint32_t messageFilter2;             // +0x10
    std::uint8_t unusedMiddle[16];            // +0x14
    std::uint32_t parameter;                  // +0x24
};
#pragma pack(pop)
static_assert(sizeof(PlayerConfigurationUpdate) == 0x28);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | unused04 | uint8_t | Cleared and sent; never read by the client. | Always 0. |
| +0x05 | unused05 | uint8_t | Cleared and sent; never read by the client. | Always 0. |
| +0x06 | kind | uint8_t | Which language update accompanies the configuration. | 0, 1, 2, 3; kind table below. |
| +0x07 | unused07 | uint8_t | Cleared and sent; never read by the client. | Always 0. |
| +0x08 | playerFlags | uint8_t | Saved player flags and packed language and GM values. | Bit tables below. |
| +0x09 | behaviorFlags | uint8_t | Saved behaviour flags and message-filter level. | Bit tables below. |
| +0x0A | unusedConfiguration | uint8_t | Copied from the saved configuration; never read by the client. | 0–255 in storage. |
| +0x0B | statusFlags | uint8_t | Saved mentor, new-adventurer, head-display and recruitment settings. | Bit table below. |
| +0x0C | messageFilter | uint32_t | First message-filter word. | Independent flags, below. |
| +0x10 | messageFilter2 | uint32_t | Second message-filter word. | Independent flags, below. |
| +0x14 | unusedMiddle | uint8_t[16] | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |
| +0x24 | parameter | uint32_t | Language argument, interpreted according to kind. | 32-bit storage, 0–4294967295; kind table below. |

### Configuration bytes

These twelve bytes copy the player’s saved configuration from [server 0x0B4](../Server/0x0B4.md). They are present for every update kind. The offsets here are packet offsets.

For the independent flags, 1 means the stated setting is on and 0 means it is off. A copied bit that the client does not use is identified separately.

| Offset | Bit | Mask | Meaning |
|---|---|---|---|
| +0x08 | 0 | `0x01` | Seeking a party |
| +0x08 | 1 | `0x02` | Away |
| +0x08 | 2 | `0x04` | Anonymous: withhold job and level information from other players |
| +0x09 | 0 | `0x01` | Visibility setting returned by an unused query; no active client feature reads it |
| +0x09 | 1 | `0x02` | Copied, never read by the client |
| +0x09 | 2 | `0x04` | Copied, never read by the client |
| +0x09 | 5 | `0x20` | Copied, never read by the client |
| +0x09 | 6 | `0x40` | Automatic targeting disabled |
| +0x09 | 7 | `0x80` | Automatic party joining enabled |
| +0x0B | 0 | `0x01` | Mentor feature unlocked; enables its Help Desk choices |
| +0x0B | 1 | `0x02` | Mentor status enabled |
| +0x0B | 2 | `0x04` | New adventurer status disabled |
| +0x0B | 3 | `0x08` | Head equipment display disabled |
| +0x0B | 4 | `0x10` | Copied, never read by the client |
| +0x0B | 5 | `0x20` | Recruitment status enabled |
| +0x0B | 6 | `0x40` | Copied, never read by the client |
| +0x0B | 7 | `0x80` | Copied, never read by the client |

For a made-up example, configuration byte `+0x08 = 0x05 = 0x01 + 0x04` combines seeking a party and anonymous status, with its two packed numeric fields zero.

The remaining packed numeric fields are not independent flags. Extract each as `(byte & mask) >> shift`.

| Offset | Bits | Mask | Shift | Meaning | Values |
|---|---|---|---|---|---|
| +0x08 | 3–4 | `0x18` | 3 | Saved language code | 0, 1, 2, 3 are returned unchanged by the setting query; no language selection in this client uses that query. |
| +0x08 | 5–7 | `0xE0` | 5 | Saved GM level | 0–7; returned unchanged by a query. Actor name symbols use separate server state. |
| +0x09 | 3–4 | `0x18` | 3 | System-message filter level | 0, 1, 2, 3; a message is hidden when this is greater than that message’s assigned threshold. |

Byte `+0x0A` is copied from the server configuration and never read by the client. The two following words control chat and battle-message filtering.

### Message-filter bits

Each filter word has independent bits. Set bits hide the named message group; clear bits allow it, subject to other local chat options. First-word bit 2 is only an older menu setting and has no current message rule. The other names below are the chat-filter menu labels from [message table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md) bank 11. The first word is at `+0x0C`, the second at `+0x10`.

| Bit | Mask | First word | Second word |
|---|---|---|---|
| 0 | `0x00000001` | Say | Special action effects on/by others |
| 1 | `0x00000002` | Shout | Special actions started on/by others |
| 2 | `0x00000004` | Older menu labels this Your successful attacks; no current message rule | Attacks by foes |
| 3 | `0x00000008` | Emotes | Missed attacks by foes |
| 4 | `0x00000010` | Special actions started on/by you | Attacks evaded by foes |
| 5 | `0x00000020` | Special action effects on/by you | Damage taken by foes |
| 6 | `0x00000040` | Attacks by you | Special action effects on/by foes |
| 7 | `0x00000080` | Missed attacks by you | Special actions started on/by foes |
| 8 | `0x00000100` | Attacks you evade | Campaign-Related Data |
| 9 | `0x00000200` | Damage you take | Tell messages deemed spam |
| 10 | `0x00000400` | Special action effects on/by NPCs | Shout/Yell messages deemed spam |
| 11 | `0x00000800` | Attacks by NPCs | No menu setting; not used for message filtering |
| 12 | `0x00001000` | Missed attacks by NPCs | No menu setting; not used for message filtering |
| 13 | `0x00002000` | Special action effects on/by party | Job-specific emote |
| 14 | `0x00004000` | Attacks by party | Yell |
| 15 | `0x00008000` | Missed attacks by party | Messages from alter egos |
| 16 | `0x00010000` | Attacks evaded by party | No menu setting; not used for message filtering |
| 17 | `0x00020000` | Damage taken by party | Assist J |
| 18 | `0x00040000` | Special action effects on/by allies | Assist E |
| 19 | `0x00080000` | Attacks by allies | No menu setting; not used for message filtering |
| 20 | `0x00100000` | Missed attacks by allies | No menu setting; not used for message filtering |
| 21 | `0x00200000` | Attacks evaded by allies | No menu setting; not used for message filtering |
| 22 | `0x00400000` | Damage taken by allies | No menu setting; not used for message filtering |
| 23 | `0x00800000` | Special actions started on/by party | No menu setting; not used for message filtering |
| 24 | `0x01000000` | Special actions started on/by allies | No menu setting; not used for message filtering |
| 25 | `0x02000000` | Special actions started on/by NPCs | No menu setting; not used for message filtering |
| 26 | `0x04000000` | Others' synthesis and fishing results | No menu setting; not used for message filtering |
| 27 | `0x08000000` | Lot results | No menu setting; not used for message filtering |
| 28 | `0x10000000` | Attacks by others | No menu setting; not used for message filtering |
| 29 | `0x20000000` | Missed attacks by others | No menu setting; not used for message filtering |
| 30 | `0x40000000` | Attacks evaded by others | No menu setting; not used for message filtering |
| 31 | `0x80000000` | Damage taken by others | No menu setting; not used for message filtering |

For a made-up example, first word `0x00000003 = 0x1 + 0x2` hides Say and Shout. Second word `0x0000C000 = 0x4000 + 0x8000` hides Yell and messages from alter egos.

### Update kinds

All kinds have the same structure. Only kind and parameter differ:

| Kind | Parameter at +0x24 | Sent when |
|---|---|---|
| 0 | Stored 32-bit search-language value, copied unchanged | Message filters or anonymity change |
| 1 | Party-search language bits below; callers send the low 16 bits of the saved mask | Entering a zone, and closing a changed party-language menu |
| 2 | A single set bit, `1 << (index & 31)` | Builder exists, but never called |
| 3 | A single set bit, `1 << (index & 31)` | Builder exists, but never called |

Going by the LandSandBoat server, kind 0’s separate value describes search language and bit 4 of kind 1 means Other. The client’s party menu provides these five bits and displays the client’s own language first:

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x00000001` | Japanese |
| 1 | `0x00000002` | English |
| 2 | `0x00000004` | German |
| 3 | `0x00000008` | French |
| 4 | `0x00000010` | Other |
| 5 | `0x00000020` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 6 | `0x00000040` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 7 | `0x00000080` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 8 | `0x00000100` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 9 | `0x00000200` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 10 | `0x00000400` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 11 | `0x00000800` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 12 | `0x00001000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 13 | `0x00002000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 14 | `0x00004000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 15 | `0x00008000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 16 | `0x00010000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 17 | `0x00020000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 18 | `0x00040000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 19 | `0x00080000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 20 | `0x00100000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 21 | `0x00200000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 22 | `0x00400000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 23 | `0x00800000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 24 | `0x01000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 25 | `0x02000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 26 | `0x04000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 27 | `0x08000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 28 | `0x10000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 29 | `0x20000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 30 | `0x40000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |
| 31 | `0x80000000` | No party-menu choice; bits 16–31 are zeroed by the callers’ 16-bit conversion. |

For a made-up example, `0x00000003 = 0x1 + 0x2` selects Japanese and English. If all menu choices are cleared, the menu restores the client’s own language. Kinds 2 and 3 have no active use that assigns names to their 32 possible single-bit values.

## Not known yet

- What server operations were intended for the unused kind 2 and kind 3 builders?

## What the client does with it

The client copies its saved twelve-byte configuration and sends it with the selected kind and argument. Message-filter menus update those saved filter words before sending. The party-language menu keeps a separate local mask, saves changes on close, and sends it again after zone entry. A later server configuration update replaces the stored configuration.
