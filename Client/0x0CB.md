# 0x0CB — Open, close or remodel the Mog House

Checked against the December 2026 client.

## What it is for

Requests a change to the Mog House: allow visitors, stop allowing visitors, or choose a room style. All three choices use eight bytes.

## Layout

The packet is 8 bytes (`0x8`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct MogHouseCommand {
    std::uint8_t header[4];                   // +0x00
    std::uint8_t command;                     // +0x04
    std::uint8_t room;                        // +0x05
    std::uint16_t style;                      // +0x06
};
#pragma pack(pop)
static_assert(sizeof(MogHouseCommand) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | command | uint8_t | Requested room action. | 1 open to visitors; 2 close to visitors; 5 select room style. Other values have no caller. |
| +0x05 | room | uint8_t | Room choice argument. | 0 for commands 1 and 2; 1 for the room-style list. |
| +0x06 | style | uint16_t | Room-style choice. | 0 for commands 1 and 2; 615–618 for command 5, named below. |

### Commands 1 and 2

Same structure as above: room and style are both zero. Command 1 opens the house to visitors; command 2 closes it.

### Command 5

Same structure as above except:

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x04 | command | uint8_t | Select a room style. | 5 |
| +0x05 | room | uint8_t | Room argument supplied by the style menu. | 1 |
| +0x06 | style | uint16_t | Confirmed remodel choice. | 615 San d’Orian style; 616 Bastokan style; 617 Windurstian style; 618 Mog Patio. |

The style labels are entries `0x1BE`–`0x1C1` in menu text bank 12, from the [message tables](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). These are remodel choices, not zone numbers.

## What the client does with it

The Open/Close menu button chooses command 2 when the house is already open and command 1 otherwise. The remodel list sends command 5 after confirmation. Its No changes row has value 0 and closes the list without sending a packet.
