# 0x0AC — Available weapon skills and abilities

Checked against the December 2026 client.

## What it is for

Replaces the server-supplied part of the player’s ability list. These flags select weapon skills, job abilities and pet commands; their definitions supply names, menu categories and requirements.

## Layout

The packet is 228 bytes (`0xE4`), including the [common header](../Basics/Header.md). Ability n is bit `n % 8` of the byte at `+0x04 + n/8`, using integer division.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct AvailableAbilities {
    std::uint8_t header[4];         // +0x00
    std::uint8_t available[224];    // +0x04
};
static_assert(sizeof(AvailableAbilities) == 0xE4);
#pragma pack(pop)
```


## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | available | uint8_t[224] | One bit per ability-table record. Set includes the ability in the learned list; clear removes it. | 1792 bits, ability-table IDs 0–1791. The list skips ID 0. |

| Bit | Mask | Meaning in byte b |
|---|---|---|
| 0 | `0x01` | Make ability available `8*b+0`. |
| 1 | `0x02` | Make ability available `8*b+1`. |
| 2 | `0x04` | Make ability available `8*b+2`. |
| 3 | `0x08` | Make ability available `8*b+3`. |
| 4 | `0x10` | Make ability available `8*b+4`. |
| 5 | `0x20` | Make ability available `8*b+5`. |
| 6 | `0x40` | Make ability available `8*b+6`. |
| 7 | `0x80` | Make ability available `8*b+7`. |

For a made-up example, byte 0 equal to `0x06 = 0x02 + 0x04` enables Combo (1) and Shoulder Tackle (2). Ability-table record 528 is Mighty Strikes: it is byte 66, bit 0, at packet `+0x46`. Names and menu behavior come from [ability records](https://github.com/xi-client/xi-dats/blob/master/Formats/Chunk_53.md) and localized [ability text](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). A job/pet command parameter uses the table number minus 512; see [0x01A](../Client/0x01A.md).

## What the client does with it

The client replaces the first 224 bytes of its ability bitmap. It separately builds the next 128 bytes for actor-specific abilities; those are outside this packet. Once both parts are ready, the menu synchronizes its learned list, and named-ability commands use the same list. The bitmap does not itself start an action or set a recast timer.
