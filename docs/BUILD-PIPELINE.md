# How the builds work

The steps from Relic's source to a finished executable, for both builds. The tools aren't published yet ([BUILDING.md](BUILDING.md)).

> **Please note:** Relic's original Intel compiler is still missing, so these steps use a modified stand-in. With the real one, some of them may not be needed. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

## The steps

1. **Copy the source.** Each build starts with a fresh copy of Relic's release. The original is never changed.
2. **Add what's missing.** The [Bink header](BINK.md) replaces Relic's placeholder, and `binkw32.lib` is generated from `binkw32.dll`.
3. **Apply the patches** *(retail 1.05 only)*. The [eight source patches](DECISIONS.md#2-source-patches-for-retail-105) have to apply exactly, or the build stops.
4. **Translate the missions.** `kas2c` turns the 18 mission scripts into C.
5. **Compile.** Every file gets the options from Relic's makefile, with the compiler that the makefile assigns to it ([SOURCE-TREE.md](SOURCE-TREE.md#which-compiler-builds-what)).
6. **Repeat two files.** `titanInterface.cpp` and `ClientCDKey.cpp` are compiled until the original order of variables appears ([why](DECISIONS.md#files-compiled-until-the-order-is-right)).
7. **Link** with Visual C++'s linker 5.10, Relic's options, the libraries in Relic's order and the objects in the order of Relic's list.
8. **Fill in the copied values** *(RDN debug build only)*: link time, compiler name and a few numbers ([list](DECISIONS.md#values-copied-from-the-original)).
9. **Compare** with the original.

Steps 1 to 7 take a few seconds for retail 1.05. The RDN debug build takes between 90 seconds and 12 minutes, because step 6 depends on the clock.

## How the result is compared

- **RDN debug build:** byte for byte, since both files have the same size and layout.
- **Retail 1.05:** our code is 32 bytes shorter, so functions are first lined up with their counterparts. Then their bytes are compared without addresses, and finally every address is checked: does it point to the same function, variable or number as in the original?

## What the builds take from elsewhere

| Part | Comes from |
| --- | --- |
| WON libraries, four audio files | Relic's release, unchanged |
| C and C++ runtime | Visual C++ 5.0 SP3, unchanged |
| Windows and DirectX functions | Import libraries from Visual C++ and Relic's release |
| Icons and other resources | Relic's release |

[BYTE-BREAKDOWN.md](BYTE-BREAKDOWN.md) shows how much of the executable each of them accounts for.

## What the checks have shown

- **Repeatable:** building retail 1.05 again gives the same file, except for the time stamp.
- **Nothing is superfluous:** each compiler change and each patch was left out once. Every time, the functions it was made for stopped matching.
- **Blind test:** 12 builds with hidden labels were judged by two separately written programs. All 12 came out as predicted.

All of this was done on one PC running CachyOS.
