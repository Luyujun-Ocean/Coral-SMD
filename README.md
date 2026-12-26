# Coral-SMD

Probabilistic coral reef heat-stress forecasting from satellite sea surface
temperature (SST) via Stochastic Modal Decoding.

## Scope

Coral-SMD attaches a lightweight Stochastic Modal Decoder (27,089 parameters)
to any single-pass gridded SST forecaster. It refines multi-week forecast drift
with state-dependent damped-oscillatory modal residuals, adds
variance-normalized coarse-grid complex AR(1) stochastic forcing to preserve
day-to-day persistence and cross-reef synchrony without historical forecast
archives, and decodes Degree Heating Weeks (DHW) member by member before
averaging.

This repository provides:

- implementations of the variance-normalized Stochastic Modal Decoder
  (`ModalDecoder`, `ModalHead`, `ModalNoise`, `interpolation_sd`), optional
  basin-scale EOF forcing (`BasinNoise`), matched-parameter residual controls
  (`MatchedResidual`), seven neural SST backbones, and classical statistical
  references (`LIM`, damped persistence + AR);
- the unified training and validation entry point (`train.py`) alongside full
  preprocessing, 31-year statistical post-processing, simulated operational
  latency, cross-product CoralTemp / native 5-km retraining, and Reef Check
  ecological validation scripts;
- a self-contained synthetic CPU demonstration and unit test suite;
- archived unified five-seed reference summary tables and a verification script
  reproducing the principal manuscript metrics.

## Available materials

| Material | Location | Access |
|---|---|---|
| Core Coral-SMD library and SST backbones | [`coral/`](coral/) | Included |
| Unified training and evaluation CLI | [`train.py`](train.py) | Included |
| Synthetic CPU demonstration | [`scripts/run_demo.py`](scripts/run_demo.py) | Included |
| Manuscript reference verification script | [`scripts/reproduce_reference.py`](scripts/reproduce_reference.py) | Included |
| Preprocessing, post-processing, and diagnostic scripts | [`scripts/`](scripts/), [`cloud/`](cloud/) | Included |
| Unit tests | [`tests/`](tests/) | Included |
| Unified five-seed reference summary tables (CSV / JSON) | [`reference_results/`](reference_results/) | Included |
| Public input datasets (OISST, CoralTemp, CRW Outlook, ROMI, Reef Check) | See [`docs/DATA.md`](docs/DATA.md) | Public download |
| Full five-seed trained checkpoints and large processed `.npz` archives | See [`docs/DATA.md`](docs/DATA.md) | Archived upon publication / on request |

Manuscript figures and rendered PDF documents are intentionally excluded from
this repository.

## Installation

Clone or download this repository, then open a terminal in its root directory.
Python 3.10 or later is required.

```bash
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate
```

Install the package and test dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

For dataset download and NetCDF preprocessing scripts, install the optional
data dependencies as well:

```bash
python -m pip install -e ".[data,test]"
```

See [`docs/INSTALL.md`](docs/INSTALL.md) for Conda and CUDA notes.

## Usage

### Run the synthetic example and unit tests

```bash
python scripts/run_demo.py
pytest
```

This verifies the installation, exact $L_2$-norm variance-normalized coarse-grid
forcing, member-wise vs. mean-SST DHW decoding, and causal split utilities on
CPU without downloading external data.

### Verify archived manuscript reference metrics

```bash
python scripts/reproduce_reference.py
```

The command reads the archived five-seed tables in `reference_results/`,
recomputes the headline four-region summary metrics reported in the manuscript
(member-wise vs. mean-SST decoding, 84-day DHW CRPS against deep and 31-year
archive post-processing baselines, seven-backbone generality, 14-day-lagged
Sunday-ending CoralTemp weekly BAA >= 3 alert skill against NOAA CRW Outlook v5,
cross-product 0.25-deg and native 5-km CoralTemp retraining, globally
deduplicated Reef Check severe-bleaching ROC-AUC, fixed-marginal coherence
permutations, checkerboard spectral reduction, and Level-4 retrieval error
propagation), checks all values against tolerance, and writes
`outputs/verification.json`. See
[`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md).

### Use the Stochastic Modal Decoder API

```python
import numpy as np
import torch
from coral import ITransformer, ModalDecoder, forecast_dhw

base = ITransformer(seq_len=84, pred_len=84)
model = ModalDecoder(
    base,
    seq_len=84,
    pred_len=84,
    H=12,
    W=16,
    ocean_idx=ocean_idx,
    lat=lat,
    lon=lon,
    variance_norm=True,
).eval()

members = model(x_anom, n_members=16)  # [B, M, S, N_ocean]
```

See [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md) for input conventions,
member-wise DHW decoding, and optional basin-scale EOF forcing.

### Train a regional model

After downloading and building the public NOAA OISST v2.1 dataset (see
[`docs/DATA.md`](docs/DATA.md)), train the default variance-normalized
Coral-SMD model for one region and seed with:

```bash
python train.py --region GBR --model itransformer --smd --variance_norm \
    --members 8 --loss crps --pred_len 84 --eval_horizons 28,56,84 \
    --seed 2026 --tag coral_smd_vnorm
```

Regions are `SCS`, `CT`, `GBR`, and `CAR`; unified five-seed evaluation uses
seeds `2026` through `2030`.

## Data access

All input datasets used in the study are publicly available from their original
providers (NOAA OISST v2.1, NOAA CRW 5-km CoralTemp v3.1, NOAA CRW Four-Month
Coral Bleaching Outlook v5, NOAA PSL ROMI, and the Reef Check Global Reef
Dataset). None of the raw third-party archives are redistributed in this
repository. Source attribution, license terms, and download/preprocessing
commands are documented in [`docs/DATA.md`](docs/DATA.md).

## Repository layout

```text
.
|-- coral/                    # Stochastic Modal Decoder, backbones, DHW & CRPS metrics
|-- train.py                  # Unified training and validation entry point
|-- scripts/                  # Demo, reference verification, audit, preprocessing & evaluation
|-- cloud/                    # Multi-seed experiment matrix & scoring helpers
|-- tests/                    # Unit tests for decoder, variance norm, causal bands & stats
|-- reference_results/        # Archived five-seed CSV/JSON tables backing manuscript metrics
|-- docs/                     # Installation, user guide, data provenance, reproducibility
|-- CITATION.cff              # Software citation metadata
|-- MANIFEST.sha256           # Released-file integrity checks
`-- LICENSE
```

## Reproducibility boundary

- Level 1 (`scripts/run_demo.py` and `pytest`) runs self-contained on CPU with
  no external downloads.
- Level 2 (`scripts/reproduce_reference.py`) verifies the headline manuscript
  tables from the archived five-seed CSV/JSON summaries in `reference_results/`.
- Level 3 (full retraining, 31-year post-processing, cross-product CoralTemp,
  native 5-km GBR, and Reef Check ecological evaluation) requires downloading
  the public source datasets listed in [`docs/DATA.md`](docs/DATA.md).
- Retraining across different GPU, CUDA, and PyTorch versions can produce small
  numerical differences; trained checkpoints and versioned output manifests
  will be publicly archived upon publication.

## Associated manuscript and citation

*Probabilistic Coral Reef Heat-Stress Forecasting From Satellite SST via
Stochastic Modal Decoding* is a research manuscript submitted to *IEEE
Transactions on Geoscience and Remote Sensing*. Final bibliographic details
will be added upon publication.

Software citation metadata is provided in [`CITATION.cff`](CITATION.cff). For
the associated manuscript:

```bibtex
@unpublished{lu2026coralsmd,
  author = {Lu, Yujun and Yang, Changen and Liang, Xi and Jiang, Mingyi and Ding, Juncheng and Zuo, Kefei and Dan, Zhuolin and Huang, Wenguo and Luo, Jian and Zhou, Zhi},
  title = {Probabilistic Coral Reef Heat-Stress Forecasting From Satellite {SST} via Stochastic Modal Decoding},
  year = {2026},
  note = {Research manuscript}
}
```

## License

The source code is distributed under the GNU Affero General Public License
v3.0; see [`LICENSE`](LICENSE). Data attribution and redistribution conditions
are documented separately in [`docs/DATA.md`](docs/DATA.md).

## Contact

For usage questions, bug reports, or peer-review inquiries regarding full
checkpoints, open an issue through this repository's **Issues** tab.
