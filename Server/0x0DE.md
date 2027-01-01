# 0x0DE — End a pending group invitation

Checked against the December 2026 client.

## What it is for

Changes the pending party or alliance invitation state. Most reasons also clear the saved inviter and invitation kind; reason 3 keeps them. The packet itself prints no message.

## Layout

The packet is 8 bytes (`0x8`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GroupInvitationEnd {
    std::uint8_t header[4];                     // +0x00
    std::uint8_t reason;                        // +0x04
    std::uint8_t unused05[3];                   // +0x05
};
#pragma pack(pop)
static_assert(sizeof(GroupInvitationEnd) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | reason | uint8_t | Chooses the invitation completion state. | All values below. |
| +0x05 | unused05 | uint8_t[3] | The client never reads these bytes. | No defined value. |

| Reason | Result | Pending inviter |
|---|---|---|
| 0 | Clears the saved invitation; stores a result that is later discarded. | Cleared |
| 1 | Clears the saved invitation; stores a different result that is later discarded. | Cleared |
| 2 | Clears the saved invitation; stores a different result that is later discarded. | Cleared |
| 3 | Keeps the saved inviter; stores a result that is later discarded. | Kept |
| 4–255 | Clears the saved invitation; stores the fallback result, later discarded. | Cleared |

## What the client does with it

The client records the result. During the next local-player update it takes and clears that result without displaying it. Except for reason 3, it also clears the inviter’s actor index, server ID and group kind saved by [0x0DC](../Server/0x0DC.md).
