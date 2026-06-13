# Korean Voice Phishing Detection

This repository contains the reproducibility package for a study on Korean
voice-phishing detection using small language models, hard-negative training,
STT-noise robustness evaluation, INT8 quantization, OOD fail-safe routing,
PII masking, and hybrid cloud-escalation policies.

The repository is intentionally limited to code, aggregate paper assets, and
privacy-safe summaries. Raw recordings, AI-Hub source data, processed transcript
splits, case-level predictions, and text containing personally identifiable
information are not redistributed.

## Repository layout

```text
notebooks/
  voice_phishing_experiment1_final_colab.ipynb
  voice_phishing_experiment2_model_comparison_colab.ipynb
  voice_phishing_experiment3_3class_cv_stt_final_colab.ipynb
  voice_phishing_experiment4_int8_ondevice_final_colab.ipynb
  voice_phishing_experiment5_ood_hardnegative_colab.ipynb
  voice_phishing_experiment6_hybrid_pii_failsafe_final_colab.ipynb

paper_assets/
  figures/             # manuscript-ready figures
  main_tables/         # compact tables intended for the main text
  reference_tables/    # aggregate reference tables
  summaries/           # experiment-level result summaries
  asset_manifest.csv   # checksums for released assets
```

## Experiments

1. Dataset-artifact analysis and hard-negative control.
2. Model comparison under performance, latency, and false-positive criteria.
3. Three-class phishing-type classification with realistic Korean STT noise.
4. INT8 on-device feasibility analysis.
5. OOD and hard-negative fail-safe threshold evaluation.
6. Hybrid PII masking and cloud-escalation policy simulation.

## Running the notebooks

The notebooks are designed for Google Colab. To rerun them:

1. Open a notebook from `notebooks/` in Colab.
2. Mount Google Drive when prompted.
3. Place an authorized private dataset in the Drive path expected by the
   notebook, or edit the `DATA_CANDIDATES` / input-path cells.
4. Run cells from top to bottom.

The released notebooks preserve the full preprocessing, training, evaluation,
figure-generation, and table-generation logic, but their execution outputs have
been cleared before publication.

## Paper assets

The compact manuscript tables are in `paper_assets/main_tables/`.
The manuscript-ready figures are in `paper_assets/figures/`:

- `figure01_dataset_composition_by_source.png`
- `figure02_hard_negative_fpr_by_condition.png`
- `figure03_performance_latency_tradeoff.png`
- `figure04_size_and_f1_preservation.png`
- `figure05_ood_detection_auc_aupr.png`
- `figure06_hybrid_failsafe_pipeline.png`
- `figure07_pii_masking_metrics.png`
- `figure08_policy_tradeoff_frontier.png`

The asset manifest records SHA-256 checksums so the uploaded tables and figures
can be checked against the public release.

## Data availability

See `DATA_AVAILABILITY.md` for the privacy and licensing policy applied to this
release.
