# 0x0EB — Request the event submap number

Checked against the December 2026 client.

## What it is for

An event asks the server for its current submap number. The answer arrives in [0x10E](../Server/0x10E.md), and the event can copy that number into one of its variables.

## Layout

The packet is 4 bytes (`0x04`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct EventSubmapRequest {
    std::uint8_t header[4];               // +0x00
};
#pragma pack(pop)
static_assert(sizeof(EventSubmapRequest) == 0x04);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |

## What the client does with it

The event sends this header-only request and marks an answer pending. A later event instruction waits for the answer, then another instruction reads the saved number. No map number is sent in this request.
