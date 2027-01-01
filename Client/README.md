# Packets the client sends

Every packet the client can send to the server, by number. "Unused" means the client has code for the packet but never sends it.

| Number | What it is for |
|---|---|
| [0x00A](0x00A.md) | Enter the game session |
| [0x00B](0x00B.md) | Leave the zone |
| [0x00C](0x00C.md) | Ready after zone entry |
| [0x00D](0x00D.md) | Acknowledge leaving the zone |
| [0x00F](0x00F.md) | Client timing report |
| [0x011](0x011.md) | Confirm the zone connection |
| [0x015](0x015.md) | Player position |
| [0x016](0x016.md) | Request entity details |
| [0x017](0x017.md) | Request an entity resend |
| [0x01A](0x01A.md) | Request an action |
| [0x01B](0x01B.md) | World Pass purchase |
| [0x01C](0x01C.md) | Request pet abilities |
| [0x01E](0x01E.md) | GM command text |
| [0x01F](0x01F.md) | GM command reply |
| [0x028](0x028.md) | Discard items |
| [0x029](0x029.md) | Move or combine items |
| [0x02A](0x02A.md) | Request item details |
| [0x02B](0x02B.md) | Translate a phrase |
| [0x02C](0x02C.md) | Search for an item by name |
| [0x032](0x032.md) | Request a trade |
| [0x033](0x033.md) | Answer or confirm a trade |
| [0x034](0x034.md) | Change a trade offer |
| [0x035](0x035.md) | Item-present request |
| [0x036](0x036.md) | Hand items or gil to an NPC |
| [0x037](0x037.md) | Use an item |
| [0x038](0x038.md) | Item creation request |
| [0x039](0x039.md) | Request the inventory list |
| [0x03A](0x03A.md) | Combine item stacks |
| [0x03B](0x03B.md) | Change mannequin equipment |
| [0x03C](0x03C.md) | Request the blacklist |
| [0x03D](0x03D.md) | Edit the blacklist |
| [0x041](0x041.md) | Lot on a treasure-pool item |
| [0x042](0x042.md) | Pass on a treasure-pool item |
| [0x04B](0x04B.md) | Request server text or ranking data |
| [0x04D](0x04D.md) | Use the delivery box |
| [0x04E](0x04E.md) | Use the auction house |
| [0x050](0x050.md) | Change one equipment slot |
| [0x051](0x051.md) | Apply an equipment set |
| [0x052](0x052.md) | Check an equipment-set edit |
| [0x053](0x053.md) | Lock equipment appearance |
| [0x058](0x058.md) | Crafting recipes and recipe questions |
| [0x059](0x059.md) | Item-effect completion |
| [0x05A](0x05A.md) | Refresh regional battle maps |
| [0x05B](0x05B.md) | Event reply |
| [0x05C](0x05C.md) | Event reply with position |
| [0x05D](0x05D.md) | Emote |
| [0x05E](0x05E.md) | Cross a zone boundary |
| [0x060](0x060.md) | Event text entry |
| [0x061](0x061.md) | Refresh player status |
| [0x063](0x063.md) | Chocobo digging motion finished |
| [0x064](0x064.md) | Mark key items examined |
| [0x066](0x066.md) | Fishing progress and completion |
| [0x06E](0x06E.md) | Invite to a party or alliance |
| [0x06F](0x06F.md) | Leave a party or alliance |
| [0x070](0x070.md) | Disband a group |
| [0x071](0x071.md) | Remove a group member |
| [0x072](0x072.md) | Unused member-removal request |
| [0x073](0x073.md) | Unused group-member change request |
| [0x074](0x074.md) | Reply to a party or alliance invitation |
| [0x075](0x075.md) | Unused group-chat request |
| [0x076](0x076.md) | Request missing party-member names |
| [0x077](0x077.md) | Change a group setting by member name |
| [0x078](0x078.md) | Request the current group ID |
| [0x082](0x082.md) | Unused shop-list request |
| [0x083](0x083.md) | Buy from an NPC shop |
| [0x084](0x084.md) | Ask an NPC shop to buy an item |
| [0x085](0x085.md) | Confirm an NPC shop sale |
| [0x08C](0x08C.md) | Request saved preferences |
| [0x08D](0x08D.md) | Save a preference segment |
| [0x096](0x096.md) | Start synthesis |
| [0x09B](0x09B.md) | Request chocobo-race information |
| [0x0A0](0x0A0.md) | Start a nomination or poll |
| [0x0A1](0x0A1.md) | Reply to a nomination or poll |
| [0x0A2](0x0A2.md) | Request a random roll |
| [0x0AA](0x0AA.md) | Buy from a guild shop |
| [0x0AB](0x0AB.md) | Request the guild shop’s stock |
| [0x0AC](0x0AC.md) | Sell to a guild shop |
| [0x0AD](0x0AD.md) | Request the guild shop’s buying list |
| [0x0B5](0x0B5.md) | Send a chat line |
| [0x0B6](0x0B6.md) | Send a tell |
| [0x0B7](0x0B7.md) | Act on a character in the Assist channel |
| [0x0BE](0x0BE.md) | Change merit allocation or experience mode |
| [0x0BF](0x0BF.md) | Spend job points |
| [0x0C0](0x0C0.md) | Request job-point upgrades |
| [0x0C1](0x0C1.md) | Spend alter ego points |
| [0x0C2](0x0C2.md) | Request alter ego upgrade points |
| [0x0C3](0x0C3.md) | Make a linkpearl |
| [0x0C4](0x0C4.md) | Equip or name a linkshell |
| [0x0C5](0x0C5.md) | Change category-slot assignments |
| [0x0C6](0x0C6.md) | Request celestite assignments |
| [0x0C9](0x0C9.md) | Unused Mog House entry request |
| [0x0CA](0x0CA.md) | Unused inspect-message request |
| [0x0CB](0x0CB.md) | Open, close or remodel the Mog House |
| [0x0CD](0x0CD.md) | Unused gardening request |
| [0x0CE](0x0CE.md) | Unused plant-tending request |
| [0x0CF](0x0CF.md) | Unused harvest request |
| [0x0D0](0x0D0.md) | Unused Mog House diary request |
| [0x0D1](0x0D1.md) | Unused furnishing placement request |
| [0x0D2](0x0D2.md) | Request party positions on the map |
| [0x0D3](0x0D3.md) | Help Desk report |
| [0x0D4](0x0D4.md) | Request Help Desk parameters |
| [0x0D5](0x0D5.md) | Acknowledge a GM notice |
| [0x0D8](0x0D8.md) | Save a maze tabula |
| [0x0DB](0x0DB.md) | Save chat filters and party languages |
| [0x0DC](0x0DC.md) | Change a player setting |
| [0x0DD](0x0DD.md) | Examine a target |
| [0x0DE](0x0DE.md) | Set inspection comment |
| [0x0E0](0x0E0.md) | Set search comment and client details |
| [0x0E1](0x0E1.md) | Request linkshell message |
| [0x0E2](0x0E2.md) | Change linkshell message or posting rights |
| [0x0E4](0x0E4.md) | Request linkshell posting rights |
| [0x0E7](0x0E7.md) | Log out or shut down |
| [0x0E8](0x0E8.md) | Rest to recover HP and MP |
| [0x0E9](0x0E9.md) | Request a global character identity |
| [0x0EA](0x0EA.md) | Sit or stand |
| [0x0EB](0x0EB.md) | Request the event submap number |
| [0x0EC](0x0EC.md) | Request logout information |
| [0x0F0](0x0F0.md) | Request help for a stuck character |
| [0x0F1](0x0F1.md) | Cancel a status effect |
| [0x0F2](0x0F2.md) | Report or request a submap change |
| [0x0F4](0x0F4.md) | Request the Wide Scan list |
| [0x0F5](0x0F5.md) | Track a Wide Scan target |
| [0x0F6](0x0F6.md) | End Wide Scan tracking |
| [0x0FA](0x0FA.md) | Place a Mog House furnishing |
| [0x0FB](0x0FB.md) | Remove a furnishing from the layout |
| [0x0FC](0x0FC.md) | Plant seeds or feed a plant |
| [0x0FD](0x0FD.md) | Examine a Mog House plant |
| [0x0FE](0x0FE.md) | Harvest or discard a Mog House plant |
| [0x0FF](0x0FF.md) | Dry out a plant |
| [0x100](0x100.md) | Change main and support jobs |
| [0x101](0x101.md) | Unused Mog House request |
| [0x102](0x102.md) | Change job-specific equipment and Monstrosity settings |
| [0x104](0x104.md) | Leave another player’s bazaar |
| [0x105](0x105.md) | Browse another player’s bazaar |
| [0x106](0x106.md) | Buy from a bazaar |
| [0x109](0x109.md) | Open the player’s bazaar |
| [0x10A](0x10A.md) | Set a bazaar price |
| [0x10B](0x10B.md) | Close the player’s bazaar for editing |
| [0x10C](0x10C.md) | Start a Records of Eminence objective |
| [0x10D](0x10D.md) | Cancel a Records of Eminence objective |
| [0x10E](0x10E.md) | Claim a Records of Eminence reward |
| [0x10F](0x10F.md) | Request the first currency list |
| [0x110](0x110.md) | Report a fishing action |
| [0x111](0x111.md) | Unused lockstyle setting request |
| [0x112](0x112.md) | Request battlefield map information |
| [0x113](0x113.md) | Sit on a chair |
| [0x114](0x114.md) | Request map navigation availability |
| [0x115](0x115.md) | Request the second currency list |
| [0x116](0x116.md) | Request Unity rankings |
| [0x117](0x117.md) | Request Records of Eminence data |
| [0x118](0x118.md) | Set Unity chat participation |
| [0x119](0x119.md) | Request unlocked emotes |
| [0x11A](0x11A.md) | Unused request for additional player data |
| [0x11B](0x11B.md) | Show or hide job-mastery stars |
| [0x11C](0x11C.md) | Add or remove a party request |
| [0x11D](0x11D.md) | Jump request |
