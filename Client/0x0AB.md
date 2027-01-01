# 0x0AB — Request the guild shop’s stock

Checked against the December 2026 client.

## What it is for

Requests the current guild shop’s items for sale, quantities and prices. The server replies with [0x083](../Server/0x083.md).

## Layout

The packet is 4 bytes (`0x04`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GuildStockRequest {
    std::uint8_t header[4]; // +0x00
};
#pragma pack(pop)
static_assert(sizeof(GuildStockRequest) == 0x4);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |

## What the client does with it

The guild shop’s buy menu requests a refresh when its cached list is at least five seconds old. The server’s list supplies the item records used by the menu. No shop number or list offset is sent.
