# 0x0DD — Examine a target

Checked against the December 2026 client.

## What it is for

Requests information about the selected character or monster. The player uses this through Check, Checkname, or Checkparam. Equipment and profile information arrive in [0x0C9](../Server/0x0C9.md); inspection text arrives in [0x0CA](../Server/0x0CA.md).

## Layout

The packet is 16 bytes (`0x10`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct ExamineTarget {
    std::uint8_t header[4];               // +0x00
    std::uint32_t targetId;               // +0x04
    std::uint32_t targetIndex;            // +0x08
    std::uint8_t request;                 // +0x0C
    std::uint8_t unusedTail[3];           // +0x0D
};
#pragma pack(pop)
static_assert(sizeof(ExamineTarget) == 0x10);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | targetId | uint32_t | Server-assigned identity of the target. | 0–4294967295; paired with targetIndex. |
| +0x08 | targetIndex | uint32_t | The same target’s slot in the current zone entity table. | 32-bit storage; the target search covers slots 0–2303. |
| +0x0C | request | uint8_t | Which check command the player chose. | 0 Check; 1 Checkname; 2 Checkparam. Other byte values are not produced. |
| +0x0D | unusedTail | uint8_t[3] | The client leaves these bytes unassigned and does not interpret them. | No defined value. |

## What the client does with it

The client resolves the target, sends both identifiers, then saves them to match inspection replies. It clears the previous reply count and profile options. Checkparam asks for the target’s combat ratings; Checkname asks for its name information; Check requests the normal examination view or monster assessment.
