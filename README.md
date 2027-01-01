# xi-packets

The network messages Final Fantasy XI (FFXI) sends between the client and the server: what each packet is for, every field in it, and what each value means.

**Status: just started.** The packet pages are not written yet.

## How it will be organized

  * `Client/`: packets the client sends to the server, one page per packet number.
  * `Server/`: packets the server sends to the client, one page per packet number.

## What each page covers

  * **What it is for:** when the packet is sent and what it changes in the game.
  * **Layout:** the packet as a C++ struct. Numbers are little-endian. Packets whose contents change by type get one struct per type.
  * **Fields:** one row per field, with its offset, size and meaning. Bit flags are listed bit by bit. Fixed lists give every value the client handles, including values it never expects to see in normal play.
  * **Client code:** the functions in `FFXiMain.dll` that build or read the packet, with the client version they were read from.
  * **Not known yet:** what could not be worked out.

## Rules

  * The retail client decides. A field gets a name or meaning only when the client's code supports it.
  * A meaning worked out from context says so. If nothing supports one, the page says "Unknown".
  * "The client never reads this" and "unknown" are different things, and pages keep them apart.
  * Other projects can show where to look. Their text and layouts are not copied here.
  * No captured player data: no names, messages, account details or addresses.

## Related projects

These projects also document FFXI's packets:

  * [XiPackets](https://github.com/atom0s/XiPackets) by atom0s
  * [XiPackets-definitions](https://github.com/sruon/XiPackets-definitions) by sruon, continued in [ffxi-dev/packets](https://github.com/ffxi-dev/packets)

## Legal

xi-packets is an unofficial project. Square Enix did not make, approve or sponsor it. Final Fantasy XI is copyright Square Enix Co., Ltd.
