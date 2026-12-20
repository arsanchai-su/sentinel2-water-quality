# Revision analyses (RSASE-D-26-02637, major revision)

This folder contains the notebooks that produce the analyses added in the major revision of
*Machine Learning-Based Prediction of Turbidity, Suspended Solids, and Dissolved Oxygen Using
Sentinel-2 and Environmental Context in Southern Thailand*, together with the resulting summary
tables and figures.

## Contents

| Path | What it does | Manuscript items |
|---|---|---|
| `Colab_1_Modeling_Revision.ipynb` | Reproduces the historical configurations; strictly training-only re-selection (pooled leave-one-year-out within 2019–2023); station-cluster bootstrap CIs (2,000 resamples) and paired S2-only vs S2 + Context tests with Holm adjustment; LOSO and LOYO; negative-R² diagnostics; Duan smearing; refit stability (300 refits); SHAP refit stability; sensitivity summary | Tables 4–6, 8, S1–S6; Figs. 3, 4, 8, S1, S2 |
| `Colab_2_Maps_GEE_Sensitivity.ipynb` | Maps from the locked models with out-of-domain screening and gap-filled, smoothed GSMaP/ERA5-Land layers; Earth Engine inputs for the sensitivity analyses | Figs. 5–7 and 9; Table S7 |
| `GEE_TableS6_buffer_DynamicWorld.ipynb` | Re-extracts the Sentinel-2 features with 50-m and 200-m buffers using the unchanged functions of `src/02_station_features/01_CAL_make_gg_ee_rswq_clean_2562_2568_b100_v4.ipynb`, and computes year-specific Dynamic World land-cover fractions | Table S6 |
| `results/` | Summary tables written by the notebooks (no record-level data) | see below |
| `figures/` | Figures written by `Colab_1` | Figs. 3, 4, 8, S1, S2 |
| `requirements.txt` | Package versions used (Python 3.11) | — |

### Result tables

| File | Content |
|---|---|
| `T4_dataflow.csv` | Records retained at each stage (826 → 112 matchups) |
| `T5_reproduction.csv` | Test-set metrics of the historical configurations |
| `T6_bootstrap_ci.csv` | R², RMSE, MAE, Spearman's ρ and bias with 95% station-cluster bootstrap CIs |
| `T6_paired_tests.csv` | ΔR² and ΔRMSE (S2 + Context − S2-only) with 95% CIs, raw and Holm-adjusted p-values |
| `T6_training_only.csv` | Test-set metrics after training-only re-selection |
| `T_LOSO.csv`, `T_LOYO.csv` | Leave-one-station-out and leave-one-year-out metrics |
| `T_benchmarks.csv` | Reference and nonlinear benchmark models |
| `T_smearing.csv` | Effect of Duan's smearing correction |
| `T_refit_stability.csv` | Test R² over 300 bootstrap refits |
| `T_negR2_diagnostics.csv` | Diagnostics of models with negative R² |
| `T8_shap_refit.csv`, `T_shap_groups.csv` | SHAP ranking stability and predictor-group shares |
| `T_S1_descriptives.csv`, `T_S2_counts.csv`, `T_S2_bias_tests.csv` | Descriptive statistics, counts by group and selection-bias tests |
| `T_S6_sensitivity.csv`, `T_S6_sensitivity_GEE.csv` | Sensitivity analyses (buffer radius, without B1/B9, Dynamic World) |

## How to run

1. Obtain the processed data archive `Water_Quality_Processed_Handoff_Windows_v2.zip` from the
   authors (see *Data availability*). Place it, unextracted and unrenamed, at the top level of
   *My Drive*.
2. Open `Colab_1_Modeling_Revision.ipynb` in Google Colab and choose *Runtime ▸ Run all*. The
   notebook mounts Drive, checks the SHA-256 of the archive and extracts it. Outputs are written to
   `My Drive/RSASE_revision_outputs/` (about 40–80 min; `FAST = True` takes about 5 min).
3. Open `Colab_2_Maps_GEE_Sensitivity.ipynb`, set `GEE_PROJECT` to an Earth Engine project you can
   use, run the pip cell, restart the session once (scikit-learn 1.7.2 is required to load the
   locked models) and choose *Run all*. Sections 2–4 do not need Earth Engine.
4. For Table S6, open `GEE_TableS6_buffer_DynamicWorld.ipynb`, set `GEE_PROJECT` and `ARCHIVE`
   (the folder where the archive was extracted) and run it. Then run `Colab_1` again; Section 12
   writes `T_S6_sensitivity.csv`.

Random seeds: 42 (Tur, DO) and 19 (SS); bootstrap generator seed 42.

## Data availability

The in situ water-quality records, the satellite–field matchup table and the fitted models are not
included in this repository. They are available from the corresponding author on reasonable request,
as stated in the *Data and code availability* section of the paper.
