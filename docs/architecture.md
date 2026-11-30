# Computational Architecture

BlastoSeg Core organizes the segmentation research lifecycle into logical components. This document describes their responsibilities rather than private implementation details.

| Component | Responsibility |
| --- | --- |
| Ingestion | Register images and annotations with provenance information |
| Matching | Associate source images with corresponding anatomical masks |
| Audit | Identify missing associations, duplicate content and annotation conflicts |
| Review | Record human decisions for cases that require clarification |
| Dataset preparation | Construct versioned snapshots and anatomical labels |
| Training | Apply eligibility checks before model development |
| Evaluation | Record exploratory segmentation experiments |

## Logical workflow

```mermaid
flowchart LR
    A[Source data] --> B[Registry and audit]
    B --> C[Review and label preparation]
    C --> D[Versioned dataset]
    D --> E[Training checks]
    E --> F[Training and evaluation]
```

The registry and dataset workflow supports structured provenance and audit records. Training consumes prepared data rather than relying on unresolved source associations.

## Scope

This is a model-development framework, not a temporal blastocyst selector, clinical embryo-ranking system or a volumetric reconstruction application. BlastoMorph is documented separately.


[Back to project overview](../README.md)
