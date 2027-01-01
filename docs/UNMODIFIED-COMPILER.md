# With and without our compiler changes

Relic's Intel compiler is missing, so we use a later version that we changed to behave like it. This page shows what those changes actually do, by building the same source twice: once with Intel's compiler exactly as Intel shipped it, and once with our modified copy.

> **Please note:** Relic's original Intel compiler is still missing. Neither of the two compilers on this page is the one Relic used. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

## At a glance

Both builds use the same source, patches, settings and libraries. Only Intel's compiler differs.

| | Unmodified (Intel 4.0, build 99100) | Modified (our stand-in) |
| --- | ---: | ---: |
| **Retail 1.05:** functions that match | 13,846 of 14,041 (98.6%) | **13,976 of 14,041 (99.5%)** |
| Functions still open | 195 | **65** |
| Code compiled from Relic's source that matches, in bytes | 90.3% | **97.0%** |
| Code in the open functions | 254,336 bytes | **78,576 bytes** |
| Size of the code compared with retail | 2,736 bytes too long | 32 bytes too short |
| Size of `Homeworld.exe` | 3,072 bytes too long | identical |
| **RDN debug build:** bytes of the program that differ | 672 | **4** |

The OEM version *Raider Retreat* gives nearly the same picture: 199 open functions with the unmodified compiler, 66 with ours ([RAIDER-RETREAT.md](RAIDER-RETREAT.md#how-close-our-build-is)).

## What this shows

- **Most of the result doesn't depend on our changes.** With Intel's own, untouched compiler, 98.6% of the functions already match retail 1.05. That's strong evidence that Relic's source and our eight patches are right. *(Like the 99.5%, this figure includes ready-made libraries, which match by themselves. Measured in bytes of Relic's own code, the difference between the two compilers is larger: 90.3% against 97.0%.)*
- **The changes account for the last step**, from 195 open functions to 65.
- **They don't explain everything.** 62 functions are open with both compilers.

## Which functions change

| | Functions |
| --- | ---: |
| Open with the unmodified compiler | 195 |
| Match only with our changes | 133 |
| Matched before, but don't with our changes | 3 |
| **Open with the modified compiler** | **65** |

By area:

| Area | Open, unmodified | Fixed by our changes | Broken by our changes | Open, modified |
| --- | ---: | ---: | ---: | ---: |
| Game | 139 | 89 | 3 | 53 |
| Win32 | 34 | 26 | 0 | 8 |
| JPG | 14 | 11 | 0 | 3 |
| Ships | 8 | 7 | 0 | 1 |

The mission scripts match completely in both builds, because Visual C++ compiles them and not Intel's compiler.

### The three functions our changes break

`cloudCreateSystem` (`Game/clouds.c`), `R2atdockpathstart` (`Game/dock.c`), `nebSetFog` (`Game/nebulae.c`) match with the unmodified compiler, but not with ours. All three seem to depend on how the compiler's memory happens to be arranged ([why](COMPILER-INTERNALS.md#1-operands-are-sorted-by-memory-address)), and our changes shift that arrangement. We count them as open.

## Could the changes simply be tailored to fit?

That's a fair question, because most of them were found by comparing our output with retail 1.05. So a better result there proves little by itself. What speaks for them:

- **They're general rules.** None of them names a function or a file, and each was tested on all 242 Intel-built files.
- **They also work where they weren't made.** Two of Relic's graphics drivers were built with the real Beta-2. When we first tried the changes on them, the share of identical functions rose from 61% to 85%.
- **They fit the RDN debug build**, which names Beta-2 as its compiler: 672 different bytes became 4. This build isn't a fully independent check, though, because the first change was found on it.

What speaks against relying on them too much: a few rest on a single function, one uses fitted numbers, and several probably reach the right result in a different way than Beta-2 did. [DECISIONS.md](DECISIONS.md#3-the-13-compiler-changes) says which.

## The functions that match only with our changes

Sorted by file. 4 of the 133 are jump labels inside the assembly code of `chkcpubit`, which the comparison counts separately; they aren't listed.

| File | Functions |
| --- | --- |
| `Game/AIDefenseMan.c` | `aidCleanupUnusedTeams`, `aidTeamDied` |
| `Game/AIEvents.c` | `aieCheckFuelHigh`, `aieCheckFuelLow` |
| `Game/AIFleetMan.c` | `aifFindAllies` |
| `Game/AIHandler.c` | `aihSwarmerEmptyFuelHandler` |
| `Game/AIMoves.c` | `aimProcessLaunch` |
| `Game/AIShip.c` | `aishipFlyMineToTarget` |
| `Game/AItrack.c` | `aitrackHeadingWithBankPitchFunc` |
| `Game/AIUtilities.c` | `aiuFillInArrays` |
| `Game/battle.c` | `battlePingEvaluate` |
| `Game/bigfile.c` | `bigAddFile`, `bigFastCreate`, `bigFilenameDecrypt`, `bigFilenameEncrypt`, `bigView` |
| `Game/btg.c` | `btgRender` |
| `Game/CameraCommand.c` | `ccFocusGeneral`, `CloseOnAngle`, `NewSetFocusPoint` |
| `Game/clipper.c` | `clipProjectPoints` |
| `Game/clouds.c` | `cloudNewLightning`, `ellipsoid_octant`, `ellipsoid_seq` |
| `Game/collision.c` | `collCheckBigShipSmallShipColl`, `collCheckShipDerelictColl`, `collCheckShipResourceColl`, `collCheckShipShipColl` |
| `Game/colpick.c` | `cpValueTextureGradientCreate` |
| `Game/CommandLayer.c` | `AttackCleanup`, `clChecksum`, `processMpHyperspaceingToDo`, `protectShipsAvg` |
| `Game/consMgr.c` | `cmBuildHotKey`, `cmLoadTextures`, `cmPauseJobs` |
| `Game/crates.c` | `cratesRewardPlayer` |
| `Game/dock.c` | `LaunchShipFromCarrierMother` |
| `Game/eval.c` | `evalNum2Str`, `factor`, `logical_expression` |
| `Game/formation.c` | `FormationCalculateOffsets`, `FormationCalculateSpecialOffsets`, `processMilitaryParadeToDo` |
| `Game/gun.c` | `missileShoot` |
| `Game/HorseRace.c` | `horseGetNumBars` |
| `Game/launchMgr.c` | `lmCorvetteUsedDraw`, `lmFighterUsedDraw`, `lmLoadTextures` |
| `Game/levelload.c` | `GetResourceDistribution` |
| `Game/memory.c` | `memPoolReset` |
| `Game/mesh.c` | `meshLoad` |
| `Game/mex.c` | `mexGetDockStaticInfo`, `mexGetSalvageStaticInfo` |
| `Game/MultiplayerGame.c` | `mgCommandEntered`, `mgCommandExecute`, `mgCompleteRoomPlayerName` |
| `Game/nebulae.c` | `nebDrawTendril`, `nebTendrilBounds` |
| `Game/nis.c` | `nisFocusPointCompute`, `nisTextCardListDraw` |
| `Game/ping.c` | `pingAttackPingsCreate` |
| `Game/PlugScreen.c` | `psRenderTaskFunction`, `RemoveCommasButNotQuestionMarksFromString` |
| `Game/researchapi.c` | `rmSetShipDependCB`, `rmSetTechDependCB` |
| `Game/researchgui.c` | `getWord`, `rmGUIStartup`, `rmTechListWindow` |
| `Game/sensors.c` | `smBlobsDraw`, `smHorizonLineDraw`, `smSensorsBegin`, `smWorldPlaneDraw` |
| `Game/shader.c` | `shInvertMatrix`, `shTransformNormal` |
| `Game/shipview.c` | `svShipCoverage`, `svShipViewRender` |
| `Game/soundevent.c` | `getPanAngle`, `soundEventUpdate` |
| `Game/soundeventplay.c` | `soundEventPlay` |
| `Game/tactical.c` | `toAllShipsDraw` |
| `Game/transformer.c` | `chkcpubit` |
| `Game/Tutor.c` | `GetNextCommaDelimitedToken`, `tutGetNextTextLine` |
| `Game/universe.c` | `writeGameStatsToFile` |
| `JPG/JCCOLOR.c` | `grayscale_convert`, `rgb_gray_convert`, `rgb_ycc_convert` |
| `JPG/JCHUFF.c` | `jpeg_gen_optimal_table`, `start_pass_huff` |
| `JPG/JCMAINCT.c` | `process_data_simple_main` |
| `JPG/JDHUFF.c` | `decode_mcu` |
| `JPG/JDMARKER.c` | `get_app0`, `get_dht` |
| `JPG/JDMASTER.c` | `prepare_range_limit_table` |
| `JPG/JDSAMPLE.c` | `int_upsample` |
| `Ships/DefenseFighter.c` | `DefenseFighterHouseKeep` |
| `Ships/GenericInterceptor.c` | `GenericInterceptorAttack` |
| `Ships/GravWellGenerator.c` | `GravWellGeneratorHouseKeep` |
| `Ships/ResearchShip.c` | `addMonkeyResearchShipChangePosition`, `ResearchShipHouseKeep` |
| `Ships/SalCapCorvette.c` | `getDockIndex`, `salCapFlyToDockingPoint1` |
| `Win32/debugwnd.c` | `dbwPrint` |
| `Win32/font.c` | `glfontCopyChar` |
| `Win32/glcompat.c` | `glcLoadTextures`, `glcRectangleShaded` |
| `Win32/mainrgn.c` | `mrDeleteAllAtomsWithin`, `toDrawRadialIndicator2` |
| `Win32/mixfft.c` | `twiddleTransf` |
| `Win32/prim2d.c` | `primCircleSegment`, `primCircleSolid2`, `primGLCircleOutline2`, `primOvalArcOutline2` |
| `Win32/prim3d.c` | `primCircleSolid3Fade`, `primEllipseOutlineZ` |
| `Win32/smixer.c` | `isoundmixerthreadDSOUND` |
| `Win32/soundlow.c` | `soundbankadd` |
| `Win32/sstream.c` | `isoundstreamupdate` |
| `Win32/Subtitle.c` | `subStringsChop`, `subTitlesDraw` |
| `Win32/texreg.c` | `trColorTable`, `trMakeCurrent` |
| `Win32/trails.c` | `trailDraw`, `trailLinePyramid`, `trailStraighten` |
| `Win32/utility.c` | `gameStart`, `utyGameSystemsInit`, `utyTasksDispatch` |

The functions that are still open are listed in [DECISIONS-LIST.md](DECISIONS-LIST.md#functions-that-dont-match-yet).

## How it was counted

Both builds were compared with retail 1.05 by the same program, which checks the code first and then every address and number ([definition](METHODOLOGY.md#what-matching-means)).

Counted more strictly, the gap is wider: 221 functions against 67. This also counts functions that use the right number, but from a different place in the table of constants. The unmodified compiler stores that table in a different order than Beta-2 did, so this affects many more functions there.
