# Resistome Analysis in Different Isolates of *Escherichia coli* Using QUAST and CARD RGI

## Overview
This project compares antimicrobial resistance (AMR) determinants across seven complete *Escherichia coli* genome assemblies (`EC01`–`EC07`) retrieved from NCBI BioProject `PRJNA728709`. Assembly contiguity was verified with QUAST, AMR-associated features were detected using CARD RGI (`Perfect` and `Strict` hits), and presence/absence patterns across isolates were visualized in Python (`pandas` and `matplotlib`).

---

## Research Question & Objectives
**Research Question:** How do curated AMR-associated determinants vary across complete *E. coli* genome assemblies from the same sequencing project?

**Objectives:**
1. Assess genome assembly contiguity and basic metrics for seven *E. coli* isolates using QUAST.
2. Screen each genome for high-confidence AMR determinants (`Perfect` and `Strict` `Best_Hit_ARO` hits) using CARD RGI.
3. Compare conserved core determinants versus isolate-specific accessory features across isolates.
4. Visualize per-isolate feature counts and gene presence/absence profiles using bar charts and heatmaps.

---

## Dataset & Selection Criteria
* **Source:** NCBI GenBank (`BioProject: PRJNA728709`, deposited by USDA)
* **Selection Criteria:** Complete-level *E. coli* assemblies selected from a single BioProject to maintain consistent sequencing and assembly methodology.
* **Download Date:** 27 November 2026

| Sample ID | Assembly Accession | BioSample | Strain | Assembly Level | Release Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EC01** | `GCA_051012475.1` | `SAMN19101800` | `DEC9B` | Complete | 2025-04-03 |
| **EC02** | `GCA_048571485.1` | `SAMN19101760` | `08_3418` | Complete | 2025-03-14 |
| **EC03** | `GCA_048571475.1` | `SAMN19101759` | `08_3323` | Complete | 2025-03-14 |
| **EC04** | `GCA_048571465.1` | `SAMN19101761` | `08_3449` | Complete | 2025-03-14 |
| **EC05** | `GCA_048571455.1` | `SAMN19101762` | `08_4358` | Complete | 2025-03-14 |
| **EC06** | `GCA_048571435.1` | `SAMN19101765` | `2009C_3689` | Complete | 2025-03-14 |
| **EC07** | `GCA_048571425.1` | `SAMN19101766` | `2009C_3996` | Complete | 2025-03-14 |

*(Note: Raw FASTA files are excluded from this repository to keep the repository lightweight; they can be downloaded directly from NCBI using the accession numbers above.)*

---

## Tools & Settings
* **Assembly QC:** QUAST (Galaxy Version `5.3.0+galaxy3`, default settings)
* **AMR Detection:** CARD RGI (Galaxy, default settings; only `Perfect` and `Strict` hits recorded using the primary `Best_Hit_ARO` identifier per ORF; `Loose` hits excluded)
* **Data Curation & Visualization:** Python (`pandas`, `matplotlib`)

---

## Step-by-Step Workflow
1. **Data Retrieval:** Downloaded the seven FASTA genome assemblies from NCBI (`PRJNA728709`) and recorded isolate metadata in `metadata/genome_metadata.csv`.
2. **Quality Control:** Evaluated assembly length, contig count, N50, and GC% in QUAST (`results/assembly_quality.csv`).
3. **AMR Gene Screening:** Ran CARD RGI on each assembly and filtered for `Perfect` and `Strict` hits (`results/amr_gene_summary.csv`).
4. **Matrix Construction:** Built a binary presence/absence matrix (`1` = present, `0` = absent) across all 53 unique `Best_Hit_ARO` features.
5. **Visualization:** Generated a per-isolate feature count bar chart and a 53-feature presence/absence heatmap (`figures/`).

---

## Repository Contents
* `Ecoli_Samples.xlsx` — NCBI accession numbers, BioSample IDs, and strain details.
* `Analysis.md` — Tool parameters, filtering rules, and curation notes.
* `Quast results(Sheet1) (1).csv` — QUAST assembly metrics across `EC01`–`EC07`.
* `Curated_CARD(Sheet1) (1).csv,presence_absence_matrix (1).csv` — Curated CARD RGI hits, drug classes, and presence/absence matrix.
* `corrected_fig1.png` — Bar chart of unique AMR features detected per isolate.
* `corrected_figures.png` — Heatmap of all 53 curated AMR determinants across isolates.
* `Resistome Analysis in different isolates of Escherichia coli_4.pdf` — Complete project report with Methods, Results, Discussion, and References.

---

## Main Findings
* **High Assembly Contiguity:** All seven genomes were complete assemblies spanning 5.56–5.92 Mb (mean 5.73 Mb), resolved into 2–7 contigs with N50 values of 5.38–5.75 Mb (mean 5.57 Mb) and GC content of 50.56%–50.65%.
* **Conserved Core Resistome:** Across 366 total hits (91 `Perfect`, 275 `Strict`), 53 unique `Best_Hit_ARO` determinants were identified (50–52 per isolate), spanning all 21 represented CARD drug classes. Forty-nine determinants formed a shared chromosomal core genome dominated by antibiotic efflux systems and transcriptional regulators.
* **Isolate-Specific Differences:** Only four determinants varied across isolates:
  * **`tet(C)`:** Detected exclusively in `EC01` (encoded in duplicate on extrachromosomal plasmid `CP074757.1`).
  * **`TolC`:** Flagged under `Strict` criteria only in `EC04` and `EC06`.
  * **`AcrF`:** Absent in `EC05`.
  * **`eptA`:** Absent in `EC02`.
* **No High-Priority Acquired Beta-Lactamases or `mcr` Genes:** No carbapenemases, extended-spectrum beta-lactamases, or mobile colistin resistance (`mcr`) genes were detected.

---

## Limitations
* Small sample size ($n = 7$ isolates) limits population-level generalization.
* CARD RGI results depend on database release versions and exclude `Loose` hits.
* BioSample metadata lacked explicit host/environmental source details.
* *In silico* gene detection indicates genomic potential only; phenotypic antimicrobial susceptibility testing (AST) is required to confirm clinical resistance.

---

## References
1. GBD 2021 Antimicrobial Resistance Collaborators. (2024). Global burden of bacterial antimicrobial resistance 1990–2021: a systematic analysis with forecasts to 2050. *The Lancet*, 404(10459), 1199–1226. https://doi.org/10.1016/S0140-6736(24)01867-1
2. Goldstone, R. J., & Smith, D. G. E. (2017). A population genomics approach to exploiting the accessory 'resistome' of *Escherichia coli*. *Microbial Genomics*, 3(4), e000108. https://doi.org/10.1099/mgen.0.000108
3. Tadesse, D. A., Zhao, S., Tong, E., et al. (2012). Antimicrobial drug resistance in *Escherichia coli* from humans and food animals, United States, 1950–2002. *Emerging Infectious Diseases*, 18(5), 741–749. https://doi.org/10.3201/eid1805.111153
4. Alcock, B. P., Huynh, W., Chalil, R., et al. (2023). CARD 2023: Expanded curation, support for machine learning, and resistome prediction at the Comprehensive Antibiotic Resistance Database. *Nucleic Acids Research*, 51(D1), D690–D699. https://doi.org/10.1093/nar/gkac920
