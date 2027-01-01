# 0x0AA — Known spells

Checked against the December 2026 client.

## What it is for

Replaces the list of spells known to the player. The magic menu and named spell commands use these bits along with the spell’s job, level and other casting requirements.

## Layout

The packet is 132 bytes (`0x84`), including the [common header](../Basics/Header.md). Spell n is bit `n % 8` of the byte at `+0x04 + n/8`, using integer division.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct KnownSpells {
    std::uint8_t header[4];         // +0x00
    std::uint8_t known[128];        // +0x04
};
static_assert(sizeof(KnownSpells) == 0x84);
#pragma pack(pop)
```


## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | known | uint8_t[128] | One bit per spell-table number. Set means known; clear means absent from the learned spell list. | 1024 bits, spell IDs 0–1023. The list skips ID 0. |

| Bit | Mask | Meaning in byte b |
|---|---|---|
| 0 | `0x01` | Know spell `8*b+0`. |
| 1 | `0x02` | Know spell `8*b+1`. |
| 2 | `0x04` | Know spell `8*b+2`. |
| 3 | `0x08` | Know spell `8*b+3`. |
| 4 | `0x10` | Know spell `8*b+4`. |
| 5 | `0x20` | Know spell `8*b+5`. |
| 6 | `0x40` | Know spell `8*b+6`. |
| 7 | `0x80` | Know spell `8*b+7`. |

For a made-up example, byte 0 equal to `0x06 = 0x02 + 0x04` makes Cure (1) and Cure II (2) known. Spell names and requirements come from the [spell records](https://github.com/xi-client/xi-dats/blob/master/Formats/Chunk_49.md) and localized [text tables](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). Each of the 1024 bit positions uses that spell’s table number; the packet gives no separate spell names.

## What the client does with it

The client replaces all 128 bytes and marks spell data ready. The magic list synchronizes IDs 1–1023 against this bitmap, adding newly set spells and removing cleared spells. Knowing a spell does not by itself make it castable: the selected spell’s other requirements are checked separately.
