# 0x0AB — Unused feature data

Checked against the December 2026 client.

## What it is for

The client accepts and stores this 20-byte table. No menu, command or gameplay feature reads its contents.

## Layout

The packet is 24 bytes (`0x18`), including the [common header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct FeatureData {
    std::uint8_t header[4];         // +0x00
    std::uint8_t unusedData[20];    // +0x04
};
static_assert(sizeof(FeatureData) == 0x18);
#pragma pack(pop)
```


## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | unusedData | uint8_t[20] | Stored, not used by the client. These bytes are not interpreted as flags or numbers. | 20 bytes; no assigned value meanings. |

## What the client does with it

The client copies all 20 bytes and marks the feature data received. It has an accessor for the stored table, but nothing calls it. Receipt produces no visible change.
