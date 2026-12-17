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

| ID | Area | Finding | Summary |
|---|---|---|---|
| `001` | Rare Disease (ASO) | [**Endogenous *SPEN* intron-2 alternative donor & `SPEN-A5-0`**](preprints/001_spen_radio_tartaglia/preprint.pdf) | Across `345/345` GTEx human brains, `46.3%` of *SPEN* exon `2→3` splicing is diverted into an ultraconserved NMD-targeted donor; designed a `0/0` off-target steric-blocking ASO for Radio–Tartaglia syndrome. |
| `002` | Rare Disease (ASO) | [**Exon 11–12 junction gapmer `GLUD1-G10` for *GLUD1* `c.1493C>T`**](preprints/002_glud1_hiha_epilepsy/preprint.pdf) | Canonical exon `11→12` splicing is `99.98%` preserved in brain despite `c.1493C>T` at `-2`, enabling a junction-spanning `RNase H1` gapmer with `0/0/0` genomic hits that spares WT *GLUD1* and *GLUD2*. |
| `003` | Rare Disease (ASO) | [**Natural poison exon atlas & *NBEA* TANGO ASO**](preprints/003_nbea_poison_exon_atlas/preprint.pdf) | Screened `319` haploinsufficient diseases against `7,041` natural poison exons and designed a `0/0/0` off-target, `20/20` mouse-identical ASO (`NBEA_ACC_SHIFTM4`) for *NBEA* pediatric epilepsy. |
| `004` | Oncology / Signaling | [**Pan-cancer AlphaFold Kinome benchmark & `AKT2 → PARD3 Ser1178`**](preprints/004_pancancer_kinome_pard3/preprint.pdf) | Benchmarked `57,699` AlphaFold Kinome 3D predictions across `1,073` CPTAC human tumors, showing physical PPI scaffolding boosts accuracy and identifying an acute `MK-2206`-sensitive `PARD3 S1178` polarity/EMT switch. |
| `005` | Oncology / Isoforms | [**Isoform-selective `CLDN18.2` sensitization in PDAC & gastric cancer**](preprints/005_cldn18_isoform_sensitization/preprint.pdf) | Integrated AlphaGenome, CellGemma, Tahoe-100M, TCGA, and CPTAC to identify lung-sparing pharmacological strategies that selectively upregulate `CLDN18.2` over `CLDN18.1`. |

---

## How the results were produced

Across ~3 weeks of intensive autonomous and human-guided runs in **Google Antigravity**, over 100 rare-disease and oncology hypotheses were screened against primary public human data (GTEx, ENCODE long-read brain RNA-seq, ClinVar, gnomAD v4, CPTAC, TCGA, Tahoe-100M, DecryptM *Science* 2023, PDB, and FDA NDA clinical pharmacology reviews).

Every finalist was then handed to **independent, zero-confirmation-bias adversarial reviewers** across separate model families (**Astra 6.3** and **Claude Opus**) whose sole mandate was to break it on biology, off-targets, human expression, PK/PD margins, or prior art—and every reviewer claim was then re-checked against raw files and live APIs (e.g., Ensembl Compara, GTEx v10). **Over 90% of initial candidates were deliberately killed** (documented in [`CONTENTS.md`](CONTENTS.md)).

---

## Versions, licensing, and citations

We will preserve the public release history of this collection in [`history.md`](history.md). Corrections, wet-lab readouts (positive or negative), and revisions will be recorded transparently.

To cite an individual manuscript, use the BibTeX block in its `preprints/<id>/README.md` directory. Analyses derived from **AlphaGenome** (`https://alphagenome.google/terms`), **GENCODE** (`https://www.ebi.ac.uk/about/terms-of-use`), and **AlphaFold Kinome** (`CC BY-NC 4.0`) are strictly for **non-commercial scientific research** (see [`LICENSE`](LICENSE)).
