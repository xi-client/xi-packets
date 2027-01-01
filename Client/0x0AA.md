# 0x0AA — Buy from a guild shop

Checked against the December 2026 client.

## What it is for

Sent after confirming a purchase from a guild shop. The server’s [0x083](../Server/0x083.md) list supplies available items and prices; [0x082](../Server/0x082.md) reports the transaction.

## Layout

The packet is 8 bytes (`0x08`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GuildPurchaseRequest {
    std::uint8_t header[4]; // +0x00
    std::uint16_t itemId; // +0x04
    std::uint8_t inventoryArgument; // +0x06
    std::uint8_t quantity; // +0x07
};
#pragma pack(pop)
static_assert(sizeof(GuildPurchaseRequest) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | itemId | uint16_t | Item type selected from the current guild stock list. Names come from [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). | 0–65535 item IDs; for example 4096 is Fire Crystal. |
| +0x06 | inventoryArgument | uint8_t | Written as zero by the purchase menu. Going by the matching sale request, this is an inventory-slot argument. | 0; the client supplies no selected slot. |
| +0x07 | quantity | uint8_t | Number of individual items to buy. | 0–255 items in storage; the menu sends the confirmed positive quantity. |

## What the client does with it

The client takes the item ID from the selected stock record and passes the chosen quantity to the purchase request. It sends zero for the inventory-position byte. The server updates the shop list and inventory.
