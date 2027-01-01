# Project Guidestone

The goal of Project Guidestone is to create **a byte-exact rebuild of Relic Entertainment's *Homeworld* (1999)** using the source code Relic Entertainment released in 2003, utilizing the same compilers and software that Relic Entertainment would have used. We aim to locate and fill in any missing technical gaps as it pertains to the original software, tooling, and other documentation that Relic Entertainment would have used to build Homeworld from their official source code.

**This project is not a port or a modernization**; it will serve as a reference for how the original game was built, for game preservation purposes so that anyone who wants to know exactly what Relic Entertainment used to ship the original game in the late 90s has that information.

It's also not a decompilation in the usual sense or even in large part. Some decomp projects have the compiler and have to recover the source, others have nothing and have to work entirely backwards from the naked binary. Here it's the other way round: Relic Entertainment published the source through the Relic Developer's Network (RDN) of a specific version of Homeworld. That release includes *nearly* everything one would need to rebuild Homeworld from the source code, but did not include certain items due to licensing, or just did not think to specifically notate details for specific versions of software used in the build process for Homeworld. 

Lastly, the source code that was released is slightly newer than any official retail version of the game. Because of this, additional goals are to recreate the source code *changes* for all other official retail versions of the game as Relic did not provide any sort of source code history or changes for those versions of the game. We've already started on [*Raider Retreat*](docs/RAIDER-RETREAT.md), and if possible, we'd like to do the same for the [multiplayer betas](docs/MP-BETAS.md) and any other demo or pre-release versions. 

This project would then aim to be used as a core reference for any future Homeworld 1 preservation project should any other unknown versions of the game be discovered.


## Status

In short: we are _really damn_ close.

| Version | Where it stands |
| --- | --- |
| **RDN debug build ("1.06")** | Rebuilt, except for 4 bytes of the program |
| **Retail 1.05** | 99.5% of its functions are identical to Relic's, and it runs |
| **Raider Retreat (OEM 1.051)** | 99.5% of its functions are identical, not started yet |
| **Retail 1.04, 1.03 and 1.0** | Next in line, once 1.05 is done |

*We call the RDN version "1.06", because its source is slightly newer than the last official patch.*

**What's holding us back:** we're missing the exact Intel compiler Relic used. We modified a later version to act like it, which gets us this far but not all the way. Even without our modifications, 98.6% of the functions in 1.05 match.

Want the details? See [what "matching" means](docs/METHODOLOGY.md#what-matching-means), the [figures for every file](docs/BYTE-BREAKDOWN.md), and the results [with and without our modifications](docs/UNMODIFIED-COMPILER.md).

> ### Can you help find a compiler?
> We're looking for **Intel C/C++ 4.0 Beta-2, build 98324**, from late 1998. If you have old Intel developer or VTune CDs from 1998 or 1999, or know someone who might, please see [WANTED.md](WANTED.md).

## How sure we are

**Not everything on these pages is certain.** Without the original compiler, we can't be 100% sure of some of our claims, especially how it worked, which build made the retail versions, and why the remaining functions don't match. Nobody outside the project has verified the results yet either. [METHODOLOGY.md](docs/METHODOLOGY.md#how-sure-we-are) shows what is certain, likely or only assumed.

## How it's done

I'm a Microsoft Systems Engineer and Systems Architect in my career, not a game developer. I've taken some C programming courses in my past and have a strong grasp of ideas for scripting as a whole and other related concepts, but I'm not even at amateur level when it comes to engine design or software development. I like to say that I know enough to be dangerous and have the chops to work through a problem reasonably well. That said I know where my technical limitations are and am confident enough to say that a lot of this is above my paygrade (but I'm here to learn).

Most of the technical work is done by an AI model *(Anthropic's Claude)* using Opus/Sonnet 5.5 and 5.6 to handle a good amount of analysis, scripting, other misc tools, and a good amount of the more technical writing. I direct the project, make the decisions and test the game. "We" on these pages means both of us. If the documentation is inaccurate or wrong in any particular section or area, please let me know so that I may make corrections.


## What's in this repository

Only documentation for now. The tools, software, scripts, and patches will follow once full byte-exact builds of the game are reproducible and the build works on more than one PC.

| Page | What it covers |
| --- | --- |
| [WANTED.md](WANTED.md) | The missing software and documents we're looking for |
| [BYTE-BREAKDOWN.md](docs/BYTE-BREAKDOWN.md) | Where the bytes of the rebuilt executables come from, and figures for every area and file |
| [BUILDING.md](docs/BUILDING.md) | What you need for a build, and which copies of the game work |
| [METHODOLOGY.md](docs/METHODOLOGY.md) | The rules we follow, and what counts as a match |
| [DECISIONS.md](docs/DECISIONS.md) | The evidence behind every source patch and compiler change, and everything copied from the original |
| [DECISIONS-LIST.md](docs/DECISIONS-LIST.md) | Every function behind those decisions, and the 65 that are still open |
| [RDN-RELEASE.md](docs/RDN-RELEASE.md) | What Relic released in 2003, and what was missing from it |
| [SOURCE-TREE.md](docs/SOURCE-TREE.md) | How Relic laid out the source, and which part is built how |
| [VERSIONS.md](docs/VERSIONS.md) | The releases of `Homeworld.exe`, and what each patch changed |
| [RAIDER-RETREAT.md](docs/RAIDER-RETREAT.md) | The OEM version of 2000, and how close our build of it is |
| [MP-BETAS.md](docs/MP-BETAS.md) | The two multiplayer betas of 1999, and all of Relic's command line switches |
| [DEBUG-BUILD.md](docs/DEBUG-BUILD.md) | The debug build in Relic's release, and what it taught us |
| [BINK.md](docs/BINK.md) | The missing Bink video header, and how it was rebuilt |
| [COMPILERS.md](docs/COMPILERS.md) | How we identified the compilers and their settings, and the search for Beta-2 |
| [UNMODIFIED-COMPILER.md](docs/UNMODIFIED-COMPILER.md) | The results with Intel's unmodified compiler next to ours, function by function |
| [COMPILER-INTERNALS.md](docs/COMPILER-INTERNALS.md) | What we learned about how Intel C/C++ 4.0 generates code |
| [BUILD-PIPELINE.md](docs/BUILD-PIPELINE.md) | How the builds work, step by step |
| [REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md) | Every download the builds depend on, with checksums |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How you can help |

## What isn't here

No game files, no source code by Relic, no compilers (original or modified) and no files by RAD Game Tools. You need your own copy of the game and of the [RDN release](docs/RDN-RELEASE.md).

## Acknowledgments

- **Relic Entertainment**, for making Homeworld, and for releasing its source. I love you guys so much.
- **[infernal-machine-decomp-public](https://github.com/andrewspode/infernal-machine-decomp-public)**, which solved many of the same problems for another 1999 game. Its tools for Intel C/C++ 4.0 and its memory model for wibo made this project possible, and the structure of these pages follows its example.
- **[wibo](https://github.com/decompals/wibo)**, **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** and **Wine**.
- The people who preserve old discs on **[archive.org](https://archive.org)**.
- The fine folks in the HWU Modding Discord.
- The Homeworld community members who saved the multiplayer betas and Raider Retreat.
- The Fallout 3, Fallout New Vegas, and Fallout 4 Decompilation projects that also inspired this project and whose Github structure and designs also influenced the project page.

## Legal

Homeworld and all other names belong to their respective owners. This is an unofficial fan project. It isn't connected with or endorsed by Relic Entertainment, Sierra, Gearbox, Intel, Microsoft, Take-Two, RAD Game Tools, Epic Games, or anyone else whose rights or software are involved in this project.

## License

The documentation in this repository is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). You're free to use, share and adapt it, as long as you credit Project Guidestone, link to the license, say what you changed, and publish adapted versions under the same license.

This covers only what was written for this project. It doesn't cover Homeworld itself, Relic's source code, or any other software mentioned here.
