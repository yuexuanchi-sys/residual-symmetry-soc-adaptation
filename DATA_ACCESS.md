# Data Access and Provenance

This document describes the data files included in this repository. It does
not replace the terms or citation requirements of the original providers.

## NASA PCoE ageing records

Location: `raw_data/NASA_PCoE_24C_four_cells/`

The directory contains the four records used by the manuscript's four-cell
diagnostic: `B0005.mat`, `B0006.mat`, `B0007.mat`, and `B0018.mat`. These files
originate from the NASA Prognostics Center of Excellence battery data
collection. The NASA source page recorded for this release is:

<https://www.nasa.gov/intelligent-systems-division/>

The manuscript uses a coulomb-derived reference and fitted resistance for this
diagnostic. Native record intervals are approximately 9--19 s, so the data do
not provide three or more samples in every calibrated 10 s gate window. The
reported NASA comparison is therefore a fixed-versus-always-on diagnostic,
not selective-gate validation or an independent absolute-SOC validation.

## LG 18650HG2 records

Location: `raw_data/LG_18650HG2_25degC/`

The directory contains the 25 degC MAT source files and derived CSV exports
from version 3 of the Kollmeyer/McMaster LG 18650HG2 dataset. The public source
identifier is:

<https://doi.org/10.17632/cp3473x7xv.3>

The drive-cycle CSV records used in the manuscript are:

```text
551_HWFET.csv
551_LA92.csv
551_Mixed1.csv
551_Mixed2.csv
551_UDDS.csv
551_US06.csv
552_Mixed3.csv
552_Mixed4.csv
552_Mixed5.csv
552_Mixed6.csv
552_Mixed7.csv
552_Mixed8.csv
```

Four CSV records (`551_LA92.csv`, `551_UDDS.csv`, `552_Mixed4.csv`, and
`552_Mixed8.csv`) are deterministic exports of their bundled official MAT
counterparts. The exports preserve the voltage, current, temperature, and
capacity arrays; elapsed time is represented in milliseconds to match the
existing CSV convention.

`549_C20DisCh.csv` anchors the OCV/capacity reference. `551_HWFET.csv` is used
for resistance identification and is excluded from the reported 11-cycle
leave-one-cycle-out mean.

## Redistribution and citation

The data remain third-party materials. Users are responsible for checking and
following the original NASA and LG terms, preserving attribution, and citing
the original sources. This repository does not assert a new license for those
records and does not use the LG source DOI as a DOI for this repository.

