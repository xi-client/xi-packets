# 0x0FB — Remove a furnishing from the layout

Checked against the December 2026 client.

## What it is for

Takes a furnishing out of the visible Mog House layout. The item remains in its Mog Safe; this is not a transfer to another inventory container. Use [0x0FA](../Client/0x0FA.md) to place or move it.

## Layout

The packet is 8 bytes (`0x08`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct RemoveFurnishing {
    std::uint8_t header[4];               // +0x00
    std::uint16_t item;                   // +0x04
    std::uint8_t itemIndex;               // +0x06
    std::uint8_t container;               // +0x07
};
#pragma pack(pop)
static_assert(sizeof(RemoveFurnishing) == 0x08);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | item | uint16_t | Item number of the selected furnishing. | 0–65535 item numbers; names and properties come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). For example, 217 is Brass Flowerpot. |
| +0x06 | itemIndex | uint8_t | Slot of the selected furnishing in its Mog Safe. | 0–255 in storage; selected items use their container slot, normally 1–80. This is not the sorted menu row. |
| +0x07 | container | uint8_t | Mog Safe containing the furnishing. | 1 Mog Safe; 9 Mog Safe 2. Storage range 0–255. |

## What the client does with it

The room controls mark the selected furnishing for removal. On its next update, the client sends its container, slot, and item number. Subsequent item state determines whether the furnishing remains placed.
