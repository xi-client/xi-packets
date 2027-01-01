# 0x0BF — NPC event reply

Checked against the December 2026 client.

## What it is for

Returns a result to an NPC event that is waiting for a server reply, including registration conversations. The event script decides what that result means and what happens next.

## Layout

The packet is 16 bytes (`0x10`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct NpcEventReply {
    std::uint8_t header[4]; // +0x00
    std::uint16_t unused04; // +0x04
    std::uint16_t result; // +0x06
    std::uint32_t unused08; // +0x08
    std::uint32_t actorIndex; // +0x0C
};
#pragma pack(pop)
static_assert(sizeof(NpcEventReply) == 0x10);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | unused04 | uint16_t | The client never reads these bytes. | No defined value. |
| +0x06 | result | uint16_t | Result supplied to the waiting event script. | 0–65535; zero-extended to a script value. No packet-wide result codes. |
| +0x08 | unused08 | uint32_t | The client never reads these bytes. | No defined value. |
| +0x0C | actorIndex | uint32_t | Zone entity whose event receives the result. | 32-bit storage; selects the zone entity table, ordinarily indexes 0–2303. |



## What the client does with it

The client looks up the entity, finds its event, and completes that event’s pending server request. The script’s wait instruction can then copy result into its chosen work variable and continue. A result of zero is still a completed reply. The pending request is sent through [0x05B](../Client/0x05B.md).
