# Relic's source tree

How the source in the [RDN release](RDN-RELEASE.md) is laid out, and which compiler builds which part. The release's `src/` folder is used as it is; this project adds only the Bink header and, for retail 1.05, eight patches.

## The folders

| Folder | C/C++ files | Headers | What it holds |
| --- | ---: | ---: | --- |
| `Game/` | 141 | 160 | The game itself: orders, AI, weapons, fleet, interface |
| `Ships/` | 40 | 40 | What's special about each ship type |
| `Win32/` | 40 | 52 | The Windows side: start-up, graphics, sound, input, front end, and the makefile |
| `JPG/` | 47 | 13 | The Independent JPEG Group's library |
| `SinglePlayer/` | | | 17 mission scripts (`.kas`): missions 1 to 16 and the OEM version of mission 5 |
| `Tutorials/` | | | The tutorial script |
| `Titan/` | 2 | 156 | The interface to the WON multiplayer libraries |
| `Sigs/` | | 3 | Headers only |
| `rgl/` | 30 | 65 | Relic's graphics drivers. They're separate DLLs, not part of `Homeworld.exe` |

`Win32/Homeworld.mif` is Relic's list of the 285 objects that make up the executable (281 compiled files and the four ready-made audio files), and `Win32/MAKEFILE` the makefile. It's run by Watcom's `wmake`, which is included in the release.

## Which compiler builds what

| | RDN debug build | Retail 1.05 |
| --- | --- | --- |
| Intel C/C++ 4.0 | 2 files: `shader.c`, `knitransform.cpp` | 242 files |
| Visual C++ 5.0 SP3 | everything else | 39 files: the 18 translated mission scripts, and 21 C++ and C files without optimization |
| Ready-made | 4 audio files, 5 WON libraries | the same |

The makefile decides this through a list of dependencies for each kind of build (`Debug.depend`, `Interim.depend`, `Release.depend`).

## Missions become code

Each mission is written in Relic's own language, KAS. During the build, `kas2c` turns every `.kas` file into a C file and a header, and Visual C++ compiles the result. In retail 1.05 the missions account for 3,194 functions, more than a quarter of all functions compiled from source.

## Things worth knowing

- **Code for individual developers.** Parts of the source are only compiled for certain user names. In the RDN debug build, this affects one function.
- **Files that are listed but never linked:** `aimoves1`, `aimoves2`, `aiorders2`, `tutorial` and `wassert`. `LZSS.c` is the reverse: it's linked, but missing from the list.
- **A typo that only Windows forgives:** `knitransform.cpp` includes `<stdlib.h.>`, with a dot at the end. On Linux, the build needs a copy of the header under that name.
- **Special versions** are chosen with a setting called `HW_Demo`: the magazine and download demos, the public beta and the OEM version.
