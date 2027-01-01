# 0x005 — Lobby session accepted

Checked against the December 2026 client.

## What it is for

Accepts [Client 0x026](../Lobby/Client-0x026.md). Supplies account content and feature marks for the lobby screen.

## Layout

The packet is 40 bytes (`0x28`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct LobbyAccepted {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t credentialState; // +0x1C
    std::uint32_t registeredContent; // +0x20
    std::uint32_t features; // +0x24
};
#pragma pack(pop)
static_assert(sizeof(LobbyAccepted) == 0x28);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 40 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x005`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | credentialState | uint32_t | Login credential state. | 32-bit field; not displayed. |
| +0x20 | registeredContent | uint32_t | Content available to the account; stored in the server-content mask. | Content bits defined in [Client 0x026](../Lobby/Client-0x026.md). |
| +0x24 | features | uint32_t | Controls lobby marks and use of Mog Wardrobes 3–8. | Bit table below. |

Going by the LandSandBoat server, the content and feature bits have the names below. The client uses registered content together with installed content to brighten available expansion icons. The three add-on stories also require Rise of the Zilart to be available and installed. The startup comparison checks bits 0–4 and 11–13 for registered content absent from the installation and shows a missing-expansion notice. Other content bits are retained but do not select an additional named lobby icon.

### Feature bits

Bit flags: each value is the sum of the masks that are on.

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x00000001` | Show the security-token mark on the lobby screen. |
| 1 | `0x00000002` | Not used by the client. |
| 2 | `0x00000004` | Enable use of Mog Wardrobe 3 and brighten its lobby mark; clear disables use and dims the mark. |
| 3 | `0x00000008` | Enable use of Mog Wardrobe 4 and brighten its lobby mark; clear disables use and dims the mark. |
| 4 | `0x00000010` | Enable use of Mog Wardrobe 5 and brighten its lobby mark; clear disables use and dims the mark. |
| 5 | `0x00000020` | Enable use of Mog Wardrobe 6 and brighten its lobby mark; clear disables use and dims the mark. |
| 6 | `0x00000040` | Enable use of Mog Wardrobe 7 and brighten its lobby mark; clear disables use and dims the mark. |
| 7 | `0x00000080` | Enable use of Mog Wardrobe 8 and brighten its lobby mark; clear disables use and dims the mark. |
| 8–31 | `0xFFFFFF00` | Not used by the client. |

For a made-up example, `0x0000000C = 0x4 + 0x8` brightens the Mog Wardrobe 3 and 4 marks. The wardrobe bits also control equipment selection and use, and dim unavailable rows in the item-transfer menus.

## What the client does with it

The client stores the content and feature masks. Bits 1–31 of registeredContent are added to the server-content configuration; bit 0 is kept in the reply state but is not added there. The client then completes the login request and proceeds to request the character list. The lobby image set `menu    lobbywin` supplies the icon artwork; see [menu image sets](https://github.com/xi-client/xi-dats/blob/master/Formats/Chunk_31.md). Lobby drawing reads the masks to choose bright or dim content and wardrobe marks.
