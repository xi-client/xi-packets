# 0x0AD — Maze vouchers and runes

Checked against the December 2026 client.

## What it is for

Supplies the maze vouchers and maze runes available in the Moblin Maze Mongers placement menu. The menu uses these bits to build the voucher and rune lists.

## Layout

The packet is 132 bytes (`0x84`), including the [common header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct MazeAvailability {
    std::uint8_t header[4];         // +0x00
    std::uint8_t vouchers[8];       // +0x04
    std::uint8_t runes[64];         // +0x0C
    std::uint8_t unusedTail[56];    // +0x4C
};
static_assert(sizeof(MazeAvailability) == 0x84);
#pragma pack(pop)
```


## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | vouchers | uint8_t[8] | Available maze vouchers. Set bit n adds item 28736+n to the voucher list. | 64 bit positions, item IDs 28736–28799. |
| +0x0C | runes | uint8_t[64] | Available maze runes. Set bit n adds item 28800+n to the rune list. | 512 bit positions, item IDs 28800–29311. |
| +0x4C | unusedTail | uint8_t[56] | Copied into player state; not used by the placement menu or other client features. | No defined values. |

### Availability bits

Byte b is at `+0x04+b` for vouchers (`b = 0..7`) or `+0x0C+b` for runes (`b = 0..63`).

| Bit | Mask | Voucher item | Rune item |
|---|---|---|---|
| 0 | `0x01` | `28736+8*b+0` | `28800+8*b+0` |
| 1 | `0x02` | `28736+8*b+1` | `28800+8*b+1` |
| 2 | `0x04` | `28736+8*b+2` | `28800+8*b+2` |
| 3 | `0x08` | `28736+8*b+3` | `28800+8*b+3` |
| 4 | `0x10` | `28736+8*b+4` | `28800+8*b+4` |
| 5 | `0x20` | `28736+8*b+5` | `28800+8*b+5` |
| 6 | `0x40` | `28736+8*b+6` | `28800+8*b+6` |
| 7 | `0x80` | `28736+8*b+7` | `28800+8*b+7` |

For a made-up example, voucher byte 0 equal to `0x03 = 0x01 + 0x02` lists Maze Voucher 01 (28736) and Maze Voucher 02 (28737). Rune bit 0 lists Maze Rune 001 (28800). The [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md) supply every selected entry’s name, help and placement rules; English file 55667 contains these item ranges.

## What the client does with it

The client replaces all 128 bytes and marks the data ready. It lists set voucher bits, highlights the currently selected voucher, and lists set rune bits that match the selected category. The active voucher’s allowed-rune bits and the rune’s item definition determine whether a rune is selectable, grey, already placed or pending placement.
