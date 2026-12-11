# Math notes

Two questions I explored with AI. Each note comes with a short paper, a precise statement, a proof in Lean and a program that checks small examples. Both results are open for review. Earlier references and corrections are welcome.

## 01 · How many numbers can you pick?

Pick numbers from 0 to 999. You can never have all seven entries below in your set. The sums wrap around at 1,000 and the three starting numbers may repeat.

> x, y, z, x+y, x+z, y+z, x+y+z

**The maximum is 625.** A known example gives 625. The proof rules out 626 by showing that any such set modulo m has density at most 5/8 whenever 3 does not divide m. The example attains the bound whenever 8 divides such an m.

[Read the three-page proof](projective-cubes/cube-free.pdf) · [Check the statement](projective-cubes/audit/Statement.lean) · [Proof files and earlier work](projective-cubes/README.md)

## 02 · Which numbers have the fewest representations?

Write a number as a sum of powers of four, using at most eight copies of each power. Order does not matter. Among 64 through 255, every number has at least **six** representations. Nine numbers have exactly six.

> 65, 66, 67, 73, 74, 75, 77, 78, 79

The proof identifies a minimum and every tie at each digit length in base d, for every cap from d−1 through d²−1.

[Read the four-page proof](radix-partitions/partition-minima.pdf) · [Check the statement](radix-partitions/audit/P6Statement.lean) · [Proof files and earlier work](radix-partitions/README.md)

The [earlier growth formula](https://github.com/Caleshu/math-conjectures/blob/3d1b52fb929da3f5b8830a86722546bd60be8c10/ResearchNotes/CalkinWilf.md#L71) applies throughout this range. The question here is which numbers minimize the count at each fixed digit length, including all ties.

## What was checked

| Note | Checked by Lean | Outside the formal claim |
| --- | --- | --- |
| Projective cubes | The general upper bound and the matching construction | The alternative argument using an addition theorem |
| Bounded partitions | The finite minimum and every tie for the full range above | The faster recurrence, closed count of ties and growth corollary |

An AI assistant formulated the refinements, developed the arguments and wrote the drafts, proofs and tests. The same assistant wrote the statement checks. Independent review and priority are open for both results.

### Reproduce the checks

Install Lean 4.15.0 and Python 3.10 or later. Both proofs use only Lean core. From this directory run

```sh
python3 -B check.py
```

To check one result, append `projective-cubes` or `radix-partitions`. Each run compiles the standalone statement first, then the proof and its audit in a temporary directory. Inspect the printed axiom lists. The expected dependencies are subsets of `propext`, `Classical.choice` and `Quot.sound`. The Python tests give separate numerical checks.

[Version history](history.md) · For feedback, please identify the result and version and include the relevant reference or proof step.
