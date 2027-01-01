# 0x0BF — Spend job points

Checked against the December 2026 client.

## What it is for

Sent after confirming a job-point upgrade. It identifies the upgrade; the server determines its cost from the current rank. Job-point upgrade state arrives in [0x08D](../Server/0x08D.md). The point balance is supplied separately in [0x063](../Server/0x063.md).

## Layout

The packet is 8 bytes (`0x08`). Offsets include the [common header](../Basics/Header.md). Integers are little-endian.

```cpp
#include <cstdint>
#pragma pack(push, 1)
struct JobPointUpgradeRequest {
    std::uint8_t header[4]; // +0x00
    std::int16_t upgradeId; // +0x04
    std::uint8_t unused06[2]; // +0x06
};
#pragma pack(pop)
static_assert(sizeof(JobPointUpgradeRequest) == 0x8);
```

## Fields

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | header | uint8_t[4] | Common [packet header](../Basics/Header.md). | See linked page. |
| +0x04 | upgradeId | int16_t | Selected job-point upgrade definition, rather than a quantity of points. | Signed 16-bit storage; menu IDs and names below. |
| +0x06 | unused06 | uint8_t[2] | The client leaves these bytes unassigned and does not interpret them. | No defined value. |

### Upgrade numbers

The job is `upgradeId / 32`; its upgrade slot is `upgradeId % 32`. The menu takes available IDs from file 94 and rank limits from file 93. Names use row `2 * upgradeId`, help row `2 * upgradeId + 1`, in localized resource 30, English file 55694 (`ROM/314/62.DAT`), a [DMsg table](https://github.com/xi-client/xi-dats/blob/master/Formats/DMsg.md). For example, 32 is Mighty Strikes Effect and 33 Berserk Effect. The installed tables offer slots 0–9 for jobs 1–22; the remaining slots are not offered.

| Job number | Job | Offered upgrade IDs |
|---|---|---|
| 1 | Warrior | 32–41 |
| 2 | Monk | 64–73 |
| 3 | White Mage | 96–105 |
| 4 | Black Mage | 128–137 |
| 5 | Red Mage | 160–169 |
| 6 | Thief | 192–201 |
| 7 | Paladin | 224–233 |
| 8 | Dark Knight | 256–265 |
| 9 | Beastmaster | 288–297 |
| 10 | Bard | 320–329 |
| 11 | Ranger | 352–361 |
| 12 | Samurai | 384–393 |
| 13 | Ninja | 416–425 |
| 14 | Dragoon | 448–457 |
| 15 | Summoner | 480–489 |
| 16 | Blue Mage | 512–521 |
| 17 | Corsair | 544–553 |
| 18 | Puppetmaster | 576–585 |
| 19 | Dancer | 608–617 |
| 20 | Scholar | 640–649 |
| 21 | Geomancer | 672–681 |
| 22 | Rune Fencer | 704–713 |

<details><summary>All 220 offered job-point upgrades</summary>

| ID | Upgrade |
|---|---|
| 32 | Mighty Strikes Effect |
| 33 | Berserk Effect |
| 34 | Brazen Rush Effect |
| 35 | Defender Effect |
| 36 | Warcry Effect |
| 37 | Aggressor Effect |
| 38 | Retaliation Effect |
| 39 | Restraint Effect |
| 40 | Blood Rage Effect |
| 41 | Double Attack Effect |
| 64 | Hundred Fists Effect |
| 65 | Dodge Effect |
| 66 | Inner Strength Effect |
| 67 | Focus Effect |
| 68 | Chakra Effect |
| 69 | Counterstance Effect |
| 70 | Footwork Effect |
| 71 | Perfect Counter Effect |
| 72 | Impetus Effect |
| 73 | Kick Attacks Effect |
| 96 | Benediction Effect |
| 97 | Divine Seal Effect |
| 98 | Asylum Effect |
| 99 | Magic Accuracy Bonus |
| 100 | Afflatus Solace Effect |
| 101 | Afflatus Misery Effect |
| 102 | Divine Caress Duration |
| 103 | Sacrosanctity Effect |
| 104 | Regen Duration |
| 105 | Bar Spell Effect |
| 128 | Manafont Effect |
| 129 | Elemental Seal Effect |
| 130 | Subtle Sorcery Effect |
| 131 | Magic Burst Damage Bonus |
| 132 | Mana Wall Effect |
| 133 | Magic Accuracy Bonus |
| 134 | Enmity Douse Recast |
| 135 | Manawell Effect |
| 136 | Magic Burst Enmity Decrease |
| 137 | Magic Damage Bonus |
| 160 | Chainspell Effect |
| 161 | Convert Effect |
| 162 | Stymie Effect |
| 163 | Magic Accuracy Bonus |
| 164 | Composure Effect |
| 165 | Magic Atk. Bonus |
| 166 | Saboteur Effect |
| 167 | Enfeebling Magic Duration |
| 168 | Quick Magic Effect |
| 169 | Enhancing Magic Duration |
| 192 | Perfect Dodge Effect |
| 193 | Sneak Attack Effect |
| 194 | Larceny Duration |
| 195 | Trick Attack Effect |
| 196 | Steal Recast |
| 197 | Mug Effect |
| 198 | Despoil Effect |
| 199 | Conspirator Effect |
| 200 | Bully Effect |
| 201 | Triple Attack Effect |
| 224 | Invincible Effect |
| 225 | Holy Circle Effect |
| 226 | Intervene Effect |
| 227 | Sentinel Effect |
| 228 | Shield Bash Effect |
| 229 | Cover Duration |
| 230 | Divine Emblem Effect |
| 231 | Sepulcher Duration |
| 232 | Palisade Effect |
| 233 | Enlight Effect |
| 256 | Blood Weapon Effect |
| 257 | Arcane Circle Effect |
| 258 | Soul Enslavement Effect |
| 259 | Last Resort Effect |
| 260 | Souleater Duration |
| 261 | Weapon Bash Effect |
| 262 | Nether Void Effect |
| 263 | Arcane Crest Duration |
| 264 | Scarlet Delirium Duration |
| 265 | Endark Effect |
| 288 | Familiar Effect |
| 289 | Pet Accuracy Bonus |
| 290 | Unleash Effect |
| 291 | Charm Success Rate |
| 292 | Reward Effect |
| 293 | Pet Attack Speed |
| 294 | Ready Effect |
| 295 | Spur Effect |
| 296 | Run Wild Duration |
| 297 | Pet Magic Accuracy Bonus |
| 320 | Soul Voice Effect |
| 321 | Minne Effect |
| 322 | Clarion Call Effect |
| 323 | Minuet Effect |
| 324 | Pianissimo Effect |
| 325 | Song Accuracy Bonus |
| 326 | Tenuto Effect |
| 327 | Lullaby Duration |
| 328 | Marcato Effect |
| 329 | Requiem Effect |
| 352 | Eagle Eye Shot Effect |
| 353 | Sharpshot Effect |
| 354 | Overkill Effect |
| 355 | Camouflage Effect |
| 356 | Barrage Effect |
| 357 | Shadowbind Duration |
| 358 | Velocity Shot Effect |
| 359 | Double Shot Effect |
| 360 | Decoy Shot Effect |
| 361 | Unlimited Shot Effect |
| 384 | Meikyo Shisui Effect |
| 385 | Warding Circle Effect |
| 386 | Yaegasumi Effect |
| 387 | Hasso Effect |
| 388 | Meditate Effect |
| 389 | Seigan Effect |
| 390 | Konzen-ittai Effect |
| 391 | Hamanoha Duration |
| 392 | Hagakure Effect |
| 393 | Zanshin Effect |
| 416 | Mijin Gakure Effect |
| 417 | Yonin Effect |
| 418 | Mikage Effect |
| 419 | Innin Effect |
| 420 | Ninjutsu Accuracy Bonus |
| 421 | Ninjutsu Cast Time |
| 422 | Futae Effect |
| 423 | Elemental Ninjutsu Effect |
| 424 | Issekigan Effect |
| 425 | Tactical Parry Effect |
| 448 | Spirit Surge Effect |
| 449 | Ancient Circle Effect |
| 450 | Fly High Effect |
| 451 | Jump Effect |
| 452 | Spirit Link Effect |
| 453 | Wyvern Max HP Bonus |
| 454 | Dragon Breaker Duration |
| 455 | Wyvern Breath Effect |
| 456 | High Jump Effect |
| 457 | Wyvern Attr. Increase Effect |
| 480 | Astral Flow Effect |
| 481 | Avatar/Spirit Accuracy Bonus |
| 482 | Astral Conduit Effect |
| 483 | Avatar/Spirit Mag. Acc. Bonus |
| 484 | Elemental Siphon Effect |
| 485 | Avatar/Spirit Physical Attack |
| 486 | Mana Cede Effect |
| 487 | Avatar's Favor Effect |
| 488 | Avatar/Spirit Mag. Damage |
| 489 | Blood Pact Damage |
| 512 | Azure Lore Effect |
| 513 | Blue Magic Point Bonus |
| 514 | Unbridled Wisdom Effect |
| 515 | Burst Affinity Bonus |
| 516 | Chain Affinity Effect |
| 517 | Phys. Blue Magic Effect Acc. |
| 518 | Unbridled Learning Effect |
| 519 | Unbridled Learning Effect II |
| 520 | Efflux Effect |
| 521 | Magic Accuracy Bonus |
| 544 | Wild Card Effect |
| 545 | Phantom Roll Duration |
| 546 | Cut Card Effect |
| 547 | Bust Evasion |
| 548 | Quick Draw Effect |
| 549 | Ammo Consumption |
| 550 | Random Deal Effect |
| 551 | Ranged Accuracy Bonus |
| 552 | Triple Shot Effect |
| 553 | Optimal Range Effect |
| 576 | Overdrive Effect |
| 577 | Automaton HP and MP Bonus |
| 578 | Heady Artifice Effect |
| 579 | Activate Effect |
| 580 | Repair Effect |
| 581 | Deus Ex Automata Recast |
| 582 | Tactical Switch |
| 583 | Cooldown Effect |
| 584 | Deactivate Effect |
| 585 | Martial Arts Effect |
| 608 | Trance Effect |
| 609 | Step Duration |
| 610 | Grand Pas Effect |
| 611 | Samba Duration |
| 612 | Waltz Potency |
| 613 | Flourish I Effect |
| 614 | Jig Duration |
| 615 | Flourish II Effect |
| 616 | Flourish III Effect |
| 617 | Contradance Effect |
| 640 | Tabula Rasa Effect |
| 641 | Light Arts Effect |
| 642 | Caper Emissarius Effect |
| 643 | Dark Arts Effect |
| 644 | Stratagem Effect |
| 645 | Stratagem Effect II |
| 646 | Stratagem Effect III |
| 647 | Stratagem Effect IV |
| 648 | Modus Veritas Effect |
| 649 | Sublimation Effect |
| 672 | Bolster Effect |
| 673 | Life Cycle Effect |
| 674 | Widened Compass Effect |
| 675 | Blaze of Glory Effect |
| 676 | Magic Atk. Bonus |
| 677 | Magic Accuracy Bonus |
| 678 | Dematerialize Duration |
| 679 | Theurgic Focus Effect |
| 680 | Concentric Pulse Effect |
| 681 | Indicolure Spell Effect Dur. |
| 704 | Elemental Sforzo Effect |
| 705 | Rune Enchantment Effect |
| 706 | Odyllic Subterfuge Effect |
| 707 | Vallation Duration |
| 708 | Swordplay Effect |
| 709 | Swipe Effect |
| 710 | Embolden Effect |
| 711 | Vivacious Pulse |
| 712 | One for All Effect Duration |
| 713 | Gambit Effect Duration |

</details>

## What the client does with it

The menu checks the selected upgrade’s rank limit and next cost against that job’s unspent points, then asks for confirmation. It sends only the upgrade ID and waits for the server’s new rank and point balance. No amount or requested final rank is sent.
