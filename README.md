# Monster's True Health - MHP3rd (PPSSPP)

A CWCheat mod for Monster Hunter Portable 3rd (PSP `ULJM05800` and HD Ver. `NPJB40001`) that shows each monster's health: a bar, the numbers, and the monster's name. Large Monsters also get a fixed boss bar at the top of the screen, plus a stamina display.

Made by blue with the help of Muse Spark (AI). Built from scratch for PPSSPP. Tested on a Helio G85 phone.

## What's new in v1.1.0

- Stamina display for Large Monsters (see below).
- Boss Bar for Large Monsters at the top of the screen.
- Many small fixes since v1.0.0, including the boss bar staying correct across repeat quests.

## What it does

- Health bar above every monster in your area (up to 8 at once), green → yellow → red by remaining HP.
- Numbers below the bar (current / max).
- Monster name above the bar.
- Boss Bar: Large Monsters (40 species, including Great Jaggi) show as a fixed bar at the top-center of the screen (name + numbers + fill, up to 3 stacked). While the Boss Bar is on, the floating bar for those Large Monsters is hidden. On by default.
- Each part can be turned on/off in the cheat menu: `Monster's True Health Numbers/Bar/Name/Boss Bar ON/OFF`. Changes take effect immediately, no restart needed.

## Stamina

Large Monsters also show their stamina: a thin strip and numbers next to the health display.

- A monster starts each quest with 400–800 stamina, rolled at random, out of a maximum of 1000. The numbers show current stamina out of the value it started the quest with.
- Stamina drops as the monster attacks and moves. It refills when the monster flees to another area or faints, and it is full again at the start of a new quest.
- Watching the stamina strip is a good way to tell when a monster is getting tired.

## In game

In play, every monster in your area carries a small floating bar with its name and HP numbers. Large Monsters get the fixed boss bar at the top of the screen instead: the bar fills smoothly when you first spot the monster (about 1.8 seconds), then follows its HP. The boss bar only appears once the monster is actually on your screen, so an unseen monster does not give itself away. The bars use the same colors as the floating bars: green while healthy, yellow as it wears down, red when it is close to death.

## Install

1. Download the `.ini` for your version (PSP or HD Ver.).
2. Copy it into PPSSPP's Cheats folder, replacing the old file if there is one. Keep the exact filename (`ULJM05800.ini` or `NPJB40001.ini`) - do not rename it.
3. Enable "Monster's True Health" in PPSSPP's cheat menu.
4. Start the game fresh. Do not load an old savestate.

Please do not toggle cheats in the middle of a quest. Toggle them at the title screen or after saving.

## Notes

- PSP: tested on PPSSPP PSP-2000/3000 (64MB). PSP-1000 (32MB) worked in a light mission; 64MB is recommended for heavier missions.
- PSP only: do not use together with LunaMoo's HP Display - their code space overlaps on PSP. On HD Ver. they can coexist.
- This is a CWCheat file for PPSSPP. It is not an mhp3reload mod.

## Credits

Made by blue with the help of Muse Spark (AI).

## Source & license

Source code is included with each release. Licensed under the GNU General Public License v3.0 (see `LICENSE`).
