# Dataset Curation and Versioning

## Ingestion and association

Source images and anatomical annotations are registered and matched to construct a traceable sample inventory. Matching is audited for missing or conflicting associations. Content integrity records and manifests support identification of dataset artifacts.

## Audit categories

- Missing or unresolved image–annotation associations.
- Duplicate or conflicting annotations.
- Empty or insufficient masks.
- Cases requiring anatomical review.

An unresolved association is not automatically treated as valid. Conflicting annotations require an explicit review decision rather than an arbitrary choice.

## Dataset snapshots

Versioned dataset snapshots preserve the data selection and annotation state associated with an experiment. Subsequent corrections should be represented by a new dataset revision rather than silently modifying an established snapshot.

## Provenance

Directly supplied annotations, derived anatomical regions and unknown supervision have distinct origins. Recording these differences helps prevent inappropriate interpretation during model training and evaluation.

No original images, patient information, annotation files or dataset inventories are published here.


[Back to project overview](../README.md)
