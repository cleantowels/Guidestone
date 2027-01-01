# Methodology: what "matching" means and how evidence is weighed

Byte identity with the original is how a rebuild is *tested*; the goal is the source Relic actually wrote. This page defines the test, the rules for changing anything, and how evidence is ranked. The individual decisions are in [DECISIONS.md](DECISIONS.md).

## What "matching" means

| Term | Meaning on these pages |
| --- | --- |
| **A function matches** | Every byte of its compiled code is identical to the same function in Relic's executable, and every address in it points to the same function, variable or number |
| **A function is open** | It doesn't match yet, even if only one value is swapped. There's no partial credit |
| **A file matches** | All of its functions match |
| **The executable matches** | Everything is identical: code, data, resources and header. Neither of our builds has reached that |

**Why addresses are treated separately:** when one function is a few bytes shorter, everything behind it moves, and every reference to it changes. That's like page numbers in a book: "see page 212" becomes "see page 213", although the text is the same. So addresses are set aside for the first comparison and then checked one by one. The second step matters: one function passed the first check although it used two numbers in the wrong order.

**What a match doesn't prove:** different source code can produce the same bytes. A match shows that our source gives the same program, not that Relic typed it in exactly the same way. That's why the rules below are needed.

The comparison is done by two separately written programs. To test the second one, 58 faults were planted in a copy; it found all of them.

## How sure we are

Relic's original Intel compiler, 4.0 Beta-2, hasn't been found. We work with a later version that we changed to behave like it. So some of what these pages say is measured, and some is inferred. Until we have the real compiler, treat the inferred parts as our best current explanation, not as fact.

| How sure | What | Why |
| --- | --- | --- |
| **Certain** | Which functions and bytes of our builds match the originals | Measured directly on the finished files, by two separate programs |
| **Certain** | The compilers of the RDN debug build | Named in the file itself |
| **Certain** | What differs between two official versions of the executable | Measured directly, without our compiler |
| **Very likely** | Seven of the eight source patches | Exact matches, backed by Relic's own list of changes, by data in retail or by the [OEM version](RAIDER-RETREAT.md#what-it-tells-us-about-retail-105) |
| **Certain** | Relic used Beta-2 in the spring of 1999 | Named in [Relic's own graphics drivers](COMPILERS.md#relics-drivers-from-1999) of March, April and June 1999 |
| **Very likely** | The game itself was built with Beta-2 | Several independent signs, but the game doesn't name its compiler. A close relative of Beta-2 would look the same |
| **Likely** | Relic's source is right for the functions that are still open | Each of them matches with at least one of 33 compiler variants, but never all at once |
| **Likely** | Eight of our 13 compiler changes | An [Intel engine from December 1998](COMPILERS.md#an-engine-from-december-1998) does the same |
| **Assumed** | How Beta-2 worked inside, including the other five changes | Inferred from its output. We've never seen Beta-2 itself |
| **Unknown** | Why exactly the last 65 functions differ | We think it's the compiler's memory layout, but can't prove it |

**What the real compiler would settle:** whether our changes describe it correctly, whether patch 8 is a real source change, and whether each open function is a compiler difference or a source difference we've missed. Some conclusions on these pages may turn out to be wrong then, and we'll correct them.

**Not verified by others yet:** all checks so far were made within this project. No outside person has repeated them.

## What is not allowed

None of these is used to force a match:

- **Rewriting Relic's source to fix a compiler difference.** If two values are merely swapped, that's the compiler's choice, and bending the source to suit the wrong compiler would only hide it.
- Dummy code, `volatile`, `register` or inline assembly to steer the compiler.
- Special cases in the modified compiler for single functions. Changes have to be general rules.
- Copying code or program data from the original. What *is* copied is listed in [DECISIONS.md](DECISIONS.md#values-copied-from-the-original).

An example shows why the first rule matters. Two formation functions were 1,660 lines off. A reworded line of source brought that down to 215, which looked like a discovery. It wasn't used, because it wasn't exact. Later, a general compiler rule made both functions match **with Relic's line untouched**. Getting closer isn't proof.

## The compiler is suspected first

With the original compiler, a mismatch would mean the source is different. Without it, there are two suspects. Our starting point is that **Relic's source is right**, except for the changes made after 1.05. A source change needs:

1. an exact match,
2. a reason a programmer could have had, and
3. no compiler explanation that fits as well.

One of our eight patches doesn't meet the third point. It's labelled "probable".

## When a compiler change is accepted

Each change to the stand-in compiler is tested in these ways, as far as they apply:

1. **The whole game.** All 242 Intel-built files are compiled. It has to help more than the function it was made for, or at least break nothing. If a function stops matching, we look for the reason. That happened with [three functions](UNMODIFIED-COMPILER.md#the-three-functions-our-changes-break), which now count as open.
2. **Files it wasn't made for**, especially code known to be built by Beta-2: the RDN debug build and Relic's graphics drivers.
3. **Rival explanations.** Other rules that would explain the same thing are tried and ruled out.
4. **Predictions.** Where possible, we write down beforehand which functions should change.
5. **Random programs**, to make sure the change doesn't produce wrong code. This caught two rules of ours that matched everything in the game and were still unsafe.
6. **A review by a separate AI agent** whose task is to disprove the change.

**A gain on one setup proves nothing.** Because results depend on how the compiler's memory happens to be arranged, a change can gain functions by luck. We've been fooled by this twice, and now test on several memory layouts.

## How evidence is ranked

1. **What Relic's own files say**: text in the executables, the makefile, and `OEMVersion.txt`, which lists the changes for the OEM version.
2. **Code known to come from Beta-2**: the RDN debug build and the graphics drivers.
3. **Exact matches in retail** that weren't used to find the rule.
4. **Intel's own update notes**.
5. **Exact matches used to find the rule**.

"It gets closer", "it looks tidier" and "it's probably the same elsewhere" aren't evidence.

## Mistakes, and what we changed

In late December 2026, reviews showed that some of our analysis tools had silently dropped data and counted failed runs as results. We rebuilt them, and set aside every conclusion about the compiler's memory until it's repeated. What these pages say about it has been repeated since, or is marked as an assumption. The match counts weren't affected, because they come from comparing the finished files directly. Since then:

- a tool has to account for all of its input, or its result is invalid;
- an important result needs a second, *different* method, because repeating the same one confirms nothing;
- a claim counts as confirmed only with a stored result behind it.
