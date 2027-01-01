# The missing Bink header

Homeworld plays its videos with Bink, by RAD Game Tools. Relic wasn't allowed to include RAD's files in its release. Where `radbink.h` and `binkw32.lib` should be, both files contain only this note:

> Could not be included for licensing reasons. Please get a copy of the Bink SDK to compile.

So the game can't be built from the release alone. This page explains how we filled the gap.

## Which version is needed

Retail 1.05 and the RDN release contain the same `binkw32.dll`: version **0.8i**, built on May 13, 1999. We haven't found the SDK for it anywhere ([WANTED.md](../WANTED.md)).

## How the header was rebuilt

1. **The base** is RAD's header for Bink 0.8e, about six weeks older. It's in the source code of *Aliens versus Predator Gold*, which Rebellion released in 2001.
2. **What changed until 0.8i** can be read from the DLL, which lists the functions it offers:

   | Function | Change from 0.8e to 0.8i |
   | --- | --- |
   | `BinkOpenTrack`, `BinkCloseTrack`, `BinkGetTrackMaxSize` | new |
   | `BinkGetTrackData` | takes two parameters instead of three |
   | `BinkBufferDescription` | renamed to `BinkBufferGetDescription` |

   RAD's [public list of changes](https://www.radgametools.com/bnkhist.htm) fits with that.
3. **The missing declarations** come from the header of Bink 1.0p (June 2000), in the source code of *Jedi Outcast*, which Raven released in 2013.

## How it was checked

Visual C++ sorts some names in the debug information by how many things were declared before them. That makes the debug build a good test for a header nobody has:

- With the 0.8e header, eight of the nine files that use it get Relic's order of names.
- With the rebuilt header, **all nine** do, without any further adjustment.
- The data structures the game uses are described in Relic's debug information, and they're all the same.

In retail 1.05, the rebuilt header made three more functions match.

## The library

`binkw32.lib` contains no video code. It only tells the linker which functions are in `binkw32.dll`. So it's generated from the DLL's own list of functions.

## What remains uncertain

It's a reconstruction. Comments, constants, the order of some functions, and anything Homeworld doesn't use could be different from RAD's original.

The header isn't published here, because most of it is RAD's text.
