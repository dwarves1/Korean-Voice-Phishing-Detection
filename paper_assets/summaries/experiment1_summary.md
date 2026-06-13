# Experiment 1 Final Summary

## Recommended paper tables
- Table 1: `paper_table1_dataset_composition.csv`
- Table 2: `paper_table2_binary_real_hardnegative_summary.csv`
- Table 3: `paper_table3_hard_negative_fpr.csv`
- Table 4: `paper_table4_surface_only_artifact_baseline.csv`
- Table 5: `paper_table5_source_prediction_metrics.csv`
- Table 6: `paper_table6_experiment1_integrated_results.csv`

## Recommended paper figures
- Figure 1: dataset composition by source
- Figure 2: pruned word-count distribution
- Figure 3: augmented-to-original similarity
- Figure 4: TF-IDF SVD projection
- Figure 5: real-test F1
- Figure 6: hard-negative FPR
- Figure 7: top TF-IDF coefficients
- Figure 8: surface-only FPR
- Figure 9: source-prediction confusion matrix

## Interpretation flags
- [high] source_label_confounding: Each source appears in only one binary label. Interpret binary results with artifact controls.
- [high] source_prediction_easy_after_pruning: Source remains easily predictable after artifact pruning.

## Suggested wording
We evaluated raw, normalized, and artifact-pruned text under real-test and synthetic hard-negative settings. Hard-negative normal calls were used as a separate robustness set to measure false positives on legitimate calls containing phishing-related keywords. Source-prediction and surface-only baselines were additionally used to quantify residual dataset artifacts.