# Exact least prime factors and exceptional classes for Wu's conjectures on (2^{2^n}+1)2^{2^{2^n}}-1

**Authors:** Haobo Ma, Wenlin Zhang

For Chai Wah Wu's Conjectures 1–4 in OEIS A227244, revision 54, FORMULA (10 July 2026), we extend the bounds proved by Schott (23 October 2019) and Wu (10 July 2026) to exact least-prime-factor formulas, including all excluded classes. The values are 101 on 20n+16, 47 on 220n+8, and 149 on 72n+32 outside n≡2 (mod 5) and n≡18 (mod 55), where they are 101 and 47, respectively. On 168n+43 the value is 59 except at n≡26 (mod 55), where it is 47. A periodicity lemma and finite modular tables prove these formulas. We also characterize all indices with value 11 and extend Fried's (2025) Fermat-number counterexample to an exact criterion for Cloitre's totient condition.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24410622](https://doi.org/10.5281/zenodo.24410622)
- Concept DOI: [https://doi.org/10.5281/zenodo.24410621](https://doi.org/10.5281/zenodo.24410621)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [wu-a227244-progressions](https://mathesis-omega-research.apps.chrono-ai.fun/papers/wu-a227244-progressions?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Exact least prime factors and exceptional classes for Wu's conjectures on (2^{2^n}+1)2^{2^{2^n}}-1. Mathesis, version 3. https://doi.org/10.5281/zenodo.24410622

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ec1e94b3ab1ae33ea4f94d5484df26d748e2175e/D5/S3/Arith/Primes/WuA227244ConjectureThree.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ec1e94b3ab1ae33ea4f94d5484df26d748e2175e/D5/S3/Arith/Primes/WuA227244ConjectureThree.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ec1e94b3ab1ae33ea4f94d5484df26d748e2175e/D5/S3/Arith/Primes/WuA227244ConjectureThree.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ec1e94b3ab1ae33ea4f94d5484df26d748e2175e/D5/S3/Arith/Primes/WuA227244ConjectureThree.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ec1e94b3ab1ae33ea4f94d5484df26d748e2175e/D5/S3/Arith/Primes/WuA227244ConjectureThree.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
