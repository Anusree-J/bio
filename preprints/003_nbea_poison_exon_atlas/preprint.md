# A Genome-Wide Natural Poison Exon Atlas across Haploinsufficient Human Diseases Identifies an Ultraconserved, Mutation-Agnostic TANGO Antisense Target in *NBEA*

**Anusree Jayakrishnan**¹

¹Independent Researcher · ORCID: `0009-0003-2373-7849`  
*Correspondence: jayakrishnananusree@gmail.com*

<div class="abstract-block">
<div class="abstract-label">Abstract</div>

Haploinsufficiency (`ClinGen HI = 3`) causes more than 300 severe autosomal Mendelian disorders in which patients retain one intact wild-type allele producing ~50% of normal protein. Steric-blocking antisense oligonucleotides (ASOs) that mask naturally occurring nonsense-mediated mRNA decay (NMD) "poison exons" (Targeted Augmentation of Nuclear Gene Output, TANGO) can redirect non-productive pre-mRNA into full-length functional protein in a mutation-agnostic manner, as clinically validated for *SCN1A* exon 20N (*zorevunersen*) in Dravet syndrome. However, hundreds of ultra-rare haploinsufficient neurodevelopmental disorders remain systematically unexamined. Here, we construct a genome-wide Natural Poison Exon Atlas intersecting all 319 autosomal ClinGen `HI = 3` Mendelian disease genes with 7,041 internal NMD cassette exons mined across 20,065 protein-coding genes in GENCODE v46. Enforcing strict pure-NMD isoform purity (zero overlap with any `protein_coding` transcript), canonical `AG..GT` splice dinucleotides, reading-frame premature termination codons (PTCs) ≥55 nt upstream of the final exon–exon junction, human brain RNA-seq verification (Snaptron GTEx v2 and SRAv3h), multi-mode *in silico* AlphaGenome Human Brain (`UBERON:0000955`) steric-block simulations, 100-vertebrate conservation (`phyloP100way`/`phastCons100way`), and three sequential rounds of independent computational re-verification narrowed 7,041 exons to one Tier-1A lead: an ultraconserved 106-bp poison exon in *NBEA* (Neurobeachin; `chr13:35095996–35096101(+)`, MANE Select `ENST00000379939.7`), causative for *NBEA*-related neurodevelopmental disorder with early-onset generalized epilepsy (NEDEGE; `HI = 3`, `TS = 0`). This exon introduces an in-frame `TGA` PTC 7,278 nt upstream of the final exon–exon junction, exhibits 97.95% human–mouse sequence identity (143/146 bp) with a conserved mouse `TGA` PTC (`mm39 chr3:55950415–55950560(-)`), and is supported across 2,931 GTEx human brain samples (8.52% steady-state pooled PSI) and 23,549 SRAv3h human RNA-seq samples (including primary human Purkinje neurons). A 5-tile 2'-MOE/PS ASO micro-walk across the 3' acceptor identifies two thermodynamically accessible co-lead 20-nt oligos—`NBEA_ACC_SHIFTP2` (`5'-TTTCCAACTCCCCTAGATAC-3'`) and `NBEA_ACC_SHIFTM4` (`5'-ACTCCCCTAGATACAAAGGC-3'`)—predicting +71.6% to +72.7% canonical productive junction boost (+51.1% / +23.2% under neutral sequence replacement; +68.9% under 2-bp `AG→CC` disruption) with zero cryptic splice hops (`>0.003` floor), zero `20/20`, `19/20`, and `18/20` off-targets across all 385,659 spliced human transcripts in GENCODE v47, zero protein-coding GRCh38 genomic (`≤1`-mismatch) off-targets, 99.9987% universal patient coverage in gnomAD v4.1 (`max AF = 1.3 × 10⁻⁵`), and `20/20` (100%) human–mouse identity enabling direct *in vivo* preclinical testing of the exact human drug in `Nbea+/-` mice. Together, these findings define a reproducible computational prioritization framework and a ready-to-execute 6–8 week wet-lab validation protocol in `NBEA+/-` human cortical neurons.

</div>

<div class="keywords"><strong>Keywords:</strong> poison exon · nonsense-mediated mRNA decay (NMD) · antisense oligonucleotide (ASO) · TANGO · <em>NBEA</em> · Neurobeachin · NEDEGE · haploinsufficiency · AlphaGenome · splice switching</div>

<div class="page1-footnote">
<em>Preclinical computational research (Research Use Only); not intended for clinical use or patient management. All analysis scripts, processed JSON tables, figure scripts, and independent verification logs are openly archived under the MIT License (<code>poison-exon-atlas</code>).</em>
</div>

<div class="page-break"></div>

## 1. Introduction

Over 300 autosomal human Mendelian disorders are driven by haploinsufficiency (`ClinGen HI = 3`), wherein heterozygous loss-of-function (LoF) variants leave a single functional wild-type allele unable to supply sufficient protein for normal neurodevelopment or synaptic homeostasis [1]. In central nervous system (CNS) diseases, mutation-specific RNA therapeutics—such as N-of-1 splice-switching antisense oligonucleotides (ASOs) targeting individual deep-intronic cryptic exons—typically address only one to a few patients per drug, creating prohibitive development economics for ultra-rare genetic epilepsies [2].

**Targeted Augmentation of Nuclear Gene Output (TANGO)** bypasses this N-of-1 constraint by targeting **naturally occurring, alternatively spliced NMD-inducing cassette exons ("poison exons")** encoded on the *wild-type* allele [3, 4]. Steric-blocking 2'-O-methoxyethyl phosphorothioate (2'-MOE/PS) ASOs hybridize across the poison exon's 3' acceptor or 5' donor splice site, preventing spliceosomal recognition and redirecting pre-mRNA flux into productive, full-length mRNA and protein. Because the target resides on the intact wild-type copy, a single ASO is **mutation-agnostic** and can theoretically treat ~100% of haploinsufficient patients regardless of their individual LoF variant. The clinical feasibility of this strategy is demonstrated by **zorevunersen (STK-001)**, an intrathecal 2'-MOE/PS ASO blocking ultraconserved exon 20N in *SCN1A* for Dravet syndrome, which produced durable seizure reduction in Phase 1/2a trials and progressed to global Phase 3 testing [3–5], alongside clinical and preclinical TANGO programs targeting *OPA1*, *SYNGAP1* [6], and *PCCA*.

Commercial TANGO pipelines have understandably focused on higher-prevalence haploinsufficiencies (*SCN1A*, *SYNGAP1*, *OPA1*), leaving hundreds of recently characterized, ultra-rare CNS haploinsufficiencies systematically unexamined. One notable example is ***NBEA*-related neurodevelopmental disorder with or without early-onset generalized epilepsy (NEDEGE)**, formally established as a Mendelian disease gene by Mulhern et al. in 2018 [7]. *NBEA* (Neurobeachin, `13q13.3`) encodes a large (~327 kDa) brain-enriched A-kinase anchor protein (AKAP) required for post-Golgi vesicle trafficking and postsynaptic neurotransmitter receptor clustering [8]. Heterozygous LoF mutations in *NBEA* (`ClinGen HI = 3`, `TS = 0`; 156 Pathogenic/Likely Pathogenic variants currently cataloged in ClinVar) cause early-onset generalized epilepsy, developmental delay, and autism spectrum features, with zero approved disease-modifying therapies.

Here, we construct a genome-wide **Natural Poison Exon Atlas** across all 319 autosomal ClinGen `HI = 3` genes, integrating GENCODE v46/v47 transcriptomics, primary human brain RNA-seq (GTEx v2 and SRAv3h), sequence-to-function human-brain splice modeling (AlphaGenome [10]), thermodynamic RNA folding (`ViennaRNA`), mathematically exhaustive spliced-transcriptome specificity scanning, human population constraint (gnomAD v4.1), mouse ortholog conservation, and three rounds of independent computational re-verification to isolate an unclaimed, ultraconserved, mutation-agnostic TANGO ASO target in *NBEA*.

---

## 2. Results

### 2.1 Genome-Wide Discovery of Pure-NMD Poison Exons Across 319 ClinGen `HI = 3` Genes

We curated all **319 autosomal definitive haploinsufficient (`HI = 3`) Mendelian disease genes** from the ClinGen GRCh38 Dosage Sensitivity catalog (December 14, 2026 release), comprising 185 CNS, 10 retinal, 11 hepatic, and 113 systemic/cardiac genes. Independently, we scanned all 20,065 protein-coding genes in GENCODE v46 to extract strictly internal NMD-annotated cassette exons (20–500 bp) embedded wholly within canonical coding introns of each gene's MANE Select transcript. This genome-wide scan recovered **7,041 natural NMD poison exons across 3,857 genes**, automatically recapturing 6/6 published positive controls (*SCN1A* exon 20N `chr2:166007230–166007293(-)` 64 bp, *SYNGAP1*, *OPA1*, *PCCA*, *SRSF3*, and *TRA2B*) (**Figure 1a**).

Intersecting these 7,041 exons with `HI = 3` CNS/Retina/Liver genes and excluding 56 genes with documented clinical or academic TANGO prior art left **233 novel poison exons across 92 genes**. Enforcing a **strict pure-NMD filter**—discarding any exon overlapping *any* alternative `protein_coding` transcript in GENCODE v46—eliminated 42 isoform-ambiguous exons, retaining **143 pure-NMD coding-intron poison exons**. Quantifying junction support strictly in **Snaptron GTEx v2 Human Brain (`SMTS:Brain`, 2,931 samples)** and reconstructing exact MANE Select reading frames from UCSC GRCh38 DNA confirmed **30 strictly verified pure-NMD human-brain poison exons** with canonical `AG..GT` splice dinucleotides and an in-frame or frameshift PTC ≥55 nt upstream of the final exon–exon junction (**Figure 1a**).

<div class="figure-block">
<img src="figures/fig1_discovery_funnel_and_atlas.png" alt="Figure 1" />
<div class="caption"><strong>Figure 1 | Genome-wide discovery funnel and audited finalist landscape.</strong> <strong>(a)</strong> Sequential attrition from 7,041 GENCODE v46 internal NMD cassette exons across 319 autosomal ClinGen <code>HI = 3</code> Mendelian disease genes down to a single Tier-1A <code>ADVANCE</code> lead (<em>NBEA</em>). <strong>(b)</strong> Comparison of audited <code>HI = 3</code> CNS poison-exon finalists and clinical positive control (<em>SCN1A</em> exon 20N) by 100-vertebrate exon conservation (<code>phyloP100way</code>) versus AlphaGenome Human Brain canonical productive junction boost (%), colored by independent verification disposition.</div>
</div>

### 2.2 AlphaGenome Human Brain *In Silico* TANGO Calibration & Multi-Mode Stress Testing

To distinguish genuinely redirectable regulatory switches from low-flux or cryptic-hopping-prone exons, we simulated steric-blocking ASO perturbation across the **top 15 distinct novel `HI = 3` CNS genes** alongside clinical benchmark ***SCN1A* exon 20N** in **AlphaGenome Human Brain (`UBERON:0000955`)** using 131,072-bp windows (`SPLICE_JUNCTIONS` and `RNA_SEQ`).

Positive control ***SCN1A* exon 20N** (`GTEx Brain PSI = 23.40%`, `AlphaGenome WT Brain PSI = 64.88%`) calibrated consistently across three orthogonal perturbation modes at its 3' acceptor: 20-nt `N`-mask steric occlusion (`+347.9%` canonical boost), 20-nt strand-aware neutral `"ACACCA"` replacement (`+318.0%`), and 2-bp `AG→CC` splice-dinucleotide disruption (`+357.4%`), all with **zero cryptic hops**.

Across the 15 novel `HI = 3` CNS genes, AlphaGenome sharply separated six strong responders (*SON*, *NBEA*, *TSC2*, *PTCH1*, *SRRM2*, *KMT2E*) from nine weak responders (*ASXL1*, *KMT5B*, *BRPF1*, *SETD2*, *STAG1*, *SATB2*, *PTEN*, *FGFR1*; canonical boost `<10%`). Three-way perturbation robustness and 100-vertebrate conservation (`phyloP100way`/`phastCons100way`) immediately downgraded two fragile hits (**Table 1**, **Figure 1b**): *TSC2* (`chr16:2060953–2061039(+)`), which is primate-specific (`phastCons100way = 0.000`, `phyloP = -0.65`) and perturbation-fragile (`+66.0%` `N`-mask vs. `+6.9%` `ACACCA`), and *SRRM2* (`chr16:2768505–2768599(+)`), which flipped negative (`-9.8%`) with a cryptic splice hop under 2-bp splice disruption.

| Gene | Disease (`HI / TS`) | Poison Exon (GRCh38) | Brain PSI (GTEx / AG) | 3-Way AG Boost (`N` / `ACACCA` / `2-bp`) | 100-Vert `phyloP` / `phastCons` | Final Disposition | Decisive Verification Finding |
|---|---|---|---:|---|---:|---|---|
| **[POS] *SCN1A*** | Dravet (`3 / 0`) | `chr2:166007230–166007293(-)` | `23.4% / 64.9%` | `+348% / +318% / +357%` (`0` hops) | `3.87 / 1.00` | **CALIBRATED CONTROL** | Clinical Phase-3 benchmark (*zorevunersen*) |
| ***NBEA*** | **NEDEGE (`3 / 0`)** | **`chr13:35095996–35096101(+)`** | **`8.52% / 12.67%`** | **`+72.7% / +23.2% / +68.9%` (`0` hops `>0.003`)** | **`3.62 / 1.00`** | **`ADVANCE` (Tier-1A)** | **Cleared all computational, exhaustive v47, GRCh38 & audit gates** |
| *SON* | ZTTK (`3 / 0`) | `chr21:33572551–33572630(+)` | `12.35% / 36.94%` | `+205% / +201% / +205%` (`0` true hops) | `5.23 / 1.00` | **HELD (`REVISE`)** | Prior 2025 ASO patent (`US20250034569A1`) & tandem poison exon |
| *KMT2E* | ODLURO (`3 / 0`) | `chr7:105108544–105108658(+)` | `4.23% / 1.90%` | `+22.3% / +21.5% / +23.0%` (`0` hops) | `2.03 / 1.00` | **HELD (`REVISE`)** | Modest recoverable flux (`+22%`); lower priority than *NBEA* |
| *PTCH1* | Gorlin (`3 / 0`) | `chr9:95474012–95474143(-)` | `59.88% / 3.50%` | `+41.0% / +41.1% / +41.4%` (`0` hops) | `0.94 / 0.70` | **KILLED (`KILL`)** | Likely known dominant-negative exon 12b [9]; poor CNS route fit |
| *TSC2* | TSC2 (`3 / 0`) | `chr16:2060953–2061039(+)` | `7.13% / 3.61%` | `+66.0% / +6.9% / +22.2%` | `-0.65 / 0.00` | **DOWNGRADED** | Primate-specific (`phastCons = 0.000`) & perturbation-fragile |
| *SRRM2* | MRD72 (`3 / 0`) | `chr16:2768505–2768599(+)` | `18.71% / 6.87%` | `+23.6% / +20.3% / -9.8%` (`1` hop) | `3.79 / 1.00` | **DOWNGRADED** | Negative flip + cryptic hop under 2-bp splice disruption |

*Table 1. Audited ClinGen `HI = 3` CNS poison-exon finalists, clinical positive control (*SCN1A* exon 20N), and independent computational verification dispositions.*

### 2.3 Independent Computational Re-Verification Eliminated Three False Leads

To mitigate confirmation bias, all four remaining finalists (*SON*, *NBEA*, *PTCH1*, *KMT2E*) underwent three sequential rounds of independent computational re-verification reconstructing GENCODE v46/v47 exons, reading-frame PTCs, ClinGen triplosensitivity (`TS`) scores, ASO complementarity, and patent/literature prior art (Methods):

1. ***PTCH1* was disqualified (`KILL`):** Independent literature verification matched `chr9:95474012–95474143(-)` to previously characterized *PTCH1* exon 12b, whose truncated protein exhibited dominant-negative Hedgehog activity in reporter assays [9]; furthermore, intrathecal CNS delivery misses Gorlin syndrome's primary non-CNS tumor burden.
2. ***SON* was held (`REVISE`):** Despite a `+205%` AlphaGenome boost and `phyloP = 5.23`, patent verification identified a published 2025 ASO application (`US20250034569A1`, Table 2) already disclosing *SON* upregulation in ZTTK syndrome, alongside a secondary tandem poison exon complicating single-switch redirection.
3. ***NBEA* cleared every subsequent computational gate (`ADVANCE`):** Independent reconstruction confirmed zero coding-transcript overlap (`0/25` *NBEA* protein-coding transcripts), exact `TGA` PTC (`chr13:35096066–35096068`, `7,278 nt` upstream of the final junction), and `HI = 3 / TS = 0` status, while redirecting optimization from *NBEA*'s AT-rich 5' donor (`30%` GC) to its chemically favorable 3' acceptor (`45–50%` GC). Subsequent closure rounds enforced a 10× stricter cryptic-hop floor (`>0.003`, `8.9%` of WT `0.0336`), 3.1 Gb GRCh38 full-genome intronic specificity, and a mathematically exhaustive pigeonhole `3×6-mer` scan across all **385,659 spliced human transcripts in GENCODE v47**.

### 2.4 Characterization of the *NBEA* Ultraconserved Poison Exon and Human–Mouse Ortholog

The *NBEA* poison exon (`chr13:35095996–35096101(+)`, 106 bp) sits inside canonical coding intron `chr13:35070853–35098296` of MANE Select `ENST00000379939.7` (**Figure 2a**). Inclusion introduces an in-frame `TGA` PTC at `chr13:35096066–35096068` (7,278 nt upstream of the final exon–exon junction).

- **Primary Human Brain & Neural RNA-seq:** Across **2,931 GTEx v2 Human Brain samples**, the exon shows balanced entering/exiting junction support (`616` left / `685` right reads vs. `6,983` canonical skips; **`8.52%` steady-state pooled PSI**). Across **Snaptron SRAv3h**, it is observed in **23,549 (left-arm) / 24,582 (right-arm) human RNA-seq samples**, including **2,310 samples with ≥5 reads on both arms**, reaching `100%` inclusion in primary human single Purkinje neurons (`ENCODE ENCBS228OGR`, `L = 64, R = 54, C = 0`).
- **100-Vertebrate & Mouse Ortholog Conservation:** Across 100 vertebrates, the exon scores **`phastCons100way = 1.000`** and **`phyloP100way = 3.616` (max `5.991`; `±20 bp` flanks `3.675`)**—on par with *SCN1A* exon 20N (`3.872 / 1.000`). Ensembl `LASTZ_NET` pairwise alignment maps the orthologous element directly into mouse *Nbea* (`mm39 chr3:55950415–55950560(-)`) with **`97.95%` identity (143/146 bp across exon + `±20 bp` flanks)** and **100% conservation of both splice dinucleotides and the exact in-frame `TGA` stop codon** (**Figure 2b**).
- **Population Constraint & Prior-Art Whitespace:** Across gnomAD v4.1 (~800,000+ genomes/exomes), **zero common SNPs** occur inside either co-lead ASO binding site (`max AF = 0.000013`), yielding **`99.9987%` universal patient coverage**. Direct NCBI PubMed E-utilities queries returned `0` papers for `NBEA` + `"poison exon"` and `0` papers for `NBEA` + `("antisense oligonucleotide" OR TANGO OR "splice-switching")`; the sole `NBEA + NMD` record (`PMID: 37808736` / `PMC12077378`) studied translocation-induced NMD in fibroblasts and did not investigate this exon.

<div class="figure-block">
<img src="figures/fig2_nbea_mechanism_and_ortholog.png" alt="Figure 2" />
<div class="caption"><strong>Figure 2 | <em>NBEA</em> poison-exon architecture, TANGO mechanism, and human–mouse conservation.</strong> <strong>(a)</strong> Schematic of the 106-bp pure-NMD poison exon inside <em>NBEA</em> (<code>ENST00000379939.7</code>) and steric occlusion of the invariant <code>AG</code> 3' splice acceptor by a 20-nt 2'-MOE/PS ASO. <strong>(b)</strong> Exact human (<code>GRCh38 chr13</code>) versus mouse (<code>mm39 chr3</code>) alignment (97.95% identity, 143/146 bp) showing <code>20/20</code> (100%) human–mouse identity across both co-lead ASO target sites and 100% conservation of the internal <code>TGA</code> stop codon.</div>
</div>

### 2.5 5-Tile ASO Micro-Walk Identifies Two Zero-Off-Target, Thermodynamically Open Co-Leads

To optimize pre-mRNA accessibility, splice-redirection potency, and genome-wide specificity jointly, we evaluated a 5-tile 20-nt 2'-MOE/PS micro-walk (`shifts -6, -4, -2, 0, +2`) across the *NBEA* 3' acceptor (`chr13:35095996`) integrating `ViennaRNA` McCaskill partition-function folding (201-nt local window), exhaustive GENCODE v47 spliced-transcriptome scanning, 3.1 Gb GRCh38 GGGenome scanning, and exact-window AlphaGenome stress testing (**Table 2**, **Figure 3**).

The centered tile (`shift = 0`) contained a `19/20` intronic off-target in protein-coding gene *POMP*, whereas `shift = -6` and `shift = -2` each showed 1 cryptic hop (`>0.003`) under `"ACACCA"` replacement. Two flanking tiles emerged as clean, zero-off-target **co-lead candidates**:

1. **`NBEA_ACC_SHIFTP2` (`shift = +2`, `5'-TTTCCAACTCCCCTAGATAC-3'`, `chr13:35095988–35096007(+)`):** `45.0%` GC, completely unstructured (**`self-fold ΔG = 0.00 kcal/mol`**), accessible target (`p_unpaired = 0.432`), strong duplex (`-35.1 kcal/mol`), **`+71.6%` (`N`-mask) and `+51.1%` (`ACACCA`) canonical boost with `0 / 0` cryptic hops (`>0.003`)**, **`0 / 0 / 0`** (`20/20`, `19/20`, `18/20`) off-targets across all 385,659 spliced GENCODE v47 transcripts, and **`0`** protein-coding GRCh38 (`≤1`-mismatch) off-targets.
2. **`NBEA_ACC_SHIFTM4` (`shift = -4`, `5'-ACTCCCCTAGATACAAAGGC-3'`, `chr13:35095982–35096001(+)`):** `50.0%` GC, highest target accessibility (`p_unpaired = 0.455`), strongest duplex (**`-37.2 kcal/mol`**), **`+72.7%` (`N`-mask) and `+23.2%` (`ACACCA`) canonical boost with `0 / 0` cryptic hops (`>0.003`)**, **`0 / 0 / 0`** off-targets across all 385,659 spliced GENCODE v47 transcripts and NCBI RefSeq RNA (`RID=J1P78MR2016`), and **`0`** protein-coding GRCh38 (`≤1`-mismatch) off-targets (only 1-mismatch non-coding unprocessed pseudogenes *NBEAP1*/*NBEAP4*).

Both co-leads share **`20/20` (100%) sequence identity with mouse *Nbea***, enabling direct *in vivo* preclinical evaluation of the exact human drug in `Nbea+/-` mouse models without surrogate-oligo redesign.

| Tile ID | ASO Sequence (`5'→3'`) | GC% | `p_unpaired` | Self / Duplex ΔG (kcal/mol) | Exhaustive v47 (`20/19/18`) | GRCh38 Coding `19/20` | AG Boost (`N` / `ACACCA`) | Hops (`>0.003`) | Selection |
|---|---|---:|---:|---:|---:|---|---|---:|---|
| `SHIFTM6` | `TCCCCTAGATACAAAGGCAA` | 45% | `0.402` | `-1.10 / -35.5` | `0 / 0 / 0` | `None` | `+74.2% / +0.3%` | `0 / 1` | Backup |
| **`SHIFTM4`** | **`ACTCCCCTAGATACAAAGGC`** | **50%** | **`0.455`** | **`-1.10 / -37.2`** | **`0 / 0 / 0`** | **`None`** | **`+72.7% / +23.2%`** | **`0 / 0`** | **CO-LEAD #1** |
| `SHIFTM2` | `CAACTCCCCTAGATACAAAG` | 45% | `0.456` | `0.00 / -34.0` | `0 / 0 / 1` | `None` | `+72.3% / +19.4%` | `0 / 1` | Backup |
| `SHIFTP0` | `TCCAACTCCCCTAGATACAA` | 45% | `0.451` | `0.00 / -35.8` | `0 / 0 / 0` | *POMP* (1) | `+72.0% / +37.2%` | `0 / 0` | Disfavored (*POMP*) |
| **`SHIFTP2`** | **`TTTCCAACTCCCCTAGATAC`** | **45%** | **`0.432`** | **`0.00 / -35.1`** | **`0 / 0 / 0`** | **`None`** | **`+71.6% / +51.1%`** | **`0 / 0`** | **CO-LEAD #2** |

*Table 2. 5-tile 20-nt 2'-MOE/PS micro-walk across the `NBEA` 3' acceptor (`chr13:35095996(+)`). Both co-leads have `0` `GGGG`, `0` CpGs, `20/20` human–mouse identity, and `99.9987%` gnomAD v4.1 patient coverage.*

<div class="figure-block">
<img src="figures/fig3_nbea_microwalk_validation.png" alt="Figure 3" />
<div class="caption"><strong>Figure 3 | 5-tile <em>NBEA</em> 3' acceptor micro-walk validation.</strong> <strong>(a)</strong> AlphaGenome Human Brain canonical productive junction boost (%) under 20-nt <code>N</code>-mask and neutral <code>ACACCA</code> replacement, compared against 2-bp <code>AG→CC</code> disruption (+68.9%). Asterisks mark 1 cryptic hop (&gt;0.003) under <code>ACACCA</code>. <strong>(b)</strong> <code>ViennaRNA</code> target unpaired probability (<code>p_unpaired</code>), ASO self-fold ΔG, duplex ΔG, and mathematically exhaustive GENCODE v47 (385,659 transcripts) <code>20/19/18</code> off-target counts.</div>
</div>

---

## 3. Discussion, Limitations, and Wet-Lab Validation Protocol

This work shows that pairing genome-wide pure-NMD poison-exon mining with deep-learning splice-redirection modeling, exhaustive transcriptome specificity proofs, and independent adversarial verification isolates high-confidence, mutation-agnostic TANGO leads in neglected rare diseases while rigorously eliminating false leads (*PTCH1*, patented *SON*, fragile *TSC2*/*SRRM2*).

### Explicit Experimental Uncertainties
Four key uncertainties cannot be resolved *in silico* and are explicitly retained as wet-lab pass/fail gates:
1. **Endogenous neuronal pre-NMD flux:** Steady-state adult brain inclusion (`8.52%`) underestimates pre-mRNA inclusion due to NMD degradation, but paired `SMG1i` or `UPF1`-KD RNA-seq in human cortical neurons has not yet directly quantified NMD-sensitive fold-increase.
2. **Productive mRNA vs. splice redirection:** AlphaGenome `SPLICE_JUNCTIONS` strongly predicts canonical redirection (`+23%` to `+73%`), whereas coding-exon `RNA_SEQ` coverage varies across perturbation modes (`1.034×` `N`-mask, `1.021×` `AG→CC`, `0.976×` `ACACCA`) because sequence-to-function models do not explicitly simulate translation-dependent NMD turnover.
3. **Full-length Neurobeachin (~327 kDa) protein rescue:** Demonstrating ≥1.4× full-length NBEA protein rescue in heterozygous `NBEA+/-` human cortical neurons is the decisive translational milestone.
4. **Modified-ASO accessibility and pseudogene monitoring:** Actual 2'-MOE/PS cellular uptake, target RNA accessibility, and any off-target impact on 1-mismatch non-coding pseudogenes (*NBEAP1*/*NBEAP4*) must be profiled by bulk RNA-seq.

### Proposed 6–8 Week Wet-Lab Proof-of-Concept Protocol (~$8k–$18k)
1. **Neuronal NMD-Flux Check (2 weeks):** Treat WT and CRISPR-engineered `NBEA+/-` human iPSC-derived cortical neurons (or differentiated SH-SY5Y/LUHMES neurons) with `SMG1i` (0.3–1 µM) vs. DMSO for 6–24 h; measure `NBEA` poison-exon PSI by RT-PCR/ddPCR (**Pass:** ≥2× PSI increase).
2. **Co-Lead ASO Dose-Response (4–6 weeks):** Deliver HPLC-purified 2'-MOE/PS **`NBEA_ACC_SHIFTP2`** and **`NBEA_ACC_SHIFTM4`** (10–300 nM, 48–72 h) vs. scrambled 2'-MOE/PS control in `NBEA+/-` human cortical neurons. Quantify poison-exon skipping and cryptic splicing (RT-PCR + amplicon-seq), canonical `NBEA` mRNA (RT-qPCR), full-length ~327 kDa Neurobeachin protein (Western blot / targeted PRM-MS), and transcriptome-wide off-targets (RNA-seq) (**Pass:** ≥70% poison-exon suppression, `<5%` cryptic splicing, and ≥1.4× full-length NBEA protein rescue, $p < 0.05$).
3. **Direct *In Vivo* Translation:** Because both co-leads share `20/20` identity with mouse *Nbea*, winning oligos can move directly into intracerebroventricular (ICV) dosing in `Nbea+/-` mice with zero surrogate redesign.

---

## 4. Methods

- **ClinGen & GENCODE v46 Mining:** ClinGen GRCh38 Dosage Sensitivity (`HI = 3`, `TS` scores; Dec 14, 2026) intersected with GENCODE v46 (`gencode.v46.annotation.gtf.gz.feather`) internal NMD cassette exons (20–500 bp) inside MANE Select coding introns (`scripts/01`–`05`). Strict pure-NMD required zero overlap with any `protein_coding` exon. Reading-frame PTCs and `AG..GT` dinucleotides were verified from UCSC GRCh38 DNA (`scripts/06`).
- **Primary Human RNA-seq:** Snaptron GTEx v2 (`SMTS:Brain`, 2,931 samples) and SRAv3h (`scripts/04`, `05`, `11`). Pooled PSI was computed as `0.5 × (J_left + J_right) / [0.5 × (J_left + J_right) + J_canon]`.
- **AlphaGenome *In Silico* TANGO Simulation:** DeepMind AlphaGenome `predict_sequence` (`SEQUENCE_LENGTH_100KB = 131,072 bp`, `UBERON:0000955` Human Brain, `SPLICE_JUNCTIONS` + `RNA_SEQ`) evaluated 20-nt `N`-mask, strand-aware 20-nt `"ACACCA"` replacement, and 2-bp `AG→CC`/`GT→CC` disruption (`scripts/07`, `08`, `10`, `16`). Strict cryptic-hop filtering excluded annotated `protein_coding` introns and flagged any non-canonical junction gaining `>0.003` (`8.9%` of *NBEA* WT `0.0336`) within `±20 kb`.
- **Thermodynamics, Specificity, Constraint & Orthologs:** `ViennaRNA 2.8.0` (`RNA.fold_compound.pf()` over 201-nt local window; `RNA.fold`, `RNA.duplexfold`); mathematically exhaustive pigeonhole `3×6-mer` `≤2`-mismatch scan across all 385,659 spliced human transcripts (`562,010,008 nt`) in GENCODE v47 (`scripts/14`, `16`); NCBI `blastn-short` (`refseq_rna`, `txid9606`, `RID=J1P78MR2016`); GGGenome 3.1 Gb GRCh38 `≤1`-mismatch scan (`scripts/12`, `16`); UCSC `phyloP100way`/`phastCons100way` (`scripts/09`); gnomAD v4.1 GraphQL API and Ensembl `LASTZ_NET` human–mouse alignment (`scripts/18`).
- **Independent Computational Re-Verification:** Three sequential adversarial verification rounds were executed using `codex exec` (`gpt-6.3-astra`) independently reconstructing GENCODE v46/v47 annotations, PTC positions, ClinGen `TS` scores, ASO complementarity, and patent/literature prior art (`outputs/astra63_audit_*.md`).

---

## 5. Back Matter

- **Data and Code Availability:** All analysis scripts (`scripts/01`–`19`), processed JSON datasets (`data/`), figure-generation scripts, and independent verification reports (`outputs/`) are openly available under the MIT License in the `poison-exon-atlas` repository (GitHub / Zenodo DOI to be added upon repository publication).
- **Author Contributions:** A.J. conceived the study, directed the computational discovery and adversarial verification workflow, interpreted all results, and wrote the manuscript.
- **Competing Interests:** The author declares no competing financial or non-financial interests.
- **Funding:** This work received no external funding.
- **Ethics & Research Use Statement:** All analyses used publicly available, de-identified reference genomes and summary-level RNA-seq databases (GENCODE, ClinGen, GTEx/Snaptron, gnomAD, Ensembl). Outputs from AlphaGenome are strictly for Research Use Only.

---

## References

1. Riggs ER, Andersen EF, Cherry AM, et al. Technical standards for the interpretation and reporting of constitutional copy-number variants / ClinGen Dosage Sensitivity Map. *Genet Med.* 2020;22(2):245–257.
2. Kim J, Hu C, Moufawad El Achkar C, et al. Patient-customized oligonucleotide therapy for a rare genetic disease. *N Engl J Med.* 2019;381(17):1644–1652.
3. Lim KH, Han Z, Jeon HY, et al. Antisense oligonucleotide modulation of non-productive alternative splicing upregulates gene expression. *Nat Commun.* 2020;11:3501.
4. Han Z, Chen C, Christiansen A, et al. Antisense oligonucleotides increase *Scn1a* expression and reduce seizures and SUDEP incidence in a mouse model of Dravet syndrome. *Sci Transl Med.* 2020;12(558):eaaz6100.
5. Carvill GL, Engel KL, Ramamurthy A, et al. Aberrant inclusion of a poison exon causes Dravet syndrome and related *SCN1A*-associated genetic epilepsies. *Am J Hum Genet.* 2018;103(6):1022–1029.
6. Dawicki-McKenna JM, Felix AJ, Waxman EA, et al. Mapping PTBP2 binding in human brain identifies *SYNGAP1* as a target for therapeutic splice switching. *Nat Commun.* 2023;14:2628.
7. Mulhern MS, Stumpel C, Stong N, et al. *NBEA*: Developmental disease gene with early generalized epilepsy phenotypes. *Ann Neurol.* 2018;84(5):788–795. (`PMID: 30269351`)
8. Nair R, Lauks J, Jung S, et al. Neurobeachin regulates neurotransmitter receptor trafficking to synapses. *J Cell Biol.* 2013;200(1):61–80.
9. Nagao K, Toyoda M, Takeuchi-Inoue K, et al. Identification of a novel alternative splicing isoform of *PTCH1* (exon 12b). *Biochem Biophys Res Commun.* 2005;337(3):838–845. (`PMID: 16934747`)
10. Avsec Z, Latysheva N, Cheng J, et al. AlphaGenome: advancing regulatory variant effect prediction with a unified DNA sequence model. *bioRxiv / Google DeepMind.* 2025.
