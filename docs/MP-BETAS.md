# The multiplayer betas of 1999

Before Homeworld came out in September 1999, Relic and Sierra ran two public multiplayer tests. Copies of both CDs were saved by the Homeworld community. This page describes what's on them: how they differ from the finished game, which compiler built them, and the complete list of Relic's command line switches.

> **Please note:** everything here was read from the files. We haven't run either beta, so we don't know which of the switches still do something. Statements about the compiler are subject to [How sure we are](METHODOLOGY.md#how-sure-we-are).

## The two versions

| | Beta 1 | Beta 2 |
| --- | --- | --- |
| Name inside the game | `M22fPublicBeta` | `M24ePublicBeta2` |
| `Homeworld.exe` linked (UTC) | 1999-04-22 20:45 | 1999-06-23 05:59 |
| `Homeworld.exe`, SHA-256 | `a47a3762ba83abde966658c6128d38b789c1e98d3ae37c1e1ebd9dc0d7140aff` | `6c8e65d471830a820946522a36932a7e1ce9609728c3033715315e048b9221ac` |
| Testers, according to the readme | about 1,200 from thirty countries | 5,000 |
| Installer | `Setup-HomeworldPublicBeta.EXE` | `Setup-DLPublicBeta2RC4.EXE` |
| Files in the game data | 2,420 | 13,014 |

- **Beta 1** was cut down a lot: only internet games over WON.net, few ships and technologies, English only.
- **Beta 2** had all ships and technologies, but was still meant for play over WON.net only.

Both needed the WON.net servers to find other players. Those have been offline for a long time.

## What's different from the finished game

- **Videos** still used Smacker instead of Bink.
- **A separate 3dfx driver**, `rglfx.dll`, came with beta 1. Its source is in Relic's 2003 release, but no later version of the game includes it.
- **The maps of beta 1**, `demoCrossroads` and `demoScattered`, aren't in the finished game.
- **Nearly all of beta 2's game data** is in the finished game under the same name, and about two thirds of it is unchanged.

### Early drafts of the campaign

Single player wasn't available in either beta, but the mission scripts are compiled into both. They show the campaign at an earlier stage:

| Mission | Beta 1 (April) | Beta 2 (June) | Finished game |
| --- | --- | --- | --- |
| 4 | Great Wastelands | **Fallopian Tubes** | Great Wastelands |
| 9 | Great Wasteland | Great Wasteland | **Sea of Lost Souls** |
| 14 | *no title found* | Bridge of Sighs | Bridge of Sighs |
| 16 | *no title found* | Hiigara | Hiigara |

Around 2,200 pieces of text in beta 1 and 1,600 in beta 2 aren't in version 1.0. Many lines were still placeholders, such as "French version of Fleet Intel intro goes here". Our favorite, from beta 2:

> Beautiful, Tear Jerking, Intense yet Energy Giving Ending Animatic Here

## How close they are to the finished code

We compared every function built from Relic's 2003 source with the code in each version:

| Version | Unchanged functions |
| --- | ---: |
| Beta 1, April 1999 | 44% |
| Beta 2, June 1999 | 48% |
| Retail 1.0, September 1999 | 92% |

These are lower limits. When a single field is added to a widely used structure, many functions change slightly even though their source is the same. Still, a lot evidently happened in the last eleven weeks.

Rebuilding the betas would mean decompiling the parts that changed. That isn't planned at the moment.

## The compiler

The betas contain the best evidence so far that Relic used Beta-2 of Intel's compiler while the game was being made. Relic's graphics drivers still have debug information, and it names the compiler. See [COMPILERS.md](COMPILERS.md#relics-drivers-from-1999).

## Relic's command line switches

Each `Homeworld.exe` contains a table of its switches, with a help text and a mark that hides some of them from the help. We read that table from seven versions. Together they have **119 switches**.

In the tables below, "yes" means the switch is listed in the game's help, "hidden" means it's in the table but not shown, and an empty field means it isn't there.

### Some interesting ones

What these do was looked up in Relic's 2003 source, so the betas may behave differently.

| Switch | What it does |
| --- | --- |
| `/packetRecord`, `/packetPlay` | Record the network traffic of a multiplayer game and play it back. **Still in every retail version, but hidden** |
| `/debugSync` | Records packets, logs in detail and saves automatically, to find out why games drift apart |
| `/cheapShips` | Ships cost 1 RU, but not in multiplayer games |
| `/AllTech` | Gives the player all technologies. Only in beta 1 |
| `/noAuth` | Skips the login at WON |
| `/shortWon` | Gets around WON's check of the program files |
| `/forceLAN` | Lets players with different versions play together. It doesn't open a LAN game |
| `/showStatsFight`, `/showStatsFancyFight`, `/gatherStats` | Relic's tools for balancing: they let two kinds of ships fight and collect the results |
| `/dockLines`, `/gunLines`, `/lightLines`, `/boxes` | Draw docking paths, guns, lights and boxes around the ships. The help says "Debug only" for most of them |
| `/demoRecord`, `/demoPlay` | Record and play back a game. Later commented out in the source |
| `/testNIS`, `/testNISScript` | Play a single cutscene |
| `/NoBind` | Turns off custom key bindings so that the debug keys work. Hidden in the retail versions |
| `/BryceAndDrewAreGods` | Checks very closely whether multiplayer games stay in sync. Only in the RDN debug build, and yes, that's its real name |

### In the betas, but not in the retail versions (50)

| Switch | April beta | June beta | Demo | 1.0 | 1.05 | OEM | RDN debug | Relic's own help text |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/debugInt` | yes | yes |  |  |  |  |  | Fatal errors generate an int 3 before exiting. |
| `/noSound` | yes | yes |  |  |  |  | yes | turn all sound effects off. |
| `/noSpeech` | yes | yes |  |  |  |  | yes | turn all speech off. |
| `/noTexture` | yes |  |  |  |  |  |  | do not use textures at all. |
| `/nilTexture` | yes | yes |  |  |  |  | yes | don't ever load textures at all. |
| `/truecolor` | yes | yes |  |  |  |  |  | try 24bit modes before 15/16bit. |
| `/slowBlits` | yes | yes |  |  |  |  |  | use slow screen blits if the default is buggy. |
| `/dockLines` | yes | yes |  |  |  |  |  | show dock lines (Debug only). |
| `/gunLines` | yes | yes |  |  |  |  |  | show gun lines (Debug only). |
| `/noCompPlayer` | yes | yes |  |  |  |  | yes | disable default computer players |
| `/gatherStats` | yes | yes |  |  |  |  | yes | enable gathering of stats |
| `/showStatsFight` | yes | yes |  |  |  |  | yes | =&lt;i,j&gt; to show stats fight i,j |
| `/showStatsFancyFight` | yes | yes |  |  |  |  | yes | =filename.script |
| `/gl` | yes | yes |  |  |  |  |  | select default OpenGL as renderer. |
| `/d3d` | yes | yes |  |  |  |  |  | select Direct3D as renderer. |
| `/boxes` | yes | yes |  |  |  |  |  | render bounding bowties on the ships. |
| `/lightLines` | yes | yes |  |  |  |  |  | show light lines (Debug only). |
| `/textFeedback` | yes | yes |  |  |  |  | yes | enable text feedback for in game commands. |
| `/captaincyLogOff` | yes | yes |  |  |  |  |  | turns off captaincy log file |
| `/captaincyLogOn` | yes | yes |  |  |  |  |  | turns on captaincy log file |
| `/NoFETextures` | yes | yes |  |  |  |  | yes | turns off front end textures |
| `/testNIS` | yes | yes |  |  |  |  | yes | &lt;nisFile&gt; - enables NIS testing mode using [nisFile]. |
| `/testNISScript` | yes | yes |  |  |  |  | yes | &lt;scriptFile&gt; - enables NIS testing mode using [scriptFile]. |
| `/aiplayerLog` | yes | yes |  |  |  |  | yes | enable AI Player Logging |
| `/demoRecord` | yes | yes |  |  |  |  |  | &lt;fileName&gt; - record a demo. |
| `/demoPlay` | yes | yes |  |  |  |  |  | &lt;fileName&gt; - play a demo. |
| `/debugSync` | yes | yes |  |  |  |  | yes | autosaves game frequently, records packets, logonverbose |
| `/320` | hidden | hidden |  |  |  |  |  | run at 320x240 resolution. |
| `/d16` | yes | yes |  |  |  |  |  | run in 16 bits of colour. |
| `/d24` | yes | yes |  |  |  |  |  | run in 24 bits of colour. |
| `/d32` | yes | yes |  |  |  |  |  | run in 32 bits of colour. |
| `/AllTech` | yes |  |  |  |  |  |  | give player's all technology. |
| `/noWon` | yes | hidden |  |  |  |  | hidden | no WON stuff |
| `/shortWon` | hidden | hidden |  |  |  |  | hidden | short circuit WON stuff |
| `/forceLAN` | yes | yes |  |  |  |  | yes | allow LAN play regardless of version |
| `/notactics` | yes | yes |  |  |  |  |  | Enables the tactics in the game |
| `/noAuth` | yes | hidden |  |  |  |  | hidden | Disables WON Login |
| `/showDamage` | yes |  |  |  |  |  |  | Enables showing ship damage effects [default]. |
| `/compareBigfiles` | yes |  |  |  |  |  |  | file by file, use most recent (bigfile/filesystem) |
| `/ignoreBigfiles` | yes | yes |  |  |  |  | yes | don't use anything from bigfile(s) |
| `/logFileLoads` | yes | yes |  |  |  |  | yes | create log of data files loaded |
| `/noretreat` | yes | yes |  |  |  |  | yes | disables the 'retreat' feature of tactics |
| `/noPalettes` | hidden | hidden |  |  |  |  |  | disable paletted texture support. |
| `/allowPacking` | hidden | hidden |  |  |  |  |  | use the packed textures if available (default). |
| `/disablePacking` | hidden | yes |  |  |  |  |  | don't use the packed textures if available. |
| `/disableKatmai` | yes | yes |  |  |  |  |  | don't use KNI even if support is detected. |
| `/forceKatmai` | yes | yes |  |  |  |  |  | force usage of KNI even if determined to be unavailable. |
| `/determCompPlayer` | yes | yes |  |  |  |  | yes | makes computer players deterministic |
| `/cheapShips` |  | yes |  |  |  |  | yes | ships only cost 1 RU. |
| `/statLogOn` |  | yes |  |  |  |  | yes | generates game stats log file |

### In the betas and the retail versions (36)

| Switch | April beta | June beta | Demo | 1.0 | 1.05 | OEM | RDN debug | Relic's own help text |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/debug` | yes | yes | hidden | hidden | hidden | hidden | yes | Enable debug window. |
| `/heap` | yes | yes | yes | yes | yes | yes | yes | &lt;n&gt; - Sets size of global memory heap to [n]. |
| `/prepath` | yes | yes | yes | yes | yes | yes | yes | &lt;path&gt; - Sets path to search for opening files. |
| `/CDpath` | yes | yes | yes | yes | yes | yes | yes | &lt;path&gt; - Sets path to CD-ROM in case of ambiguity. |
| `/freemouse` | yes | yes | hidden | hidden | hidden | hidden | yes | Mouse free to move about entire screen at startup.  Use &lt;CTRL&gt;F11 to toggle during play. |
| `/waveout` | yes | yes | yes | yes | yes | yes | yes | forces mixer to write to Waveout even if a DirectSound supported object is available. |
| `/noBG` | yes | yes | yes | yes | yes | yes | yes | disable display of galaxy backgrounds. |
| `/noFilter` | yes | yes | yes | yes | yes | yes | yes | disable bi-linear filtering of textures. |
| `/noBorder` | yes | yes | yes | yes | yes | yes | yes | draw window without title bar or border. |
| `/noSmooth` | yes | yes | yes | yes | yes | yes | yes | do not use polygon smoothing. |
| `/fullscreen` | yes | yes | yes | yes | yes | yes | yes | display fullscreen with software renderer (default). |
| `/window` | yes | yes | yes | yes | yes | yes | yes | display in a window. |
| `/device` | yes | yes | yes | yes | yes | yes | yes | &lt;dev&gt; - select an rGL device by name, eg. sw, fx, d3d. |
| `/logOff` | yes | yes | hidden | hidden | hidden | hidden | yes | turns of network logging file |
| `/logOn` | yes | yes | hidden | hidden | hidden | hidden | yes | turns network logging file on |
| `/logOnVerbose` | yes | yes | hidden | hidden | hidden | hidden | yes | turns verbose network logging file on |
| `/stipple` | yes | yes | yes | yes | yes | yes | yes | enable stipple alpha with software renderer. |
| `/packetRecord` | yes | yes | hidden | hidden | hidden | hidden | yes | record packets of this multiplayer game |
| `/packetPlay` | yes | yes | hidden | hidden | hidden | hidden | yes | &lt;fileName&gt; - play back packet recording |
| `/640` | yes | yes | yes | yes | yes | yes | yes | run at 640x480 resolution (default). |
| `/800` | yes | yes | yes | yes | yes | yes | yes | run at 800x600 resolution. |
| `/1024` | yes | yes | yes | yes | yes | yes | yes | run at 1024x768 resolution. |
| `/1280` | yes | yes | yes | yes | yes | yes | yes | run at 1280x1024 resolution. |
| `/1600` | yes | yes | yes | yes | yes | yes | yes | run at 1600x1200 resolution. |
| `/nohint` | yes | yes | yes | yes | yes | yes | yes | disable usage of OpenGL perspective correction hints. |
| `/noShowDamage` | yes | yes | yes | yes | yes | yes | yes | Disables showing ship damage effects. |
| `/disableAVI` | hidden | hidden | hidden | hidden | hidden | hidden | hidden | don't display intro AVI sequences. |
| `/noSavedMode` | hidden | hidden | hidden | hidden | hidden | hidden | hidden | disable recovery of previous display mode. |
| `/sw` | yes | yes | yes | yes | yes | yes | yes | reset rendering system to defaults at startup. |
| `/smCentreCamera` | yes | yes | hidden | hidden | hidden | hidden | hidden | centres the SM world plane about the camera rather than 0,0,0. |
| `/noPause` | yes | yes | hidden | hidden | hidden | hidden | hidden | don't pause when you alt-tab. |
| `/closeCaptioned` | yes | yes | hidden | hidden | hidden | hidden | hidden | close captioned for the hearing impared. |
| `/reverseStereo` |  | yes | yes | yes | yes | yes | yes | swap the left and right audio channels. |
| `/dsound` |  | yes | yes | yes | yes | yes | yes | forces mixer to write to DirectSound driver, even if driver reports not certified. |
| `/noMinimize` |  | yes | hidden | hidden | hidden | hidden | hidden | don't minimize when you alt-tab. |
| `/logFilePath` |  | yes | hidden | hidden | hidden | hidden | yes | =filepath.txt |

### Added after the betas (18)

| Switch | April beta | June beta | Demo | 1.0 | 1.05 | OEM | RDN debug | Relic's own help text |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/nodebugInt` |  |  | hidden | hidden | hidden | hidden | yes | Fatal errors don't genereate an int 3 before exiting. |
| `/debugToFile` |  |  | hidden | hidden | hidden | hidden | yes | output debugging info to a file. |
| `/enableSSE` |  |  | yes | yes | yes | yes | yes | allow use of SSE if support is detected. |
| `/forceSSE` |  |  | yes | yes | yes | yes | yes | force usage of SSE even if determined to be unavailable. |
| `/enable3DNow` |  |  | yes | yes | yes | yes | yes | allow use of 3DNow! if support is detected. |
| `/dsoundCoop` |  |  | yes | yes | yes | yes | yes | switches to co-operative mode of DirectSound (if supported) to allow sharing with other applications. |
| `/rasterSkip` |  |  | yes | yes | yes | yes | yes | enable interlaced display with software renderer. |
| `/safeGL` |  |  | yes | yes | yes | yes | yes | don't use possibly buggy optimized features of OpenGL for rendering. |
| `/triple` |  |  | yes | yes | yes | yes | yes | use when frontend menus are flickering madly. |
| `/nodrawpixels` |  |  | yes | yes | yes | yes | yes | use when background images don't appear while loading. |
| `/noswddraw` |  |  | yes | yes | yes | yes | yes | don't use DirectDraw for the software renderer. |
| `/noglddraw` |  |  | yes | yes | yes | yes | yes | don't use DirectDraw to setup OpenGL renderers. |
| `/noFastFE` |  |  | yes | yes | yes | yes | yes | disable fast frontend rendering. |
| `/d3dDeviceCRC` |  |  | hidden | hidden | hidden | hidden | hidden | generate d3dDeviceCRC.txt for video troubleshooting. |
| `/minny` |  |  | hidden | hidden | hidden | hidden | hidden | run at 320x240 resolution. |
| `/NoBind` |  |  | hidden | hidden | hidden | hidden | yes | disable key bindings so that debug keys work. |
| `/nopal` |  |  | yes | yes | yes | yes | yes | disable paletted texture support. |
| `/pilotView` |  |  |  |  | yes | yes | yes | enable pilot view.  Focus on single ship and hit Q to toggle. |

### Only in the RDN debug build (15)

| Switch | April beta | June beta | Demo | 1.0 | 1.05 | OEM | RDN debug | Relic's own help text |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/ranCallerDebug` |  |  |  |  |  |  | yes | debug non-deterministic calling of random numbers. |
| `/autosavedebug` |  |  |  |  |  |  | yes | autosaves game frequently |
| `/noEffects` |  |  |  |  |  |  | yes | disable all effects (Debug only). |
| `/sensorLevel` |  |  |  |  |  |  | yes | &lt;n&gt; - set initial sensors level (0.. 2).  Default is 0. |
| `/specialTextures` |  |  |  |  |  |  | yes | enable special debugging textures. |
| `/morphDebug` |  |  |  |  |  |  | yes | enable debugging of morphed mesh rendering code. |
| `/lodScaleDebug` |  |  |  |  |  |  | yes | enable fixing a LOD scale factor. |
| `/focusRoids` |  |  |  |  |  |  | yes | enable focussing on asteroids and dust clouds. |
| `/showExtents` |  |  |  |  |  |  | yes | draw elliptical universe extents. |
| `/loadFreeLog` |  |  |  |  |  |  | yes | enable logging of what was loaded and freed between missions. |
| `/BryceAndDrewAreGods` |  |  |  |  |  |  | yes | =&lt;X&gt;!&lt;Y&gt;   X = size of SyncDumpWindow  Y = granularity in universe Frames |
| `/nisCounter` |  |  |  |  |  |  | yes | display nis time index info by default. |
| `/nisNoLockout` |  |  |  |  |  |  | yes | don't lock out the interface when playing an NIS. |
| `/disableFakeRenders` |  |  |  |  |  |  | yes | disable feature where playback will try to keep up with recorded demo. |
| `/noPlug` |  |  |  |  |  |  | yes | don't display relic logo on pause. |
