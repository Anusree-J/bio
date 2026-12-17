# Contents & Catalogue Map

A complete map of active manuscripts, real-world open-source patient audits, and deliberately killed hypotheses.

---

## 1. Active Preprints (`preprints/`)

| ID | Discipline | Title | Key Tools / Data | Verification | Files |
|---|---|---|---|---|---|
| `001` | Rare Neurogenetic Disease | Characterization of an endogenous intron-2 alternative 5' splice donor in *SPEN* and computational design of a steric-blocking ASO | AlphaGenome, GTEx (345/345 brains), ENCODE Nanopore, GTEx v10 sQTLs, ViennaRNA, gnomAD v4 | Astra 6.3 `ADVANCE` · Opus `REVISE` (fixes applied) · Zenodo [`25334298`](https://doi.org/10.5281/zenodo.25334298) | [README](preprints/001_spen_radio_tartaglia/README.md) · [PDF](preprints/001_spen_radio_tartaglia/preprint.pdf) · [MD](preprints/001_spen_radio_tartaglia/preprint.md) |
| `002` | Rare Pediatric Epilepsy | Computational design of an exon 11–12 junction-spanning antisense gapmer targeting *GLUD1* `c.1493C>T` (`p.Ser498Leu`) | AlphaGenome, GTEx/ENCODE BAMs, PDB (`1L1F`/`1HWZ`/`2QK9`), Ensembl Compara (`10/10` Ser498), ViennaRNA | Astra 6.3 `ADVANCE` · Opus `REVISE` (fixes applied; ortholog check passed) · Zenodo [`25336279`](https://doi.org/10.5281/zenodo.25336279) | [README](preprints/002_glud1_hiha_epilepsy/README.md) · [PDF](preprints/002_glud1_hiha_epilepsy/preprint.pdf) · [MD](preprints/002_glud1_hiha_epilepsy/preprint.md) |
| `003` | Rare Pediatric Epilepsy | Genome-Wide Natural Poison Exon Atlas & Mouse-Identical (`20/20`) TANGO ASO (`NBEA_ACC_SHIFTM4`) in *NBEA* | AlphaGenome 5-mode brain, Snaptron GTEx/SRAv3h, GENCODE v47 (`385,659` transcripts), gnomAD v4.1 | 3 rounds Astra 6.3 sign-off · Published Zenodo [`25233775`](https://doi.org/10.5281/zenodo.25233775) | [README](preprints/003_nbea_poison_exon_atlas/README.md) · [PDF](preprints/003_nbea_poison_exon_atlas/preprint.pdf) · [MD](preprints/003_nbea_poison_exon_atlas/preprint.md) |
| `004` | Pan-Cancer Signaling | Pan-Cancer Benchmarking of AlphaFold Kinome (1,073 CPTAC Tumors) & `AKT2 → PARD3 Ser1178` | AlphaFold Kinome (`57,699` 3D predictions), CPTAC (10 cancers), DecryptM (*Science* 2023), STRING | 2 rounds Claude Opus review · Published Zenodo [`25301351`](https://doi.org/10.5281/zenodo.25301351) | [README](preprints/004_pancancer_kinome_pard3/README.md) · [PDF](preprints/004_pancancer_kinome_pard3/preprint.pdf) · [MD](preprints/004_pancancer_kinome_pard3/preprint.md) |
| `005` | Oncology / Isoform Regulation | Isoform-Selective Pharmacological Induction of `CLDN18.2` in Pancreatic & Gastric Cancer | AlphaGenome, CellGemma, Tahoe-100M, TCGA, CPTAC-PDAC | Published GitHub + Zenodo [`24771650`](https://doi.org/10.5281/zenodo.24771650) | [README](preprints/005_cldn18_isoform_sensitization/README.md) · [PDF](preprints/005_cldn18_isoform_sensitization/preprint.pdf) · [MD](preprints/005_cldn18_isoform_sensitization/preprint.md) |

---

## 2. Real-World Open-Source Patient Vaccine Audits (External PRs)

| Project | Contribution | External Link | Outcome |
|---|---|---|---|
| **PopVax / Yash Bindal** | Read-only raw-BAM audit of Lead Design #3 catching 4 compromised splice targets (including `HLA-B → HLA-C*01:02` germline bug) & 4 off-tumor-risk CTAs | [popvax/yash#12](https://github.com/popvax/yash/pull/12) | **Merged** — cited on 9 of 10 antigen changes in manufacturing-locked Lead Design #4 |
| **Alexander Young (`youngcrc`)** | Multi-sample raw-BAM & proteomics audit verifying omitted truncal stop-loss neoantigen `PRKDC p.*4129Gext*14` (`0/14` Swiss-Prot self-matches) and intact Class-I HLA | [AlexTISYoung/youngcrc#1](https://github.com/AlexTISYoung/youngcrc/pull/1) | **Open** (submitted 2026-12-10) |

---

## 3. Selected Killed / Dropped Hypotheses (Transparent Negative Ledger)

Over 90% of hypotheses screened by this pipeline were killed before wet-lab spend. Representative examples:

| Dropped Candidate | Disease / Area | Primary Reason Killed |
|---|---|---|
| `KMT2D` LoF → Gemcitabine / Cytarabine | Pan-cancer synthetic lethality | Killed by 23,680-patient MSK-CHORD 2024 clinical audit (`0` survival benefit in `n = 2,997` post-Gemcitabine patients, `Adj HR = 1.105, p = 0.46`) |
| `BPTF` & `NFIX` & `TSC2` splice ASOs | Rare neurogenetic disorders | Killed by independent Astra 6.3 audits (prior-art/switch-exon overlap, `0.017%` fetal cortex WT-skipping risk, or `±1-nt` activity cliff) |
| `GSK3B → SETD1A Ser267` | Epilepsy kinome switch | Killed: undetected in `0/5` adult CPTAC cohorts including GBM |
| `Roflumilast` → `PDE4B` | Lumbar spinal stenosis | Killed: `3.1×–3.8×` free PDE4B exposure deficit, `0` GWAS signal, failed Bonferroni |
| `Tofacitinib` generic | Hidradenitis suppurativa | Killed: active RCT (`NCT06707246`) already underway |
| `ZFYVE26` exon 27 ASO | Spastic paraplegia | Killed: `19/20` pre-mRNA splice-donor off-target in `SLX4` |
