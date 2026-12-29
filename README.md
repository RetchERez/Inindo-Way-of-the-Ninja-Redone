# Inindo: Way of the Ninja Redone

**Version 1.0** · SNES · By RetchERezzed

A quality-of-life and balance mod for Inindo: Way of the Ninja (USA) that cuts the grind and makes the endgame fair, while keeping the original story, maps, music, recruitment and saves

<p align="center"><img src="images/00_title.png" width="384"> <img src="images/08_stats_screen.png" width="384"></p>

## Download

Get the patch from the [latest release](../../releases/latest); the ZIP contains the BPS patch and README.txt

## Features

- **One-hit protection**; a party member at full Health survives any single enemy attack, critical hit or spell with 1 HP
- **Less grinding**; lower EXP requirements through Level 39
- **Better start**; Gold 50 > 75, Health 25 > 30, Energy 10 > 12
- **Run shortcut**; B + Direction as an extra running option
- **Snappier menus**; faster field menus and inventory lists
- **Faster battles**; shorter battle, EXP and level-up message delays
- **Fairer bosses**; lower HP or stats for 12 late-game boss records
- **Cheaper essentials**; seven recovery and equipment items cost less
- **FastROM** enabled

<p align="center"><img src="images/07_start_menu.png" width="384"> <img src="images/04_battle_menu.png" width="384"></p>

## All changes

<details><summary>One-hit protection</summary>

- Applies when a party member is at full Health
- A single enemy attack, critical hit or spell leaves them at 1 HP instead of knocking them out
- A wounded party member can still be knocked out
- A second hit in the same round can still knock them out
- Enemy Health, healing, spells and critical hit chances work as before
</details>

<details><summary>Boss stat changes</summary>

```
Enemy                                 HP              Energy       Power       Defense     Speed
Ashura                                2,000 > 1,700   0            220 > 175   170         100
Nicolai                               500             112          200 > 175   160         90
Balioc                                1,400 > 1,280   220          120         180         100
Abadon                                600 > 430       400 > 120    230 > 145   235 > 200   220 > 175
Oda Nobunaga (final, sorcerer route)  700 > 560       80           240 > 150   242 > 205   230 > 160
Mori Ranmaru                          600 > 264       400 > 74     235 > 89    230 > 200   220 > 107
Oda Nobunaga (final, normal route)    800 > 344       0            240 > 92    240 > 205   235 > 98
Mugenbo                               550 > 510       300          190 > 175   180         90
Kidomaru                              650 > 600       300          170         170         80
Kasumimaru                            450 > 425       200          170         150         75
Top Bodyguard                         800 > 680       400          210 > 170   220         210 > 175
Oda Nobunaga (Mt. Hiei)               2,000 > 1,650   0            205 > 175   190         100
```
Values show original > Redone; boss AI and spells are unchanged
</details>

<details><summary>EXP table: ninja (main character)</summary>

```
Level      Original    Redone
 1 to 2           18        17
 2 to 3           39        37
 3 to 4           54        51
 4 to 5           75        71
 5 to 6          108       103
 6 to 7          144       137
 7 to 8          180       166
 8 to 9          210       193
 9 to 10         270       248
10 to 11         327       301
11 to 12         405       373
12 to 13         495       455
13 to 14         606       558
14 to 15         741       682
15 to 16         903       813
16 to 17       1,098       988
17 to 18       1,365     1,229
18 to 19       1,644     1,480
19 to 20       2,046     1,841
20 to 21       2,454     2,209
21 to 22       3,072     2,765
22 to 23       3,681     3,313
23 to 24       4,146     3,731
24 to 25       4,614     4,153
25 to 26       5,184     4,666
26 to 27       5,760     5,184
27 to 28       6,480     5,832
28 to 29       7,200     6,480
29 to 30       8,040     7,236
30 to 31       9,000     8,550
31 to 32      10,050     9,548
32 to 33      11,250    10,688
33 to 34      12,654    12,021
34 to 35      14,064    13,361
35 to 36      15,819    15,028
36 to 37      17,559    16,681
37 to 38      19,773    18,784
38 to 39      21,963    20,865
39 to 40      23,340    22,173
40 to 41      24,717    24,717   (same)
41 to 42      26,259    26,259   (same)
42 to 43      27,792    27,792   (same)
43 to 44      29,541    29,541   (same)
44 to 45      31,305    31,305   (same)
45 to 46      33,231    33,231   (same)
46 to 47      35,187    35,187   (same)
47 to 48      37,383    37,383   (same)
48 to 49      39,582    39,582   (same)
49 to 50      42,291    42,291   (same)
```
</details>

<details><summary>EXP table: second class (some companions)</summary>

```
Level      Original    Redone
 1 to 2           15        15   (same)
 2 to 3           33        33   (same)
 3 to 4           45        45   (same)
 4 to 5           60        60   (same)
 5 to 6           84        84   (same)
 6 to 7          102       102   (same)
 7 to 8          144       137
 8 to 9          177       168
 9 to 10         219       208
10 to 11         276       262
11 to 12         324       308
12 to 13         402       382
13 to 14         501       476
14 to 15         609       579
15 to 16         732       673
16 to 17         867       798
17 to 18         996       916
18 to 19       1,326     1,220
19 to 20       1,749     1,609
20 to 21       2,214     2,037
21 to 22       2,934     2,699
22 to 23       3,615     3,326
23 to 24       4,389     4,038
24 to 25       4,761     4,380
25 to 26       5,373     4,943
26 to 27       5,895     5,423
27 to 28       6,360     5,851
28 to 29       7,296     6,712
29 to 30       8,130     7,480
30 to 31       9,621     9,140
31 to 32      10,320     9,804
32 to 33      11,532    10,955
33 to 34      13,233    12,571
34 to 35      13,896    13,201
35 to 36      15,744    14,957
36 to 37      17,592    16,712
37 to 38      19,752    18,764
38 to 39      21,927    20,831
39 to 40      23,616    22,435
40 to 41      24,564    24,564   (same)
41 to 42      26,376    26,376   (same)
42 to 43      27,729    27,729   (same)
43 to 44      29,289    29,289   (same)
44 to 45      31,272    31,272   (same)
45 to 46      33,156    33,156   (same)
46 to 47      35,139    35,139   (same)
47 to 48      37,395    37,395   (same)
48 to 49      39,516    39,516   (same)
49 to 50      42,306    42,306   (same)
```
</details>

<details><summary>Item prices</summary>

```
Item           Original   Redone
Ninja Cure          800      680
Restorer          2,000    1,700
Health Kit        5,000    4,400
Magic Armor      25,000   22,500
Superblade       30,000   27,000
Kirin Bone       14,000   12,800
Power Rod         9,200    8,500
```
</details>

<details><summary>Other changes</summary>

- Starting Gold 50 > 75, Health 25 > 30, Energy 10 > 12
- B + Direction runs at double walking speed; R + Direction keeps the original faster run and B still cancels menus
- Faster cursor movement in selected field menus and inventory lists
- Shorter waits on selected battle, EXP and level-up messages
- FastROM mode enabled
</details>

## Screenshots

<p align="center">
<img src="images/10_elder_warning.png" width="256"> <img src="images/11_soldiers.png" width="256"> <img src="images/12_ambush_battle.png" width="256">
<img src="images/13_battle_hit.png" width="256"> <img src="images/06_iga_village.png" width="256"> <img src="images/14_level99_stats.png" width="256">
<img src="images/20_world_map.png" width="256"> <img src="images/21_mountain_pass.png" width="256"> <img src="images/22_river_valley.png" width="256">
<img src="images/23_dungeon.png" width="256"> <img src="images/24_cave_battle.png" width="256"> <img src="images/26_duel_mochizuki.png" width="256">
<img src="images/25_riverside_gate.png" width="256"> <img src="images/27_ise_castle_town.png" width="256"> <img src="images/28_ise_inn_save.png" width="256"> <img src="images/29_shop_prices.png" width="256">
</p>

## Good to know

- **Level cap**: the game goes to Level 99, not 50; every level past 50 costs 45,000 EXP
- **Saves**: native saves keep the original two-slot format

## Installation

1. Use your own original, unmodified USA ROM without a copier header
2. Apply `Inindo_Way_of_the_Ninja_Redone_v1.0.bps` with a BPS patcher such as Floating IPS or Rom Patcher JS
3. Save the result under a new name and play it in your SNES emulator

| | CRC32 |
|---|---|
| Original ROM (USA, headerless, 1,048,576 bytes) | `543F3327` |
| Patched ROM | `7EC4F912` |

No game ROM, save file or emulator is included in this repository

<p align="center"><img src="images/01_intro.png" width="384"> <img src="images/06_iga_village.png" width="384"></p>

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
