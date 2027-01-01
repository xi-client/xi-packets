# 0x024 — Request the world list

Checked against the December 2026 client.

## What it is for

Asks for the world numbers and names used by world selection and world-name lookups. The reply is [Server 0x023](../Lobby/Server-0x023.md).

## Layout

Same as [Client 0x01F](../Lobby/Client-0x01F.md), except for the command. Total size: 44 bytes (`0x2C`).

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x08 | command | uint32_t | Request the world list. | `0x024`. |

## What the client does with it

The client sends the credential-only request, stores the returned world list, and uses that list to turn world numbers into names.
