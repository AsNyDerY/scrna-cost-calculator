# Single-Cell RNA-Seq Cost & Turnaround Calculator

An interactive single-page web calculator for estimating total experimental costs, kit/lane sizing, input cell requirements, doublet rates, and end-to-end time-to-results across major single-cell RNA sequencing platforms.

## Features

- **9 Providers / 18 Products:** Covers 10x Genomics (GEM-X 3' v4, GEM-X 5' v3 + VDJ, 4-plex OCM, Flex 16-plex, ScaleBio QuantumScale), Parse Biosciences (Evercode WT Mini, WT, Mega, Penta), Illumina PIPseq (T2, T10, T20, T100), BD Biosciences (BD Rhapsody WTA), Honeycomb Bio (HIVE CLX), Takara Bio (ICELL8 cx), SeekGene (SeekOne DD), MGI / Complete Genomics (DNBelab C4 / C-TaiM 4), and Singleron (GEXSCOPE).
- **Experiment Sizing & Filtering:** Configure target recovered cells (`500`–`5M`), sample count (`1`–`384`), assay modality (`3' GEX`, `5' + TCR/BCR`, `Surface Protein`, `Full-Length`, `Single-Nuclei`), species (`Human / Mouse` vs. `Rat / Non-Model`), and fresh vs. fixed preservation.
- **Full Cost Modeling:** Separates library prep/kit costs, sequencing cost across major platforms (Illumina NovaSeq X, NextSeq 2000, Element AVITI, Ultima UG 100), optional solid-tissue dissociation, QC/TapeStation, and primary alignment.
- **Turnaround & Yield Modeling:** Models hands-on hours, wet-lab days, core queue/flow-cell pooling wait, recovery-adjusted live input cells needed, and dynamic doublet-rate warnings.
- **Share & Export:** URL query-parameter sync, CSV export, and Markdown summary table copy.

## Usage

Open `index.html` directly in any modern web browser (no build step required).
