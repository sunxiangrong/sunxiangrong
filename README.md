# Xiangrong Sun

**Computational Biology & Statistical Genetics PhD Candidate**
Chinese Academy of Agricultural Sciences (CAAS) & University College Dublin (UCD) Joint PhD Programme · Dublin, Ireland · Expected Sep 2028

[![Academic Website](https://img.shields.io/badge/Academic_Website-sunxiangrong.github.io-17324D?style=flat-square)](https://sunxiangrong.github.io)
[![UCD Email](https://img.shields.io/badge/UCD_Email-xiangrong.sun%40ucdconnect.ie-087E8B?style=flat-square)](mailto:xiangrong.sun@ucdconnect.ie)
**Location:** Dublin, Ireland · **Website:** [sunxiangrong.github.io](https://sunxiangrong.github.io) · **Email:** [xiangrong.sun@ucdconnect.ie](mailto:xiangrong.sun@ucdconnect.ie) · **GitHub:** [github.com/sunxiangrong](https://github.com/sunxiangrong) · **ORCID:** [0009-0004-0546-1305](https://orcid.org/0009-0004-0546-1305) · **Google Scholar:** [Profile](https://scholar.google.com/citations?user=071B2qAAAAAJ)

[![Colab Demos](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sunxiangrong/BioMultiOmics-Toolkit/blob/main/02_interactive_notebooks/01_shared_plotting_templates/06_gwas_bulk_ieqtl_joint_locus_plot.ipynb)

---

## Research Focus

My research uses **sheep** as a primary model organism, with cross-species validation in cattle and humans. It has three parts:

1. **Regulatory atlases** — population-scale resources for sheep gene regulation: multi-tissue molecular QTLs (`SheepGTEx`: 2,816 sheep, 51 tissues, 7 molQTL modalities), epigenomic annotation (`SheepEpimap`: 43 tissues, 516 profiles) and a single-cell atlas (`SheepCA`: 1.46M cells, 42 tissues, 129 cell types), with the analysis code maintained as reusable public tools.
2. **Multi-omics methods and applications** — maintaining and applying the methods that connect these atlases to complex traits, including GWAS–molQTL colocalisation, TWAS, heritability enrichment and cell-type trait mapping (cell-type interaction eQTLs, `ieQTL`; `scPagwas`). In a parallel cattle tuberculosis GWAS project, I use `CellGemma` for in silico perturbation of prioritised candidate genes. A current application is the interpretation of Australian sheep GWAS with the sheep multi-omics resources during a Feb–May 2027 (~3 months) visiting research stay at Agriculture Victoria (DEECA), Australia.
3. **Multi-omics & prior-guided modelling** — developing in parallel towards (a) **biology-informed prior models** built on the sheep regulatory atlases above and (b) **statistical/prior-based foundation models** (e.g., `TabPFN`), building on earlier exposure to pathway-guided models (`P-Net`, `PASNet`, `TOSICA`).

![Representative multi-omics outputs](assets/toolkit_showcase.png)
*Representative plotting templates from `BioMultiOmics-Toolkit` (demonstration data): (a) three-track joint regional association across GWAS, bulk molQTL and cell-interaction ieQTL — the colocalisation view used for GWAS–molQTL trait annotation; (b) paired heritability differences (Δh²) for 7 molQTL modalities against matched controls; (c) `scPagwas` complex-trait enrichment across cell lineages. The SheepGTEx Fig. 1 graphical summary is in the published article linked below.*

---

## Selected Publications & Presentations

- **Nature Genetics (2026, Published)** — M. Gong\*, Z. Zhuang\*, **X. Sun\*** (co-first author), et al. *A multi-tissue atlas of genetic regulatory effects in sheep.* ([PubMed: 43004001](https://pubmed.ncbi.nlm.nih.gov/43004001/) · [bioRxiv](https://doi.org/10.1101/2025.11.03.686346) · [Code](https://github.com/sunxiangrong/BioMultiOmics-Toolkit/tree/main/03_project_workflows/01_SheepGTEx))
  My contribution centred on the trait-association side of the atlas: annotating GWAS loci for the 34 complex traits with molecular-QTL evidence, and applying GWAS–molQTL integration — colocalisation and TWAS-based prioritisation — to identify candidate regulatory mechanisms. The TWAS code is maintained within the SheepGTEx project in `BioMultiOmics-Toolkit`.
- **bioRxiv Preprint (2026, under review at Nature Genetics)** — Z. Meng\* et al., including **X. Sun\*** (co-first author). *A multi-tissue epigenomic atlas links the sheep non-coding genome to domestication and complex traits.* ([bioRxiv](https://doi.org/10.64898/2026.08.22.746371) · [Code](https://github.com/sunxiangrong/BioMultiOmics-Toolkit/tree/main/03_project_workflows/02_SheepEpimap))
- **Sheep Single-Cell Atlas (`SheepCA`, Manuscript in Preparation; VIBE 2026 Poster)** — X. Zhang\*, **X. Sun\*** (second co-first author), et al. Single-cell regulatory genetics (`ieQTL`) and cross-species complex-trait mapping. ([Code](https://github.com/sunxiangrong/SheepCellAtlas))
- **Earlier Peer-Reviewed Outputs (2022–2023)** — **IEEE PRML 2023** (1st author, oral, [DOI](https://doi.org/10.1109/PRML59573.2023.10348276)) & **ICAI 2023** (2nd author, oral, [Springer](https://link.springer.com/chapter/10.1007/978-981-97-0903-8_14)) on pathway-guided interpretable deep learning for neurodegenerative disease.

*\* Equal contribution (co-first authors)*

---

## Open-Source Code & Reproducible Workflows

| Repository | Scope | Interactive Demo |
| :--- | :--- | :---: |
| **[`BioMultiOmics-Toolkit`](https://github.com/sunxiangrong/BioMultiOmics-Toolkit)** | Data-processing pipelines (WGS, RNA-seq/scRNA-seq preprocessing, GWAS and meta-analysis), maintained multi-omics methods for trait interpretation (12 method groups, including the SheepGTEx TWAS module), **12 Colab-ready plotting and analysis notebooks**, and project workflow maps for SheepGTEx, SheepEpimap and SheepCA. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sunxiangrong/BioMultiOmics-Toolkit/blob/main/02_interactive_notebooks/01_shared_plotting_templates/06_gwas_bulk_ieqtl_joint_locus_plot.ipynb) |
| **[`SheepCellAtlas`](https://github.com/sunxiangrong/SheepCellAtlas)** | Public genetics codebase for `SheepCA`: cell-type interaction eQTL (`DWLS` + `OmiGA`), `scPagwas` cell–trait mapping, and cross-species disease analysis. | [Explore Repo](https://github.com/sunxiangrong/SheepCellAtlas) |
| **[`bio-plotting`](https://github.com/sunxiangrong/bio-plotting)** | Structured catalog of 28 publication figure types (`POP` / `QTL` / `SC` / `ML`), pre-publication statistical QA checklists, and CLI search helper across multi-omics studies. | [Explore Repo](https://github.com/sunxiangrong/bio-plotting) |

**Own work vs. forks:** the repositories above are my own work. Forked or starred repositories elsewhere on my GitHub profile are upstream tools and resources that I use or follow; they are not my own work and are not part of the research code above.

---

## Education

- **Joint PhD, Animal Genetics and Breeding** — CAAS & University College Dublin (UCD), 2024 – Expected Sep 2028
- **Visiting Researcher (Incoming)** — Agriculture Victoria (DEECA), Australia, Feb–May 2027 (~3 months; applying sheep multi-omics resources to Australian sheep GWAS)
- **MSc, Biomedical Engineering** — Guilin Medical University & Shenzhen Institute of Advanced Technology, CAS (joint programme; based in Shenzhen from 2022), 2021 – 2024

---

## Core Technical Stack

- **Statistical Genetics & Multi-Omics Methods**: `PLINK` · `GCTA / MLMA / COJO` · `METAL` · `REGENIE` · `LDAK / SumHer` · `SuSiE` · `MESuSiE` · `coloc` · `fastENLOC` · `MashR` · `SMR / HEIDI` · `S-PrediXcan / S-MultiXcan` · `E-MAGMA` · `S-LDSC`
- **Single-Cell & Regulatory Genomics**: `Scanpy` · `Seurat` · `scPagwas` · `TensorQTL` · `DWLS` · `OmiGA` · `GATK4` · `GLIMPSE2` · `Beagle` · `STAR / WASP` · `bcftools`
- **Programming & Engineering**: `Python` · `R` · `scikit-learn` · `P-Net / PASNet / TOSICA` (used) · `TabPFN` (exploring) · `Snakemake` · `Linux / SLURM` · `Git`

---

**Website**: [https://sunxiangrong.github.io](https://sunxiangrong.github.io) · **Email**: [xiangrong.sun@ucdconnect.ie](mailto:xiangrong.sun@ucdconnect.ie) · **GitHub**: [github.com/sunxiangrong](https://github.com/sunxiangrong)


— Xiangrong
