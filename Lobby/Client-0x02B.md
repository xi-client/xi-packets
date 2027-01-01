# 0x02B — Move a character to another world

Checked against the December 2026 client.

## What it is for

Requests a world move for the selected character. The client uses this request in its world-transfer selection flow. It waits for [Server 0x003](../Lobby/Server-0x003.md), then refreshes the character list and selects the character again.

## Layout

Same as [Client 0x028](../Lobby/Client-0x028.md), except for the fields below. Total size: 68 bytes (`0x44`).

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x08 | command | uint32_t | Move-character request. | `0x02B`. |
| +0x20 | destinationWorld | uint32_t | Destination world number chosen in the world-selection dialog. | 0–4294967295; matched to the world numbers and names in [Server 0x023](../Lobby/Server-0x023.md). |
| +0x24 | newName | char[16] | Selected character’s name, copied with the move request. | Up to 15 single-byte characters followed by NUL; 16-byte field. |

## What the client does with it

The client copies the chosen destination number, the selected Content ID and character name. A successful move is followed by a list refresh and a new character-selection request.
