# Reference results manifest

This directory holds compact, archived five-seed CSV and JSON summary tables
backing the verification checks in `scripts/reproduce_reference.py`:

- `metrics_final.csv`: unified five-seed (2026--2030) per-region and per-lead
  metrics on 2016--2025 test reef cells across `oisst`, `coraltemp`, and
  `native5km` datasets (Coral-SMD variance-normalized, basin EOF extensions,
  residual/coherence ablations, and seven SST backbones).
- `decoding_comparison_5seed.json`: unified single-source comparison of
  member-wise vs. mean-SST decoding and point iTransformer (Table II).
- `unified_5seed_baselines.json` and `regional_5seed_tables.json`: unified
  five-seed deep probabilistic baselines (including five-seed frozen-backbone
  TMDM diffusion and proper threshold-weighted CRPS sensitivity) and regional
  breakdowns (Table III).
- `neural_reference_metrics.csv`: per-seed deep probabilistic and
  remote-sensing SST baseline summaries.
- `postproc31/`: per-region 31-year cross-validated damped-persistence
  post-processing outputs (direct censored EMOS, quantile regression,
  EMOS+ECC, EMOS+Schaake, historical Analog Ensemble) and split audits.
- `crw_calibrated_comparison.json` and `crw_rev_vnorm.json`: 2018--2025
  Sunday-ending 5-km CoralTemp weekly BAA >= 3 hindcast verification under 0-
  and 14-day OISST latency against raw and causally recalibrated NOAA CRW
  Outlook v5 (plus Tuesday-release and 494-cell overlap-dedup sensitivities and
  matched relative economic value; Table V(a)).
- `native5km_bootstrap_5seed.json`: five-seed native 5-km CoralTemp retraining
  and 180-day moving-block bootstrap comparisons in the Great Barrier Reef
  subregion (Table V(b)).
- `ecology_fig8_vnorm.json`: globally deduplicated *in situ* Reef Check
  bleaching discrimination (ROC-AUC, AP, and paired region--year / site
  bootstrap CIs across 3,323 / 3,269 / 3,235 surveys and 38 region--year
  clusters; Table V(c)).
- `samecache_permutation_5seed.json`: exact same-cache fixed-marginal temporal
  and spatial member-permutation ablations and frozen-mean time-only AR(1)
  controls (Table VI(c)).
- `event_lead_time_5seed.json`: outbreak detection counts, median warning lead
  times, and issue/episode false alarm ratios across 27 regional episodes.
- `spatial_spectra.json`: 2-D spatial power spectrum diagnostics around
  ~1 cycle/degree comparing unnormalized and variance-normalized bilinear
  forcing.
- `l4_propagation.json`: daily Level-4 OISST analysis error propagation into
  84-day DHW CRPS and Alert Level 1 Brier scores.
- `pofd_vnorm_5seed.json`: pooled 84-day hit rates at 5% and 10% POFD.
- `product_break_2016.json`: pre- and post-2016 OISST vs. CoralTemp offset
  diagnostics.
- `extra_manuscript_metrics_vnorm.json`: warming-adjusted climatology skill
  (fixed, linear trend, causal rolling 30-year), reliability curves, Alert
  Level 2 metrics, and initial-state stratification.
- `table1_study_areas.csv` and `learned_modes.csv`: study-province metadata and
  learned modal timescales.
