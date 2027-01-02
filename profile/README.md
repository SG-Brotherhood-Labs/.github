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
- [SkillsBench skill-lift reanalysis: recheck](https://github.com/SG-Brotherhood-Labs/skillsbench-lift-recheck) — full recheck of arXiv:2611.33943v3's 8,769-trial accounting: sample rebuilt from raw exports, permutation null, controlled grader checks, static-audit counts and gating/held-out reruns all reproduce; one stale pre-v3 timeout sentence (385/387 vs 419/421).
- [Nature 2022 proteomics workbook: t-test and FDR recheck](https://github.com/SG-Brotherhood-Labs/nature-2022-proteomics-ttest-recheck) — re-derived from Supplementary Table 3: all 17,286 T.TEST formulas are type 1 (paired), no BH/FDR formula exists, and 16,759 cached P values equal the paired t-test, not the stated unpaired test.
- [Nature 2022 social-competition ANOVA: F(1,24)=2.06 vs p=0.002](https://github.com/SG-Brotherhood-Labs/nature-2022-social-competition-fstat-recheck) — the printed F with df (1,24) gives an exact upper-tail P of 0.1641; P=0.002 would need F≈12.02. Re-analysis of the released source data: no pair ids, so F(1,24) is not reconstructible; ordinary ANOVA F(1,682)=3.37, p=.067.
- [Nature 2024 ecDNA Table S1: impossible 95% CI for KIRC](https://github.com/SG-Brotherhood-Labs/nature-2024-ecdna-ci-recheck) — 9/739 with 95% CI printed "5.6-2.3"; exact Clopper–Pearson is 0.56–2.30. The only Table S1 row whose CI excludes its own point estimate.
- [Nature 2026 DUSTY emulator: global normalisation before the train/test split](https://github.com/SG-Brotherhood-Labs/nature-2026-common-envelope-emulator-leakage-recheck) — code-level recheck of the reported leakage: min/max over all grid rows at lines 229–230, random_split at 236; same order in the r1 script.
- [Nature 2023 cardiogenic-control F statistics: three inconsistent P values](https://github.com/SG-Brotherhood-Labs/nature-2023-cardiogenic-fstat-recheck) — F(2,24)=1.531 printed P=0.024 has exact P=0.2367; F(1,12)=5.69 with P=0.0035 has exact P=0.0344; F(1,12)=0.11 with P=0.91 has exact P=0.7459; the control row reproduces.

## Capability demonstrations

- [Exact lookup, not similarity: a near-miss demonstration](https://github.com/SG-Brotherhood-Labs/exact-lookup-nearmiss) — a synthetic 1,000-record corpus: exact identity lookup returns no record for a one-character variant where a character-ngram similarity baseline returns a top-1, with contestable membership certificates and three rejected tamper tests.

## Contact

Open an issue in this repository.

This organization is independent of AlphaFold, DeepMind, RCSB PDB, the SkillsBench authors, and the other public databases whose data we examine.
