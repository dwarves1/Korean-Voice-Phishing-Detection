# Experiment 2 Summary

## Default setting
- Input column: `text_pruned`
- Training data: original phishing train + augmented phishing + real normal train + synthetic hard-negative train
- Evaluation: real test, synthetic hard-negative test, combined test

## Recommended paper tables
- Table 1: `paper_table1_experiment2_split_summary.csv`
- Table 2: `paper_table2_model_performance_all_tests.csv`
- Table 3: `paper_table3_model_profile_latency_size.csv`
- Table 4: `paper_table4_model_comparison_summary.csv`
- Table 5: `paper_table5_hard_negative_fpr_by_model.csv`
- Table 6: `paper_table6_model_efficiency_latency.csv`
- Table 7: `paper_table7_best_model_error_cases.csv`

## Recommended paper figures
- Figure 1: combined test F1 by model
- Figure 2: hard-negative FPR by model
- Figure 3: performance-latency trade-off
- Figure 4: performance-model size trade-off
- Figure 5: best model confusion matrix

## Interpretation flags
- [info] hard_negative_fpr_zero_for_best_model: At least one model achieves zero false positives on the synthetic hard-negative test set.
- [info] high_combined_test_f1: The best model maintains high F1 on the combined real plus hard-negative test set.
- [info] recommended_model: Recommended model by combined F1, hard-negative FPR, and CPU latency: TF-IDF + Logistic Regression.

## Suggested wording
Experiment 2 compares TF-IDF logistic regression and Korean transformer classifiers under the artifact-pruned, hard-negative-enhanced setting established in Experiment 1. In addition to real-test F1, hard-negative false positive rate, model size, and batch-size-1 latency are reported to assess suitability for an on-device first-stage detector.