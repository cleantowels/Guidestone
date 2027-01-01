# How the original toolchain was identified

`Homeworld.exe` was built with two compilers. This page gives the evidence for each, the settings, and the search for the one that's missing.

> **Please note:** Relic's original Intel compiler is still missing, so what we say about it is largely inferred from the code it produced and can't be confirmed yet. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

| Code | Compiler | Status |
| --- | --- | --- |
| Most of the RDN debug build; 39 files of retail 1.05 | Microsoft Visual C++ 5.0 with Service Pack 3 | identified and available |
| 2 files of the RDN debug build | Intel C/C++ 4.0 **Beta-2, build 98324** | identified, **missing** |
| 242 files of retail 1.05 | Intel C/C++ 4.0, very likely the same build | **missing** |
| Mission scripts | Relic's `kas2c`, then Visual C++ | included in the RDN release |

## Contents

- [Visual C++ 5.0 SP3](#visual-c-50-sp3)
- [Intel C/C++ 4.0 Beta-2: the missing one](#intel-cc-40-beta-2-the-missing-one)
- [Known builds of Intel's compiler](#known-builds-of-intels-compiler)
- [The stand-in](#the-stand-in)
- [Compiler settings](#compiler-settings)
- [Running 1990s compilers on a modern system](#running-1990s-compilers-on-a-modern-system)
- [The search for Beta-2's differences](#the-search-for-beta-2s-differences)
- [What is still open](#what-is-still-open)

## Visual C++ 5.0 SP3

Relic's documentation says to use Visual C++ 5.0 and not 6.0. It doesn't mention a service pack, but the executables do: they were linked with linker version **5.10**, which only came with Service Pack 3. With it, every file of the RDN debug build that Visual C++ compiled matches.

## Intel C/C++ 4.0 Beta-2: the missing one

### In the RDN release: certain

The debug build of `Homeworld.exe`, `rgl.dll` and `rglsw.dll` all contain the text `Intel C Compiler Version 4.0 98324 Beta-2`. Intel's build numbers appear to be dates (year, then day of the year), which would make this November 20, 1998.

### Relic's drivers from 1999

The 2003 release alone doesn't show what Relic used four years earlier. The [multiplayer betas](MP-BETAS.md) do. Their graphics drivers still have debug information, and it contains the same text, `Intel C Compiler Version 4.0 98324 Beta-2`:

| Driver | Linked |
| --- | --- |
| `rglfx.dll` (3dfx) | March 18, 1999 |
| `rgl.dll`, `rglsw.dll` | April 22, 1999, about an hour before the beta's `Homeworld.exe` |
| `rgl.dll`, `rglsw.dll` | June 19, 1999 |

These drivers are Relic's own work, and their source is part of the 2003 release. So **Relic was using Beta-2 in the spring of 1999**, even though the first official release was probably out by then. Strictly speaking, this shows what built the drivers, not the game.

### Evidence in the game itself

The game has no debug information in any public version, so it doesn't name its compiler. Four things point to Beta-2:

1. **Its own code is in there.** These functions of `shader.c` are in retail 1.05 byte for byte as Beta-2 compiled them for the RDN debug build. Unmodified build 99100 was tried with 61 different setups and never produced any of them.

   | Function | Bytes compared | Beta-2's code against retail | Best of 61 setups with 99100 |
   | --- | ---: | --- | --- |
   | `shInvertMatrix` | 501 | identical | different size |
   | `shTransformNormal` | 270 | identical | 6 bytes differ |
   | `shMultiplyHMatByHMatRot` | 233 | identical | 4 bytes differ |
   | `shSpecularColour` | 1,108 | identical in 1.0 | different size |

2. **Constants are stored in the opposite order.** How often is the constant used first also stored first?

   | | |
   | --- | ---: |
   | Build 99100, whole game | 92% |
   | **Retail 1.05**, same functions | **16%** |
   | **Beta-2**, `shader.c` in the RDN debug build | **12%** |

3. **Intel's update notes.** Build 99057 changed when the stack is aligned, and build 99078 improved certain 64-bit comparisons. Retail still behaves the old way in both areas.

4. **The "handwriting" of all versions.** From the same source, unmodified 99100 and our [stand-in](#the-stand-in) produce different code in hundreds of places. We checked which of the two variants each version of the game contains:

   | Version | Like 99100 | Like Beta-2 (our stand-in) |
   | --- | ---: | ---: |
   | Beta 1, April 1999 | 3 | **134** |
   | Beta 2, June 1999 | 3 | **142** |
   | Demo, September 1999 | 5 | **368** |
   | Retail 1.0 | 3 | **373** |
   | Retail 1.05 | 4 | **406** |
   | OEM 1.051, June 2000 | 3 | **400** |

   For 1.05 this proves little, because the stand-in was developed on it. The betas weren't used for that, although they share part of their code with 1.05.

**This points to something older than 99057 that behaves like Beta-2.** Beta-2 is the best fit. A close relative can't be ruled out, such as a neighboring beta or the first official release, 99026. But since Relic's drivers still name Beta-2 in June 1999, 99026 has become less likely. The same compiler seems to have been used from April 1999 to June 2000.

### Could it have been a different compiler?

We tested that directly by building the whole of retail 1.05 with other compilers, from the same source. This is how many functions of the files we attribute to Intel's compiler can be found in the original (functions with 12 or more instructions):

| Compiler | Found in retail 1.05 |
| --- | ---: |
| Microsoft Visual C++ 5.0 | 1 of 4,339 (0.0%) |
| Intel C/C++ 3.0, build 98309 | 380 of 5,405 (7.0%) |
| Intel C/C++ 4.0, build 99100, unmodified | 5,194 of 5,404 (96.1%) |
| Our [stand-in](#the-stand-in) for Beta-2 | **5,319 of 5,382 (98.8%)** |

- **The test itself works:** in the files that really come from Microsoft's compiler, it finds 862 of 890 functions.
- **Intel 3.0** was released only about two weeks before Beta-2, but it's a late update of the older product line with a different engine. We compared it with every version from the April 1999 beta to *Raider Retreat* as well. It never finds more than 7%, and from the release version 1.0 on, there's nothing that only 3.0 gets right.
- **What this can't tell:** whether it was exactly Beta-2 or a close relative of it. And Relic may have used other compilers before March 1999, the date of the earliest file we have.

## Known builds of Intel's compiler

| Build | Date, if the number is one | Found? | |
| --- | --- | --- | --- |
| 3.0, 98309 | Nov 5, 1998 | **yes** | An update to the older 3.0. Nearly all functions of `shader.c` come out different |
| **4.0 Beta-2, 98324** | **Nov 20, 1998** | **no** | |
| *4.0 engine in a Java compiler* | Dec 16, 1998 | **yes** | Not a C compiler, see [below](#an-engine-from-december-1998) |
| 4.0, 99026 | Jan 26, 1999 | no | The first official release |
| 4.0, 99057 | Feb 26, 1999 | no | Update |
| 4.0, 99067 | Mar 8, 1999 | no | Update |
| 4.0, 99078 | Mar 19, 1999 | no | Update |
| 4.0, 99089 | Mar 30, 1999 | no | Update |
| 4.0, 99100 | Apr 10, 1999 | **yes** | A 14-day trial, and the base of our stand-in |

The ones we haven't found are known from Intel's archived web pages. Updates after 99100, and versions such as 2.4 and 4.5, are further away from Beta-2, so we haven't tested them. Cracked copies of 4.0 also circulate; we don't use them.

**We've searched** archive.org, the file index of DiscMaster, the Wayback Machine's copies of Intel's pages, and collections of old compilers. The most promising leads are physical CDs that aren't online, listed in [WANTED.md](../WANTED.md).

### An engine from December 1998

A member of the HWU Modding Discord found a beta of Intel's performance analyzer: VTune 4.0 Beta 3. It doesn't include the C compiler, but it has a compiler for Java, `jcom.exe`, that's built on the same engine as Intel C 4.0. Intel linked it on **December 16, 1998**, less than four weeks after Beta-2 and almost four months before 99100.

- **Is it genuine?** We found no sign of tampering, and its dates fit together to within two seconds. There's no second copy to compare it with.
- **Is it the same engine?** 2,086 of its longer functions are identical to ones in 99100, but only 90 to ones in Intel C 3.0.
- **What we learned:** the sizes of the compiler's internal records and its memory manager are the same as in 99100. And eight of our 13 changes do what this engine does ([details](DECISIONS.md#checked-against-an-intel-engine-from-december-1998)).
- **What it didn't solve:** we put about 1,550 of its routines into our stand-in, one at a time, and then 1,385 of them at once. None of this reliably fixes any of the 65 open functions.

We only read the file and never ran it. Like all of Intel's software, it isn't published here.

## The stand-in

Build 99100 is about five months newer than Beta-2. Unmodified, it leaves 195 functions of retail 1.05 that don't match ([comparison](UNMODIFIED-COMPILER.md)). So we worked out from Beta-2's output what it did differently, and changed a private copy of 99100 to do the same: 13 general rules, with no special cases for single functions. They're listed with their evidence in [DECISIONS.md](DECISIONS.md#3-the-13-compiler-changes).

Three of these rules now follow an [Intel engine from December 1998](#an-engine-from-december-1998) instead of our own reconstruction.

**What that means for the results:** we've never seen Beta-2's own code. The changes reproduce what it did, not necessarily how. A match made with the stand-in is good evidence that the source is right, but only the real compiler can settle it.

The modified copy isn't published, because it's Intel's software. The trial's 14-day limit is switched off with [intel-cc-4.0-setup](https://github.com/andrewspode/intel-cc-4.0-setup).

## Compiler settings

From Relic's makefile. Every file gets:

```
-c -MT -Zp4 -nologo -W2 -DWIN32 -Zl -D_WINSOCK_VERSION=1 -G6 -DHW_English -D__MSC__=yes -Zi
```

plus `-DHW_Debug` or `-DHW_Release`, the user name, and:

| | Adds |
| --- | --- |
| Intel, release | `-Qwr137 /Ogitb1 /GsF` |
| Intel, debug | `-Qwr137 -O2` |
| Visual C++, C files without optimization | `-Od` |
| Visual C++, C++ files | `-Od /GX /GR` |
| Visual C++, missions | nothing |

- We tried about 40 other combinations for the release build. None came closer than Relic's own.
- `-Zi` (debug information) matters even for retail: with Intel's compiler, it changes the code.
- Intel's headers have to come before Microsoft's, for both compilers.
- 99100 has 573 hidden switches. We tried them one by one and in pairs, and none brings back Beta-2's behavior.

## Running 1990s compilers on a modern system

Microsoft's compiler gives the same output under Wine as on Windows, as far as we can tell. We have not yet tried to re-run the build attempts on a native Windows OS, or within an era-appropriate build of Windows.

**Intel's doesn't necessarily**: its output depends on where things are in memory ([COMPILER-INTERNALS.md](COMPILER-INTERNALS.md#1-operands-are-sorted-by-memory-address)).

We run it under [wibo](https://github.com/decompals/wibo) with the memory model of Windows NT that the [Infernal Machine project](https://github.com/andrewspode/infernal-machine-decomp-public) developed. Without that model, 20 of the 34 functions of `shader.c` match in the RDN debug build; with it, 33 do.

## The search for Beta-2's differences

We think the functions still open come down to how Beta-2 arranged its own memory. We've tried to find the difference by simulating the compiler's memory with changed rules and checking which setup puts everything in the right order.

**The reference** is code where only the compiler is unknown: 13 files of Relic's graphics drivers, which Beta-2 is known to have built, and 30 files of the game that use none of Relic's own headers.

| Tried | Combinations | Result |
| --- | ---: | --- |
| Single changes to record sizes and memory handling | 1,149 | no match |
| Every pair of them | 656,465 | no match |
| Larger differences, such as other rules for reusing memory | 3,215 | no match |
| Those combined with a second change | 352,796 | no match |
| Three changes at once, from a shorter list | 17.2 of 20.4 million | no match so far |

**Is the search any good?** The simulation was compared with real modified compilers: it predicted most of the functions that really changed. And in a blind test, a separate AI agent built five compilers with secret changes:

| Secret changes | Found? |
| --- | --- |
| none | yes, recognized as unchanged |
| one | yes |
| two (two cases) | yes, both |
| four | **no** |

With four changes, having three of them right looks no better than having none. So if Beta-2 differs in that many places, or in a way that isn't on our list, this search can't find it.

**January 2027:** a better search can recognize many changes at once, as long as they're of a natural kind, for example all records of one type growing by the same amount. It went through 1.4 million such combinations without a match. Together with the [December 1998 engine](#an-engine-from-december-1998), that makes different record sizes an unlikely explanation.

Other ideas we tested, all without a match:

| Idea | Tried |
| --- | ---: |
| Beta-2 clears its memory in a different order after each function | all 5,040 orders |
| It had a bug and didn't clear some of its memory, or did it too late | 990 variants |
| It gave variables longer or shorter internal names | 378 settings |
| Its installation folders or the start of its memory were different | changes a few functions, not the cause |
| The two Intel files of the debug build influence each other | no, each is compiled on its own |
| The functions before a wrong one have something in common | 2,009 traits compared, nothing beyond their place in the file |

We've stopped this search until there's new evidence, which means the real Beta-2 or a build even closer to it.

## What is still open

- Whether retail was built with exactly 98324.
- How Beta-2 arranged its records in memory.
- Whether the compiler behaves differently on real Windows NT 4 or 2000. We've only used Wine and wibo.
