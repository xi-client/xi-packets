# 0x0FC — Plant seeds or feed a plant

Checked against the December 2026 client.

## What it is for

Adds the selected seeds or crystal to a flowerpot in the Mog House. The packet identifies both the flowerpot and the item being added, including their separate storage locations.

## Layout

The packet is 12 bytes (`0x0C`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct AddGardeningItem {
    std::uint8_t header[4];               // +0x00
    std::uint16_t potItem;                // +0x04
    std::uint16_t addedItem;              // +0x06
    std::uint8_t potIndex;                // +0x08
    std::uint8_t addedIndex;              // +0x09
    std::uint8_t potContainer;            // +0x0A
    std::uint8_t addedContainer;          // +0x0B
};
#pragma pack(pop)
static_assert(sizeof(AddGardeningItem) == 0x0C);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | potItem | uint16_t | Item number of the flowerpot. | 0–65535 item numbers; names and properties come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). For example, 217 Brass Flowerpot; 218 Earthen Flowerpot. |
| +0x06 | addedItem | uint16_t | Item number of the seeds or crystal chosen for that pot. | 0–65535 item numbers; names and properties come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). For example, 4096 Fire Crystal. |
| +0x08 | potIndex | uint8_t | Slot of the flowerpot in potContainer. | 0–255 in storage; selected items use their container slot, normally 1–80. This is not the sorted menu row. |
| +0x09 | addedIndex | uint8_t | Slot of the seeds or crystal in addedContainer. | 0–255 in storage; selected items use their container slot, normally 1–80. This is not the sorted menu row. |
| +0x0A | potContainer | uint8_t | Mog Safe holding the flowerpot. | 1 Mog Safe; 9 Mog Safe 2. Storage range 0–255. |
| +0x0B | addedContainer | uint8_t | Mog Safe holding the item being added. | 1 Mog Safe; 9 Mog Safe 2. Storage range 0–255. |

## What the client does with it

The gardening menu selects the pot, opens a list of eligible seeds or crystals, and sends this request after confirmation. The two container fields are independent: the added item can come from a different Mog Safe. Planting and feeding use the same layout; the selected item and the plant’s state distinguish them.
