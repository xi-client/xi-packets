# 0x0DC — Change a player setting

Checked against the December 2026 client.

## What it is for

Requests one player setting to be set or cleared, such as seeking a party, away, mentor status or head equipment display. The server returns the saved state in [0x0B4](../Server/0x0B4.md).

## Layout

The packet is 20 bytes (`0x14`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct PlayerSettingChange {
    std::uint8_t header[4];                   // +0x00
    std::uint32_t settingMask;                // +0x04
    std::uint32_t unusedFilter;               // +0x08
    std::uint32_t unusedFilter2;              // +0x0C
    std::uint8_t setFlag;                     // +0x10
    std::uint8_t unusedTail[3];               // +0x11
};
#pragma pack(pop)
static_assert(sizeof(PlayerSettingChange) == 0x14);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | settingMask | uint32_t | Selects the setting to change. | One mask from the table below. |
| +0x08 | unusedFilter | uint32_t | Cleared message-filter storage; no filter selected. | Always 0. |
| +0x0C | unusedFilter2 | uint32_t | Cleared second message-filter storage; no filter selected. | Always 0. |
| +0x10 | setFlag | uint8_t | Whether to set or clear the selected setting. | 1 set; 2 clear. No other value is sent. |
| +0x11 | unusedTail | uint8_t[3] | Left unassigned by the builder; the client does not interpret these bytes. | No defined value. |

### Setting masks

This word selects a setting; setFlag says whether to set or clear it. Except for language, each selectable value is one independent bit. All other bits and both filter words are zero in this builder.

| Bit | Mask | Setting selected |
|---|---|---|
| 0 | `0x00000001` | Seeking a party |
| 1 | `0x00000002` | Away |
| 2 | `0x00000004` | Anonymous |
| 14 | `0x00004000` | Automatic targeting disabled |
| 15 | `0x00008000` | Automatic party joining enabled |
| 25 | `0x02000000` | Mentor status enabled |
| 26 | `0x04000000` | New adventurer status disabled |
| 27 | `0x08000000` | Head equipment display disabled |
| 29 | `0x20000000` | Recruitment status enabled |

Bits 3–4 are a packed language field (mask `0x00000018`, shift 3). The language-option branch writes value 1 there, giving settingMask `0x00000008`. The other bits are zero and have no selectable branch: bits 5–13, 16–24, 28 and 30–31. In particular, this builder does not select the mentor-unlocked flag.

For a made-up example, `settingMask = 0x00000001` with `setFlag = 1` requests seeking a party; the same mask with `setFlag = 2` requests that it be cleared. The builder chooses one setting per packet, so it does not produce combinations of these masks.

The mask occupies the same positions as the saved flags in [0x0DB](0x0DB.md#configuration-bytes), with the configuration starting at `+0x04` here instead of `+0x08`. It is a selection mask in this packet, not a complete replacement of the stored flags.

## What the client does with it

The client clears twelve configuration bytes, marks the selected setting, and writes setFlag from the requested on/off state. For negatively named settings, setting the bit turns the feature off: for example, setting the head-display-disabled bit hides head equipment. Chat commands and settings menus read the server’s saved flags when deciding the next toggle.
