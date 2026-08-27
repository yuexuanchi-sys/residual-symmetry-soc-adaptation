# Supplementary Battery Data for Manuscript 4502089

This repository provides the battery measurements used for the measured-data
diagnostics accompanying manuscript 4502089, **Residual-Symmetry-Gated Online
Resistance Adaptation for Lithium-Ion Battery SOC Estimation**.

This release contains data and documentation only. The analysis and plotting
scripts are maintained separately and are intentionally not included here.

## Contents

- `raw_data/NASA_PCoE_24C_four_cells/`: four NASA Prognostics Center of
  Excellence ageing records (`B0005.mat`, `B0006.mat`, `B0007.mat`, and
  `B0018.mat`).
- `raw_data/LG_18650HG2_25degC/`: 25 degC LG 18650HG2 source MAT files and
  the associated drive-cycle CSV records.
- `DATA_ACCESS.md`: source identifiers, file inventory, intended use, and
  redistribution notes.
- `SHA256SUMS.txt`: SHA-256 checksums for every data file in this release.
- `CITATION.cff`: citation metadata for this data release.

## Scope of use

The NASA and LG records are supplied to make the reported measured-data
diagnostics inspectable. Because the native sampling intervals are not
uniformly compatible with the calibrated 10 s selective-gate window, those
diagnostics compare fixed-parameter and always-on adaptation only; they are not
validation of the selective gate or independent absolute-SOC labels.

## Data responsibility

The files remain subject to the terms, attribution requirements, and access
conditions of their original providers. Inclusion in this repository does not
transfer ownership or grant a new dataset license. See `DATA_ACCESS.md` before
redistributing or reusing the records.

