# 0x0CC — Linkshell welcome message

Checked against the December 2026 client.

## What it is for

Reports a linkshell welcome message or the result of reading, editing, or changing its edit permission. Message replies show the linkshell name, author, text, and posting time in chat.

## Layout

The packet is 176 bytes (`0xB0`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct LinkshellWelcome {
    std::uint8_t header[4]; // +0x00
    std::uint8_t statusAndAttributes; // +0x04
    std::uint8_t accessAndIndex; // +0x05
    std::uint16_t unusedSequence; // +0x06
    char message[128]; // +0x08
    std::uint32_t updateTime; // +0x88
    char author[16]; // +0x8C
    std::uint16_t operation; // +0x9C
    std::uint8_t unused9E[2]; // +0x9E
    std::uint8_t linkshellName[16]; // +0xA0
};
#pragma pack(pop)
static_assert(sizeof(LinkshellWelcome) == 0xB0);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | statusAndAttributes | uint8_t | Result number and message-presence attributes. | Packed values described below. |
| +0x05 | accessAndIndex | uint8_t | Read/edit levels and linkshell selection. | Four packed two-bit numbers described below. |
| +0x06 | unusedSequence | uint16_t | The client never reads these bytes. | No defined value. |
| +0x08 | message | char[128] | Welcome message text. | NUL-terminated client text; up to 127 bytes before NUL. |
| +0x88 | updateTime | uint32_t | Posting time appended to the displayed message. | 32-bit Unix time in seconds; formatted through the client’s signed 32-bit time formatter. |
| +0x8C | author | char[16] | Character who last changed the message. | Client text encoding (Shift-JIS based); up to 15 bytes followed by NUL in a 16-byte field. |
| +0x9C | operation | uint16_t | Which response is being supplied. | 1 posted message; 2 requested message; 3 edit-permission change; 6 edit-permission query. Other 16-bit values have no effect. |
| +0x9E | unused9E | uint8_t[2] | The client never reads these bytes. | No defined value. |
| +0xA0 | linkshellName | uint8_t[16] | Linkshell name in the game’s compressed name encoding. | Six-bit character codes; decoded before display. |

### Packed values

| Byte | Bit range | Mask | Shift | Meaning |
|---|---|---|---|---|
| +0x04 | 0–3 | `0x0F` | 0 | Status, 0–15. |
| +0x05 | 0–1 | `0x03` | 0 | Read level, 0–3; read by the packet handler but discarded by the display path. |
| +0x05 | 2–3 | `0x0C` | 2 | Edit level: 0 linkshell holder only; 1 linkshell or pearlsack holders; 2 all members; 3 produces no permission text. |
| +0x05 | 4–5 | `0x30` | 4 | The client never reads this value. |
| +0x05 | 6–7 | `0xC0` | 6 | Linkshell selection: 0 first linkshell, 1 second linkshell; 2 and 3 are forwarded as response indexes 3 and 4. |

The high nibble of +0x04 contains independent attributes:

| Bit | Mask | Meaning |
|---|---|---|
| 4 | `0x10` | The client never reads this bit. |
| 5 | `0x20` | The client never reads this bit. |
| 6 | `0x40` | Message content is present; required for status 0 with operations 1 and 2. |
| 7 | `0x80` | The client never reads this bit. |

For a made-up example, `statusAndAttributes = 0x40` means status 0 with message content present; `accessAndIndex = 0x44` selects the second linkshell and edit level 1.

### Status by operation

All operations use the same layout. Only their behavior differs:

| Status | Operation 1 | Operation 2 | Operation 3 | Operation 6 |
|---|---|---|---|---|
| 0 | Display nonempty text when content-present is set. | Return message text when content-present is set. | Report edit level. | Report edit level. |
| 3 | Report denied access. | Report a failed request. | Report denied access. | Report a failed request. |
| 5 | Display nonempty text without requiring content-present. | Return the linkshell and author with no message text. | Report failure. | Report failure. |
| 1, 2, 4, 6–15 | Report failure. | Report failure. | Report failure. | Report failure. |

Operations 0, 4, 5, and 7–65535 have no effect. Empty text in operation 1 produces no chat entry. Operation 2 also consults the outstanding request: an explicit request can display an empty-message response; automatic requests display only nonempty text. Names use the same compressed encoding as linkshell item data. The permission and error wording comes from the [localized text tables](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md).

## What the client does with it

The client routes the reply by operation. Message text is reformatted for the chat log and followed by a formatted posting time. Permission replies discard the read level and show who can edit the welcome message. Related requests are [0x0E1](../Client/0x0E1.md), [0x0E2](../Client/0x0E2.md), and [0x0E4](../Client/0x0E4.md).
