# The debug build in Relic's release

Relic's 2003 release contains a debug build of `Homeworld.exe`, made from the very source it ships with. It's the strongest evidence this project has: we know its source, and the file itself says which compilers built it. This page describes what it is, what it taught us, and how close our rebuild comes.

> **Please note:** the compilers of this build are certain, because the file names them. Our rebuild still uses a stand-in for the missing Intel compiler. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

**We call this version "1.06"**, because its source is slightly newer than retail 1.05 ([RDN-RELEASE.md](RDN-RELEASE.md#it-isnt-the-source-of-retail-105)).

## What it is

| | |
| --- | --- |
| File | `exe/Homeworld.exe`, 11,462,804 bytes |
| Linked | 2003-08-22 00:29:35 UTC |
| Version | `HomeworldV1C`, `06.1` |
| Debug information | 6,647,956 bytes in CodeView format (`NB11`), with about 25,000 global symbols |
| Built in | `c:\ReleaseHomeworldSource` |

Most of it is compiled without optimization, so its code follows the source closely.

## What it names

The debug information records the compiler of every file:

| Compiler, as named in the file | Files |
| --- | --- |
| `Microsoft (R) 32-bit C/C++ Optimizing Compiler Version 11.00` (Visual C++ 5.0) | nearly all |
| `Intel C Compiler Version 4.0 98324 Beta-2` | `shader.c` and `knitransform.cpp` |

Two graphics drivers in the same release, `rgl.dll` and `rglsw.dll`, name the same Intel build. They were linked seconds earlier. Apart from [the drivers in the 1999 betas](COMPILERS.md#relics-drivers-from-1999), these are the only places that say which Intel compiler to look for.

## What it taught us

- **The compiler settings**, including the user name `lmoloney`, which the code checks in one place.
- **How Beta-2 behaves.** `shader.c` is the one game file where we have Relic's source *and* Beta-2's output.
- **A link to retail.** Three functions in `shader.c` are in retail 1.05 exactly as Beta-2 compiled them here ([COMPILERS.md](COMPILERS.md#evidence-in-the-game-itself)).
- **The Bink header.** The debug information shows how many things RAD's header declares and what some of them look like ([BINK.md](BINK.md)).

## How close the rebuild is

| | With Intel 99100, unmodified | With the stand-in |
| --- | --- | --- |
| Program (4,814,848 bytes) | 672 bytes differ: four functions and the constants of `shader.c` | **4 bytes differ**, in `shMultiplyHMatByHMatRot` |
| Debug information | | 327 bytes differ, all unused filler |

Relic's source is used without any change, apart from the [Bink header](BINK.md) that was missing. What's copied from the original, and why, is in [DECISIONS.md](DECISIONS.md#values-copied-from-the-original).

### The last 4 bytes

They belong to a single multiplication in `shMultiplyHMatByHMatRot`, which multiplies two matrices. Relic's file loads one value and multiplies it by the other, and ours does it the other way around. The result is the same.

Beta-2 chose the order by [the memory addresses of its own records](COMPILER-INTERNALS.md#1-operands-are-sorted-by-memory-address). Here it comes down to two distances between records, 136 and 112 bytes in our stand-in. For Relic's order, the second would have to be larger than the first. All other functions in the two Intel files match, so the difference must be small or rare, but 4 bytes aren't enough to tell what it is.

### The filler

Some bytes in the debug information are never written by the tools. They contain whatever was in the computer's memory at that moment, so they hold leftovers from Relic's PC in 2003. We confirmed this by filling the memory with a known pattern: it appeared in exactly these places. They have no function, and there's no practical way to recreate them.

**So the complete file will probably never be byte-identical**, even with the original compiler. The program inside it could be.

## Not done yet

The rebuilt debug executable hasn't been started.
