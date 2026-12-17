# Readme

This repository contains open-science computational biology manuscripts and pre-registered wet-lab protocols produced by an independent researcher using **Google Antigravity (Gemini 4 Neon / Carbon)**, **AlphaGenome**, **AlphaFold Kinome**, and **CellGemma**, cross-checked against primary human genomics, proteomics, and structural biology datasets.

This collection includes work at different stages of verification:
- **Published computational preprints** (with Zenodo DOIs and reproducible archives)
- **New rare-disease therapeutic manuscripts** (independently audited across three model families and ready for Phase-1 wet-lab falsification)
- **Real-world patient bioinformatics audits** (open-source GitHub PRs on personalized cancer vaccine designs, including one merged into a manufacturing-locked design)

**All therapeutic candidates in `preprints/` are computational and pre-wet-lab.** None represent clinical or dosing recommendations. Some unvalidated hypotheses may fail at the bench; we publish our negative controls, caveats, and >90% killed hypotheses alongside our survivors so the community can inspect every claim directly.

In our view, these manuscripts are best understood as open, falsifiable research packages rather than finished clinical claims. Everything here is released with **zero patent restrictions** for academic and non-commercial scientific collaboration. We defer completely to the biomedical community on matters of credit, precedence, and concurrent work.

---

## Navigating the collection

- Use the **[manuscript & contribution map](CONTENTS.md)** to browse all 5 manuscripts, 2 real-world patient vaccine audits, and our transparent log of killed/dropped leads.
- The **[`preprints/`](preprints/)** directory contains individual manuscripts (Markdown and PDF), plain-English summaries, and BibTeX citation blocks.
- Release updates and corrections are tracked in **[`history.md`](history.md)**.

### Findings at a glance

| ID | Area | Finding | Finding & Potential Impact |
|---|---|---|---|
| `001` | Rare Disease | [**Radio–Tartaglia syndrome (`SPEN`) — single RNA drug design**](preprints/001_spen_radio_tartaglia/preprint.pdf) | **Radio–Tartaglia syndrome** is caused by missing one working copy of *SPEN*, a gene too large for standard gene therapy. Healthy human brains naturally waste nearly half (`46%`) of *SPEN*'s RNA in a dead-end splice trap; blocking that trap with one short RNA drug could boost healthy *SPEN* protein for patients regardless of their specific mutation. |
| `002` | Rare Disease | [**`HI/HA` syndrome (`GLUD1`) — precision RNA "scissors" for epilepsy**](preprints/002_glud1_hiha_epilepsy/preprint.pdf) | In **Hyperinsulinism–Hyperammonemia (`HI/HA`) syndrome**, standard medication fixes blood sugar, yet up to 64% of children still suffer seizures from an overactive mutant brain enzyme. Targeting the unique stitched RNA seam created after splicing lets a precision RNA drug cut only the faulty copy while leaving the healthy copy intact. |
| `003` | Rare Disease | [**`NBEA`-related childhood epilepsy (NEDEGE) — blocking an RNA self-destruct switch**](preprints/003_nbea_poison_exon_atlas/preprint.pdf) | **NEDEGE (`NBEA` haploinsufficiency)** causes severe childhood epilepsy and developmental delay. The *NBEA* gene contains a natural "poison" segment that makes brain cells destroy part of their own RNA; blocking it with a short RNA drug could raise healthy *NBEA* levels across patients, and the exact 20-letter target is 100% identical in mice (`mm39`). |
| `004` | Cancer | [**Breast cancer (`PARD3`) & benchmarking AlphaFold Kinome in real tumors**](preprints/004_pancancer_kinome_pard3/preprint.pdf) | Testing 57,000 AlphaFold Kinome predictions across 1,073 real human tumors showed that adding physical protein-interaction data consistently improves accuracy — and uncovered a previously unknown **basal-like breast cancer** invasion switch (`AKT2 → PARD3`) that shuts off within 60 minutes under clinical AKT drugs. |
| `005` | Cancer | [**Pancreatic & stomach cancer — turning on `CLDN18.2` without lung toxicity**](preprints/005_cldn18_isoform_sensitization/preprint.pdf) | Many **pancreatic and stomach tumors** have too little `CLDN18.2` on their surface for targeted antibody or CAR-T therapies to work. We mapped drug combinations that selectively turn on the tumor version (`CLDN18.2`) while keeping the lung version (`CLDN18.1`) off — potentially expanding eligibility for existing targeted therapies. |

---

## How the results were produced

Across ~3 weeks of intensive autonomous and human-guided runs in **Google Antigravity**, over 100 rare-disease and oncology hypotheses were screened against primary public human data (GTEx, ENCODE long-read brain RNA-seq, ClinVar, gnomAD v4, CPTAC, TCGA, Tahoe-100M, DecryptM *Science* 2023, PDB, and FDA NDA clinical pharmacology reviews).

Every finalist was then handed to **independent, zero-confirmation-bias adversarial reviewers** across separate model families (**Astra 6.3** and **Claude Opus**) whose sole mandate was to break it on biology, off-targets, human expression, PK/PD margins, or prior art—and every reviewer claim was then re-checked against raw files and live APIs (e.g., Ensembl Compara, GTEx v10). **Over 90% of initial candidates were deliberately killed** (documented in [`CONTENTS.md`](CONTENTS.md)).

---

## Versions, licensing, and citations

We will preserve the public release history of this collection in [`history.md`](history.md). Corrections, wet-lab readouts (positive or negative), and revisions will be recorded transparently.

To cite an individual manuscript, use the BibTeX block in its `preprints/<id>/README.md` directory. Analyses derived from **AlphaGenome** (`https://alphagenome.google/terms`), **GENCODE** (`https://www.ebi.ac.uk/about/terms-of-use`), and **AlphaFold Kinome** (`CC BY-NC 4.0`) are strictly for **non-commercial scientific research** (see [`LICENSE`](LICENSE)).
