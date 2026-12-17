# Computational design of an exon 11–12 junction-spanning antisense gapmer targeting *GLUD1* `c.1493C>T` (`p.Ser498Leu`)

**Author:** Anusree Jayakrishnan  
**Affiliation:** Independent Researcher  
**Date:** December 17, 2026  
**License:** CC BY-NC 4.0 (Non-commercial research; incorporates AlphaGenome and GENCODE non-commercial research predictions)  
**Preprint note:** This manuscript reports computational analyses and a pre-registered experimental validation protocol. No wet-lab or clinical efficacy is claimed.

---

## Abstract

Heterozygous gain-of-function variants in *GLUD1*, encoding mitochondrial glutamate dehydrogenase 1 (GDH), cause hyperinsulinism–hyperammonemia (`HI/HA`) syndrome (`OMIM #606762`) by impairing allosteric GTP inhibition [1]. Although oral diazoxide controls pancreatic hyperinsulinism, `38%–64%` of patients exhibit generalized, myoclonic-astatic, or atypical-absence epilepsy and neurodevelopmental impairment that can persist during documented euglycemia [2]. The most frequently submitted activating allele in ClinVar is `NM_005271.5:c.1493C>T` (`p.Ser498Leu` / mature `p.Ser445Leu`, `VCV000016122.26`; `9` *de novo* probands in Su et al. [3], `4` with epilepsy). Across `10/10` true mammalian Ensembl Compara *GLUD1* orthologs (`ENSG00000148672`), `Ser498` (`QDRISGASE`) is `100%` conserved.

Although `c.1493C>T` lies `2 nt` upstream of the 3' boundary of exon 11, AlphaGenome modeling across `7` human tissues (`98.03%–100.70%` canonical retention; `99.98%–100.15%` in adult brain), `4,735,631` canonical GTEx junction reads (`1,498,343` brain vs. `64` exon-11 skips), and `32` ENCODE brain BAM slices (`4,176` canonical, `0` skips) indicate that canonical exon `11→12` splicing is preserved across all `10/10` defined coding GENCODE v47 isoforms. Leveraging this mature splice junction across `4,286-bp` intron 11, we designed a `20-nt`, `0-CpG`, `50%` GC exon-junction `5mC-2'-MOE / DNA / 5mC-2'-MOE` phosphorothioate `RNase H1` gapmer (`GLUD1-G10`: `5'-GATGCACCCAATATCCTGTC-3'`, spanning `12 nt` of exon 11 and `8 nt` of exon 12). Because the two target halves are separated by `4.3 kb` in genomic DNA, `GLUD1-G10` has `0` exact, `0` single-substitution, and `0` single-indel contiguous matches across GRCh38 (`3.30 Gb`) and `0` non-*GLUD1* `≤1`-edit matches across `385,659` GENCODE v47 spliced transcripts (`gnomAD r4` max subgroup AF `1.93 × 10⁻⁴`). On wild-type *GLUD1*, position `10` introduces a central `rC • dA` mismatch that partitions the `RNase H1` DNA gap into `3 + 3` (`6-7-7`), `3 + 4` (`6-8-6`), or `4 + 4` (`5-9-6`) matched bases, while `2` mismatches (`positions 10, 15`) separate the target from human paralog *GLUD2*. Under binomial assembly of the GDH homohexamer (`PDB 1L1F`/`1HWZ`), achieving `≥80%` mutant knockdown with `<15%` wild-type loss increases pure GTP-inhibitable `WT₆` hexamers `18.0-fold` (`1.56%` to `28.1%`). We outline a pre-registered Phase-1 cellular validation protocol using patient lymphoblasts and dermal fibroblasts, incorporating two-site GTP-inhibitable-fraction enzymology, NMD-inhibited splicing controls, and cut-site-straddling nascent-RNA counterscreens for intronic `d = 2` matches (`KDM4C`, `PDZRN3`).

---

## 1. Introduction

Glutamate dehydrogenase 1 (*GLUD1*) is expressed across human brain (`GTEx` up to `226.48 TPM`; `587.6 nCPM` astrocytes, `56.5–59.2 nCPM` neurons), lymphoblastoid cell lines (`87.61 TPM`), and dermal fibroblasts (`111.71 TPM`). In `HI/HA` syndrome, heterozygous mutations in the GTP-binding/antenna domain relieve allosteric inhibition of GDH, driving leucine-stimulated insulin release and persistent hyperammonemia. Whereas diazoxide mitigates hypoglycemia, neurological morbidity remains frequent (`19/25` epilepsy cases persistent or new after hypoglycemia control in a recent cohort [2]). Because liver-specific *Glud1* deletion impairs ammonia detoxification in mice [4], hepatic (`GalNAc`) knockdown is contraindicated; any allele-selective oligonucleotide strategy must be restricted to the central nervous system while maintaining standard glycemic care.

---

## 2. Methods

### 2.1 Splicing Preservation, Conservation, and Structural Modeling
Canonical exon `11→12` splicing in the presence of `c.1493C>T` (`chr10:87,057,692 G>A`, minus strand) was evaluated using AlphaGenome (`v1`, three shifted `131,072-bp` windows across `7` human tissues), `Snaptron gtexv2` junction counts, and `32` ENCODE human brain BAM slices. Mammalian conservation at `Ser498` was audited via live Ensembl Compara ortholog alignments (`ENSG00000148672`). Inter-subunit antenna geometry and `RNase H1` heteroduplex contacts were inspected in `PDB 1L1F`, `1HWZ`, `6DHD`, and `2QK9`. Binomial homohexamer distributions were modeled across wild-type subunit fractions `f_WT`.

### 2.2 Gapmer Design, Thermodynamics, and Specificity
Candidate `20-nt` sequences tiling the spliced `Exon 11 | Exon 12` mutant junction (`5'-GACAGGATATTG|GGTGCATC-3'`) were screened against `GRCh38` (`hg38p.2bit`, `GGGenome hg38/1`), `385,659` GENCODE v47 spliced transcripts (`≤1` edit and `d = 2` intronic pre-mRNA scans), and `gnomAD r4`. Hybridization energetics across `150–300 nt` contexts were computed with `ViennaRNA 2.8.0` (`RNAup -b`).

---

## 3. Results

### 3.1 Preservation of Exon 11–12 Splicing and Ortholog Conservation
Across `7` human tissues in AlphaGenome, `c.1493C>T` retained `98.03%–100.70%` of wild-type canonical exon `11→12` splicing (`99.98%–100.15%` in adult brain; donor score `1.000`). In `Snaptron gtexv2`, `4,735,631` reads supported canonical splicing (`1,498,343` in brain vs. `64` exon-11 skips), and `32` ENCODE brain BAM slices contained `4,176` canonical alignments with `0` exon-11 skips. All `10/10` defined coding GENCODE v47 *GLUD1* isoforms include this junction.

Live Ensembl Compara alignment of `ENSG00000148672` confirmed that `10/10` true mammalian *GLUD1* orthologs (human, chimpanzee, gorilla, macaque, marmoset, *Cebus imitator*, cow, dog, mouse, rat) conserve `Ser498` (`QDRISGASE`). Five non-human NCBI `nt` `LOC` entries matching the mutant `20-mer` (`XM_017516583` et al.) represent primate *GLUD* retrogene paralogs rather than true *GLUD1* orthologs.

### 3.2 `GLUD1-G10` Architecture, Off-Target Profile, and Hexamer Stoichiometry
Lead sequence `GLUD1-G10` (`5'-GATGCACCCAATATCCTGTC-3'`, `50%` GC, `0` CpG, `0` GGGG, self-fold `0.00 kcal/mol`) yielded `0/0/0` (`0` exact, `0` 1-sub, `0` 1-indel) contiguous matches across `GRCh38` and `0` non-*GLUD1* `≤1`-edit matches across `385,659` GENCODE v47 transcripts. Because binding affinity remains high on both alleles (`RNAup` `150-nt` `ΔG_total = -28.76 kcal/mol` on mutant vs. `-23.74` on WT and `-20.85` on *GLUD2*), allele selectivity relies on `RNase H1` cleavage-rate discrimination via gap geometry rather than equilibrium binding alone. We therefore specify parallel testing of **`6-7-7`** (`3+3` WT split), **`6-8-6`** (`3+4`), and **`5-9-6`** (`4+4`), alongside `16-` and `18-nt` length variants (`5-10-5` leaves a `4+5` split meeting the `5-bp` `RNase H1` threshold and is retained solely as a potency comparator).

At `d = 2`, `GLUD1-G10` has a `17-nt` gap-intact intronic match in `KDM4C` (`chr9:7,078,161–7,078,180`, `RNAup -26.16 kcal/mol` at `300 nt`) and an intronic match in `PDZRN3` (`chr3:73,593,492–73,593,512`), plus `13` contiguous pre-mRNA bases across the exon 11 `+1G` donor; all three are built into mandatory Phase-1 counterscreens. Under binomial hexamer assembly, reducing mutant mRNA by `80%` with `<15%` WT loss (`f_WT = 0.8095`) increases pure `WT₆` hexamers `18.0-fold` (`1.56%` to `28.1%`; `25.4-fold` at `85%`/`10%`).

---

## 4. Proposed Experimental Validation (Phase-1)

- **Cells:** Phased constitutional heterozygous *GLUD1* `c.1493C>T` patient EBV-LCLs (`n ≥ 2` unrelated donors, excluding *in-trans* second loss-of-function alleles), matched WT LCLs, and primary human dermal fibroblasts (`PDZRN3 15.8`, `KDM4C 6.8`, `GLUD2 1.4 TPM`).
- **Panel and controls:** `GLUD1-G10` in `6-7-7`, `6-8-6`, `5-9-6`, `16/18-mer`, and `5-10-5` (potency comparator) `5mC-2'-MOE/PS` formats, alongside gapless `GLUD1-G10-Steric` (pre-mRNA donor control), a non-allele-selective intron-11 gapmer (compartment-penalty calibrator), `WT10` (noting its CpG), `MM5`, scramble, and vehicle. Treatment duration spans `≥2` GDH protein half-lives (verified by GDH immunoblot time course).
- **Readouts:** (1) Cell-free recombinant human `RNase H1` cleavage kinetics; (2) Allele-specific RT-ddPCR (with ASO spike-recovery control), **NMD-inhibited (`CHX`/`SMG1i`)** exon `10–13` splicing, cut-site-straddling nascent `KDM4C` and `PDZRN3` amplicons, and DNase-treated / `RT-minus` `GLUD2` ddPCR; (3) `340-nm` NADH GDH two-site GTP-inhibition curves (`0–5,000 nM` GTP ± `50 µM` ADP).
- **Pre-registered advancement criterion:** At a single tolerated concentration (`≥90%` viability), a lead architecture must achieve `≥80%` mutant `c.1493T` reduction with `<15%` WT `c.1493C` loss in the same well, `<2%` NMD-inhibited exon-11 skipping, no detectable `GLUD2` reduction, `<20%` nascent/mature `KDM4C`/`PDZRN3` depletion, and a statistically significant increase in the **within-batch GTP-inhibitable fraction of total GDH activity at fixed low GTP (`100 nM` / `500 nM`) and two-site low-IC₅₀ amplitude vs. same-plate vehicle** (avoiding pooled literature IC₅₀ absolutes and biphasic midpoint artifacts), while preserving `≥45%` WT ADP-stimulated Vmax.

---

## 5. Limitations and Discussion

1. **Hexamer composition–phenotype relationship and competing etiologies:** In a reported hemizygous `p.S445L` patient (`PMC5545170`) [5], plasma ammonia and clinical phenotype were comparable to heterozygotes despite a `7-fold` higher GDH `GTP IC₅₀`, suggesting systemic saturation; whether brain GDH flux exhibits steeper dose-sensitivity remains unproven. Additionally, chronic renal hyperammonemia and early hypoglycemic injury are competing seizure drivers that intrathecal knockdown would not address.
2. **Compartment penalty and astrocytic safety:** Because junction-spanning gapmers cannot cleave unspliced nuclear pre-mRNA, potency must be benchmarked against an intron-11 calibrator. Reducing astrocytic GDH (`587.6 nCPM`) to `45%–50%` carries a theoretical risk of impaired glutamate clearance; WT astrocyte glutamate-clearance and MEA assays, a `d ≤ 3` off-target scan (human and tox species), and acute mouse ICV tolerability testing are required prior to *in vivo* advancement.
3. **Cohort sizing:** Of `9` nucleotide-verified unrelated `c.1493C>T` probands in Su et al. [3], `4` had epilepsy and `0` have yet been documented with synchronized CGM+EEG euglycemic seizures; patient line acquisition and consenting represent the primary timeline bottleneck (`6–12` months prior to `4–6` weeks of bench execution).

---

## Data Availability & Licensing

All computational scripts, raw output tables, independent adversarial audit logs, and SHA-256 checksum manifests (`9,595` files) are archived openly for non-commercial inspection. Analyses using AlphaGenome (`https://alphagenome.google/terms`) and GENCODE (`https://www.ebi.ac.uk/about/terms-of-use`) are restricted to non-commercial scientific research.

## References

1. Stanley CA, Lieu YK, Hsu BYL, et al. Hyperinsulinism and hyperammonemia in infants with regulatory mutations of the glutamate dehydrogenase gene. *N Engl J Med*. 1998;338(19):1352–1357. `PMID 9571255`.
2. Rosenfeld E, et al. Neurological outcomes and persistent epilepsy in *GLUD1* hyperinsulinism–hyperammonemia syndrome. 2026. `PMC13173416`.
3. Su C, Liang XJ, Li WJ, et al. Clinical and molecular spectrum of glutamate dehydrogenase gene defects in 26 Chinese congenital hyperinsulinemia patients. *J Diabetes Res*. 2018. `PMC6165593`.
4. Karaca M, et al. Liver-specific *Glud1* deletion impairs hepatic ammonia detoxification. *Diabetes*. 2018. `PMID 30002133`.
5. MacMullen C, et al. Functional homozygosity for activating *GLUD1* `p.S445L` mutation. `PMC5545170`.
