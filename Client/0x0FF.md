# 0x0FF — Discard a growing plant

Checked against the December 2026 client.

## What it is for

Sent after the player confirms discarding a plant in a Mog House flowerpot. It identifies the flowerpot by item number, position, and container. Harvesting uses [0x0FE](../Client/0x0FE.md).

## Layout

The packet is 8 bytes (`0x8`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct Packet0FF {
    std::uint8_t header[4]; // +0x00
    std::uint16_t flowerpotItem; // +0x04
    std::uint8_t itemIndex; // +0x06
    std::uint8_t container; // +0x07
};
#pragma pack(pop)
static_assert(sizeof(Packet0FF) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | flowerpotItem | uint16_t | The selected flowerpot's item number; its name and description come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). | 0–65535 item numbers; not the seed or crystal number. |
| +0x06 | itemIndex | uint8_t | Position of that flowerpot in the selected container. | 0–255 in storage; copied from the selected item. |
| +0x07 | container | uint8_t | Container holding the flowerpot. | 1 Mog Safe; 9 Mog Safe 2. These are the two choices offered by the garden container menu. |

For example, flowerpot item 217 is Brass Flowerpot and 218 is Earthen Flowerpot. The item number identifies the pot; container and itemIndex identify its particular inventory entry.

## What the client does with it

The confirmation takes all three values from the selected flowerpot. After sending, the client reopens the plant list at the saved cursor position. The server supplies the resulting item state.
