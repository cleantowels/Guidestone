# Byte breakdown

Where the bytes of the two rebuilt executables come from, and how much of them matches the original. "Matches" means identical byte for byte, with addresses checked separately ([definition](METHODOLOGY.md#what-matching-means)). Everything on this page was built with a modified stand-in for the compiler Relic used ([COMPILERS.md](COMPILERS.md#intel-cc-40-beta-2-the-missing-one)).

> **Please note:** Relic's original Intel compiler is still missing, so these figures were measured with a modified stand-in. The figures themselves are certain, but with the real compiler, they could be different. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

**The 99.5% in the README counts every function in the executable, including ready-made libraries, which match by themselves.** Counting only what is compiled from Relic's source, 10,980 of 11,045 functions match (99.4%). In bytes it's 97.0%, because the functions still open are larger than average.

For the same figures with Intel's unmodified compiler, see [UNMODIFIED-COMPILER.md](UNMODIFIED-COMPILER.md).

## Retail 1.05

### Where the code comes from

| Code from | Functions | Bytes | Share of the code |
| --- | ---: | ---: | ---: |
| **Compiled from Relic's source** *(with 8 patches)* | 11,045 | 2,638,080 | 83.54% |
| WON Titan libraries, ready-made by Relic | 1,852 | 284,384 | 9.01% |
| Four audio files, ready-made by Relic | 43 | 11,152 | 0.35% |
| Microsoft's C and C++ runtime | 1,078 | 223,970 | 7.09% |
| Links to Windows, DirectX and Bink | 40 | 272 | 0.01% |
| **Total** | 14,058 | 3,157,858 | 100.00% |

Two separately written programs compared this build with retail. They count library functions slightly differently (14,041 and 14,058 in total), but find the same 65 functions that don't match.

### The rest of the file

| Part | Against retail 1.05 |
| --- | --- |
| File size | identical, 4,183,040 bytes |
| Code (`.text`) | 65 functions differ; 32 bytes shorter in total |
| Read-only data (`.rdata`) and data (`.data`) | identical, once shifted addresses are allowed for |
| Intel's constants (`.data1`) | every value is right; 68 bytes are in a different order |
| Resources (`.rsrc`) | identical |
| Imported functions | identical, in the same order |
| Header | differs in the link time, the entry point and the code size |

Since the code is 32 bytes shorter, much of it sits at a slightly different address. A plain byte-by-byte comparison of the two files would therefore show far more differences than there are. All figures here are taken with addresses lined up first, and the addresses are then checked separately.

Counted strictly, 67 functions aren't identical: two more (`mrRegionDraw` and `alodAdjustScaleFactor`) use the right numbers, but from a different place in the table of constants.

### Progress by area and file

A file counts as matching only when every one of its functions does. Of the 281 compiled files, 8 contain no functions in this build, so 273 are listed.

![Matching code by area](../progress/areas.svg)

| Area                  | What it is                                                | Matching files | Matching functions | Matching code |
| --------------------- | --------------------------------------------------------- | -------------: | -----------------: | ------------: |
| [Game](#game)         | The game itself: orders, AI, weapons, fleet, interface    |        112/135 |        5,522/5,575 |        95.16% |
| [Ships](#ships)       | Each ship type's own behavior                             |          39/40 |            341/342 |        99.13% |
| [Win32](#win32)       | Windows side: start-up, graphics, sound, input, front end |          32/39 |        1,679/1,687 |        98.75% |
| [JPG](#jpg)           | The Independent JPEG Group's library                      |          38/41 |            244/247 |        97.21% |
| [Missions](#missions) | Mission scripts, translated to C by `kas2c`               |          18/18 |        3,194/3,194 |       100.00% |
| **All source**        |                                                           |    **239/273** |  **10,980/11,045** |    **97.02%** |

### Game

112 of 135 files matching; 5,522 of 5,575 functions; 1,381,608 of 1,451,904 code bytes (95.16%).

| File | Matching functions | Matching code |
| --- | ---: | ---: |
| `Game/AIFleetMan.c` | 21/22 | 97.47% |
| `Game/AIShip.c` | 25/26 | 50.27% |
| `Game/AIUtilities.c` | 114/115 | 99.00% |
| `Game/battle.c` | 25/28 | 88.96% |
| `Game/CameraCommand.c` | 40/42 | 92.37% |
| `Game/clouds.c` | 45/46 | 97.85% |
| `Game/colpick.c` | 46/47 | 95.01% |
| `Game/consMgr.c` | 82/86 | 86.85% |
| `Game/crates.c` | 14/15 | 69.19% |
| `Game/dock.c` | 107/113 | 83.40% |
| `Game/gun.c` | 18/19 | 79.37% |
| `Game/HorseRace.c` | 30/31 | 81.73% |
| `Game/hs.c` | 30/31 | 88.10% |
| `Game/levelload.c` | 43/49 | 65.10% |
| `Game/mesh.c` | 46/49 | 82.89% |
| `Game/nebulae.c` | 72/73 | 96.43% |
| `Game/nis.c` | 151/155 | 76.82% |
| `Game/researchgui.c` | 46/47 | 93.56% |
| `Game/select.c` | 29/36 | 63.36% |
| `Game/shader.c` | 24/26 | 75.00% |
| `Game/statscript.c` | 55/58 | 97.75% |
| `Game/teams.c` | 7/8 | 84.39% |
| `Game/Tutor.c` | 78/79 | 69.03% |

<details>
<summary>112 files that match completely</summary>

`AIAttackMan.c`, `AIDefenseMan.c`, `AIEvents.c`, `AIHandler.c`, `AIMoves.c`, `AIOrders.c`, `AIPlayer.c`, `AIResourceMan.c`, `AITeam.c`, `AItrack.c`, `AIVar.c`, `Alliance.c`, `animatic.c`, `attack.c`, `autodownloadmap.c`, `autolod.c`, `b-spline.c`, `bigfile.c`, `BitIO.c`, `blobs.c`, `bmp.c`, `bounties.c`, `btg.c`, `camera.c`, `Captaincy.c`, `ChannelFSM.c`, `chatting.c`, `clamp.c`, `clipper.c`, `collision.c`, `CommandLayer.c`, `CommandNetwork.c`, `CommandWrap.c`, `crc32.c`, `damage.c`, `Debug.c`, `demo.c`, `etg.c`, `eval.c`, `fastmath.c`, `FeFlow.c`, `FeReg.c`, `file.c`, `flightman.c`, `fontreg.c`, `formation.c`, `GameChat.c`, `gamepick.c`, `Globals.c`, `hash.c`, `InfoOverlay.c`, `KAS.c`, `KASFunc.c`, `key.c`, `KeyBindings.c`, `knitransform.cpp`, `LagPrint.c`, `launchMgr.c`, `linkedlist.c`, `LOD.c`, `LZSS.C`, `madLinkIn.c`, `matrix.c`, `memory.c`, `meshanim.c`, `mex.c`, `MultiplayerGame.c`, `MultiplayerLANGame.c`, `navlights.c`, `netcheck.c`, `Objectives.c`, `objtypes.c`, `options.c`, `particle.c`, `physics.c`, `pieplate.c`, `ping.c`, `PlugScreen.c`, `randy.c`, `region.c`, `rescollect.c`, `researchapi.c`, `SaveGame.c`, `scenpick.c`, `scroller.c`, `sensors.c`, `shipselect.c`, `shipview.c`, `singleplayer.c`, `soundevent.c`, `soundeventplay.c`, `SoundEventStop.c`, `speechevent.c`, `star3d.c`, `stats.c`, `Strings.c`, `tactical.c`, `tactics.c`, `task.c`, `taskbar.c`, `Timer.c`, `titannet.c`, `TradeMgr.c`, `transformer.c`, `tweak.c`, `twiddle.c`, `UIcontrols.c`, `undo.c`, `universe.c`, `univupdate.c`, `vector.c`, `Volume.c`

</details>

### Ships

39 of 40 files matching; 341 of 342 functions; 90,784 of 91,584 code bytes (99.13%).

| File | Matching functions | Matching code |
| --- | ---: | ---: |
| `Ships/MinelayerCorvette.c` | 13/14 | 85.25% |

<details>
<summary>39 files that match completely</summary>

`AdvanceSupportFrigate.c`, `Carrier.c`, `CloakGenerator.c`, `DDDFrigate.c`, `DefaultShip.c`, `DefenseFighter.c`, `DFGFrigate.c`, `Drone.c`, `FloatingCity.c`, `GenericDefender.c`, `GenericInterceptor.c`, `GravWellGenerator.c`, `HeavyCorvette.c`, `HeavyCruiser.c`, `IonCannonFrigate.c`, `LightCorvette.c`, `MissileDestroyer.c`, `Mothership.c`, `MultiGunCorvette.c`, `P1IonArrayFrigate.c`, `P1MissileCorvette.c`, `P1Mothership.c`, `P1StandardCorvette.c`, `P2AdvanceSwarmer.c`, `P2FuelPod.c`, `P2Mothership.c`, `P2MultiBeamFrigate.c`, `P2Swarmer.c`, `P3StandardShip.c`, `Probe.c`, `ProximitySensor.c`, `RepairCorvette.c`, `ResearchShip.c`, `ResourceCollector.c`, `ResourceController.c`, `SalCapCorvette.c`, `SensorArray.c`, `StandardDestroyer.c`, `StandardFrigate.c`

</details>

### Win32

32 of 39 files matching; 1,679 of 1,687 functions; 424,974 of 430,368 code bytes (98.75%).

| File | Matching functions | Matching code |
| --- | ---: | ---: |
| `Win32/font.c` | 25/26 | 93.47% |
| `Win32/glcompat.c` | 55/56 | 92.81% |
| `Win32/light.c` | 13/14 | 86.93% |
| `Win32/mainrgn.c` | 79/80 | 96.79% |
| `Win32/mixfft.c` | 10/11 | 90.84% |
| `Win32/rglu.c` | 18/19 | 94.86% |
| `Win32/trails.c` | 45/47 | 95.84% |

<details>
<summary>32 files that match completely</summary>

`avi.cpp`, `bink.c`, `ClientCDKey.cpp`, `color.c`, `ddraw.cpp`, `debugwnd.c`, `dxdraw.cpp`, `glcaps.c`, `gldll.c`, `LinkEnd.c`, `LinkStart.c`, `main.c`, `Md52.cpp`, `mouse.c`, `prim2d.c`, `prim3d.c`, `Queue.c`, `render.c`, `rinit.cpp`, `screenshot.c`, `smixer.c`, `soundlow.c`, `sstglide.c`, `sstream.c`, `Subtitle.c`, `texreg.c`, `TimeoutTimer.c`, `Titan.c`, `TitanInterface.cpp`, `TitanPacketMsg.cpp`, `utility.c`, `wave.c`

</details>

### JPG

38 of 41 files matching; 244 of 247 functions; 70,352 of 72,368 code bytes (97.21%).

| File | Matching functions | Matching code |
| --- | ---: | ---: |
| `JPG/JCCOLOR.c` | 7/8 | 83.80% |
| `JPG/JCHUFF.c` | 13/14 | 94.61% |
| `JPG/JIDCTINT.c` | 0/1 | 0.00% |

<details>
<summary>38 files that match completely</summary>

`INTERFCE.c`, `JCAPIMIN.c`, `JCAPISTD.c`, `JCCOEFCT.c`, `JCDCTMGR.c`, `JCINIT.c`, `JCMAINCT.c`, `JCMARKER.c`, `JCMASTER.c`, `JCOMAPI.c`, `JCPARAM.c`, `JCPREPCT.c`, `JCSAMPLE.c`, `JCTRANS.c`, `JDAPIMIN.c`, `JDAPISTD.c`, `JDATADST.c`, `JDATASRC.c`, `JDCOEFCT.c`, `JDCOLOR.c`, `JDDCTMGR.c`, `JDHUFF.c`, `JDINPUT.c`, `JDMAINCT.c`, `JDMARKER.c`, `JDMASTER.c`, `JDPOSTCT.c`, `JDSAMPLE.c`, `JDTRANS.c`, `JERROR.c`, `JFDCTFLT.c`, `JFDCTFST.c`, `JFDCTINT.c`, `JIDCTFLT.c`, `JIDCTFST.c`, `JMEMMGR.c`, `JMEMNOBS.c`, `JUTILS.c`

</details>

### Missions

18 of 18 files matching; 3,194 of 3,194 functions; 591,856 of 591,856 code bytes (100.00%).

<details>
<summary>18 files that match completely</summary>

`Mission01.c`, `Mission02.c`, `Mission03.c`, `Mission04.c`, `Mission05.c`, `Mission05_OEM.c`, `Mission06.c`, `Mission07.c`, `Mission08.c`, `Mission09.c`, `Mission10.c`, `Mission11.c`, `Mission12.c`, `Mission13.c`, `Mission14.c`, `Mission15.c`, `Mission16.c`, `Tutorial1.c`

</details>

The same figures in machine-readable form are in [`progress/report.json`](../progress/report.json).

## Raider Retreat (OEM 1.051)

13,962 of 14,028 functions match (99.5%), and the file size is identical: 4,180,992 bytes. 62 of the 66 open functions are open in retail 1.05 as well. Details are in [RAIDER-RETREAT.md](RAIDER-RETREAT.md). We don't have figures for each file yet.

## RDN debug build

The executable from Relic's 2003 release ([DEBUG-BUILD.md](DEBUG-BUILD.md)), 11,462,804 bytes.

| Part | Bytes | Against Relic's executable |
| --- | ---: | --- |
| Program (header and all sections) | 4,814,848 | **4 bytes differ**, all in `shMultiplyHMatByHMatRot` |
| Debug information | 6,647,956 | 327 bytes differ, all of them unused filler |

Of the code, 77.1% is compiled from Relic's source, 15.9% was ready-made by Relic (the WON libraries and four audio files) and 6.9% is Microsoft's runtime.

With Intel's compiler unmodified, 672 bytes of the program differ. What this build copies from the original is listed in [DECISIONS.md](DECISIONS.md#values-copied-from-the-original).
