# Workflow & Analysis Notes

## 1. Data Retrieval (NCBI)
* **Database:** NCBI GenBank (`BioProject: PRJNA728709`, deposited by USDA)
* **Download Date:** 27 November 2026
* **Selection Criteria:** Complete-level *Escherichia coli* genome assemblies (`EC01`–`EC07`) from a single BioProject to maintain consistent sequencing and assembly methodology.
* **Note on Duplicate Removal:** An initial candidate (`EC00`, `GCA_051012485.1`) produced identical assembly and CARD RGI profiles to `EC01` (`GCA_051012475.1`) and was excluded to prevent duplicate counting, yielding a final dataset of $n = 7$ distinct isolates (`EC01`–`EC07`).

---

## 2. Genome Assembly Quality Control (QUAST)
* **Platform & Tool:** Galaxy — QUAST (`Version 5.3.0+galaxy3`)
* **Parameters:** Default settings (eukaryotic/fungal options disabled; standard bacterial assembly evaluation).
* **Metrics Recorded:** Total assembly length (bp), number of contigs, N50 (bp), and GC content (%).
* **QC Acceptance Threshold:** All 7 assemblies exhibited complete-level contiguity (2–7 contigs, N50 = 5.38–5.75 Mb, GC = 50.56%–50.65%) and were retained for AMR screening.

---

## 3. Antimicrobial Resistance Gene Screening (CARD RGI)
* **Platform & Tool:** Galaxy — CARD Resistance Gene Identifier (RGI)
* **Parameters:** Default alignment settings.
* **Curation & Filtering Rules:**
  * Recorded only **`Perfect`** and **`Strict`** hits; **`Loose`** hits were excluded to avoid low-identity false positives (for example, `EC01` contained 372 `Loose` hits down to ~23% identity).
  * Extracted the primary **`Best_Hit_ARO`** identifier per predicted open reading frame (ORF) to prevent duplicate counting of overlapping alignments.
  * Checked the **`SNPs_in_Best_Hit_ARO`** column for protein-variant and overexpression models (`EF-Tu`, `MarR`, `PBP3`, `AcrR`, `soxR`, `soxS`) to distinguish confirmed point substitutions from wild-type sequence alignments.
  * Checked **`Contig`** assignments to separate chromosomal hits from extrachromosomal plasmid hits (e.g., *tet(C)* localized in duplicate on plasmid contig `CP074757.1` in `EC01`).

---

## 4. Matrix Construction & Visualization (Python)
* **Environment:** Google Colab / Python 3 (`pandas`, `matplotlib`)
* **Binary Presence/Absence Matrix:**
  * Converted curated `Best_Hit_ARO` lists across `EC01`–`EC07` into a `53 × 7` binary table (`1` = detected at least once in the isolate; `0` = not detected).
  * Multiple hits of the same `Best_Hit_ARO` within a single isolate (such as two chromosomal copies of `EF-Tu` across all isolates and two plasmid copies of *tet(C)* in `EC01`) were collapsed to `1` in the binary presence/absence matrix while retained in total hit counts (`366` total hits vs. `53` unique features).
* **Generated Figures (`figures/`):**
  1. `genes_per_isolate.png` — Bar chart showing unique `Best_Hit_ARO` features detected per isolate (`50`–`52`).
  2. `gene_presence_absence_heatmap.png` — Binary heatmap displaying all 53 curated determinants across `EC01`–`EC07`.