# The evidence behind the builds

Everything in the two builds that goes beyond "Relic's source, compiled": the eight source patches, the changes to the compiler, and the values copied from the original executable. For each, this page gives the evidence and how sure we are.

> **Please note:** Relic's original Intel compiler is still missing, so the evidence for some of these decisions can't be final, above all for the compiler changes. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

The functions concerned are in [DECISIONS-LIST.md](DECISIONS-LIST.md), the rules in [METHODOLOGY.md](METHODOLOGY.md).

## At a glance

| | RDN debug build | Retail 1.05 |
| --- | --- | --- |
| Changes to Relic's source | none | [8 small patches](#2-source-patches-for-retail-105) |
| Changes to Intel's compiler | 3 of the 13 (1, 2 and 12), plus one for line numbers | [all 13](#3-the-13-compiler-changes) |
| Rebuilt files | Bink header and library ([BINK.md](BINK.md)) | the same |
| Values copied from the original | [yes](#values-copied-from-the-original) | none so far |
| Files compiled repeatedly until an order appears | 2 | 2 |

## 1. The RDN debug build

### Values copied from the original

None of these is program code or game data:

| What | Why |
| --- | --- |
| Link time | The moment Relic built the file |
| Compiler name in the debug information | Our stand-in would name itself as build 99100 |
| Two clock-based numbers | Visual C++ puts the time into some internal names |
| One type number in the debug information of the two Intel files | Differs in our stand-in |

### Files compiled until the order is right

Visual C++ 5.0 builds a clock-based number into the names of some C++ variables and sorts by those names. So the order of variables in `titanInterface.cpp` and `ClientCDKey.cpp` depends on *when* they're compiled. These two are compiled again until Relic's order appears, in all three builds. *Raider Retreat* has a different order in `ClientCDKey.cpp` than 1.05.

### The version without differences

By making one kind of record in the stand-in compiler 8 bytes larger, the last 4 bytes match too, and the whole program is identical to Relic's. We tried about 100 such changes and three of them fitted, which is roughly what chance would give.

**So this only shows that an identical build is possible. It isn't counted as a result.**

## 2. Source patches for retail 1.05

The RDN source is newer than 1.05. These patches take later changes back. Relic's release includes a file, `OEMVersion.txt`, that lists the files and fixes of the later OEM version 1.051. Most of our patches are on that list.

"Very likely" means an exact match that is also backed by Relic's own list or by data in retail. "Probable" means an exact match only.

| # | Patch | Evidence | Level |
| ---: | --- | --- | --- |
| 1 | Version text `HomeworldV1C`, `06.1` back to `HomeworldV1B`, `05` | Retail contains this text | very likely |
| 2 | Mission 8: Spanish and Italian texts removed, two titles in plain English | Retail's tables have three languages here; two functions match | very likely |
| 3 | No limit on build jobs per ship class | Its names and tables don't exist in retail; `cmIncrement` matches | very likely |
| 4 | No damage limit for kamikaze strike craft | `kamikazeCheck` matches. Relic's list: "Kamikaze damage reduced" | very likely |
| 5 | Support ships can target themselves | `mouseLDoubleClick` matches. Relic's list: "Support frigates cannot support themselves" | very likely |
| 6 | Player names in chat use the normal chat color | Two functions match. Relic's list: "User name text in multiplayer is white" | very likely |
| 7 | Mission 5 (OEM): `WideScreenOut` back to `WideScreenIn` | Retail calls the other function | very likely |
| 8 | `scriptSetBitUword`: `udword readval` back to `uword readval` | Matches exactly, and would have been a real bug worth fixing. But nothing else in the game can confirm it, and the compiler could be the cause | **probable** |

Without any one of these patches, exactly the functions or data it's meant for stop matching.

**Confirmed by the OEM version:** *Raider Retreat* came out ten weeks after 1.05 and already has the newer state of patches 2, 4, 5, 6 and 7. So those are real changes by Relic. Patches 3 and 8 are still needed there, which means that change 3 was made after June 2000. For patch 8, the question remains open ([details](RAIDER-RETREAT.md#what-it-tells-us-about-retail-105)).

**More about patch 8:** retail reads a number as 16 bits where the RDN source has 32. Either Relic changed the source later, or Beta-2 shortened the number by itself. We compiled the unpatched source with Intel C 3.0 (1998), with 99100 (1999) and with our stand-in, also with 1,385 routines of the [December 1998 engine](COMPILERS.md#an-engine-from-december-1998) in it. None of them shortens the number. That makes a source change more likely, but only the real Beta-2 could prove it, so the patch stays "probable".

**A candidate we don't use:** uncommenting the line `real32 range;` in `SetAIVecHeading` makes that function match in every retail version. But it may only work by shifting the compiler's memory, so the function stays on the open list.

## 3. The 13 compiler changes

The stand-in is Intel C/C++ 4.0 build 99100, changed to behave like Beta-2. "Open" is the number of functions of retail 1.05 that didn't match after each change, starting from 195. "Confidence" says how well we can show that the change is needed, not that Beta-2 worked exactly this way inside. Later corrections outside the compiler brought the number down to 65. [UNMODIFIED-COMPILER.md](UNMODIFIED-COMPILER.md) compares the results with and without these changes, function by function.

| # | What Beta-2 did differently | Open after | Confidence |
| ---: | --- | ---: | --- |
| 1 | Stored constants in another order | 185 | strong |
| 2 | Decided by another rule when to align the stack | 162 | the effect is strong; the exact formula is fitted |
| 3 | Counted 64-bit integers towards that alignment | 161 | strong |
| 4 | Didn't turn loop comparisons around | 159 | good |
| 5 | Made fewer copies of values | 114 | strong |
| 6 | Skipped loads of values it already had | 93 | strong |
| 7 | Reused a counter it had just stored | 90 | fair; one condition is fitted |
| 8 | Had one memory check less | | modest; one function |
| 9 | Didn't treat address calculations as memory accesses | 87 | strong |
| 10 | Took inline assembly with labels to change every register | 79 | modest |
| 11 | Compared 64-bit numbers in two halves | 75 | strong for this game |
| 12 | Left inner calculations unsorted in certain places | 71 | strong |
| 13 | Updated its loop statistics once, not twice | 67 | modest; one function |

*Changes 8 and 9 were introduced together. Some were improved later, which accounts for the remaining steps. The numbers were counted at the time, before patch 8 and an additional check, so they can differ by one or two from today's way of counting.*

**The best outside check** is code these rules weren't made for. When we first tried them on two graphics drivers that Beta-2 is known to have built, the share of identical functions rose from 61% to 85%.

### Checked against an Intel engine from December 1998

On January 1, 2027, we got an independent check: a compiler engine that Intel built on December 16, 1998, less than four weeks after Beta-2 ([what it is](COMPILERS.md#an-engine-from-december-1998)). Two AI agents, working separately, compared it with our 13 changes. They agreed on 12 of them, and the last one was settled by reading and testing the code:

| Changes | In Intel's engine of December 1998 |
| --- | --- |
| **1, 3, 4, 8, 11** | does the same as our change |
| **5, 6, 12** | had its own rule with the same effect. **We now use Intel's rule** |
| 7, 9, 10, 13 | works like the later version, 99100. So Intel had already changed this by December, or our change sits in a different place than the real cause |
| 2 | has a third rule, which is clearly wrong for Beta-2: 124 open functions in Relic's drivers instead of 46. We kept ours |

**What replacing 5, 6 and 12 changed:** nothing in the result. Retail 1.05 and *Raider Retreat* come out byte for byte the same as before, apart from the time stamp. With the rules of 99100 in their place, up to 51 more functions of 1.05 would be open.

**What this doesn't prove:** December 1998 isn't Beta-2, as change 2 shows. The check makes eight of our changes more credible. It doesn't confirm them for Beta-2 itself.

**What an earlier review found:** it didn't show any of the changes to be wrong, but some may reach the right result in a different way than Beta-2 did.

**A known flaw:** change 11 uses a routine from Intel C 3.0. In one of 350 test programs, the result was wrong. The cause isn't our version of the routine: Intel's own from December 1998 makes the same mistake in the same program. So it must be a later step of build 99100 that doesn't always cope with this older form. Both places in Homeworld that use it match retail exactly, so the game isn't affected.

## 4. Settings

| Setting | Evidence |
| --- | --- |
| Relic's own options for release builds (`/Ogitb1 /GsF -G6 -Zi`) | From the makefile; also the best of about 40 we tried |
| Intel's headers before Microsoft's, for both compilers | Relic's `setvc5.bat`; four functions in `etg.c` match only this way |
| Link options from `MAKEFILE.NoDebugInfo` | Retail's headers and sections then agree |
| Mission 8 compiled for three languages, all others for five | Retail's own tables. Why only this mission is different is unexplained |
| User name in the RDN build: `lmoloney` | The code checks who is compiling it; one function matches only this way |
| User name in retail | Unknown. Only `gshaw` is ruled out |

## What is still open

- The [65 functions](DECISIONS-LIST.md#functions-that-dont-match-yet).
- Whether patch 8 is a source change or a compiler difference.
- Whether headers changed between 1.05 and the RDN source in ways that leave no trace in the program.
