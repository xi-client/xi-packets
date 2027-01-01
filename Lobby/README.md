# Lobby packets

The messages exchanged before entering the world: login, character list, and creating, renaming or deleting a character. They use a longer header than [game packets](../Basics/Header.md); each page shows it.

## Sent by the client

| Number | What it is for |
|---|---|
| [0x007](Client-0x007.md) | Select a character |
| [0x014](Client-0x014.md) | Delete a character |
| [0x01F](Client-0x01F.md) | Request the character list |
| [0x021](Client-0x021.md) | Create a character |
| [0x022](Client-0x022.md) | Check a new character name and world |
| [0x024](Client-0x024.md) | Request the world list |
| [0x026](Client-0x026.md) | Open the lobby session |
| [0x028](Client-0x028.md) | Rename a character |
| [0x02B](Client-0x02B.md) | Move a character to another world |

## Sent by the server

| Number | What it is for |
|---|---|
| [0x003](Server-0x003.md) | Lobby request succeeded |
| [0x004](Server-0x004.md) | Lobby request failed |
| [0x005](Server-0x005.md) | Lobby session accepted |
| [0x00B](Server-0x00B.md) | Game and search destinations |
| [0x020](Server-0x020.md) | Character slots and previews |
| [0x023](Server-0x023.md) | World names |
