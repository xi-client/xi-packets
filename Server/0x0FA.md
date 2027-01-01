# 0x0FA — Mog House operation notice

Checked against the December 2026 client.

## What it is for

The client accepts this packet and ignores its contents. It causes no Mog House menu change or message.

## Layout

The total length N comes from the [common header](../Basics/Header.md); no fixed body size is imposed by this handler. The structure below is the four-byte prefix. Any remaining bytes occupy +0x04 through N − 1. Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct MogHouseOperationNotice {
    std::uint8_t header[4];                     // +0x00
};
#pragma pack(pop)
static_assert(sizeof(MogHouseOperationNotice) == 0x4);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x04 | unusedBody | uint8_t[N − 4] | The client never reads the body. | N is the total byte length from the header. |

## What the client does with it

The packet is skipped using its header length. The handler does not read the body or change any state.
