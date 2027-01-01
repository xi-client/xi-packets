# 0x0DE — Set inspection comment

Checked against the December 2026 client.

## What it is for

Replaces the comment other players see when they examine the player or open the player’s bazaar. This is separate from the search comment sent by [0x0E0](../Client/0x0E0.md).

## Layout

The packet is 128 bytes (`0x80`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct InspectionComment {
    std::uint8_t header[4];               // +0x00
    char message[123];                    // +0x04
    std::uint8_t unusedTail;              // +0x7F
};
#pragma pack(pop)
static_assert(sizeof(InspectionComment) == 0x80);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | message | char[123] | Inspection comment in the client’s Shift-JIS based text encoding. | The editor sends three 40-byte lines padded with spaces, followed by three spaces. These 123 bytes have no NUL terminator. |
| +0x7F | unusedTail | uint8_t | The client leaves this byte unassigned and does not interpret it. | No defined value. |

## What the client does with it

Closing the comment editor sends this packet when its inspection text changed. The client copies the text into a fixed-size packet. Other players receive it through [0x0CA](../Server/0x0CA.md).
