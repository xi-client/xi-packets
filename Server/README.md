# Packets the server sends

Every packet the client accepts from the server, by number.

| Number | What it is for |
|---|---|
| [0x005](0x005.md) | Client send interval |
| [0x006](0x006.md) | Request recent movement samples |
| [0x008](0x008.md) | Zones the player has entered |
| [0x009](0x009.md) | System message with text arguments |
| [0x00A](0x00A.md) | Enter a zone |
| [0x00B](0x00B.md) | Leave the zone or log out |
| [0x00D](0x00D.md) | Player character in the zone |
| [0x00E](0x00E.md) | NPC and zone-object update |
| [0x011](0x011.md) | Ignored character removal notice |
| [0x012](0x012.md) | GM message text |
| [0x013](0x013.md) | GM diagnostic request |
| [0x014](0x014.md) | Formatted message text |
| [0x016](0x016.md) | Length-delimited message text |
| [0x017](0x017.md) | Chat message |
| [0x01B](0x01B.md) | Job-change choices and saved levels |
| [0x01C](0x01C.md) | Item-container capacities |
| [0x01D](0x01D.md) | Item-container update complete |
| [0x01E](0x01E.md) | Change an item quantity |
| [0x01F](0x01F.md) | Set an item slot |
| [0x020](0x020.md) | Set an item and its attributes |
| [0x021](0x021.md) | Incoming trade request |
| [0x022](0x022.md) | Trade start and result |
| [0x023](0x023.md) | Partner’s trade offer |
| [0x024](0x024.md) | Unused item-present response |
| [0x025](0x025.md) | Your trade offer |
| [0x026](0x026.md) | Mannequin equipment appearance |
| [0x027](0x027.md) | Dialogue with eight parameters |
| [0x028](0x028.md) | Battle actions and results |
| [0x029](0x029.md) | Battle message |
| [0x02A](0x02A.md) | Dialogue with four parameters |
| [0x02B](0x02B.md) | Unused channel-item response |
| [0x02C](0x02C.md) | Unused channel-state response |
| [0x02D](0x02D.md) | Battle message with a source-only identity |
| [0x02E](0x02E.md) | Open the Mog House menu |
| [0x02F](0x02F.md) | Chocobo digging motion |
| [0x030](0x030.md) | Timed synthesis effect |
| [0x031](0x031.md) | Recipe reply |
| [0x032](0x032.md) | Start an event |
| [0x033](0x033.md) | Start an event with text |
| [0x034](0x034.md) | Start an event with numbers |
| [0x036](0x036.md) | Numbered NPC dialogue |
| [0x037](0x037.md) | Player effects and world state |
| [0x038](0x038.md) | Actor action sequence |
| [0x039](0x039.md) | Room action sequence |
| [0x03A](0x03A.md) | Numbered effect sequence |
| [0x03B](0x03B.md) | Interactive NPC dialogue |
| [0x03C](0x03C.md) | Shop items |
| [0x03D](0x03D.md) | Shop sale quote or result |
| [0x03E](0x03E.md) | Open a shop |
| [0x03F](0x03F.md) | Shop purchase result |
| [0x040](0x040.md) | Close a shop |
| [0x041](0x041.md) | Blacklist snapshot |
| [0x042](0x042.md) | Blacklist edit |
| [0x043](0x043.md) | Named speaker message |
| [0x044](0x044.md) | Extra job state |
| [0x047](0x047.md) | Translation reply |
| [0x048](0x048.md) | Linkshell concierge entries |
| [0x049](0x049.md) | Item search reply |
| [0x04B](0x04B.md) | Delivery-box result |
| [0x04C](0x04C.md) | Auction-house result |
| [0x04D](0x04D.md) | Long-message and ranking transfer |
| [0x04F](0x04F.md) | Clear equipped-item references |
| [0x050](0x050.md) | Equipped-item reference |
| [0x051](0x051.md) | Local character appearance |
| [0x052](0x052.md) | Event and interaction release |
| [0x053](0x053.md) | System message |
| [0x054](0x054.md) | Server diagnostic value |
| [0x055](0x055.md) | Key-item ownership and examined state |
| [0x056](0x056.md) | Quest and mission log state |
| [0x057](0x057.md) | Change weather |
| [0x058](0x058.md) | Assist target |
| [0x059](0x059.md) | World Pass reply |
| [0x05A](0x05A.md) | Emote and motion |
| [0x05B](0x05B.md) | Move or turn an entity |
| [0x05C](0x05C.md) | Event numeric parameters |
| [0x05D](0x05D.md) | Event string parameters |
| [0x05E](0x05E.md) | Conquest and Besieged maps |
| [0x05F](0x05F.md) | Choose background music |
| [0x060](0x060.md) | Change music volume |
| [0x061](0x061.md) | Player status and progression |
| [0x062](0x062.md) | Skill levels |
| [0x063](0x063.md) | Player progression and menu data |
| [0x064](0x064.md) | Saved preference segment |
| [0x065](0x065.md) | Extended position update |
| [0x067](0x067.md) | Entity relationships and pet values |
| [0x068](0x068.md) | Character, Trust, and pet state |
| [0x069](0x069.md) | Chocobo race playback data |
| [0x06F](0x06F.md) | Synthesis result |
| [0x070](0x070.md) | Nearby synthesis result |
| [0x071](0x071.md) | Campaign and Colonization maps |
| [0x072](0x072.md) | Battlefield panel and map markers |
| [0x073](0x073.md) | Chocobo race toteboard |
| [0x074](0x074.md) | Chocobo race card |
| [0x075](0x075.md) | Battlefield timer and status display |
| [0x076](0x076.md) | Party member status icons |
| [0x077](0x077.md) | Actor visibility list |
| [0x078](0x078.md) | Poll proposal |
| [0x079](0x079.md) | Poll results |
| [0x081](0x081.md) | Fishing challenge parameters |
| [0x082](0x082.md) | Guild purchase result |
| [0x083](0x083.md) | Guild items to buy |
| [0x084](0x084.md) | Guild sale result |
| [0x085](0x085.md) | Guild items to sell |
| [0x086](0x086.md) | Open a guild shop |
| [0x08C](0x08C.md) | Merit upgrade ranks and costs |
| [0x08D](0x08D.md) | Job Point upgrade ranks and costs |
| [0x08E](0x08E.md) | Alter Ego Points and upgrades |
| [0x08F](0x08F.md) | Alter Ego celestite and slot assignments |
| [0x096](0x096.md) | Unused Mog House entry reply |
| [0x097](0x097.md) | Unused Mog House exit reply |
| [0x098](0x098.md) | Unused Mog House command reply |
| [0x099](0x099.md) | Unused Mog House existence reply |
| [0x09A](0x09A.md) | Unused Mog House planting reply |
| [0x09B](0x09B.md) | Unused Mog House plant care reply |
| [0x09C](0x09C.md) | Unused Mog House harvest reply |
| [0x09D](0x09D.md) | Save a Mog House diary entry |
| [0x09E](0x09E.md) | Unused Mog House placement reply |
| [0x0A0](0x0A0.md) | Party and alliance map position |
| [0x0AA](0x0AA.md) | Known spells |
| [0x0AB](0x0AB.md) | Unused feature data |
| [0x0AC](0x0AC.md) | Available weapon skills and abilities |
| [0x0AD](0x0AD.md) | Maze vouchers and runes |
| [0x0AE](0x0AE.md) | Available mounts |
| [0x0B4](0x0B4.md) | Player settings and message filters |
| [0x0B5](0x0B5.md) | Help Desk parameter reply |
| [0x0B6](0x0B6.md) | GM notice text |
| [0x0B7](0x0B7.md) | GM key-item listing |
| [0x0BF](0x0BF.md) | NPC event reply |
| [0x0C8](0x0C8.md) | Party and group roster |
| [0x0C9](0x0C9.md) | Inspected equipment and profile |
| [0x0CA](0x0CA.md) | Inspect comment and title |
| [0x0CC](0x0CC.md) | Linkshell welcome message |
| [0x0D2](0x0D2.md) | Treasure-pool entry |
| [0x0D3](0x0D3.md) | Treasure lots and distribution |
| [0x0DC](0x0DC.md) | Party or alliance invitation |
| [0x0DD](0x0DD.md) | Group member status |
| [0x0DE](0x0DE.md) | End a pending group invitation |
| [0x0DF](0x0DF.md) | Party member vitals and jobs |
| [0x0E0](0x0E0.md) | Selected linkshell item |
| [0x0E1](0x0E1.md) | Group ID for a member search |
| [0x0E2](0x0E2.md) | Add or refresh a party member |
| [0x0E6](0x0E6.md) | Ballista scoreboard and scouting |
| [0x0F4](0x0F4.md) | Wide Scan entry |
| [0x0F5](0x0F5.md) | Tracked target position |
| [0x0F6](0x0F6.md) | Wide Scan list state |
| [0x0F9](0x0F9.md) | Raise or Tractor prompt |
| [0x0FA](0x0FA.md) | Mog House operation notice |
| [0x105](0x105.md) | Bazaar item listing |
| [0x106](0x106.md) | Bazaar purchase result |
| [0x107](0x107.md) | Bazaar closed during a transaction |
| [0x108](0x108.md) | Someone enters or leaves your bazaar |
| [0x109](0x109.md) | Update an inspected bazaar after a sale |
| [0x10A](0x10A.md) | Sale from your bazaar |
| [0x10E](0x10E.md) | Event submap number |
| [0x10F](0x10F.md) | Logout information reply |
| [0x110](0x110.md) | Sparks, Deeds, and objective requirements |
| [0x111](0x111.md) | Records of Eminence progress |
| [0x112](0x112.md) | Records of Eminence completion log |
| [0x113](0x113.md) | Currencies: first page |
| [0x115](0x115.md) | Fishing bite settings |
| [0x116](0x116.md) | Equipment-set editor entries |
| [0x117](0x117.md) | Equipment-set failures |
| [0x118](0x118.md) | Currencies: second page |
| [0x119](0x119.md) | Ability and mount recast timers |
| [0x11A](0x11A.md) | Job-emote and chair unlocks |
| [0x11B](0x11B.md) | Lockstyle status |
| [0x11C](0x11C.md) | Items whose appearance could not be locked |
| [0x11D](0x11D.md) | Request to join a party |
| [0x11E](0x11E.md) | Jump |
