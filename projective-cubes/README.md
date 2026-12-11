# A sharp density bound for projective cubes

Version 1.0 for review · 11 December 2026

For a positive integer m with 3 ∤ m, a cube-free subset A of the cyclic group of order m has **8|A| ≤ 5m**. A set is cube-free if no three elements have all seven nonempty subset sums in the set. The generators may repeat, and the sums may coincide. When 8 divides m the bound is attained. For instance the exact maximum modulo 1,000 is 625.

Start with the [paper](cube-free.pdf) or the [source](cube-free.tex). The three pages cover the construction, the upper bound and the structural lemma.

## Review the statement first

- [The theorem](lean/CubeFree.lean) is `CubeFree.five_eighths`. The second result is `CubeFree.five_eighths_attained`. The construction takes the residues 1, 3, 4, 5 and 7 modulo 8. It works on all positive multiples of 8, including those outside the upper bound's hypotheses.
- [The isolated statement](audit/Statement.lean) imports only Lean core. It expresses both results using Boolean tables. Compile it first. The theorem `audited_C3` checks that the proof supplies exactly this claim.
- [The audit](audit/Audit.lean) states the seven sums using addition on `Fin m` and counts the accepted elements of `List.finRange m`. Check the hypotheses and the count before reading the proof. The audit uses the proof as a dependency.
- The file retains an earlier bound called `cyclic_density`. For the 5/8 proof, see `high_odd_density`, `six_witness`, `seven_positions`, `large_sum_free` and `exclude_large_link`. The five-step argument proves the structural fact directly. The formal proof does not need the alternative argument on page 3.

## Replay

Use Lean **4.15.0** and Python 3.10 or newer. Only Lean core and the Python standard library are needed. Run these commands from the folder containing this file. With Elan, entering the lean directory selects the [pinned version](lean/lean-toolchain).

```sh
set -eu
cd lean
lean --version
out=$(mktemp -d)
lean --trust=0 -DwarningAsError=true -R ../audit -o "$out/Statement.olean" ../audit/Statement.lean
lean --trust=0 -DwarningAsError=true -o "$out/CubeFree.olean" CubeFree.lean
LEAN_PATH="$out" lean --trust=0 -DwarningAsError=true ../audit/Audit.lean
python3 -B ../verify.py
```

There are 23 axiom reports in the proof and three in the audit. They should use only subsets of `propext`, `Classical.choice` and `Quot.sound`. The Python script exhausts the 128 binary runs of length seven and 512 ordered triples modulo 8, tests the structural lemma for orders through 32 and computes exact maxima from the original definition through order 24 for 3 ∤ m. It also tests the earlier estimates. The finite experiments are supplementary.

## Attribution and status

[Table 1 of arXiv:1810.01225](https://arxiv.org/pdf/1810.01225#page=5) gives the construction. [Conjecture 5.1](https://arxiv.org/pdf/1810.01225#page=21) concerns powers of two. Prove2Me reports a proof for that family for exponents at least four. The [high-density lemma](https://prove2.me/theorems/1ebf3f86-4860-4bdd-b603-59334a63f028) and a [second supporting lemma](https://prove2.me/theorems/335612ce-dc1b-40db-bce4-88fa27f920eb) are public. The full proof there has not been replayed here.

[3-Cube-Free Sets in Cyclic Groups](https://arxiv.org/pdf/2611.23559v1) gives a uniform gap below 2/3 for the general family. The argument here uses the high odd-density case of its Proposition 2. The structural lemma also follows from [arXiv:1303.3539, Theorem 1](https://arxiv.org/pdf/1303.3539).

The question for review is whether an earlier result gives the 5/8 upper bound for **all** cyclic orders coprime to 3, including 1,000. This note makes no claim of priority. It does not resolve the interval conjecture or the prescribed generator patterns of Conjecture 5.2.

An AI assistant developed the refinement, drafted the argument and wrote the formalization, audit and tests. The proof and the audit came from the same assistant. Independent mathematical review is pending. Corrections and references to earlier results are welcome.
