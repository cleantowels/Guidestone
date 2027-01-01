# Reproducibility: every input

A claim about matching bytes is only worth something if others can repeat it. This page lists everything the builds and the research depend on, where our copy came from, and its SHA-256 or commit. We don't host any of these files.

## The inputs

| Input               | Version                                   | Our copy came from                                                                                                                                              | SHA-256 or commit                                                  | Used for                                                         |
| ------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Relic's RDN release | 2003 (installer from 2004) | [Majiir/homeworld](https://github.com/Majiir/homeworld), a mirror, and a local copy of Relic's original installer `hwsource.exe`, kept for more than 20 years | mirror: commit `05106931ce1de81f329b3fbcd4a8afb047d903da`; installer: `2134c4673fe1d710d5d4781951a274df31cbec30f2847ca7dc8e1259fdaf4ec3` | the source                                                       |
| Visual C++ 5.0      | Service Pack 3                            | a commercial product by Microsoft, no longer sold                                                                                                               |                                                                    | both builds                                                      |
| Visual C++ 6.0      | linker only                               | the same                                                                                                                                                        |                                                                    | the small Bink library                                           |
| Intel C/C++ 4.0     | build 99100, 14-day trial                 | [Intel Developers Insight CD, May 1999](https://archive.org/details/Intel_Technologies_Developers_Insight_CD-ROM_May_1999), `design/perftool/icl/compeval.exe`  | `931fecd143c7532dc944bad4d2a7a1aadf76d143c08161eec25ba8801131746e` | base of the stand-in                                             |
| Intel C 3.0         | build 98309, update                       | the same CD, `support/perfor~1/c/p98309.exe`                                                                                                                    | `dfb09cd09bad8820c6cf8ee7bb9f5415bc14bb703d5e76b9a17371ce1ac6456b` | one old routine; comparison                                      |
| `msvcrt.dll`        | 6.10.9844.0                               | Windows 2000 Service Pack 4                                                                                                                                     | `3a777e86e8d98a6674ec7209db341ddd86e14ab732dfbde3f5efadea4c345bb0` | the RDN debug build: order of imports and spelling of some names |
| Bink header         | 0.8e                                      | source of *Aliens versus Predator Gold*, [mirror](https://github.com/OpenSourcedGames/Aliens-vs-Predator)                                                       | `748e509c136f552b4f3eeef3d6437b304343ff12f1a91f42e64c08f5388dbac8` | [rebuilt header](BINK.md)                                        |
| Bink header         | 1.0p                                      | source of *Jedi Outcast*, [mirror](https://github.com/grayj/Jedi-Outcast)                                                                                       | `0cec162271197a935802d744c3a40d4eb4d57913e00373e7afdf71bcee2d74d5` | [rebuilt header](BINK.md)                                        |
| wibo                | 1.1.0, with a memory model for Windows NT | [decompals/wibo](https://github.com/decompals/wibo), patch from [infernal-machine-decomp-public](https://github.com/andrewspode/infernal-machine-decomp-public) |                                                                    | running Intel's compiler                                         |
| intel-cc-4.0-setup  |                                           | [andrewspode/intel-cc-4.0-setup](https://github.com/andrewspode/intel-cc-4.0-setup)                                                                             | commit `5adedde9ddf0a539f5d8bd5bc6227ebd7b2d29f6`                  | switching off the trial's time limit                             |

## The game

| File | Our copy came from | SHA-256 |
| --- | --- | --- |
| Homeworld 1.0 | an original CD | see [VERSIONS.md](VERSIONS.md) |
| Patch 1.03 | [CD-Gamer 5, January 2000](https://archive.org/details/czpcg5cd) | `0e799bd15700cc88795c37a63e32141c4d001bf79a60bb36a5fadf74f760026b` |
| Patch 1.04 | [PC Gamer, February 2000](https://archive.org/details/pcgamer-coverdisc-2000-02) | `1c96818f41185c70f04e49f386129a86d3bb45c70ad8a7f6a93162d7ec039243` |
| Patch 1.05 | a private copy | `43a114935eeca78b160dc00088f6fae8abe651320ba18f283632dd22397eb7c0` |
| Patch 1.05, multi-language | [Patch & Go 11/12 2000](https://archive.org/details/patch-go-111200) | `964d942025b4d2ebaf26570af203a5e8c52112381e029d6c0aefd35c9171fc33` |
| Demo, September 1999 | [HomeworldDemo](https://archive.org/details/HomeworldDemo) | `792c9cc3c845498f2cacb744d770bde2c1e758bb29d434d0a10bcb274a335a10` |
| Multiplayer beta, April 1999 | [homeworld-multiplayer-beta-1999-04-20](https://archive.org/details/homeworld-multiplayer-beta-1999-04-20) | `24d6c6dab968c47f03b78a4298e09c319dcd0ca1e68b00298ba0a002a45ae936` |
| Multiplayer beta 1, CD image (`HWMP_BETA_042099.iso`) | the Homeworld community, kept for years | `4ab9994b7781fcc5f12e1fd973c2bf5d8f5e7fdbe8b5844ca4f32e1436ca98ae` |
| Multiplayer beta 2, CD image (`HWMP_BETA_070199.iso`) | the Homeworld community, kept for years | `5920027ed75b76826ba25dbe6e8d37ac3b09f82f2792cf1d8b1e34a2015c7842` |
| *Raider Retreat* (`hw-raiders-retreat.exe`) | the Homeworld community, kept for years | `52c901e6d1e9b1da9afe69043c28b8c5b233f351f1f03305ab89afc48a6f1b23` |

The magazine CDs are raw disc images, so the patches have to be extracted from them.

## Intel's documentation

Much of what we know about the missing builds comes from Intel's own pages:

- [Update 99260 and the list of all updates](https://web.archive.org/web/19991013052749/http://support.intel.com/support/performancetools/c/cv4updates.htm)
- [What each update changed](https://web.archive.org/web/19991004054333/http://support.intel.com/support/performancetools/c/upnotes.htm)
- [The contents of the VTune 4.0 CD](https://web.archive.org/web/19990508000000/http://developer.intel.com/vtune/vtcd/order.htm)
- The release notes on the May 1999 CD above

## What cannot be reproduced by anyone yet

- **Retail 1.05 in full**, without the [missing compiler](COMPILERS.md#intel-cc-40-beta-2-the-missing-one).
- **The filler bytes** in the RDN debug build, which are leftovers from the memory of Relic's PC ([DEBUG-BUILD.md](DEBUG-BUILD.md#the-filler)).

## What hasn't been checked

- Whether the mirrors of the *Aliens versus Predator* and *Jedi Outcast* sources equal the original releases. The mirror of Relic's release has been [checked](RDN-RELEASE.md).
- A build on real Windows, or on any PC but ours.
