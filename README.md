# Xiangrong Sun

**Computational Biology & Statistical Genetics PhD Candidate**  
Chinese Academy of Agricultural Sciences (CAAS) & University College Dublin (UCD) Joint PhD Programme · Dublin, Ireland  

[![Academic Website](https://img.shields.io/badge/Academic_Website-sunxiangrong.github.io-17324D?style=flat-square)](https://sunxiangrong.github.io)
[![UCD Email](https://img.shields.io/badge/UCD_Email-xiangrong.sun%40ucdconnect.ie-087E8B?style=flat-square)](mailto:xiangrong.sun@ucdconnect.ie)
[![Colab Demos](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sunxiangrong/BioMultiOmics-Toolkit/blob/main/02_interactive_notebooks/01_shared_plotting_templates/06_gwas_bulk_ieqtl_joint_locus_plot.ipynb)

---

## Research Focus

Centered on **sheep** as a primary model organism, my research connects large-scale population genetics, multi-tissue regulatory genomics, and single-cell transcriptomics toward bottom-up multi-omics deep learning modelling:

1. **Multi-Tissue Regulatory Atlases**: Constructing and integrating multi-tissue molecular QTL (`SheepGTEx`: 2,816 sheep, 51 tissues, 7 molQTL modalities) and epigenomic (`SheepEpimap`: 43 tissues, 516 profiles) resources to interpret complex-trait GWAS loci.
2. **Single-Cell & Cell-Context Regulation**: Integrating the `SheepCA` single-cell atlas (1.46M cells, 42 tissues, 129 cell types) with bulk transcriptomes and GWAS via cell-type interaction eQTLs (`ieQTL`) and `scPagwas` across livestock and human traits.
3. **Cross-Species Post-GWAS & Multi-Omics Deep Learning**: Validating multi-omics post-GWAS workflows across species (e.g., 14,987 Holstein-Friesian cattle) and developing end-to-end multi-omics deep learning models for regulatory and phenotypic prediction.

![Representative Multi-Omics Outputs](assets/toolkit_showcase.png)

---

## Selected Publications & Presentations

- **Nature Genetics (2026, Published, Co-first Author)** — Gong, M., Zhuang, Z., **Sun, X.** (co-first author), et al. *A multi-tissue atlas of genetic regulatory effects in sheep.* ([PubMed: 43004001](https://pubmed.ncbi.nlm.nih.gov/43004001/) · [bioRxiv](https://doi.org/10.1101/2025.11.03.686346) · [Code](https://github.com/sunxiangrong/sheep-twas))
- **Nature Genetics (2026, Under Review, Co-first Author)** — Meng, Z., Zhang, S., Zhuang, Z., et al. (**Sun, X.**, co-first author). *A multi-tissue epigenomic atlas links the sheep non-coding genome to domestication and complex traits.* ([bioRxiv](https://doi.org/10.64898/2026.08.22.746371) · [Code](https://github.com/sunxiangrong/BioMultiOmics-Toolkit))
- **Sheep Single-Cell Atlas (`SheepCA`, Manuscript in Preparation; VIBE 2026 Poster)** — Single-cell regulatory genetics (`ieQTL`) and cross-species complex-trait mapping ([Code](https://github.com/sunxiangrong/SheepCellAtlas))
- **Earlier Peer-Reviewed Outputs (2022–2023)** — **IEEE PRML 2023** (1st author, oral, [DOI](https://doi.org/10.1109/PRML59573.2023.10348276)) & **ICAI 2023** (2nd author, oral, [Springer](https://link.springer.com/chapter/10.1007/978-981-97-0903-8_14)) on pathway-guided interpretable deep learning for neurodegenerative disease.

---

## Open-Source Code & Reproducible Workflows

| Repository | Scope | Interactive Demo |
| :--- | :--- | :---: |
| **[`BioMultiOmics-Toolkit`](https://github.com/sunxiangrong/BioMultiOmics-Toolkit)** | 18 HPC pipelines (`WGS` / `RNA-seq` / `Meta-GWAS` / 11 `Post-GWAS` methods), **12 Colab-ready plotting & analysis notebooks**, and 6 project workflow maps. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sunxiangrong/BioMultiOmics-Toolkit/blob/main/02_interactive_notebooks/01_shared_plotting_templates/06_gwas_bulk_ieqtl_joint_locus_plot.ipynb) |
| **[`SheepCellAtlas`](https://github.com/sunxiangrong/SheepCellAtlas)** | Public genetics codebase for `SheepCA`: cell-type interaction eQTL (`DWLS` + `OmiGA`), `scPagwas` cell-trait mapping, and cross-species disease analysis. | [Explore Repo](https://github.com/sunxiangrong/SheepCellAtlas) |
| **[`sheep-twas`](https://github.com/sunxiangrong/sheep-twas)** | Multi-tissue transcriptome-wide association study (`S-PrediXcan` / `S-MultiXcan`) summarization, fair benchmarking, and `TWAS × coloc` UpSet workflows for `SheepGTEx`. | [Explore Repo](https://github.com/sunxiangrong/sheep-twas) |

---

## Core Technical Stack

- **Statistical Genetics & Post-GWAS**: `PLINK` · `GCTA / MLMA / COJO` · `METAL` · `REGENIE` · `LDAK / SumHer` · `SuSiE` · `MESuSiE` · `coloc` · `fastENLOC` · `MashR` · `SMR / HEIDI` · `S-PrediXcan / S-MultiXcan` · `E-MAGMA` · `S-LDSC`
- **Single-Cell & Regulatory Genomics**: `Scanpy` · `Seurat` · `scPagwas` · `TensorQTL` · `DWLS` · `OmiGA` · `GATK4` · `GLIMPSE2` · `Beagle` · `STAR / WASP` · `bcftools`
- **Programming & Engineering**: `Python` · `R` · `scikit-learn` · `P-Net / PASNet` · `Snakemake` · `Linux / SLURM` · `Git`

---

**Website**: [https://sunxiangrong.github.io](https://sunxiangrong.github.io) · **Email**: `xiangrong.sun@ucdconnect.ie` / `sxr3339856719@gmail.com`
