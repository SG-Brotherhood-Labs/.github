# SG Brotherhood Labs

Independent research group for reproducible verification of public scientific claims.

## What we aim to check

- **Identity** — stable identifiers and SHA-256 hashes for inputs and results.
- **Reproducibility** — declared commands, code, environments and tolerances.
- **Evidence** — raw results, conditions and negative or inconclusive outcomes.
- **Limits** — what a check does and does not establish.

## Public audits

- [AlphaFold crambin model v6 vs PDB 1CNR](https://github.com/SG-Brotherhood-Labs/alphafold-crambin-audit) — a small known-good reproducibility pilot against a sequence-matched experimental reference.
- [MODNAP 2026: reproduction of two AlphaFold 3 failure-case RMSDs](https://github.com/SG-Brotherhood-Labs/modnap-2026-recheck) — exact PyMOL rerun of the published 6ZW3 and 3BSU values, with outlier-refinement, precision and source-consistency notes.
- [SkillsBench skill-lift reanalysis: recheck](https://github.com/SG-Brotherhood-Labs/skillsbench-lift-recheck) — independent recompute of arXiv:2611.33943v3's 8,769-trial accounting: the paired sample rebuilt from the raw exports, the 100,000-draw permutation null rerun (all 83 p-values exact), and the controlled grader checks rerun; one sentence quotes a pre-v3 timeout count (385/387; the v3 tables give 419/421).

## Capability demonstrations

- [Exact lookup, not similarity: a near-miss demonstration](https://github.com/SG-Brotherhood-Labs/exact-lookup-nearmiss) — a synthetic 1,000-record corpus: exact identity lookup returns no record for a one-character variant where a character-ngram similarity baseline returns a top-1, with contestable membership certificates and three rejected tamper tests.

## Contact

Open an issue in this repository.

This organization is independent of AlphaFold, DeepMind, RCSB PDB, the SkillsBench authors, and the other public databases whose data we examine.
