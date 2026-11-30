# Segmentation Methodology

## Anatomical scope

The framework focuses on blastocyst anatomical segmentation, including the inner cell mass (ICM), trophectoderm (TE) and blastocoel (BC). The blastocoel is a fluid-filled cavity whose candidate labels may be derived from suitable anatomical annotations.

## Label preparation

Multiclass dataset preparation requires a consistent representation of anatomical regions. Source annotations may be incomplete or contain overlapping labels. Label construction applies documented rules and flags cases that cannot be resolved reliably.

## Partial supervision

A missing annotation does not establish that the corresponding structure is absent. Unknown or insufficiently supervised regions are distinguished from confirmed background during dataset preparation. Derived labels remain identifiable by their provenance.

The partial-supervision and derived-label workflows are research-stage methods. They should not be interpreted as independently validated ground truth.

## Model development

The framework supports deep learning training with dataset and selection checks. Experimental evaluation is intended to characterize model behavior under documented conditions; no numerical performance claims are made here.

BlastoSeg Core is not intended to predict gestational outcomes or provide clinical recommendations.


[Back to project overview](../README.md)
