# 0x003 — Lobby request succeeded

Checked against the December 2026 client.

## What it is for

Completes a pending character-creation, deletion, name-check, rename or world-move request. It acknowledges the operation; a later character-list refresh supplies the updated entries.

## Layout

The client reads only the 28-byte lobby header shown here. `packetSize` gives the total message length; any bytes after +0x1C are not read by this reply handler. Lobby framing is separate from the [game-packet header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct LobbySuccessPrefix {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
};
#pragma pack(pop)
static_assert(sizeof(LobbySuccessPrefix) == 0x1C);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | Length in bytes; the body follows at +0x1C. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x003`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |

## What the client does with it

The client completes the waiting request successfully. It does not read any payload field after the 28-byte header. The meaning of success comes from the request currently awaiting a reply.
