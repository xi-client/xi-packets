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
  * **What the client does with it:** how the client fills in or uses the fields, in plain words. Pages do not list function addresses, because they change with every client update.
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

## Contributing

Found a mistake, or know something a page is missing? Open an issue or a pull request. Read the [contribution guide](/CONTRIBUTING.md) first. It covers the sources you may use and the conditions every contributor must meet.

## Legal

xi-packets is an unofficial project that studies how FFXI's client and server talk to each other. Square Enix did not make, approve or sponsor it.

The game, its files and its content belong to Square Enix and their other owners. Our copyright covers only what we wrote ourselves. It does not cover any Square Enix content, or the facts we learned by studying the client.

Final Fantasy XI is copyright Square Enix Co., Ltd. FINAL FANTASY, VANA'DIEL, TETRA MASTER and PLAYONLINE are trademarks or registered trademarks of Square Enix Co., Ltd. Other trademarks belong to their owners.

## License

Copyright (C) 2027 Hokuten85 and the xi-packets contributors.

xi-packets, including its documentation and code, is licensed under version 3 of the GNU Affero General Public License (AGPL-3.0). See [LICENSE.md](/LICENSE.md) for the full terms. It comes with no warranty.

Section 7(b) of that license allows this extra condition: copies and modified versions of this material must keep this credit:

> xi-packets by Hokuten85, https://github.com/xi-client/xi-packets

The license covers only the contributors' own work. It does not cover Square Enix content (see [Legal](#legal)).
