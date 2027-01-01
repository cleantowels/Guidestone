# Raider Retreat, the OEM version 1.051

*Homeworld: Raider Retreat* is a shortened version of Homeworld from June 2000. The game calls it the OEM version, so it was probably made to be bundled with other products. Its campaign has five missions, and the last one, "Turanic Raider Planetoid", isn't part of the normal game. The Homeworld Raider Retreat Mission is an official release by Relic. It is actually a mission set after mission 4 which did not make it into the final cut of Homeworld, however, it was fully completed and later released by Relic due to popular demand.

Relic's 2003 source contains a setting for exactly this version. So we tried to build it, and it worked almost at once.

> **Please note:** Relic's original Intel compiler is still missing, so this build uses a modified stand-in as well. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

## How close our build is

| | Intel's compiler, unmodified | Our modified version |
| --- | ---: | ---: |
| Functions that match | 13,829 of 14,028 (98.6%) | **13,962 of 14,028 (99.5%)** |
| Functions still open | 199 | **66** |
| File size compared with the original | 2,560 bytes too large | **identical** |

- **Source:** Relic's 2003 release with the makefile's own setting for the OEM version, plus two of our [patches for 1.05](DECISIONS.md#2-source-patches-for-retail-105) (3 and 8). Without any patch, 73 functions are open.
- **The open functions** are mostly the same as in retail 1.05: 62 are open in both. Four are open only here (`cloudNewLightning`, `cloudSetFog`, `mgCommandExecute`, `spScenarioBitmap`), and three match here but not in 1.05 (`hrInitBackground`, `nebSetFog`, `rmDrawTechListItem`).
- **Checked twice:** two separately written programs find the same 66. The variables in `ClientCDKey.cpp` are in a different order here than in 1.05. That order depends on the time of compiling, so the file is compiled again until Relic's order appears ([why](DECISIONS.md#files-compiled-until-the-order-is-right)).

**It runs.** On January 1, 2027, the rebuilt version was tested next to the original, under Wine:

- [x] Intro videos and main menu
- [x] Mission 5, "Turanic Raider Planetoid", played to the end, which also ends the campaign
- [x] Saving and loading
- [x] The advertising screens for the full game when quitting
- [ ] Missions 1 to 4, the training and skirmish games

Mission 5 was started directly. Relic's code has a shortcut for that, which is also in retail 1.05: if the game folder has a text file called `Warp.script`, a new single player game starts at the mission named there, with the fleet listed in it.

```
WarpTo 5
WarpStartRU 4000
WarpFleet HeavyInterceptor 10
WarpFleet StandardFrigate 4
```

## What it is

| | |
| --- | --- |
| Calls itself | `OEMV1`, version `051`. The readme says "Homeworld OEM, Version 1.51" |
| `Homeworld.exe` | 4,180,992 bytes, linked 2000-06-07 18:31 UTC |
| SHA-256 | `b7cefa3b66301bec62504902fa0d63aff57b1245d6db442500f396cf990a0187` |

Our copy was repackaged by a third party in the 2000s. The program itself looks untouched, since our own build matches it so closely. A copy from an original disc would settle it ([WANTED.md](../WANTED.md)).

## How it differs from retail 1.05

**In the program**, according to the settings in Relic's source:

- The campaign ends after mission 5, which is a different one from the normal game.
- Internet games over WON.net are switched off.
- It has its own list of music.
- Advertising screens for the full game appear when you quit.

**In the game data:**

- The main data file is **identical to the one on the retail CD**, including all missions of the full campaign.
- `Update.big` has 69 files. 37 of them are the same as in the 1.05 patch. The others change several frigates and the Cloaked Fighter, the research tree, the tactics, mission 5 and the advertising screens.

**According to Relic's own list** in the 2003 release (`OEMVersion.txt`): swarms are weaker, kamikaze attacks do less damage, Support Frigates can't repair themselves and are less effective, and Cloaked Fighters, Drone Frigates and Standard Frigates are stronger.

## What it tells us about retail 1.05

Our patches for 1.05 undo changes that Relic made later. The OEM version came out only ten weeks after 1.05, so it shows when those changes happened:

| Patch | In the OEM version | Conclusion |
| --- | --- | --- |
| 2, 4, 5, 6, 7 | the newer state, as in the 2003 source | these are real changes by Relic, made between March and June 2000 |
| 3 (limit on build jobs) | the older state, as in 1.05 | a real change, made after June 2000 |
| 8 (`scriptSetBitUword`) | the older state, as in 1.05 | **still open**: it could be a later change or a compiler difference |
| 1 (version text) | has its own text | no statement possible |
