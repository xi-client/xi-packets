# 0x0AC — Sell to a guild shop

Checked against the December 2026 client.

## What it is for

Sent after confirming a sale to a guild shop. The server’s [0x085](../Server/0x085.md) list supplies accepted items and prices; [0x084](../Server/0x084.md) reports the transaction.

## Layout

The packet is 8 bytes (`0x08`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GuildSaleRequest {
    std::uint8_t header[4]; // +0x00
    std::uint16_t itemId; // +0x04
    std::uint8_t inventorySlot; // +0x06
    std::uint8_t quantity; // +0x07
};
#pragma pack(pop)
static_assert(sizeof(GuildSaleRequest) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | itemId | uint16_t | Item type taken from the selected inventory record. Names come from [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). | 0–65535 item IDs; for example 4096 is Fire Crystal. |
| +0x06 | inventorySlot | uint8_t | Inventory slot containing the items being sold. | 1–80; byte storage 0–255. |
| +0x07 | quantity | uint8_t | Number of individual items to sell from that slot. | 0–255 items in storage; the menu limits the positive selection to the slot’s current count. |

## What the client does with it

The guild sale menu sends the selected inventory record’s item ID and slot with the confirmed quantity. The server supplies the transaction result and updated inventory.
