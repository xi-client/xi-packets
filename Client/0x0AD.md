# 0x0AD — Request the guild shop’s buying list

Checked against the December 2026 client.

## What it is for

Requests the current guild shop’s items it will buy and their prices. The server replies with [0x085](../Server/0x085.md).

## Layout

The packet is 4 bytes (`0x04`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GuildBuyingListRequest {
    std::uint8_t header[4]; // +0x00
};
#pragma pack(pop)
static_assert(sizeof(GuildBuyingListRequest) == 0x4);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |

## What the client does with it

The guild shop’s sell menu requests a refresh when its cached list is at least five seconds old. The server’s list supplies the item records used by the menu. No shop number or list offset is sent.
