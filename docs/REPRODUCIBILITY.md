# Reproducibility runbook

## Level 1: synthetic demo and unit tests (CPU, no external data)

```bash
python scripts/run_demo.py
pytest
```

This validates:

- exact L2-norm variance normalization (`interpolation_sd`) restoring unit
  marginal variance across bilinearly upsampled coarse grids;
- zero-initialized `ModalDecoder` parity with the wrapped SST backbone,
  deterministic seeded ensemble generation, state-dependent spread, and
  basin-scale EOF noise augmentation (`BasinNoise`);
- exact parameter parity of matched MLP/linear residual controls
  (`MatchedResidual`);
- strictly causal multi-band decomposition, historical analog split safety,
  CRW causal recalibration and Murphy decomposition, and paired moving-block
  bootstrap utilities.

## Level 2: archived manuscript reference verification (CPU)

```bash
python scripts/reproduce_reference.py
```

Using the archived five-seed tables under `reference_results/`, this script
verifies the headline metrics reported in the manuscript and writes
`outputs/verification.json`:

1. Member-wise vs. mean-SST decoding on identical Coral-SMD trajectories
   (`1.02` vs. `0.32` degC-weeks against `1.15` observed at 84 days; `1.723` vs.
   `2.173` degC-weeks RMSE, Table II);
2. Unified five-seed 2016--2025 four-region OISST metrics (`0.572` 84-day DHW
   CRPS, `5.87e-2` DHW >= 4 Brier score, `0.052` regional alert-area CRPS,
   `0.235` `twCRPS_4`), beating the strongest five-seed deep ensembles (`0.714`,
   `-19.9%`), damped persistence + AR (`0.671`, `-14.8%`), and all five 31-year
   statistical post-processors in four-region mean CRPS (Table III);
3. Cross-backbone generality across seven SST backbones (`34.4%` static RMSE
   spread narrowed to `5.3%` with SMD, Table IV);
4. Sunday-ending 2018--2025 5-km CoralTemp weekly BAA >= 3 hindcast skill under
   a 14-day final-OISST lag (`+0.264` pooled 84-day BSS vs. `+0.146` for
   causally recalibrated NOAA CRW Outlook and `-0.458` for raw CRW, Table V(a));
5. Cross-product 0.25-deg CoralTemp retraining (`0.599` 84-day CRPS) and native
   5-km GBR subregion retraining (`0.218 / 0.467 / 0.699` CRPS at 28/56/84 days,
   84-day SSR `0.61` vs. `0.28` for DeepAR, Table V(b));
6. Globally deduplicated Reef Check severe-bleaching (>30%) pooled ROC-AUC
   (`0.802`, `0.810`, `0.767` across `3,323`, `3,269`, `3,235` surveys at
   28/56/84 days, Table V(c));
7. Component ablations and exact same-cache fixed-marginal permutations
   (unnormalized `0.596` with `94.5%` ~1 cycle/degree checkerboard reduction,
   basin `+5/+10` EOFs `0.049` alert-area CRPS, matched MLP/linear residuals
   `0.583`, no-residual `0.693`, time-permuted `0.725` CRPS / `0.22` SSR,
   space-permuted `0.572` CRPS / `0.057` alert-area CRPS, proper `twCRPS` loss
   `0.590`, Table VI);
8. Outbreak warning lead time (`27/27` episodes detected at 28-day horizon,
   `21.0`-day median lead at `8.5%` issue FAR; `63.0`-day combined 28--84-day
   median lead), daily Level-4 retrieval error propagation (`|Delta CRPS| <
   0.0014`), and warming-adjusted climatology skill (`+0.208` to `+0.310`
   CRPSS; `+0.663` vs. DHW persistence).

## Level 3: full training and evaluation pipeline (GPU + public datasets)

After downloading and building the public datasets listed in `docs/DATA.md`:

1. Train the five-seed variance-normalized Coral-SMD ensemble (`seeds 2026--2030`,
   regions `SCS`, `CT`, `GBR`, `CAR`):
   ```bash
   python train.py --region GBR --model itransformer --smd --variance_norm \
       --members 8 --loss crps --pred_len 84 --eval_horizons 28,56,84 \
       --seed 2026 --tag coral_smd_vnorm
   ```
2. Run multi-seed benchmarks, 31-year DP post-processing, 14-day-lagged CRW
   comparisons, fixed-marginal member-permutation ablations, and Reef Check
   diagnostics via `scripts/review_inference.py`, `scripts/review_postproc.py`,
   `scripts/review_crw.py`, `scripts/review_diagnostics.py`,
   `scripts/fixed_marginal_permutation_ablation.py`, and
   `cloud/run_tgrs_major.py`.
3. Verify the synthetic AR(1) HotSpot analytical propositions with
   `scripts/eaai_synthetic.py` and `scripts/theory_check.py`.

## Release integrity check

```bash
python scripts/audit_release.py
```

Verifies that no manuscript figures, rendered PDFs, embedded documentation
images, credentials, local user paths, or files >= 50 MB are present in the
working tree.
