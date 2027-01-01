# The RDN release

In 2003, Relic published Homeworld's source code through the Relic Developer's Network (RDN). This page lists what's in the release and what isn't. We worked with a mirror on GitHub with 2,016 files (about 81 MB).

**The mirror is genuine.** We compared it with Relic's original installer, `hwsource.exe`, from a copy kept since 2004. All 2,014 paths are the same, and so is the content of all 2,013 files except the uninstaller. The only difference is in the line endings of text files: Windows style in the original, Unix style in the mirror. We compiled retail 1.05's 242 Intel files from both, and the results are identical.

The source code and the debug build date from August 2003 or earlier. This installer is a slightly later package: its `license.txt` is from February 2004.

## It isn't the source of retail 1.05

The source calls itself `HomeworldV1C`, minor version `06.1`. The last official patch calls itself `HomeworldV1B`, `05`. So the release is slightly newer than anything players got, and was never published as a patch. We call it "1.06".

## What's included

| Folder | Files | What it holds |
| --- | ---: | --- |
| `src/` | 897 | The source code: about 450,000 lines of C and C++, with headers and comments ([SOURCE-TREE.md](SOURCE-TREE.md)) |
| `exe/` | 6 | A debug build of `Homeworld.exe` ([DEBUG-BUILD.md](DEBUG-BUILD.md)), the graphics drivers `rgl.dll`, `rglsw.dll` and `rgld3d.dll`, `binkw32.dll`, and the graphics card settings `devstats.dat` |
| `Lib/` | 24 | Ready-made libraries: WON Titan (multiplayer), DirectX and 3dfx |
| `obj/` | 12 | Four audio files, compiled only: `dct`, `fqcodec`, `fqeffect`, `fquant` |
| `tools/` | 838 | Relic's in-house tools, many with source. Includes `wmake` and `kas2c`, which the build needs |
| `documents/` | 25 | 21 documents: compiling the game, mission scripting, file formats, effects, fonts |
| `EB Levels/` | 163 | 11 extra multiplayer levels |
| `sound/` | 47 | Headers and databases for sound effects and speech, no recordings |

The single player campaign is included as Relic's own mission scripts: all 16 missions, the OEM version of mission 5 and the tutorial. They're translated to C and become part of the executable.

## What's missing

| What | Needed for a build? | What we did |
| --- | --- | --- |
| Bink header and library | yes | rebuilt them ([BINK.md](BINK.md)) |
| The exact compiler versions | for an exact match | worked them out ([COMPILERS.md](COMPILERS.md)) |
| Source of the WON libraries | no, they're included ready-made | nothing; they're the ones retail 1.05 uses |
| Source of the four audio files | no, they're included ready-made | nothing |
| The source of earlier versions | for those versions | worked out the changes for 1.05 ([DECISIONS.md](DECISIONS.md#2-source-patches-for-retail-105)) |
| Game data (`.big` files, music, movies) | to play | you need your own copy of the game |

Relic's documentation says to use Visual C++ 5.0, not 6.0, and "the Intel Compiler version 4.0". About the latter it says: "we only used the Intel compiler for the last little bit of the project". That last little bit includes every version that was sold.
