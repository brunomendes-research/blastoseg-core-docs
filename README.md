<p align="center">
  <img src="assets/banner.png" alt="BlastoSeg Core — deep learning framework for blastocyst anatomical segmentation; conceptual illustration" width="100%">
</p>

<h1 align="center">BlastoSeg Core</h1>
<p align="center"><strong>Deep Learning Framework for Blastocyst Anatomical Segmentation</strong></p>
<p align="center">Biomedical Image Analysis · Dataset Engineering · Reproducible AI</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Status-Research%20Software-2563EB?style=flat-square" alt="Research software">
  <img src="https://img.shields.io/badge/Access-Public%20Documentation-64748B?style=flat-square" alt="Public documentation">
</p>

## Overview

BlastoSeg Core is a research-oriented framework for curating annotated blastocyst images, constructing versioned segmentation datasets, and developing deep learning models for anatomical image analysis.

Its focus is the research lifecycle of segmentation models, from annotation ingestion and quality control to dataset preparation, training and experimental evaluation. Unlike [BlastoMorph](https://github.com/brunomendes-research/blastomorph-docs), which focuses on image analysis and representative frame selection, BlastoSeg Core emphasizes dataset engineering and model development.

## Core Capabilities

| Capability | Purpose |
| --- | --- |
| Image and annotation ingestion | Organize source images and anatomical annotations |
| Data matching and auditing | Identify missing associations, duplicates and conflicting masks |
| Human review | Support documented decisions for unresolved cases |
| Dataset versioning | Preserve identifiable dataset snapshots |
| Multiclass label preparation | Represent anatomical classes and unknown supervision explicitly |
| Model development | Support controlled training and exploratory evaluation |

## Anatomical Targets

| Structure | Abbreviation | Role |
| --- | --- | --- |
| Inner cell mass | ICM | Anatomical segmentation target |
| Trophectoderm | TE | Anatomical segmentation target |
| Blastocoel | BC | Cavity delineation derived from suitable anatomical annotations |

The blastocoel is a fluid-filled cavity. Derived labels and directly annotated structures have different provenance and should not be treated as equivalent ground truth without appropriate review.

## Computational Workflow

```mermaid
flowchart TD
    A[Images and annotations] --> B[Ingestion and matching]
    B --> C[Integrity and annotation audit]
    C --> D{Review needed?}
    D -->|Yes| E[Human review]
    E --> C
    D -->|No| F[Versioned dataset preparation]
    F --> G[Label construction and supervision checks]
    G --> H[Training eligibility checks]
    H --> I[Model training]
    I --> J[Exploratory evaluation]
```

## Scientific Quality and Traceability

The framework records dataset provenance and supports review of unresolved associations and annotation conflicts. Missing annotations are not automatically interpreted as biological absence. Derived labels and partially supervised regions require explicit handling.

Dataset eligibility and experimental validation are distinct from clinical approval. Group-aware evaluation requires reliable biological grouping identifiers.

## Technical Documentation

| Document | Scope |
| --- | --- |
| [Computational architecture](docs/architecture.md) | Logical components and research workflow |
| [Dataset curation and versioning](docs/dataset-curation.md) | Ingestion, matching, provenance and snapshots |
| [Segmentation methodology](docs/methodology.md) | Anatomical targets, derived labels and partial supervision |
| [Quality control and human review](docs/quality-control.md) | Annotation conflicts and eligibility checks |
| [Reproducibility and evaluation](docs/reproducibility.md) | Experimental traceability and validation limits |
| [Development roadmap](docs/roadmap.md) | Documented capabilities and future research directions |

## Technology Stack

| Domain | Technologies and methods |
| --- | --- |
| Programming | Python |
| Deep learning | PyTorch |
| Dataset engineering | Annotation matching, manifests, dataset snapshots |
| Data management | SQLite, structured audit records |
| Research methodology | Semantic segmentation, partial supervision, experimental evaluation |

## Project Status and Access

BlastoSeg Core is research software under active development and evaluation. Training and evaluation workflows are exploratory. The public repository contains documentation only; source code, trained weights, restricted datasets, proprietary configurations and unpublished experimental results are not distributed.

No clinical validation or independent generalization performance is claimed.

## Author

**Bruno Gomes Mendes**  
Biotechnology Engineer · AI & Computer Vision Researcher  
São Paulo State University (UNESP), Brazil

[GitHub](https://github.com/brunomendes-research) · [ORCID](https://orcid.org/0009-0007-9590-6196) · [Google Scholar](https://scholar.google.com/citations?user=Y5M4ZEwAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/bruno-mendes-ai/)
