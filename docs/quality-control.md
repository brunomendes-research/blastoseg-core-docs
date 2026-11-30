# Quality Control and Human Review

## Purpose

Quality control aims to identify annotation and association problems before they propagate into training datasets.

| Review category | Objective |
| --- | --- |
| Image–mask association | Confirm that annotations correspond to the intended source image |
| Duplicate and conflict review | Resolve incompatible or redundant annotations |
| Mask integrity | Identify empty, insufficient or unsuitable masks |
| Anatomical review | Assess candidate derived regions and unresolved anatomical cases |
| Dataset eligibility | Prevent unsuitable selections from being accepted silently |

## Review workflow

```mermaid
flowchart TD
    A[Ingested annotations] --> B[Automated audit]
    B --> C{Unresolved issue?}
    C -->|Yes| D[Human review]
    D --> E[Record decision]
    E --> B
    C -->|No| F[Dataset eligibility assessment]
```

Human review decisions support auditability. Cases without adequate evidence remain unresolved or are excluded according to the research protocol.

Candidate blastocoel regions that require annotation or review should not be treated as automatically accepted ground truth.

Passing these checks does not establish clinical validity or annotation accuracy against an independent reference.


[Back to project overview](../README.md)
