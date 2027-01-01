# 0x0BE — Change merit allocation or experience mode

Checked against the December 2026 client.

## What it is for

Requests merit status, switches between experience and limit points, or changes one merit’s rank. The server supplies merit state in [0x08C](../Server/0x08C.md). [0x063](../Server/0x063.md) supplies the limit-point mode and point balance.

## Layout

The packet is 12 bytes (`0x0C`). The structure shows kind 1; kinds 2 and 3 use the same layout with the differences listed below. Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct MeritRequest {
    std::uint8_t header[4]; // +0x00
    std::uint8_t kind; // +0x04
    std::uint8_t option; // +0x05
    std::uint16_t meritId; // +0x06
    std::uint32_t unusedValue; // +0x08
};
#pragma pack(pop)
static_assert(sizeof(MeritRequest) == 0xC);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | kind | uint8_t | Request merit status. The two other operations are below. | 1. |
| +0x05 | option | uint8_t | Unused for the status request; written as zero. | 0. |
| +0x06 | meritId | uint16_t | No individual merit is selected by a status request. | 0; kind 3 selects a merit as described below. |
| +0x08 | unusedValue | uint32_t | Written as zero for every operation. | 0. |

### Kind 2: choose experience mode

Same layout as kind 1 except:

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x04 | kind | uint8_t | Change point-earning mode. | 2. |
| +0x05 | option | uint8_t | Whether to earn limit points toward merits. | 0 experience points; 1 limit points. |

### Kind 3: change a merit rank

Same layout as kind 1 except:

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x04 | kind | uint8_t | Change a merit’s rank. | 3. |
| +0x05 | option | uint8_t | Direction of the one-rank change. | 0 lower; 1 raise. |
| +0x06 | meritId | uint16_t | Selected merit definition. | Definitions 0–3071; only active, selectable merits are sent. |

The [merit table](https://github.com/xi-client/xi-dats/blob/master/Formats/MeritTable.md) supplies rank limits and job eligibility. The ID splits into category `meritId >> 5` and entry `meritId & 31`. Names and help use rows `2 * meritId` and `2 * meritId + 1` of localized resource 29, the [merit text table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md#named-english-tables). For example, 32 names Max HP and 33 Max MP. Category IDs and inactive entries are not rank purchases. These are IDs and choices, not independent flags.

<details><summary>All 274 active merit definitions</summary>

| ID | Merit |
|---|---|
| 32 | Max HP |
| 33 | Max MP |
| 34 | Maximum Merit Points |
| 64 | STR |
| 65 | DEX |
| 66 | VIT |
| 67 | AGI |
| 68 | INT |
| 69 | MND |
| 70 | CHR |
| 96 | Hand-to-Hand Skill |
| 97 | Dagger Skill |
| 98 | Sword Skill |
| 99 | Great Sword Skill |
| 100 | Axe Skill |
| 101 | Great Axe Skill |
| 102 | Scythe Skill |
| 103 | Polearm Skill |
| 104 | Katana Skill |
| 105 | Great Katana Skill |
| 106 | Club Skill |
| 107 | Staff Skill |
| 108 | Archery Skill |
| 109 | Marksmanship Skill |
| 110 | Throwing Skill |
| 111 | Guarding Skill |
| 112 | Evasion Skill |
| 113 | Shield Skill |
| 114 | Parrying Skill |
| 128 | Divine Magic Skill |
| 129 | Healing Magic Skill |
| 130 | Enhancing Magic Skill |
| 131 | Enfeebling Magic Skill |
| 132 | Elemental Magic Skill |
| 133 | Dark Magic Skill |
| 134 | Summoning Magic Skill |
| 135 | Ninjutsu Skill |
| 136 | Singing Skill |
| 137 | String Instrument Skill |
| 138 | Wind Instrument Skill |
| 139 | Blue Magic Skill |
| 140 | Geomancy Skill |
| 141 | Handbell Skill |
| 160 | Enmity Increase |
| 161 | Enmity Decrease |
| 162 | Critical Hit Rate |
| 163 | Enemy Critical Hit Rate |
| 164 | Spell Interruption Rate |
| 192 | Berserk Recast |
| 193 | Defender Recast |
| 194 | Warcry Recast |
| 195 | Aggressor Recast |
| 196 | Double Attack Rate |
| 224 | Focus Recast |
| 225 | Dodge Recast |
| 226 | Chakra Recast |
| 227 | Counter Rate |
| 228 | Kick Attack Rate |
| 256 | Divine Seal Recast |
| 257 | Cure Cast Time |
| 258 | Bar Spell Effect |
| 259 | Banish Effect |
| 260 | Regen Effect |
| 288 | Elemental Seal Recast |
| 289 | Fire Magic Potency |
| 290 | Ice Magic Potency |
| 291 | Wind Magic Potency |
| 292 | Earth Magic Potency |
| 293 | Lightning Magic Potency |
| 294 | Water Magic Potency |
| 320 | Convert Recast |
| 321 | Fire Magic Accuracy |
| 322 | Ice Magic Accuracy |
| 323 | Wind Magic Accuracy |
| 324 | Earth Magic Accuracy |
| 325 | Lightning Magic Accuracy |
| 326 | Water Magic Accuracy |
| 352 | Flee Recast |
| 353 | Hide Recast |
| 354 | Sneak Attack Recast |
| 355 | Trick Attack Recast |
| 356 | Triple Attack Rate |
| 384 | Shield Bash Recast |
| 385 | Holy Circle Recast |
| 386 | Sentinel Recast |
| 387 | Cover Effect Length |
| 388 | Rampart Recast |
| 416 | Souleater Recast |
| 417 | Arcane Circle Recast |
| 418 | Last Resort Recast |
| 419 | Last Resort Effect |
| 420 | Weapon Bash Recast |
| 448 | Killer Effects |
| 449 | Reward Recast |
| 450 | Call Beast Recast |
| 451 | Sic Recast |
| 452 | Tame Recast |
| 480 | Lullaby Recast |
| 481 | Finale Recast |
| 482 | Minne Effect |
| 483 | Minuet Effect |
| 484 | Madrigal Effect |
| 512 | Scavenge Effect |
| 513 | Camouflage Recast |
| 514 | Sharpshot Recast |
| 515 | Unlimited Shot Recast |
| 516 | Rapid Shot Rate |
| 544 | Third Eye Recast |
| 545 | Warding Circle Recast |
| 546 | Store TP Effect |
| 547 | Meditate Recast |
| 548 | Zanshin Attack Rate |
| 576 | Subtle Blow Effect |
| 577 | Katon Effect |
| 578 | Hyoton Effect |
| 579 | Huton Effect |
| 580 | Doton Effect |
| 581 | Raiton Effect |
| 582 | Suiton Effect |
| 608 | Ancient Circle Recast |
| 609 | Jump Recast |
| 610 | High Jump Recast |
| 611 | Super Jump Recast |
| 612 | Spirit Link Recast |
| 640 | Avatar Physical Accuracy |
| 641 | Avatar Physical Attack |
| 642 | Avatar Magical Accuracy |
| 643 | Avatar Magical Attack |
| 644 | Summoning Magic Cast Time |
| 672 | Chain Affinity Recast |
| 673 | Burst Affinity Recast |
| 674 | Monster Correlation |
| 675 | Physical Potency |
| 676 | Magical Accuracy |
| 704 | Phantom Roll Recast |
| 705 | Quick Draw Recast |
| 706 | Quick Draw Accuracy |
| 707 | Random Deal Recast |
| 708 | Bust Duration |
| 736 | Automaton Skills |
| 737 | Maintenance Recast |
| 738 | Repair Effect |
| 739 | Activate Recast |
| 740 | Repair Recast |
| 768 | Step Accuracy |
| 769 | Haste Samba Effect |
| 770 | Reverse Flourish Effect |
| 771 | Building Flourish Effect |
| 800 | Grimoire Recast |
| 801 | Modus Veritas Duration |
| 802 | Helix Magic Acc./Atk. |
| 803 | Max Sublimation |
| 832 | Shijin Spiral |
| 833 | Exenterator |
| 834 | Requiescat |
| 835 | Resolution |
| 836 | Ruinator |
| 837 | Upheaval |
| 838 | Entropy |
| 839 | Stardiver |
| 840 | Blade: Shun |
| 841 | Tachi: Shoha |
| 842 | Realmrazer |
| 843 | Shattersoul |
| 844 | Apex Arrow |
| 845 | Last Stand |
| 864 | Full Circle Effect |
| 865 | Ecliptic Attrition Recast |
| 866 | Life Cycle Recast |
| 867 | Blaze of Glory Recast |
| 868 | Dematerialize Recast |
| 896 | Rune Enchantment Effect |
| 897 | Vallation Effect |
| 898 | Lunge Effect |
| 899 | Pflug Effect |
| 900 | Gambit Recast |
| 1024 | Warrior's Charge |
| 1025 | Tomahawk |
| 1026 | Savagery |
| 1027 | Aggressive Aim |
| 1056 | Mantra |
| 1057 | Formless Strikes |
| 1058 | Invigorate |
| 1059 | Penance |
| 1088 | Martyr |
| 1089 | Devotion |
| 1092 | Animus Solace |
| 1093 | Animus Misery |
| 1126 | Ancient Magic MAB |
| 1127 | Ancient Magic MB Dmg. |
| 1128 | Elemental Mag. Acc. |
| 1129 | Ele. Mag. Debuff Dur. |
| 1130 | Ele. Mag. Debuff Pot. |
| 1131 | Aspir Abs. Amount |
| 1158 | Enfeebling Magic Duration |
| 1159 | Magic Accuracy |
| 1160 | Enhancing Magic Duration |
| 1161 | Immunobreak Chance |
| 1162 | Enspell Damage |
| 1163 | Accuracy |
| 1184 | Assassin's Charge |
| 1185 | Feint |
| 1186 | Aura Steal |
| 1187 | Ambush |
| 1216 | Fealty |
| 1217 | Chivalry |
| 1218 | Iron Will |
| 1219 | Guardian |
| 1248 | Dark Seal |
| 1249 | Diabolic Eye |
| 1250 | Muted Soul |
| 1251 | Desperate Blows Effect |
| 1280 | Feral Howl |
| 1281 | Killer Instinct |
| 1282 | Beast Affinity |
| 1283 | Beast Healer |
| 1312 | Nightingale |
| 1313 | Troubadour |
| 1316 | Con Anima |
| 1317 | Con Brio |
| 1344 | Stealth Shot |
| 1345 | Flashy Shot |
| 1346 | Snapshot |
| 1347 | Recycle Rate |
| 1376 | Shikikoyo |
| 1377 | Blade Bash |
| 1378 | Ikishoten |
| 1379 | Overwhelm |
| 1408 | Sange |
| 1409 | Ninja Tool Expertise |
| 1416 | Yonin Effect |
| 1417 | Innin Effect |
| 1418 | Ninjutsu Magic Accuracy |
| 1419 | Ninjutsu Mag. Atk. Bonus |
| 1440 | Deep Breathing |
| 1441 | Angon |
| 1442 | Empathy |
| 1443 | Strafe Effect |
| 1472 | Meteor Strike |
| 1473 | Heavenly Strike |
| 1474 | Wind Blade |
| 1475 | Geocrush |
| 1476 | Thunderstorm |
| 1477 | Grand Fall |
| 1504 | Convergence |
| 1505 | Diffusion |
| 1506 | Enchainment |
| 1507 | Assimilation |
| 1536 | Snake Eye |
| 1537 | Fold |
| 1538 | Winning Streak |
| 1539 | Loaded Deck |
| 1568 | Role Reversal |
| 1569 | Ventriloquy |
| 1570 | Fine-Tuning |
| 1571 | Optimization |
| 1600 | Saber Dance |
| 1601 | Fan Dance |
| 1602 | No Foot Rise |
| 1603 | Closed Position |
| 1632 | Altruism |
| 1633 | Focalization |
| 1634 | Tranquility |
| 1635 | Equanimity |
| 1636 | Enlightenment |
| 1637 | Stormsurge |
| 1696 | Mending Halation |
| 1697 | Radial Arcana |
| 1698 | Curative Recantation |
| 1699 | Primeval Zeal |
| 1728 | Battuta |
| 1729 | Rayke |
| 1730 | Inspiration |
| 1731 | Sleight of Sword |

</details>

## What the client does with it

The experience-mode menu sends kind 2. Merit allocation confirmation sends kind 3 with the selected merit ID and raise/lower choice. Kind 1 has a status-request helper, but no direct caller. The client waits for server merit state to refresh its ranks and balances.
