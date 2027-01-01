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
| +0x04 | command | uint8_t | Open or close the house. The room-style request is below. | 1 open to visitors; 2 close to visitors. |
| +0x05 | room | uint8_t | No room choice for opening or closing the house. | 0. |
| +0x06 | style | uint16_t | No style choice for opening or closing the house. | 0. |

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
