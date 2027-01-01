# 0x0AE — Available mounts

Checked against the December 2026 client.

## What it is for

Replaces the player’s mount unlocks. The mount menu and named mount command use the same set of bits. A set bit makes that mount available to select; riding restrictions are checked separately.

## Layout

The packet is 12 bytes, including the [common header](../Basics/Header.md). Mount n is bit `n % 8` of the byte at `+0x04 + n/8`, using integer division.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct AvailableMounts {
    std::uint8_t header[4];         // +0x00
    std::uint8_t unlocked[8];       // +0x04
};
static_assert(sizeof(AvailableMounts) == 12);
#pragma pack(pop)
```


## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | unlocked | uint8_t[8] | One unlock bit per mount-list index. | 64 bits, indexes 0–63; set means available, clear means unavailable. |

### Mount bits

For mount n, the offset is `+0x04+n/8` and the mask is `1 << (n % 8)`.

| Mount n | Byte offset | Mask | Name |
|---|---|---|---|
| 0 | `+0x04` | `0x01` | Chocobo |
| 1 | `+0x04` | `0x02` | Raptor |
| 2 | `+0x04` | `0x04` | Tiger |
| 3 | `+0x04` | `0x08` | Crab |
| 4 | `+0x04` | `0x10` | Red Crab |
| 5 | `+0x04` | `0x20` | Bomb |
| 6 | `+0x04` | `0x40` | Sheep |
| 7 | `+0x04` | `0x80` | Morbol |
| 8 | `+0x05` | `0x01` | Crawler |
| 9 | `+0x05` | `0x02` | Fenrir |
| 10 | `+0x05` | `0x04` | Beetle |
| 11 | `+0x05` | `0x08` | Moogle |
| 12 | `+0x05` | `0x10` | Magic Pot |
| 13 | `+0x05` | `0x20` | Tulfaire |
| 14 | `+0x05` | `0x40` | Warmachine |
| 15 | `+0x05` | `0x80` | Xzomit |
| 16 | `+0x06` | `0x01` | Hippogryph |
| 17 | `+0x06` | `0x02` | Spectral Chair |
| 18 | `+0x06` | `0x04` | Spheroid |
| 19 | `+0x06` | `0x08` | Omega |
| 20 | `+0x06` | `0x10` | Coeurl |
| 21 | `+0x06` | `0x20` | Goobbue |
| 22 | `+0x06` | `0x40` | Raaz |
| 23 | `+0x06` | `0x80` | Levitus |
| 24 | `+0x07` | `0x01` | Adamantoise |
| 25 | `+0x07` | `0x02` | Dhalmel |
| 26 | `+0x07` | `0x04` | Doll |
| 27 | `+0x07` | `0x08` | Golden Bomb |
| 28 | `+0x07` | `0x10` | Buffalo |
| 29 | `+0x07` | `0x20` | Wivre |
| 30 | `+0x07` | `0x40` | Red Raptor |
| 31 | `+0x07` | `0x80` | Iron Giant |
| 32 | `+0x08` | `0x01` | Byakko |
| 33 | `+0x08` | `0x02` | Noble Chocobo |
| 34 | `+0x08` | `0x04` | Ixion |
| 35 | `+0x08` | `0x08` | Phuabo |
| 36 | `+0x08` | `0x10` | Craklaw |
| 37 | `+0x08` | `0x20` | Alicorn |
| 38 | `+0x08` | `0x40` | Bubble Crab |
| 39 | `+0x08` | `0x80` | No name row in the mount text file. |
| 40 | `+0x09` | `0x01` | No name row in the mount text file. |
| 41 | `+0x09` | `0x02` | No name row in the mount text file. |
| 42 | `+0x09` | `0x04` | No name row in the mount text file. |
| 43 | `+0x09` | `0x08` | No name row in the mount text file. |
| 44 | `+0x09` | `0x10` | No name row in the mount text file. |
| 45 | `+0x09` | `0x20` | No name row in the mount text file. |
| 46 | `+0x09` | `0x40` | No name row in the mount text file. |
| 47 | `+0x09` | `0x80` | No name row in the mount text file. |
| 48 | `+0x0A` | `0x01` | No name row in the mount text file. |
| 49 | `+0x0A` | `0x02` | No name row in the mount text file. |
| 50 | `+0x0A` | `0x04` | No name row in the mount text file. |
| 51 | `+0x0A` | `0x08` | No name row in the mount text file. |
| 52 | `+0x0A` | `0x10` | No name row in the mount text file. |
| 53 | `+0x0A` | `0x20` | No name row in the mount text file. |
| 54 | `+0x0A` | `0x40` | No name row in the mount text file. |
| 55 | `+0x0A` | `0x80` | No name row in the mount text file. |
| 56 | `+0x0B` | `0x01` | No name row in the mount text file. |
| 57 | `+0x0B` | `0x02` | No name row in the mount text file. |
| 58 | `+0x0B` | `0x04` | No name row in the mount text file. |
| 59 | `+0x0B` | `0x08` | No name row in the mount text file. |
| 60 | `+0x0B` | `0x10` | No name row in the mount text file. |
| 61 | `+0x0B` | `0x20` | No name row in the mount text file. |
| 62 | `+0x0B` | `0x40` | No name row in the mount text file. |
| 63 | `+0x0B` | `0x80` | No name row in the mount text file. |

For a made-up example, the first byte `0x06 = 0x02 + 0x04` unlocks Raptor and Tiger. Mount names and icons come from [text file 55681](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md); help comes from file 55682.

## What the client does with it

The client copies all eight bytes and marks mount data ready. Before it is ready, mount lookup supplies no unlock bitmap. The menu lists unlocked mounts and resolves names and help by the same index. [0x01A](../Client/0x01A.md), action 26, sends the chosen index.
