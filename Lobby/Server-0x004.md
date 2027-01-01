# 0x004 — Lobby request failed

Checked against the December 2026 client.

## What it is for

Ends a waiting lobby request with an error code. The player sees the corresponding connection, character, name, world or update message.

## Layout

The packet is 36 bytes (`0x24`). Integers are little-endian; offsets start at the packet’s first byte. Lobby messages have a 28-byte header, separate from the [game-packet header](../Basics/Header.md).

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct LobbyError {
    std::uint32_t packetSize; // +0x00
    std::uint32_t signature; // +0x04
    std::uint32_t command; // +0x08
    std::uint8_t identifier[16]; // +0x0C
    std::uint32_t unusedSessionId; // +0x1C
    std::uint32_t errorCode; // +0x20
};
#pragma pack(pop)
static_assert(sizeof(LobbyError) == 0x24);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | packetSize | uint32_t | Total message length, including this header. | 36 bytes. |
| +0x04 | signature | uint32_t | Lobby message signature. | `0x46465849` (bytes `49 58 46 46`, “IXFF”). |
| +0x08 | command | uint32_t | Message number. The client uses the low 31 bits. | `0x004`; bit 31 does not change the message number. |
| +0x0C | identifier | uint8_t[16] | Message checksum bytes. | 16 binary bytes; not displayed. |
| +0x1C | unusedSessionId | uint32_t | The client does not use this word. | No client-defined value. |
| +0x20 | errorCode | uint32_t | Reason the pending lobby request failed; used to choose an error dialog. | 0–4294967295 in storage; named codes below. |

### Error codes

The dialog uses the code plus 3000 to select its message. These are the lobby-specific entries in the client’s message list; their labels come from the [error-message DMsg table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md).

| Value | Meaning |
|---|---|
| 100 | Connection to the lobby failed. |
| 101 | Communication with the lobby failed. |
| 102 | Packet error 1. |
| 103 | Packet error 2. |
| 109 | PlayOnline connection ended. |
| 110 | Character name has fewer than three letters. |
| 111 | Gold World Pass is too short. |
| 112 | World selection requires a Gold World Pass or an existing character on that world. |
| 113 | Request timed out. |
| 114 | Handle information disagrees. |
| 115 | Game-server connection ended. |
| 116 | The character’s Content ID is inactive. |
| 117 | Local character-file operation failed. |
| 118 | Requested world does not exist. |
| 119 | World name was not supplied. |
| 120 | Content ID for the selected character was not found. |
| 201 | Character is already logged in. |
| 202 | Character data needs support attention. |
| 203 | Area-server connection failed. |
| 204 | World character-data creation failed at step 1. |
| 205 | World character-data creation failed at step 2. |
| 206 | Area server is busy. |
| 207 | Area-server connection failed. |
| 208 | World server is busy. |
| 214 | Expansion area is not registered. |
| 215 | Expansion area is not installed. |
| 300 | Unsupported request. |
| 301 | Game-server communication failed. |
| 302 | Login credential was rejected. |
| 303 | Character was not found. |
| 304 | Content ID was not found. |
| 305 | World operation failed. |
| 306 | Login search service returned an error. |
| 307 | Character is already logged in. |
| 308 | World server is unavailable. |
| 309 | Lobby registration failed. |
| 310 | World registration failed at step 1. |
| 311 | World registration failed at step 2. |
| 312 | Removal from the world server failed. |
| 313 | Name is unavailable. |
| 314 | Name-server registration failed. |
| 315 | Internal error 1. |
| 316 | Gold World Pass is incorrect. |
| 317 | Gold World Pass has expired. |
| 318 | Character deletion failed. |
| 319 | Internal error 2. |
| 320 | Internal error 3. |
| 321 | Character parameters are incorrect. |
| 322 | Name is unavailable. |
| 324 | Gold World Pass is for another world. |
| 325 | Internal error 4; character creation must be retried. |
| 326 | Cancelling a character reservation failed. |
| 327 | World population limit prevents character creation. |
| 329 | Packet error 3. |
| 330 | Character cannot be deleted while logged in. |
| 331 | Client update is required. |
| 332 | Lobby server is unavailable. |
| 334 | Internal error 6. |
| 335 | Name is unavailable. |
| 336 | World registration failed at step 3. |
| 337 | Internal error 5. |
| 338 | Internal error 7. |
| 339 | A Gold World Pass is only valid for the first character. |
| 108 | Generic connection-error dialog, displaying 108. |
| Other values | The general error dialog displays the code when no message entry exists. Negative values when read as signed 32-bit use PlayOnline error reporting. |

The unavailable-name messages for 313, 322 and 335 are supplied by PlayOnline. Codes 313 and 322 return name selection to another attempt. Code 331 ends the current creation, rename or deletion flow so the client can be updated.

## What the client does with it

The client stores errorCode as the request result and returns failure to the waiting menu. It uses that code for the dialog and for the retry or exit decisions listed above. The word before errorCode is not used.
