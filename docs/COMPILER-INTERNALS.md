# Inside Intel C/C++ 4.0: selected findings

What we learned about how Intel's compiler generates code, mostly from build 99100 and from comparing its output with code by Beta-2. It may help other projects with games from 1998 to 2000. Statements about Beta-2 are inferred from its output, since we don't have it.

> **Please note:** Relic's original Intel compiler is still missing, so everything about Beta-2 on this page is our best current explanation, not proven fact. See [How sure we are](METHODOLOGY.md#how-sure-we-are).

## Contents

1. [Operands are sorted by memory address](#1-operands-are-sorted-by-memory-address)
2. [The compiler manages its own memory](#2-the-compiler-manages-its-own-memory)
3. [One more type in a header can change unrelated functions](#3-one-more-type-in-a-header-can-change-unrelated-functions)
4. [The order of constants](#4-the-order-of-constants)
5. [When the stack is aligned](#5-when-the-stack-is-aligned)
6. [Copies and repeated loads](#6-copies-and-repeated-loads)
7. [64-bit comparisons](#7-64-bit-comparisons)
8. [Line numbers after inline assembly](#8-line-numbers-after-inline-assembly)
9. [What is not decoded yet](#what-is-not-decoded-yet)

## 1. Operands are sorted by memory address

For `a * b` or `a + b`, the order of the two values doesn't change the result, so the compiler sorts them. The sort value of each side is calculated from the **memory address of the compiler's own record** for it:

| Operand | Sort value |
| --- | --- |
| Variable | the address of its record |
| Number | the address of its record times 1.3 |
| Larger expression | calculated from the addresses of its parts |

We checked this rule against a full recording of the compiler at work: it explains all 136,828 sort values in the 242 files of the game.

**The consequence:** if the records are arranged differently in memory, `a * b` can become `b * a`. We think that's why the last 65 functions are so stubborn. We compiled the game with 33 variants of the compiler that arrange their memory differently. **Every one of the 65 functions matches retail exactly in at least one of them, but never all at once.** That suggests, without proving it, that their source is right.

The same effect is known from Visual C++ 5.0, where the order depends on how many names were declared before. In Intel's compiler it depends on real addresses, which makes it harder to control.

## 2. The compiler manages its own memory

It requests memory from Windows in large pieces (about 2.8 MB) and hands it out in 4 KB blocks. Different kinds of records go into different groups of blocks. When a group is no longer needed, its blocks are released and used again.

Two records in the same block keep their order no matter what. Between blocks, the order depends on which block was handed out when. That matches what we see in Relic's graphics drivers:

| Comparisons where our stand-in and Beta-2 disagree | |
| --- | ---: |
| Both records in the same block | 0 of 467 |
| Records in different blocks | 123 of 2,053 |

In the four driver files with the most differences, the first functions all match. The differences start once blocks are used again.

## 3. One more type in a header can change unrelated functions

Header files create records, too. Adding a single **unused type** to a widely used header changed about 50 functions of the game. Unused functions, variables and macros changed nothing.

For anyone working with this compiler: if a handful of unrelated functions have swapped operands, the cause may be a header and not the functions themselves.

## 4. The order of constants

Floating-point constants are stored in the order in which the compiler translates the code. Build 99100 translates a block of code and then the blocks that follow it. Beta-2's order fits the opposite: first the blocks that follow, then the block itself.

With that one change, the constants of `shader.c` became identical to Beta-2's in the RDN debug build, where 184 of 544 bytes had been different.

## 5. When the stack is aligned

Functions that use many `double` values can start with a few extra instructions that align the stack, which makes them faster. The compiler weighs this against the cost, since it loses a register.

Beta-2 decided differently from 99100. Our rule gives the right answer in all but one of 199 known cases, 128 in retail and 71 in the graphics drivers. Its constants are fitted, though, so it isn't necessarily Intel's formula. Intel's notes for build 99057 mention improvements in exactly this area.

64-bit integers also count as large values in Beta-2, but not in 99100.

## 6. Copies and repeated loads

- **Copies.** When a type conversion turns out to be unnecessary, the compiler either uses the original value or makes a copy. Beta-2 copied less often. This was the change with the largest effect: it accounts for 49 functions.
- **Repeated loads.** Beta-2 skipped loading a value again if it was still in a register. Build 99100 contains the same step, but the check it relies on always answers "no", so it's effectively switched off. An [Intel engine from December 1998](COMPILERS.md#an-engine-from-december-1998) still has a real check there, and we now use it. Our own reconstruction could produce wrong code in rare cases. With Intel's check, more than 1,000 random test programs all gave the right result.

## 7. 64-bit comparisons

Beta-2 compares the upper halves, jumps, and then compares the lower halves. Build 99100 combines both into one calculation. Intel C 3.0 still has the older routine, and it produces exactly Beta-2's pattern.

In our tests with random programs, 99100's newer version gave **wrong results** for some unsigned comparisons.

## 8. Line numbers after inline assembly

When a block of inline assembly contains jump labels, Beta-2 writes one more line number at its end than 99100 does. This only affects debug information. It holds for all 18 blocks we could check: 12 with labels, 6 without.

## What is not decoded yet

- **Which free block Beta-2 takes next.** We think this is what's left of the whole problem.
- The exact formula for aligning the stack.
- What one flag means that Beta-2 seems to ignore when it checks for overlapping memory. One function depends on it.
