# 0x0DC — Party or alliance invitation

Checked against the December 2026 client.

## What it is for

Notifies the player of an invitation to join a party or form an alliance. The party menu keeps the inviter’s identity for the reply, shows the invitation, and can play the configured party-invitation sound.

## Layout

The packet is 32 bytes (`0x20`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct GroupInvitation {
    std::uint8_t header[4]; // +0x00
    std::uint32_t inviterId; // +0x04
    std::uint16_t inviterIndex; // +0x08
    std::uint8_t flags; // +0x0A
    std::uint8_t kind; // +0x0B
    char inviterName[16]; // +0x0C
    std::uint16_t race; // +0x1C
    std::uint8_t unusedTail[2]; // +0x1E
};
#pragma pack(pop)
static_assert(sizeof(GroupInvitation) == 0x20);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | inviterId | uint32_t | Inviter identity retained for the reply. | 0–4294967295; server-assigned identity. |
| +0x08 | inviterIndex | uint16_t | Inviter entity retained for the reply. | 16-bit storage; ordinary zone entity indexes are 0–2303. |
| +0x0A | flags | uint8_t | Controls invitation wording and chat notice. | Independent flags below. |
| +0x0B | kind | uint8_t | Invitation type. | 0 party; 5 alliance. Other values retain a pending invitation but have no type-specific chat notice. |
| +0x0C | inviterName | char[16] | Name shown in the invitation. | Client text encoding (Shift-JIS based); up to 15 bytes followed by NUL in a 16-byte field. |
| +0x1C | race | uint16_t | Inviter race used for the pronoun in the chat notice. | 1–8 as listed below; other values use neutral wording. |
| +0x1E | unusedTail | uint8_t[2] | The client never reads these bytes. | No defined value. |

### Invitation flags

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x01` | Use neutral invitation wording instead of the race-dependent pronoun. |
| 1 | `0x02` | Suppress the chat notice. It does not cancel the invitation or suppress the party-invitation sound. |
| 2 | `0x04` | The client never reads this bit. |
| 3 | `0x08` | The client never reads this bit. |
| 4 | `0x10` | The client never reads this bit. |
| 5 | `0x20` | The client never reads this bit. |
| 6 | `0x40` | The client never reads this bit. |
| 7 | `0x80` | The client never reads this bit. |

For a made-up example, `0x03 = 0x01 + 0x02` selects neutral wording and hides the chat notice.

### Race and wording

| Race | Name | Text form |
|---|---|---|
| 1 | Hume male | Masculine |
| 2 | Hume female | Feminine |
| 3 | Elvaan male | Masculine |
| 4 | Elvaan female | Feminine |
| 5 | Tarutaru male | Masculine |
| 6 | Tarutaru female | Feminine |
| 7 | Mithra | Feminine |
| 8 | Galka | Masculine |

Race 0 and 9–65535 use the neutral form. This affects “his/her/their party” wording, not the inviter’s model.

## What the client does with it

The client saves the inviter ID, entity index, name, and kind. Kind 5 selects the alliance-invitation menu state; every other kind selects the party-invitation state. Kind 0 posts the party notice and plays the configured sound; kind 5 posts the alliance notice. Both mark an invitation pending. The response uses [0x074](../Client/0x074.md).
