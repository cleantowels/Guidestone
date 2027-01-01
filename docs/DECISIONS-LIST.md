# Every function that rests on a choice

The lists behind [DECISIONS.md](DECISIONS.md), for retail 1.05. A function that isn't named here matches with Relic's source as released and needs none of our compiler changes directly.

> **Please note:** Relic's original Intel compiler is still missing, so we can't be sure whether every function listed here really differs because of the compiler. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

## Functions that don't match yet

All 65, sorted by file. "Don't match" can mean a single swapped value ([definition](METHODOLOGY.md#what-matching-means)). Why they're open is explained in [COMPILER-INTERNALS.md](COMPILER-INTERNALS.md#1-operands-are-sorted-by-memory-address).

| Function | File |
| --- | --- |
| `aifSkimHyperspaceRUs` | `Game/AIFleetMan.c` |
| `aishipFlyToPointAvoidingObjsFunc` | `Game/AIShip.c` |
| `aiuGenerateCircularPath` | `Game/AIUtilities.c` |
| `batGlobalFrequencyModifierSet` | `Game/battle.c` |
| `battleChatterAttempt` | `Game/battle.c` |
| `battleCanChatterAtThisTime` | `Game/battle.c` |
| `CubicLogUnsigned` | `Game/CameraCommand.c` |
| `ccFocusOnPlayersMothership` | `Game/CameraCommand.c` |
| `cloudCreateSystem` | `Game/clouds.c` |
| `cpValueProcess` | `Game/colpick.c` |
| `cmShipCostsDraw` | `Game/consMgr.c` |
| `cmSelectShipType` | `Game/consMgr.c` |
| `cmShipNumbersDraw` | `Game/consMgr.c` |
| `cmShipInfoDraw` | `Game/consMgr.c` |
| `cratesGetBestCrateLocation` | `Game/crates.c` |
| `FindNearestShipToDockAt` | `Game/dock.c` |
| `dockFlyToBottomOfDoor3` | `Game/dock.c` |
| `ShipDocksAtCarrierMother` | `Game/dock.c` |
| `R2atdockpathstart` | `Game/dock.c` |
| `R2spinintoplace` | `Game/dock.c` |
| `ShipDocksAtFuelPod` | `Game/dock.c` |
| `gunShoot` | `Game/gun.c` |
| `hrInitBackground` | `Game/HorseRace.c` |
| `hsContinue` | `Game/hs.c` |
| `scriptSetResourcesCB` | `Game/levelload.c` |
| `scriptSetShipsCB` | `Game/levelload.c` |
| `SetInfoNeededForShipAndRelatedStaticInfo` | `Game/levelload.c` |
| `llExcludeAsteroid` | `Game/levelload.c` |
| `llExcludeGasCloud` | `Game/levelload.c` |
| `scriptSetShipsToBeNeeded` | `Game/levelload.c` |
| `meshObjectRenderLit` | `Game/mesh.c` |
| `meshObjectRenderLitRGL` | `Game/mesh.c` |
| `meshObjectRenderLitRGLvx` | `Game/mesh.c` |
| `nebSetFog` | `Game/nebulae.c` |
| `nisStart` | `Game/nis.c` |
| `nisStaticOnExp` | `Game/nis.c` |
| `nisLoad` | `Game/nis.c` |
| `nisStaticDraw` | `Game/nis.c` |
| `rmDrawTechListItem` | `Game/researchgui.c` |
| `selStatusDraw0` | `Game/select.c` |
| `selStatusDraw1` | `Game/select.c` |
| `selStatusDraw2` | `Game/select.c` |
| `selStatusDraw3` | `Game/select.c` |
| `selStatusDraw4` | `Game/select.c` |
| `selHotKeyNumbersSet` | `Game/select.c` |
| `selHotKeyGroupRemoveReferences` | `Game/select.c` |
| `shSpecularColour` | `Game/shader.c` |
| `shMultiplyHMatByHMatRot` | `Game/shader.c` |
| `scriptSetCosAngSqrCB` | `Game/statscript.c` |
| `scriptSetSinAngCB` | `Game/statscript.c` |
| `scriptSetTanAngCB` | `Game/statscript.c` |
| `teColorAdjust` | `Game/teams.c` |
| `tutDrawTextPointers` | `Game/Tutor.c` |
| `cmyk_ycck_convert` | `JPG/JCCOLOR.c` |
| `htest_one_block` | `JPG/JCHUFF.c` |
| `jpeg_idct_islow` | `JPG/JIDCTINT.c` |
| `SetAIVecHeading` | `Ships/MinelayerCorvette.c` |
| `fontLoad` | `Win32/font.c` |
| `glcRectSolidTexturedScaled2` | `Win32/glcompat.c` |
| `_inplace_glify` | `Win32/light.c` |
| `toDrawPulsedLine` | `Win32/mainrgn.c` |
| `fft_5` | `Win32/mixfft.c` |
| `rgluPerspective` | `Win32/rglu.c` |
| `trailColorDesaturate` | `Win32/trails.c` |
| `trailColorSaturate` | `Win32/trails.c` |

## Functions changed by a source patch

| Patch | Functions or data |
| --- | --- |
| 1. Version text | data only |
| 2. Mission 8 texts | mission tables, `Init_Mission08_Events_WaitForStopped`, `Init_Mission08_Events_AttackBegun` |
| 3. No limit on build jobs per ship class | `cmIncrement`, plus tables in `consMgr.c` and code in `universe.c` |
| 4. Kamikaze damage | `kamikazeCheck` |
| 5. Support ships | `mouseLDoubleClick` |
| 6. Chat name color | `mgDrawChatWindowItem`, `lgDrawChatWindowItem` |
| 7. Mission 5 (OEM) | one call in the mission script |
| 8. `scriptSetBitUword` **(probable)** | `scriptSetBitUword` |

## Functions that first matched through a compiler change

These match only because the stand-in compiler was changed to behave like Beta-2. The changes are general rules that apply to the whole game; this list shows where each one made the difference when it was introduced. A few of these functions have moved to the open list since, or were found through two changes together.

| # | Change | Functions | Which |
| ---: | --- | ---: | --- |
| 1 | Order of constants | 10 | `glfontCopyChar`, `mexGetDockStaticInfo`, `mexGetSalvageStaticInfo`, `cpValueTextureGradientCreate`, `ellipsoid_seq`, `btgRender`, `rgb_ycc_convert`, `rgb_gray_convert`, `grayscale_convert`, `int_upsample` |
| 2 | When the stack is aligned | 26 | `primGLCircleOutline2`, `primCircleSolid2`, `primCircleSolid3Fade`, `primEllipseOutlineZ`, `trailStraighten`, `bigView`, `getPanAngle`, `soundEventPlay`, `battlePingEvaluate`, `writeGameStatsToFile`, `aitrackHeadingWithBankPitchFunc`, `ccFocusGeneral`, `processMilitaryParadeToDo`, `logical_expression`, `factor`, `ellipsoid_octant`, `cloudNewLightning`, `aieCheckFuelLow`, `aieCheckFuelHigh`, `aihSwarmerEmptyFuelHandler`, `svShipViewRender`, `svShipCoverage`, `GenericInterceptorAttack`, `GravWellGeneratorHouseKeep`, `trailDraw`, `ResearchShipHouseKeep` |
| 3 | 64-bit integers count towards alignment | 1 | `utyTasksDispatch` |
| 4 | Loop comparisons keep their sides | 2 | `memPoolReset`, `prepare_range_limit_table` |
| 5 | Fewer copies of a value | 49 | `gameStart`, `primCircleSegment`, `trMakeCurrent`, `subStringsChop`, `RemoveCommasButNotQuestionMarksFromString`, `glcRectangleShaded`, `bigFilenameEncrypt`, `bigFilenameDecrypt`, `bigFastCreate`, `soundEventUpdate`, `mgCompleteRoomPlayerName`, `mgCommandEntered`, `mgCommandExecute`, `AttackCleanup`, `clChecksum`, `cmBuildHotKey`, `smSensorsBegin`, `evalNum2Str`, `LaunchShipFromCarrierMother`, `nebDrawTendril`, `aifFindAllies`, `lmFighterUsedDraw`, `lmCorvetteUsedDraw`, `get_app0`, `primOvalArcOutline2`, `trailLinePyramid`, `nisFocusPointCompute`, `aishipFlyMineToTarget`, `missileShoot`, `NewSetFocusPoint`, `CloseOnAngle`, `protectShipsAvg`, `processMpHyperspaceingToDo`, `collCheckShipShipColl`, `collCheckBigShipSmallShipColl`, `collCheckShipResourceColl`, `collCheckShipDerelictColl`, `smWorldPlaneDraw`, `smBlobsDraw`, `nebTendrilBounds`, `addMonkeyResearchShipChangePosition`, `mrDeleteAllAtomsWithin`, `FormationCalculateOffsets`, `FormationCalculateSpecialOffsets`, `rmSetShipDependCB`, `rmSetTechDependCB`, `getWord`, `GetNextCommaDelimitedToken`, `clipProjectPoints` |
| 6 | Loads skipped when the value is already in a register | 23 | `isoundmixerthreadDSOUND`, `twiddleTransf`, `psRenderTaskFunction`, `pingAttackPingsCreate`, `cmLoadTextures`, `smHorizonLineDraw`, `aidCleanupUnusedTeams`, `aidTeamDied`, `aiuFillInArrays`, `lmLoadTextures`, `rmTechListWindow`, `rmGUIStartup`, `getDockIndex`, `salCapFlyToDockingPoint1`, `DefenseFighterHouseKeep`, `start_pass_huff`, `process_data_simple_main`, `isoundstreamupdate`, `meshLoad`, `cmPauseJobs`, `get_dht`, `dbwPrint`, `tutGetNextTextLine` |
| 7 | Reuse of a counter that was just stored | 3 | `soundbankadd`, `aimProcessLaunch`, `horseGetNumBars` |
| 8 | One memory check less | 1 | `decode_mcu` |
| 9 | Calculating an address isn't a memory access | 3 | `trColorTable`, `glcLoadTextures`, `GetResourceDistribution` |
| 10 | Inline assembly with labels | 1 | `chkcpubit` |
| 11 | 64-bit comparisons, half by half | 2 | `cratesRewardPlayer`, `utyGameSystemsInit` |
| 12 | Inner calculations stay unsorted | 5 | `shTransformNormal`, `shInvertMatrix`, `toAllShipsDraw`, `subTitlesDraw`, `bigAddFile` |
| 13 | Loop frequencies updated once | 1 | `jpeg_gen_optimal_table` |

The evidence for each change is in [DECISIONS.md](DECISIONS.md#3-the-13-compiler-changes).
