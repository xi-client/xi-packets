# 0x0CF — Unused harvest request

Checked against the December 2026 client.

## What it is for

The client has a Mog House harvest builder for this packet, but never calls it. Current harvesting uses [0x0FE](0x0FE.md).

## Layout

The packet is 12 bytes (`0xC`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

The builder supplies ten bytes; the transmitted length rounds up to twelve bytes.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct UnusedHarvestRequest {
    std::uint8_t header[4];                   // +0x00
    std::uint16_t potReference;               // +0x04
    std::uint8_t unused06[2];                 // +0x06
    std::uint8_t potTable;                    // +0x08
    std::uint8_t unused09;                    // +0x09
    std::uint8_t unusedTail[2];               // +0x0A
};
#pragma pack(pop)
static_assert(sizeof(UnusedHarvestRequest) == 0xC);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | potReference | uint16_t | Pot argument supplied to the unused builder. | 0–65535; no active menu supplies it. |
| +0x06 | unused06 | uint8_t[2] | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |
| +0x08 | potTable | uint8_t | Table argument paired with the pot reference. | 0–255; no active menu supplies it. |
| +0x09 | unused09 | uint8_t | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |
| +0x0A | unusedTail | uint8_t[2] | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |

## Not known yet

- Does the pot reference identify an item kind or an item position, and which table does the table byte select?

## What the client does with it

The builder writes only the pot reference and table byte. The second item fields present in [0x0CD](0x0CD.md) are left unassigned.
