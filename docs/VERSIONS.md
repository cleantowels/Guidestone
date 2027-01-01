# Versions of Homeworld.exe

Homeworld had three official patches. This page lists the executables relevant here, so you can tell which one you have, and what changed between them.

> **Please note:** the comparison of the official versions is measured directly. What caused some of the differences is an inference, because Relic's original Intel compiler is still missing. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

| Version | Where it comes from | Linked (UTC) | SHA-256 | Rebuilt here |
| --- | --- | --- | --- | --- |
| Beta 1 | saved by the community | 1999-04-22 20:45 | `a47a3762ba83abde966658c6128d38b789c1e98d3ae37c1e1ebd9dc0d7140aff` | no ([MP-BETAS.md](MP-BETAS.md)) |
| Beta 2 | saved by the community | 1999-06-23 05:59 | `6c8e65d471830a820946522a36932a7e1ce9609728c3033715315e048b9221ac` | no ([MP-BETAS.md](MP-BETAS.md)) |
| **1.0** | original CD | 1999-09-11 04:06 | `e0d9de3521c405859a166d6b662d4785b2ccc7a2f8dce650440df600a67d508b` | planned |
| **1.03** | official patch | 1999-09-16 19:03 | `8e8b74c55bfa016ac20bb19330440068228d338c556670fe2482a192ed60b85d` | planned |
| **1.04** | official patch | 1999-11-15 19:28 | `294268c58ec07f09c516100e5193184674a47cb990855088ef6177b6eb17a1cb` | planned |
| **1.05** | official patch | 2000-03-28 00:47 | `f4b394e0b12b0e3aeaf3e0a8ffda8925f6f06297b0e504ec5bfac1eb299e6819` | **yes, 65 functions open** |
| 1.05, multi-language | official patch | | `eba1db9f07292e6c0fd69c3f2945c8891cd31342f7d8f1f9f0d199fae06a8efe` | no |
| **OEM 1.051** (*Raider Retreat*) | saved by the community | 2000-06-07 18:31 | `b7cefa3b66301bec62504902fa0d63aff57b1245d6db442500f396cf990a0187` | **yes, 66 functions open** ([RAIDER-RETREAT.md](RAIDER-RETREAT.md)) |
| **RDN debug build** ("1.06") | Relic's 2003 release | 2003-08-22 00:29 | `4e2953d5665be3ccf564a293743bafb4003f1a38e75648fd121f509c302a63e2` | **yes, 4 bytes open** |

1.0 and 1.03 are 4,084,224 bytes, 1.04 and 1.05 are 4,183,040, the OEM version is 4,180,992, and the debug build is 11,462,804. The betas are 3,381,760 and 3,824,128.

Patches 1.01 and 1.02 have never turned up, although the 1.03 readme lists "changes to version 1.02".

## The official patches

Each patch is a self-extracting archive with a complete `Homeworld.exe`, not a binary patch.

| File | 1.03 | 1.04 | 1.05 |
| --- | --- | --- | --- |
| `Homeworld.exe` | new | new | new |
| `Update.big` (game data) | | 40 files | 42 files |
| `rgld3d.dll` (Direct3D driver) | included | same file | same file |
| `devstats.dat` (graphics card settings) | included | updated | same as 1.04 |
| `Patcher.exe` | included | same file | same file |

What the readme files say:

- **1.03** (September 16, 1999): firewall detection, OpenGL on TNT cards, Intel i740 under Direct3D.
- **1.04** (October 21, 1999): balancing, bug fixes, dedicated servers, chat commands such as `!Ban` and `!Kick`, cheat detection, the view from any ship.
- **1.05** (March 27, 2000): the "superscouts" and "dancing scouts" problems, and the Support Frigate's repair rate.

## What changed in the executable

Compared piece by piece, with addresses masked, in Relic's own code:

| Step | Result |
| --- | --- |
| 1.0 to 1.03 | Few changes. Nothing else shifted |
| **1.03 to 1.04** | **The big step.** Much of the code changed, and so did at least some shared headers. In the files built with Intel's compiler, 44 otherwise unchanged pieces of code come out in a different order |
| 1.04 to 1.05 | Only `commandlayer` (built with Intel's compiler), `tactics` and `univupdate` (built with Visual C++) have changed code. Everything else is identical except for shifted addresses |

So there are really two pairs: 1.0 with 1.03, and 1.04 with 1.05.

The last row was confirmed with a second method that compares raw bytes without interpreting them as code.

### From three languages to five

In 1.04, the structure for a menu element (`featom` in `FeFlow.h`) grew from 72 to 76 bytes. The position of its fields shows that its list of hotkeys had room for three languages before and has five now. The patch files agree: 1.04 is the first to bring Italian and Spanish text, next to the English, French and German on the CD.

### What the 1.05 patch changed outside the executable

Compared with 1.04, `Update.big` has two new files, the Support Frigates of both races, and one changed file, a missile. So the change to the repair rate was made in the game data. The readme doesn't mention the missile.

## What still has to be done for the older versions

For 1.04, the differences to 1.05 are limited to three files. For 1.03 and 1.0, the changes in the shared headers have to be found first. Some of them may leave no trace in the program, apart from a different order elsewhere. Without the [missing compiler](COMPILERS.md#intel-cc-40-beta-2-the-missing-one), that's very hard to tell apart from a compiler difference.