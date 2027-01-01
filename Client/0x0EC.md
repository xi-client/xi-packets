# 0x0EC — Request logout information

Checked against the December 2026 client.

## What it is for

A send routine can ask the server for logout information, returned by [0x10F](../Server/0x10F.md). The client never calls that routine, so this packet is not sent during play. It is separate from the active [logout request](../Client/0x0E7.md).

## Layout

The packet is 4 bytes (`0x04`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct LogoutInformationRequest {
    std::uint8_t header[4];               // +0x00
};
#pragma pack(pop)
static_assert(sizeof(LogoutInformationRequest) == 0x04);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |

## Not known yet

- What player-facing logout information was this unused exchange intended to provide?

## What the client does with it

The unused routine saves a completion callback, sends the four-byte header, and marks the reply pending. The reply delivers its mode byte to that callback. This request has no mode field.
