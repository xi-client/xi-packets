# 0x0CA — Unused inspect-message request

Checked against the December 2026 client.

## What it is for

The client has an inspect-message request builder, but never calls it. Current equipment examination uses [0x0DD](0x0DD.md) and [0x0DE](0x0DE.md).

## Layout

The packet is 8 bytes (`0x8`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct UnusedInspectMessageRequest {
    std::uint8_t header[4];                   // +0x00
    std::uint8_t unusedPayload[4];            // +0x04
};
#pragma pack(pop)
static_assert(sizeof(UnusedInspectMessageRequest) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | unusedPayload | uint8_t[4] | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |

## What the client does with it

The builder queues eight bytes and writes no payload. In particular, it supplies neither a target ID nor an inventory position.
