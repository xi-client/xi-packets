# 0x0FA — Place a Mog House furnishing

Checked against the December 2026 client.

## What it is for

Saves the position and facing of one furnishing when the player changes the Mog House layout. A separate use of the same packet marks the end of layout editing. [0x0FB](../Client/0x0FB.md) takes a furnishing out of the layout.

## Layout

The packet is 16 bytes (`0x10`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct PlaceFurnishing {
    std::uint8_t header[4];               // +0x00
    std::uint16_t item;                   // +0x04
    std::uint8_t itemIndex;               // +0x06
    std::uint8_t container;               // +0x07
    std::uint8_t room;                    // +0x08
    std::uint8_t x;                       // +0x09
    std::uint8_t height;                  // +0x0A
    std::uint8_t z;                       // +0x0B
    std::uint8_t facing;                  // +0x0C
    std::uint8_t unusedTail[3];           // +0x0D
};
#pragma pack(pop)
static_assert(sizeof(PlaceFurnishing) == 0x10);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | item | uint16_t | Item number of the furnishing being moved. | 0–65535 item numbers; names and properties come from the [item records](https://github.com/xi-client/xi-dats/blob/master/Formats/ItemInfo.md). For example, 217 is Brass Flowerpot. |
| +0x06 | itemIndex | uint8_t | Furnishing’s slot in the selected Mog Safe. | 0–255 in storage; selected items use their container slot, normally 1–80. This is not the sorted menu row. |
| +0x07 | container | uint8_t | Mog Safe holding that furnishing. | 1 Mog Safe; 9 Mog Safe 2. Storage range 0–255. |
| +0x08 | room | uint8_t | Room layout used for the placement. | 0–3 in saved placement data; the current room supplies the value. Layouts 0 and 1 have the grid definitions described below. Byte storage 0–255. |
| +0x09 | x | uint8_t | Floor-grid X coordinate; for a hanging furnishing, the wall placement-slot number instead. | 0–255 in storage. Floor placement uses grid cells; wall slots are 0–4 in layout 0 and 0–91 in layout 1. |
| +0x0A | height | uint8_t | Height above the floor for grid placement. | 0–255 tenths of a world unit; sent from the furnishing’s stored grid height. Not used to position a hanging furnishing. |
| +0x0B | z | uint8_t | Floor-grid Z coordinate. | 0–255 in storage; one grid cell is 0.6 world units. Not used to position a hanging furnishing. |
| +0x0C | facing | uint8_t | Rotation about the vertical axis. | 0 = 0°; 1 = 90°; 2 = 180°; 3 = 270°. Byte storage 0–255; placement controls cycle through 0–3. |
| +0x0D | unusedTail | uint8_t[3] | The client leaves these bytes unassigned and does not interpret them. | No defined value. |

### Placement coordinates

Floor placement uses the furnishing’s lower grid corner, with half of its rotated footprint added when positioning the model. Layout 0 has a 20 × 24 grid and origin (10, 12); layout 1 has a 20 × 26 grid and origin (10, 13). A furnishing must fit within that grid. X and Z each advance by 0.6 world units per cell. Height advances by 0.1 world units; increasing it moves upward (negative world Y).

For a hanging furnishing, `x` selects a wall slot. Its room-specific slot table supplies position and facing, so height and Z do not position it.

### Finish editing

Same structure as placement except:

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x04–+0x07 | item, itemIndex, container | uint16_t, uint8_t, uint8_t | All cleared to mark completion rather than an individual furnishing. | 0. |
| +0x08 | room | uint8_t | Left unassigned in this form. | No defined value. |
| +0x09–+0x0C | x, height, z, facing | uint8_t[4] | Cleared on completion. | 0 for all four bytes. |

## What the client does with it

The client copies the furnishing’s item, container slot, room layout, grid coordinates and facing when a move is pending. Its room display also uses these values to position the model. Leaving layout mode sends the completion form; later item updates determine the saved placement.
