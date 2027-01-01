# 0x026 — Open the lobby session

Checked against the December 2026 client.

## What it is for

Sent after the connection to the lobby is open. Introduces the client version, installed content and login credential. A successful reply is [Server 0x005](../Lobby/Server-0x005.md).

## Layout

The packet is 152 bytes (`0x98`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct OpenLobby {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    char account[16]; // +0x1C
    std::uint32_t clientCode[2]; // +0x2C
    std::uint8_t credential[64]; // +0x34
    char version[16]; // +0x74
    std::uint32_t installedContent; // +0x84
    std::uint32_t unusedTail[4]; // +0x88
};
#pragma pack(pop)
static_assert(sizeof(OpenLobby) == 0x98);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 152 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x026`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | account | char[16] | PlayOnline account field. | Up to 15 characters and NUL; starts with NUL in the current credential-based login flow. |
| +0x2C | clientCode | uint32_t[2] | Client kind reported to the lobby. | First word is 2 for this Windows client; second word is 0. |
| +0x34 | credential | uint8_t[64] | Login credential bytes. | 64 binary bytes. |
| +0x74 | version | char[16] | Client version text. | First 15 bytes copied from the version string; final byte is not written by the packet builder. |
| +0x84 | installedContent | uint32_t | Content installed on the client, copied from its configuration. | Bit table below. |
| +0x88 | unusedTail | uint32_t[4] | Cleared extension words. | All zero. |

Going by the LandSandBoat server (GPL-3.0), bits 0–11 name the following content packs. The client copies all 32 bits into its installed-content state. Its lobby icons use bits 1–11.

### Content bits

Bit flags: each value is the sum of the masks that are on.

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x00000001` | Base game (set to 1 by the client). |
| 1 | `0x00000002` | Rise of the Zilart. |
| 2 | `0x00000004` | Chains of Promathia. |
| 3 | `0x00000008` | Treasures of Aht Urhgan. |
| 4 | `0x00000010` | Wings of the Goddess. |
| 5 | `0x00000020` | A Crystalline Prophecy. |
| 6 | `0x00000040` | A Moogle Kupo d’Etat. |
| 7 | `0x00000080` | A Shantotto Ascension. |
| 8 | `0x00000100` | Visions of Abyssea. |
| 9 | `0x00000200` | Scars of Abyssea. |
| 10 | `0x00000400` | Heroes of Abyssea. |
| 11 | `0x00000800` | Seekers of Adoulin. |
| 12 | `0x00001000` | No named content pack; retained in the installed-content mask. |
| 13 | `0x00002000` | No named content pack; retained in the installed-content mask. |
| 14 | `0x00004000` | No named content pack; retained in the installed-content mask. |
| 15 | `0x00008000` | No named content pack; retained in the installed-content mask. |
| 16 | `0x00010000` | No named content pack; retained in the installed-content mask. |
| 17 | `0x00020000` | No named content pack; retained in the installed-content mask. |
| 18 | `0x00040000` | No named content pack; retained in the installed-content mask. |
| 19 | `0x00080000` | No named content pack; retained in the installed-content mask. |
| 20 | `0x00100000` | No named content pack; retained in the installed-content mask. |
| 21 | `0x00200000` | No named content pack; retained in the installed-content mask. |
| 22 | `0x00400000` | No named content pack; retained in the installed-content mask. |
| 23 | `0x00800000` | No named content pack; retained in the installed-content mask. |
| 24 | `0x01000000` | No named content pack; retained in the installed-content mask. |
| 25 | `0x02000000` | No named content pack; retained in the installed-content mask. |
| 26 | `0x04000000` | No named content pack; retained in the installed-content mask. |
| 27 | `0x08000000` | No named content pack; retained in the installed-content mask. |
| 28 | `0x10000000` | No named content pack; retained in the installed-content mask. |
| 29 | `0x20000000` | No named content pack; retained in the installed-content mask. |
| 30 | `0x40000000` | No named content pack; retained in the installed-content mask. |
| 31 | `0x80000000` | No named content pack; retained in the installed-content mask. |

For a made-up example, `0x00000007 = 0x1 + 0x2 + 0x4` reports the base game, Rise of the Zilart and Chains of Promathia.

## What the client does with it

The client copies its version and installed-content mask into the request. It reports client code 2, supplies the credential block, and clears the four extension words. It then waits for the server’s content and feature reply.
