# 0x0FE — Harvest or discard a Mog House plant

Checked against the December 2026 client.

## What it is for

Confirms either gathering a plant’s yields or throwing the plant away. Both choices name the flowerpot; the last assigned byte distinguishes the requested action. [0x0FC](../Client/0x0FC.md) handles planting and feeding.

## Layout

The packet is 12 bytes (`0x0C`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct HarvestPlant {
    std::uint8_t header[4];               // +0x00
    std::uint16_t potItem;                // +0x04
    std::uint8_t potIndex;                // +0x06
    std::uint8_t potContainer;            // +0x07
    std::uint8_t action;                  // +0x08
    std::uint8_t unusedTail[3];           // +0x09
};
#pragma pack(pop)
static_assert(sizeof(HarvestPlant) == 0x0C);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | potItem | uint16_t | Item number of the selected flowerpot. | 0–65535 item numbers; names and properties come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). For example, 217 Brass Flowerpot; 218 Earthen Flowerpot. |
| +0x06 | potIndex | uint8_t | Flowerpot’s slot in its Mog Safe. | 0–255 in storage; selected items use their container slot, normally 1–80. This is not the sorted menu row. |
| +0x07 | potContainer | uint8_t | Mog Safe containing the flowerpot. | 1 Mog Safe; 9 Mog Safe 2. Storage range 0–255. |
| +0x08 | action | uint8_t | Which gardening confirmation the player accepted. | 0 gather the current plant yields; 1 throw the plant away. Other values are not produced; this is an enum, not bit flags. |
| +0x09 | unusedTail | uint8_t[3] | The client leaves these bytes unassigned and does not interpret them. | No defined value. |

## What the client does with it

Accepting the gather-yields prompt sends action 0; accepting the throw-away prompt sends action 1. Declining either prompt sends nothing. The client reopens the plant list at the saved cursor after the prompt. The server decides the yield and updates the plant and items.
