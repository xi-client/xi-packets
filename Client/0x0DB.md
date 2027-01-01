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
| +0x0A | unusedConfiguration | uint8_t | Copied back to the server; no client feature interprets this byte. | 0–255 in storage. |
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
| +0x09 | 1 | `0x02` | Copied back to the server; not used for a client setting |
| +0x09 | 2 | `0x04` | Copied back to the server; not used for a client setting |
| +0x09 | 5 | `0x20` | Copied back to the server; not used for a client setting |
| +0x09 | 6 | `0x40` | Automatic targeting disabled |
| +0x09 | 7 | `0x80` | Automatic party joining enabled |
| +0x0B | 0 | `0x01` | Mentor feature unlocked; enables its Help Desk choices |
| +0x0B | 1 | `0x02` | Mentor status enabled |
| +0x0B | 2 | `0x04` | New adventurer status disabled |
| +0x0B | 3 | `0x08` | Head equipment display disabled |
| +0x0B | 4 | `0x10` | Copied back to the server; not used for a client setting |
| +0x0B | 5 | `0x20` | Recruitment status enabled |
| +0x0B | 6 | `0x40` | Copied back to the server; not used for a client setting |
| +0x0B | 7 | `0x80` | Copied back to the server; not used for a client setting |

For a made-up example, configuration byte `+0x08 = 0x05 = 0x01 + 0x04` combines seeking a party and anonymous status, with its two packed numeric fields zero.

The remaining packed numeric fields are not independent flags. Extract each as `(byte & mask) >> shift`.

| Offset | Bits | Mask | Shift | Meaning | Values |
|---|---|---|---|---|---|
| +0x08 | 3–4 | `0x18` | 3 | Saved language code | 0, 1, 2, 3 are returned unchanged by the setting query; no language selection in this client uses that query. |
| +0x08 | 5–7 | `0xE0` | 5 | Saved GM level | 0–7; returned unchanged by a query. Actor name symbols use separate server state. |
| +0x09 | 3–4 | `0x18` | 3 | System-message filter level | 0, 1, 2, 3; a message is hidden when this is greater than that message’s assigned threshold. |

The two following words control chat and battle-message filtering.

### Message-filter bits

Each filter word has independent bits. Set bits hide the named message group; clear bits allow it, subject to other local chat options. First-word bit 2 is only an older menu setting and has no current message rule. The other names below are the chat-filter menu labels from [message table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md) bank 11. The first word is at `+0x0C`, the second at `+0x10`.

First word (`+0x0C`):

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x00000001` | Say |
| 1 | `0x00000002` | Shout |
| 2 | `0x00000004` | Older menu labels this Your successful attacks; no current message rule |
| 3 | `0x00000008` | Emotes |
| 4 | `0x00000010` | Special actions started on/by you |
| 5 | `0x00000020` | Special action effects on/by you |
| 6 | `0x00000040` | Attacks by you |
| 7 | `0x00000080` | Missed attacks by you |
| 8 | `0x00000100` | Attacks you evade |
| 9 | `0x00000200` | Damage you take |
| 10 | `0x00000400` | Special action effects on/by NPCs |
| 11 | `0x00000800` | Attacks by NPCs |
| 12 | `0x00001000` | Missed attacks by NPCs |
| 13 | `0x00002000` | Special action effects on/by party |
| 14 | `0x00004000` | Attacks by party |
| 15 | `0x00008000` | Missed attacks by party |
| 16 | `0x00010000` | Attacks evaded by party |
| 17 | `0x00020000` | Damage taken by party |
| 18 | `0x00040000` | Special action effects on/by allies |
| 19 | `0x00080000` | Attacks by allies |
| 20 | `0x00100000` | Missed attacks by allies |
| 21 | `0x00200000` | Attacks evaded by allies |
| 22 | `0x00400000` | Damage taken by allies |
| 23 | `0x00800000` | Special actions started on/by party |
| 24 | `0x01000000` | Special actions started on/by allies |
| 25 | `0x02000000` | Special actions started on/by NPCs |
| 26 | `0x04000000` | Others' synthesis and fishing results |
| 27 | `0x08000000` | Lot results |
| 28 | `0x10000000` | Attacks by others |
| 29 | `0x20000000` | Missed attacks by others |
| 30–31 | `0xC0000000` | Copied; not used for message filtering |

Second word (`+0x10`):

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x00000001` | Attacks evaded by others |
| 1 | `0x00000002` | Damage taken by others |
| 2 | `0x00000004` | Special action effects on/by others |
| 3 | `0x00000008` | Special actions started on/by others |
| 4 | `0x00000010` | Attacks by foes |
| 5 | `0x00000020` | Missed attacks by foes |
| 6 | `0x00000040` | Attacks evaded by foes |
| 7 | `0x00000080` | Damage taken by foes |
| 8 | `0x00000100` | Special action effects on/by foes |
| 9 | `0x00000200` | Special actions started on/by foes |
| 10 | `0x00000400` | Campaign-Related Data |
| 11 | `0x00000800` | Tell messages deemed spam |
| 12 | `0x00001000` | Shout/Yell messages deemed spam |
| 13 | `0x00002000` | No menu setting; not used for message filtering |
| 14 | `0x00004000` | No menu setting; not used for message filtering |
| 15 | `0x00008000` | Job-specific emote |
| 16 | `0x00010000` | Yell |
| 17 | `0x00020000` | Messages from alter egos |
| 18 | `0x00040000` | No menu setting; not used for message filtering |
| 19 | `0x00080000` | Assist J |
| 20 | `0x00100000` | Assist E |
| 21–31 | `0xFFE00000` | Copied; not used for message filtering |

For a made-up example, first word `0x00000003 = 0x1 + 0x2` hides Say and Shout. Second word `0x00030000 = 0x10000 + 0x20000` hides Yell and messages from alter egos.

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
| 5–15 | `0x0000FFE0` | No party-menu choice; copied from the saved mask |
| 16–31 | `0xFFFF0000` | Always 0 in kind 1; the client sends only the saved mask’s low 16 bits |

For a made-up example, `0x00000003 = 0x1 + 0x2` selects Japanese and English. If all menu choices are cleared, the menu restores the client’s own language. Kinds 2 and 3 have no active use that assigns names to their 32 possible single-bit values.

## What the client does with it

The client copies its saved twelve-byte configuration and sends it with the selected kind and argument. Message-filter menus update those saved filter words before sending. The party-language menu keeps a separate local mask, saves changes on close, and sends it again after zone entry. A later server configuration update replaces the stored configuration.
