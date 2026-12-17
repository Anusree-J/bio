# Characterization of an endogenous intron-2 alternative 5' splice donor in *SPEN* and computational design of a steric-blocking antisense oligonucleotide

**Author:** Anusree Jayakrishnan  
**Affiliation:** Independent Researcher  
**Date:** December 17, 2026  
**License:** CC BY-NC 4.0 (Non-commercial research; incorporates AlphaGenome and GENCODE non-commercial research predictions)  
**Preprint note:** This manuscript reports computational analyses and a pre-registered experimental validation protocol. No wet-lab or clinical efficacy is claimed.

---

## Abstract

Heterozygous loss-of-function variants in *SPEN* cause Radio–Tartaglia syndrome (`OMIM #619312`), an autosomal-dominant neurodevelopmental disorder in which `116/118` (`98.3%`) pathogenic or likely pathogenic small variants in ClinVar are truncating (`ClinGen HI = 3`). Because the canonical *SPEN* coding sequence spans `10,995 bp` (`3,664` amino acids; `402 kDa`), it exceeds standard adeno-associated virus packaging limits, motivating investigation of endogenous transcript-regulation mechanisms that might increase expression from the intact wild-type allele.

Using bulk human brain RNA-seq (`Snaptron gtexv2`, `n = 345` depth-qualified donors; `SRAv3h`) and ENCODE adult human cortex Oxford Nanopore long-read sequencing, we examined an annotated, evolutionarily conserved (`phastCons100way = 1.000`, `phyloP100way = 7.263`) alternative 5' splice donor located `1,259 bp` downstream of the canonical exon 2 donor (`chr1:15,874,396 (+)`, GRCh38). This alternative donor introduces an in-frame `TAA` stop codon `11,714 nt` upstream of the final exon–exon junction and accounts for a median `46.34%` (95% CI `45.20%–48.12%`) of exon `2→3` junction reads across adult human brain donors (`9,329` alternative vs. `10,530` canonical reads in GTEx). Across four ENCODE cortical Nanopore libraries (`6` canonical vs. `2` alternative reads), one full-length read (`ENCFF041KSY`, `13,476 nt`, `MAPQ = 60`) chains all `14` splice junctions from the canonical exon-1 promoter through the alternative donor to exon 15, while FANTOM5 and AlphaGenome brain CAGE signals argue against an internal promoter (`~100×` below the canonical TSS). Querying GTEx v10 (`Brain_Cortex`, `Brain_Frontal_Cortex_BA9`, `Brain_Cerebellum`) identified `0` brain sQTLs for *SPEN* (`ENSG00000065526.10`).

We computationally evaluated `20-nt` steric-blocking `2'-O-methoxyethyl` phosphorothioate (`2'-MOE/PS`) antisense oligonucleotides tiling this donor. Lead candidate `SPEN-A5-0` (`5'-ACATACCAACCTTTTCCAAG-3'`, `chr1:15,874,386–15,874,405 (+)`, `40%` GC, `0` CpG, self-fold `0.0`, homodimer `+0.7 kcal/mol`) has `0` exact, `0` single-mismatch, and `0` single-indel off-target matches across GRCh38 and `385,659` GENCODE v47 spliced transcripts, and covers `>99.997%` of haplotypes in gnomAD v4 (`max ancestry AF = 1.20 × 10⁻⁵`). In AlphaGenome human brain DNA-substitution masking, predicted alternative donor usage decreases by `99.98%–99.99%` (`0.332031` to `0.000058` / `0.000035`), whereas predicted canonical exon `2→3` gain differs between output heads (`+4.88%` on basewise dense `SPLICE_SITE_USAGE` vs. `+25.02%` on sparse `SPLICE_JUNCTIONS`). We also report a verified `0/0` backup tile (`SPEN-A5-6`: `5'-CAACCTTTTCCAAGTGTGGA-3'`), exclude the `+3` tile due to a `1`-indel deep-intronic match in `SOX5`, and define a pre-registered Phase-1 cellular validation protocol using RT-ddPCR (including intron-2 retention) and targeted PRM-MS quantification of full-length `402-kDa` SPEN.

---

## 1. Introduction

*SPEN* (`ENSG00000065526`, encoding the `3,664`-residue nuclear transcriptional corepressor SHARP/MINT) participates in Notch/RBPJ repression and XIST-mediated X-chromosome inactivation. Heterozygous truncating variants in *SPEN* cause Radio–Tartaglia syndrome (`OMIM #619312`), presenting with developmental delay, intellectual disability, hypotonia, characteristic craniofacial features, and a female-specific blood DNA-methylation episignature [1]. In ClinVar, `116/118` (`98.3%`) pathogenic or likely pathogenic small variants in *SPEN* are truncating, establishing haploinsufficiency (`ClinGen HI = 3, TS = 0`) as the primary mechanism.

Because the *SPEN* coding sequence (`10,995 bp`) exceeds the packaging capacity of recombinant AAV vectors, modulation of endogenous pre-mRNA splicing from the intact wild-type allele represents a plausible alternative to gene replacement. A recent transcriptome-wide survey of neurodevelopmental-disorder genes catalogued *SPEN* among `521` prioritized candidate genes harboring non-productive splicing events [2], but no specific *SPEN* oligonucleotide design, long-read phasing analysis, or specificity audit has been reported. Here, we characterize the intron-2 alternative 5' splice donor of *SPEN* across human brain transcriptomes and present a computationally audited steric-blocking antisense oligonucleotide design and experimental validation plan.

---

## 2. Methods

### 2.1 Human Brain Splicing, Long-Read Phasing, and Promoter Assessment
Junction read counts across human brain tissues were queried via `Snaptron` (`gtexv2`, `n = 345` depth-qualified brain donors; `SRAv3h`). Full-length transcript architecture was assessed in four ENCODE adult human prefrontal cortex Oxford Nanopore cDNA/dRNA BAM files (including `ENCFF041KSY`). Potential internal transcription initiation was evaluated using FANTOM5 human brain CAGE tracks and AlphaGenome brain CAGE predictions. Common cis-acting splicing quantitative trait loci (sQTLs) in `Brain_Cortex`, `Brain_Frontal_Cortex_BA9`, and `Brain_Cerebellum` were queried via the GTEx v10 REST API (`ENSG00000065526.10`). Evolutionary conservation was extracted from UCSC `phastCons100way` and `phyloP100way`.

### 2.2 In Silico Splice Perturbation, Thermodynamics, and Specificity
Steric donor blockade was approximated in AlphaGenome (`v1`, human brain tracks) using `20×N` and neutral `ACACCA` sequence substitutions across `chr1:15,874,386–15,874,405 (+)`, inspecting both basewise dense `SPLICE_SITE_USAGE` and sparse `SPLICE_JUNCTIONS` outputs. Oligonucleotide self-folding, homodimer formation, and target accessibility (`500-nt` context) were computed with `ViennaRNA 2.8.0` (`RNAfold`, `RNAduplex`, `RNAup -b`). Whole-genome (`GRCh38`, `≤1` mismatch or `≤1` indel) and spliced-transcriptome (`385,659` GENCODE v47 transcripts) specificity scans were performed across the lead and flanking tiles (`-6, -3, 0, +3, +6`). Population variant frequencies across the target footprint were retrieved from `gnomAD v4`.

---

## 3. Results

### 3.1 Intron-2 Alternative 5' Donor Usage in Adult Human Brain
Across `345/345` (`100%`) depth-qualified GTEx human brain donors, the `+1,259 bp` intron-2 alternative 5' splice donor (`chr1:15,874,396→15,876,201`) accounts for a median `46.34%` (95% CI `45.20%–48.12%`) of exon `2→3` junction reads (`9,329` alternative vs. `10,530` canonical reads; `SRAv3h`: `1,319,795` vs. `2,141,424`). The extended exon introduces an in-frame `TAA` stop codon `11,714 nt` upstream of the final exon–exon junction.

Across four ENCODE adult human cortex Oxford Nanopore libraries, `6` reads supported the canonical exon `2→3` junction and `2` supported the alternative donor, including one intact `13,476-nt` molecule (`ddb866c9-578b-4309-9e13-e60c9e631a9d`, `MAPQ = 60`) chaining all `14` splice junctions from the canonical exon-1 promoter through the `+1,259 bp` donor to exon 15. Brain CAGE signals across the `1,259-nt` extension were `~100×` lower than at the canonical exon-1 TSS, arguing against an internal promoter. The `20-nt` target region is highly conserved (`phastCons100way = 1.000`, `phyloP100way = 7.263`), and GTEx v10 reports `0` brain sQTLs for *SPEN* across Cortex, Frontal Cortex (BA9), and Cerebellum.

### 3.2 Computational Splice-Block Modeling and Oligonucleotide Selection
In AlphaGenome human brain predictions, substituting the `20-nt` target window reduced dense `SPLICE_SITE_USAGE` at `chr1:15,874,395` from `0.332031` to `0.000058` (`20×N`, `-99.98%`) and `0.000035` (`ACACCA`, `-99.99%`). Predicted canonical exon `2→3` gain differed across model heads: basewise dense `SPLICE_SITE_USAGE` increased by `+4.88%` (`0.800781` to `0.839844`, `N`) and `+4.39%` (`0.835938`, `AC`), whereas sparse `SPLICE_JUNCTIONS` increased by `+25.02%` (`0.209051` to `0.261362`, `N`) and `+24.44%` (`0.260142`, `AC`). Because neural splicing usage heads are not strictly flux-conserving and approximate steric blockade via DNA substitution, both figures are reported as bounds rather than point predictions.

| Tile | Sequence (`5'→3'`) | GC / CpG | Self-fold / Homodimer (`kcal/mol`) | GRCh38 & GENCODE v47 (`≤1` edit) | Disposition |
|---|---|---|---|---|---|
| `SPEN-A5-0` (lead) | `ACATACCAACCTTTTCCAAG` | `40%` / `0` | `0.0` / `+0.7` | `0` off-targets | **Primary candidate** |
| `SPEN-A5-6` (backup) | `CAACCTTTTCCAAGTGTGGA` | `45%` / `0` | `-2.2` / `-8.8` | `0` off-targets | **Backup (monitor dimer)** |
| `SPEN-A5+3` | `AGGACATACCAACCTTTTCC` | `45%` / `0` | `-0.2` / `-3.0` | `1`-indel deep intron of `SOX5` (`chr12:24,016,732`) | **Excluded** |

For `SPEN-A5-0`, `ViennaRNA RNAup -b` (`500-nt` context) yielded net binding energy `ΔG_total = -24.52 kcal/mol` (`ΔG_duplex = -32.31`, `ΔG_open = +7.76`), indicating favorable net hybridization despite substantial local RNA secondary structure. In `gnomAD v4`, the maximum ancestry allele frequency across the `20-nt` footprint is `1.20 × 10⁻⁵` (`>99.997%` haplotype coverage).

---

## 4. Proposed Experimental Validation (Phase-1)

- **Cellular models:** Isogenic CRISPR `SPEN +/-` human cells and/or `1–2` consented Radio–Tartaglia patient fibroblast lines (which retain intact X-chromosome inactivation). Contiguous proximal `1p36` deletions in ClinVar span ≥ 1.45 Mb (`≥114` genes) and should be used solely as an allele-purity control rather than a clinical coverage model.
- **Reagents and delivery:** HPLC-purified fully `2'-MOE/PS` `SPEN-A5-0`, backup `SPEN-A5-6`, composition-matched scramble, and a positive-control splice-switching ASO delivered by nucleofection or `1–10 µM` gymnotic uptake (`n ≥ 6` biological replicates), with cellular ASO uptake verification.
- **Primary and secondary readouts (72 h RNA; 5–7 d protein):** (1) Absolute RT-ddPCR measuring canonical exon `2→3`, `+1,259` alternative donor, **intron-2 retention**, and distal exon `14→15`; (2) **Targeted C-terminal PRM-MS** as the primary quantitative readout for `402-kDa` full-length SPEN (supplemented by 3–8% Tris-Acetate immunoblotting); (3) Autoregulation control (`SPEN` knockdown/overexpression vs. alternative-donor ratio) and allele-specific X-escapee RNA-seq in female fibroblasts.
- **Pre-registered advancement criterion:** Advance to multi-line iPSC-derived cortical neuron testing if `SPEN-A5-0` produces a **≥ 20% increase in full-length wild-type `402-kDa` SPEN protein by PRM-MS** (*p* < 0.05 vs. scramble), supported by alternative-donor suppression without intron-2 retention, truncated-polypeptide stabilization, or overshoot above `100%` diploid wild-type levels.

---

## 5. Limitations and Discussion

1. **Flux conservation and autoregulation:** The divergence between dense (`+4.88%`) and sparse (`+25.02%`) AlphaGenome canonical gains, together with extreme sequence conservation (`phyloP = 7.263`), raises the possibility that the intron-2 event participates in homeostatic autoregulation or that donor occlusion could induce intron-2 retention. Both hypotheses are directly tested by the intron-2 retention amplicon and `SPEN` KD/OE arm in Phase-1.
2. **NMD sensitivity and isoform complexity:** Two public emetine-treatment datasets showed reduced alternative-donor fractions (potentially reflecting direct splicing effects of emetine), and `ENST00000487496.1` is abundantly annotated in GTEx brain. Direct measurement of full-length `402-kDa` protein is therefore designated as the primary endpoint.
3. **Dosage ceiling and translational boundaries:** Overexpression of *Spen*/*Nito* impairs axon outgrowth in *Drosophila* [3], and no postnatal *Spen* restoration study exists in mammals; structural craniofacial and cardiac features of Radio–Tartaglia syndrome are not expected to be postnatally reversible. Prior to *in vivo* work, a `2`-mismatch (`18/20`) steric off-target screen and an acute mouse ICV tolerability study are required.

---

## Data Availability & Licensing

All computational scripts, raw output tables, independent adversarial audit logs, and SHA-256 checksum manifests (`2,941` files) are archived openly for non-commercial inspection. Analyses using AlphaGenome (`https://alphagenome.google/terms`) and GENCODE (`https://www.ebi.ac.uk/about/terms-of-use`) are restricted to non-commercial scientific research.

## References

1. Radio FC, Pang K, Ciolfi A, et al. *SPEN* haploinsufficiency causes a neurodevelopmental disorder overlapping proximal 1p36 deletion syndrome with an episignature of X chromosomes in females. *Am J Hum Genet*. 2021;108(3):502–516. `PMID 33596411`.
2. Hu Y, et al. Alternative splicing-triggered mRNA decay informs splice-switching targets for neurodevelopmental disorders. *J Clin Invest*. 2026 (`JCI197271`).
3. Gu T, et al. *Spen* and *Nito* dosage balance regulates axon outgrowth in *Drosophila*. *Dev Biol*. 2017. `PMID 28916169`.
