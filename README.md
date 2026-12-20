# Xiangrong Sun

**Computational Biology & Statistical Genetics PhD Candidate**
Chinese Academy of Agricultural Sciences (CAAS) & University College Dublin (UCD) Joint PhD Programme · Dublin, Ireland · Expected Sep 2028

[![Academic Website](https://img.shields.io/badge/Academic_Website-sunxiangrong.github.io-17324D?style=flat-square)](https://sunxiangrong.github.io)
[![UCD Email](https://img.shields.io/badge/UCD_Email-xiangrong.sun%40ucdconnect.ie-087E8B?style=flat-square)](mailto:xiangrong.sun@ucdconnect.ie)
[![Colab Demos](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sunxiangrong/BioMultiOmics-Toolkit/blob/main/02_interactive_notebooks/01_shared_plotting_templates/06_gwas_bulk_ieqtl_joint_locus_plot.ipynb)

---

## Research Focus

My research uses **sheep** as a primary model organism, with cross-species validation in cattle and humans. It has three parts:

1. **Regulatory atlases** — population-scale resources for sheep gene regulation: multi-tissue molecular QTLs (`SheepGTEx`: 2,816 sheep, 51 tissues, 7 molQTL modalities), epigenomic annotation (`SheepEpimap`: 43 tissues, 516 profiles) and a single-cell atlas (`SheepCA`: 1.46M cells, 42 tissues, 129 cell types), with the analysis code maintained as reusable public tools.
2. **Multi-omics methods and applications** — maintaining and applying the methods that connect these atlases to complex traits, including GWAS–molQTL colocalisation, TWAS, heritability enrichment and cell-type trait mapping (cell-type interaction eQTLs, `ieQTL`; `scPagwas`). Post-GWAS analysis sits within this methods-and-applications work rather than as a separate research line; a current application is the interpretation of Australian sheep GWAS with the sheep multi-omics resources during a 2027 visiting research stay at DEECA (Victoria, Australia).
3. **Multi-omics fusion modelling** — developing towards an end-to-end multi-omics deep-learning fusion model with biological priors in latent space, building on the atlas and methods work above.

![Representative multi-omics outputs](assets/toolkit_showcase.png)
*Representative plotting templates from `BioMultiOmics-Toolkit` (demonstration data): (a) three-track joint regional association across GWAS, bulk molQTL and cell-interaction ieQTL — the colocalisation view used for GWAS–molQTL trait annotation; (b) paired heritability differences (Δh²) for 7 molQTL modalities against matched controls; (c) `scPagwas` complex-trait enrichment across cell lineages. The SheepGTEx Fig. 1 graphical summary is in the published article linked below.*

---

## Selected Publications & Presentations

- **Nature Genetics (2026, Published, Co-first Author)** — Gong, M., Zhuang, Z., **Sun, X.** (co-first author), et al. *A multi-tissue atlas of genetic regulatory effects in sheep.* ([PubMed: 43004001](https://pubmed.ncbi.nlm.nih.gov/43004001/) · [bioRxiv](https://doi.org/10.1101/2025.11.03.686346) · [Code](https://github.com/sunxiangrong/BioMultiOmics-Toolkit/tree/main/03_project_workflows/01_SheepGTEx))
  My contribution centred on the trait-association side of the atlas: annotating GWAS loci for the 34 complex traits with molecular-QTL evidence, and applying GWAS–molQTL integration — colocalisation and TWAS-based prioritisation — to identify candidate regulatory mechanisms. The TWAS code is maintained within the SheepGTEx project in `BioMultiOmics-Toolkit`.
- **Nature Genetics (2026, Under Review, Co-first & Co-corresponding Author)** — Meng, Z., Zhang, S., Zhuang, Z., et al. (**Sun, X.**, co-first author, co-corresponding author). *A multi-tissue epigenomic atlas links the sheep non-coding genome to domestication and complex traits.* ([bioRxiv](https://doi.org/10.64898/2026.08.22.746371) · [Code](https://github.com/sunxiangrong/BioMultiOmics-Toolkit/tree/main/03_project_workflows/02_SheepEpimap))
- **Sheep Single-Cell Atlas (`SheepCA`, Manuscript in Preparation; VIBE 2026 Poster)** — Zhang, X., **Sun, X.** (co-first, 2nd listed), et al. Single-cell regulatory genetics (`ieQTL`) and cross-species complex-trait mapping. ([Code](https://github.com/sunxiangrong/SheepCellAtlas))
- **Earlier Peer-Reviewed Outputs (2022–2023)** — **IEEE PRML 2023** (1st author, oral, [DOI](https://doi.org/10.1109/PRML59573.2023.10348276)) & **ICAI 2023** (2nd author, oral, [Springer](https://link.springer.com/chapter/10.1007/978-981-97-0903-8_14)) on pathway-guided interpretable deep learning for neurodegenerative disease.

---

## Open-Source Code & Reproducible Workflows

| Repository | Scope | Interactive Demo |
| :--- | :--- | :---: |
| **[`BioMultiOmics-Toolkit`](https://github.com/sunxiangrong/BioMultiOmics-Toolkit)** | Data-processing pipelines (WGS, RNA-seq/scRNA-seq preprocessing, GWAS and meta-analysis), maintained multi-omics methods for trait interpretation (12 method groups, including the SheepGTEx TWAS module), **12 Colab-ready plotting and analysis notebooks**, and project workflow maps for SheepGTEx, SheepEpimap and SheepCA. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sunxiangrong/BioMultiOmics-Toolkit/blob/main/02_interactive_notebooks/01_shared_plotting_templates/06_gwas_bulk_ieqtl_joint_locus_plot.ipynb) |
| **[`SheepCellAtlas`](https://github.com/sunxiangrong/SheepCellAtlas)** | Public genetics codebase for `SheepCA`: cell-type interaction eQTL (`DWLS` + `OmiGA`), `scPagwas` cell–trait mapping, and cross-species disease analysis. | [Explore Repo](https://github.com/sunxiangrong/SheepCellAtlas) |

---

## Education

- **Joint PhD, Animal Genetics and Breeding** — CAAS & University College Dublin (UCD), 2024 – Expected Sep 2028
- **Visiting Researcher** — DEECA, Victoria, Australia, 2027 (applying sheep multi-omics resources to Australian sheep GWAS)
- **MSc, Biomedical Engineering** — Shenzhen Institute of Advanced Technology, CAS & Guilin Medical University, 2021 – 2024

---

## Core Technical Stack

- **Statistical Genetics & Multi-Omics Methods**: `PLINK` · `GCTA / MLMA / COJO` · `METAL` · `REGENIE` · `LDAK / SumHer` · `SuSiE` · `MESuSiE` · `coloc` · `fastENLOC` · `MashR` · `SMR / HEIDI` · `S-PrediXcan / S-MultiXcan` · `E-MAGMA` · `S-LDSC`
- **Single-Cell & Regulatory Genomics**: `Scanpy` · `Seurat` · `scPagwas` · `TensorQTL` · `DWLS` · `OmiGA` · `GATK4` · `GLIMPSE2` · `Beagle` · `STAR / WASP` · `bcftools`
- **Programming & Engineering**: `Python` · `R` · `scikit-learn` · `P-Net / PASNet` · `Snakemake` · `Linux / SLURM` · `Git`

---

**Website**: [https://sunxiangrong.github.io](https://sunxiangrong.github.io) · **Email**: `xiangrong.sun@ucdconnect.ie` / `sxr3339856719@gmail.com`

This profile README and the [academic homepage](https://sunxiangrong.github.io) carry the same content and are maintained in sync: this repository (`sunxiangrong/sunxiangrong`) is the GitHub profile view, and the homepage is the formatted academic page served by GitHub Pages from the [`sunxiangrong.github.io`](https://github.com/sunxiangrong/sunxiangrong.github.io) repository.

— Xiangrong
