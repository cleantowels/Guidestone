# Building

What you need to build Homeworld's executables, and which copy of the game to compare with.

> **Please note:** Relic's original Intel compiler is still missing, so the requirements for the retail versions are our best current knowledge and could change. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

> **The build tools aren't published yet.** So far, the builds have only been made on one PC. Before we publish the tools, they have to work from scratch on another one. Until then, this page shows what's involved.

## The original executables

You need your own copy. Each build is compared with one original:

| Build | Compare with | SHA-256 |
| --- | --- | --- |
| RDN debug build | `exe/Homeworld.exe` from Relic's 2003 release | `4e2953d5665be3ccf564a293743bafb4003f1a38e75648fd121f509c302a63e2` |
| Retail 1.05 | `Homeworld.exe` from the official 1.05 patch | `f4b394e0b12b0e3aeaf3e0a8ffda8925f6f06297b0e504ec5bfac1eb299e6819` |
| *Raider Retreat* (OEM 1.051) | its `Homeworld.exe` | `b7cefa3b66301bec62504902fa0d63aff57b1245d6db442500f396cf990a0187` |

*Homeworld Remastered* doesn't work for this. Its version of the original game is a different executable.

## What you need

| | RDN debug build | Retail 1.05 | 1.04, 1.03, 1.0 *(expected)* |
| --- | --- | --- | --- |
| [Relic's RDN release](RDN-RELEASE.md) | yes | yes | yes |
| Source patches | none | [8](DECISIONS.md#2-source-patches-for-retail-105) | still to be worked out |
| Visual C++ 5.0 with Service Pack 3 | yes | yes | yes |
| Intel C/C++ 4.0 Beta-2, or a stand-in | for 2 files | for 242 files | yes |
| [Bink 0.8i header and library](BINK.md) | yes | yes | yes |
| `wmake`'s rules and `kas2c` | from the release | from the release | from the release |

***Raider Retreat*** needs the same as retail 1.05, but only two of the patches (3 and 8), and the makefile's setting for the OEM version (`HW_Demo=OEM`).

The compilers run on Linux through Wine or wibo. Where each download comes from is in [REPRODUCIBILITY.md](REPRODUCIBILITY.md), and how the builds work in [BUILD-PIPELINE.md](BUILD-PIPELINE.md).

## Does the result run?

The rebuilt retail 1.05 was tested next to the official one, under Wine on Linux:

- [x] Main menu, identical pixel for pixel
- [x] Mission 1, from start to finish
- [x] Saving
- [ ] Loading a saved game
- [ ] Later missions
- [ ] Skirmish and multiplayer
- [ ] Real Windows

The rebuilt *Raider Retreat* runs as well. What was tested is listed in [RAIDER-RETREAT.md](RAIDER-RETREAT.md#how-close-our-build-is).

Changing the screen resolution can freeze the game under Wine. The official executable does the same.
