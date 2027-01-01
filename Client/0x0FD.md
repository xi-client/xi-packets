# 0x0FD — Examine a Mog House plant

Checked against the December 2026 client.

## What it is for

Sent when the player examines a flowerpot through the gardening menus. The client also describes the plant using the growth state already stored with the pot’s item data.

## Layout

The packet is 8 bytes (`0x08`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct ExaminePlant {
    std::uint8_t header[4];               // +0x00
    std::uint16_t potItem;                // +0x04
    std::uint8_t potIndex;                // +0x06
    std::uint8_t potContainer;            // +0x07
};
#pragma pack(pop)
static_assert(sizeof(ExaminePlant) == 0x08);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | potItem | uint16_t | Item number of the examined flowerpot. | 0–65535 item numbers; names and properties come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). For example, 217 Brass Flowerpot; 218 Earthen Flowerpot. |
| +0x06 | potIndex | uint8_t | Flowerpot’s slot in its Mog Safe. | 0–255 in storage; selected items use their container slot, normally 1–80. This is not the sorted menu row. |
| +0x07 | potContainer | uint8_t | Mog Safe containing that flowerpot. | 1 Mog Safe; 9 Mog Safe 2. Storage range 0–255. |

## What the client does with it

The client sends the selected pot’s item number, slot, and container. It then rereads the pot’s current item data to choose the displayed growth description, including paired message variants. This packet carries no new growth stage or examination text.
