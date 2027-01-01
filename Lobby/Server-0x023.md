# 0x023 — World names

Checked against the December 2026 client.

## What it is for

Answers [Client 0x024](../Lobby/Client-0x024.md). Supplies the world-number-to-name list used by world choice, transfer dialogs, and world names shown by other menus.

## Layout

The total length is `0x20 + 0x14*worldCount` bytes, recorded by packetSize. The 32-byte prefix is followed by worldCount records of 20 bytes each. Integers are little-endian; offsets include the 28-byte lobby header. The [game-packet header](../Basics/Header.md) is separate.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct WorldListPrefix {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t worldCount; // +0x1C
};
#pragma pack(pop)
static_assert(sizeof(WorldListPrefix) == 0x20);
```

Each record has this layout (comments use B as its packet-relative base):

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct WorldEntry {
    std::uint32_t worldNumber; // B + 0x00
    char name[16]; // B + 0x04
};
#pragma pack(pop)
static_assert(sizeof(WorldEntry) == 0x14);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | Length in bytes; the body follows at +0x1C. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x023`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | worldCount | uint32_t | Number of 20-byte world records after the prefix. | 0–144 records in a single message of up to 2920 bytes; the stored world list has 200 entries. |

### World records

For record `i` (starting at 0), `B = 0x20 + 0x14*i`. The offsets below are relative to B.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| B + 0x00 | worldNumber | uint32_t | Number matched by world-name lookups and used for world selection. | 0–4294967295; the supplied name decides which world it denotes. |
| B + 0x04 | name | char[16] | World name displayed in world-selection dialogs and used by world-name lookups. | 16-byte NUL-terminated single-byte text; examples of world names are Asura and Bahamut. |

World numbers are supplied by the server, rather than fixed by a client enumeration. A lookup with no matching record returns `unknown`.

## What the client does with it

The client replaces the stored count and copies that many world records. To display a world name it searches the list for the requested number. Character creation can copy a chosen name into [Client 0x022](../Lobby/Client-0x022.md); transfer uses the number in [Client 0x02B](../Lobby/Client-0x02B.md).
