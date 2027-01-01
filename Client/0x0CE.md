# 0x0CE — Unused plant-tending request

Checked against the December 2026 client.

## What it is for

The client has a Mog House gardening builder for this packet, but never calls it. It does not send this request from the gardening menu.

## Layout

The packet is 12 bytes (`0xC`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

The builder supplies ten bytes; the transmitted length rounds up to twelve bytes.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct UnusedGardeningRequestCE {
    std::uint8_t header[4];                   // +0x00
    std::uint16_t potReference;               // +0x04
    std::uint16_t seedReference;              // +0x06
    std::uint8_t potTable;                    // +0x08
    std::uint8_t seedTable;                   // +0x09
    std::uint8_t unusedTail[2];               // +0x0A
};
#pragma pack(pop)
static_assert(sizeof(UnusedGardeningRequestCE) == 0xC);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | potReference | uint16_t | Pot argument supplied to the unused builder. | 0–65535; no active menu supplies it. |
| +0x06 | seedReference | uint16_t | Second gardening-item argument supplied to the unused builder. | 0–65535; no active menu supplies it. |
| +0x08 | potTable | uint8_t | Table argument paired with the pot reference. | 0–255; no active menu supplies it. |
| +0x09 | seedTable | uint8_t | Table argument paired with the second item reference. | 0–255; no active menu supplies it. |
| +0x0A | unusedTail | uint8_t[2] | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |

## Not known yet

- Do the item references identify item kinds or item positions, and which tables do the table bytes select?
- What tending operation was intended for the second item?

## What the client does with it

The builder copies the four arguments. It does not resolve an item name, find a pot or change a plant locally. Current gardening requests use [0x0FC](0x0FC.md), [0x0FD](0x0FD.md), [0x0FE](0x0FE.md) and [0x0FF](0x0FF.md).
