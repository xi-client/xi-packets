# 0x0EA — Sit or stand

Checked against the December 2026 client.

## What it is for

The `/sit` command asks the server to sit or stand. The optional on/off argument selects a definite state; omitting it requests a toggle.

## Layout

The packet is 8 bytes (`0x08`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct SitRequest {
    std::uint8_t header[4];               // +0x00
    std::uint32_t mode;                   // +0x04
};
#pragma pack(pop)
static_assert(sizeof(SitRequest) == 0x08);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | mode | uint32_t | Requested sit or stand action. | 0 toggle; 1 on; 2 off. The client produces no other values; this is an enum, not a bit mask. |

## What the client does with it

The command is available while the player is standing normally or sitting. `on` asks to sit, `off` asks to stand, and an omitted or unrecognized argument sends 0. The client waits for server state updates to represent the result.
