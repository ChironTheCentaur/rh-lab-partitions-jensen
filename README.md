# Jensen polynomials of colored partitions and of partitions into parts ≡ a (mod p) are eventually hyperbolic, in Lean 4

Author: Sky ([@ChironTheCentaur](https://github.com/ChironTheCentaur)). Standalone package, 2026-11-27.

> **AI disclosure.** The Lean proofs and this package were written with AI assistance (Claude, by Anthropic), under
> the author's direction. The results are listed only because the Lean kernel checks them here and `#print axioms`
> shows nothing beyond Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## The theorems

Bal, Haraldson, Males and Thompson (INTEGERS 25 (2025), A36), Theorem 3 part 1 and Theorem 4 part 2: for each degree
d ≥ 1, the degree-d Jensen polynomials of

* the number of r-colored partitions of n (r ≥ 1), and
* the number of partitions of n into parts ≡ a (mod p) (p prime, 1 ≤ a < p)

have only real roots for all large n. Both are stated in facebookresearch/atlas-lean
(`WantedExt/Combinatorics/Enumerative/JensenPolynomialsWrightCircleWanted.lean`, commit `fa0c8033`) as
`theorem_wanted`, in namespace `MetaMathlibExt`, as "the number of roots equals the degree":

```lean
theorem eventually_jensen_hyperbolic_coloredPartitions {r : ℕ} (hr : 1 ≤ r) {d : ℕ} (hd : 1 ≤ d) :
    ∀ᶠ n in atTop,
      (∑ j ∈ Finset.range (d + 1), C ((d.choose j : ℝ) *
          ((∑ x ∈ Finset.Nat.antidiagonalTuple r (n + j),
            ∏ i, Fintype.card (Nat.Partition (x i)) : ℕ) : ℝ)) * X ^ j).roots.card =
        (∑ j ∈ Finset.range (d + 1), C ((d.choose j : ℝ) *
          ((∑ x ∈ Finset.Nat.antidiagonalTuple r (n + j),
            ∏ i, Fintype.card (Nat.Partition (x i)) : ℕ) : ℝ)) * X ^ j).natDegree
```

and `eventually_jensen_hyperbolic_partitions_parts_mod` (`PartitionsJensen/Target.lean`). Both are proved here,
statements verbatim, in namespace `PartitionsJensen`. The hypothesis `hd` is not used: the colored statement holds for
every d. No hypothesis beyond atlas-lean's own.

## The proof

A general reduction (`Reduction`, `SmoothClass`, using Griffin–Ono–Rolen–Zagier's criterion from `XiJensenLarge/`)
turns a smooth asymptotic model of log α(n) into eventual hyperbolicity. The models come from the circle method:

* colored partitions: the transformation of ∏(1 − qⁿ)⁻¹ under τ ↦ 4π²/τ (from Mathlib's η), a major arc evaluated
  through Hankel's formula, and a minor-arc bound, giving C_r(n) = c′_r · (Bessel-type integral) · (1 + O(e^{−c√n}));
* parts ≡ a (mod p): an Euler–Maclaurin expansion of every order (`EulerMaclaurin`, partly ported from
  girving/interval), a cone expansion of the generating function, a minor-arc bound and the circle method, giving an
  asymptotic expansion to every order in n^{−1/2}.

The mathematics is Bal, Haraldson, Males and Thompson's (and Griffin–Ono–Rolen–Zagier's); the formal proof is ours.

## Other Lean work we know of (searched 2026-11-27)

| where | what it has |
|---|---|
| facebookresearch/atlas-lean | both statements as `theorem_wanted` (no proof); no open pull request on them |
| this package | both, proved, statements verbatim |

Searched by GitHub code search (default branches only) and atlas-lean's pull requests. "None found" is a search result
with those limits, not proof that nothing exists.

## What is in the package

The import closure of the two results, 50 modules (17120 lines of Lean) under their original module names.
Mathlib (pinned at `56a005855ea17e0b0958f73ec801ae140b0a1679`) and PrimeNumberTheoremAnd (pinned at `127b50e3`) are fetched at build time. The
atlas-lean source file is vendored in `target/` (Apache-2.0, `LICENSE.atlas-lean`). Source commit: `d14c41981c7ba7b1ef0782e8a5937218e583114d`.

## Verify it

```
python3 check.py
```

It runs `lake exe cache get` and `lake build` (every module), then:

* `AxiomAudit.lean`: 449 `#print axioms` lines, every named result of the proof. PASS needs every one to report
  only standard axioms, and the set of reported names to equal the set listed.
* `PlantedSorry.lean`: a planted `sorry` that the audit must report as `sorryAx`, so the audit is shown able to fail.
* `controls/StatementPlant.lean`: 144 wrong statements, each reusing a real proof, that must fail at exactly the
  expected lines. `controls/StatementPlantTrue.lean` has the same 144 with the right hypotheses and must compile
  (`lake env lean controls/StatementPlantTrue.lean`).
* `MANIFEST.sha256`: every checked file hashes to the shipped bytes.

It writes `CHECK_RESULT.json` and exits 0 only on PASS.

Statement fidelity: `bash controls/fidelity.sh` checks the vendored atlas-lean file against its sha256 pin, cuts each
statement from it (never retyped), elaborates it in atlas-lean's own context with our proof, checks that one-token
mutations of each statement fail, and checks that the statement in `PartitionsJensen/Target.lean` equals the cut text.
