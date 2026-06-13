# Experiment 5 OOD and Hard Negative Defense Summary

## Task
Experiment 5 evaluates whether the INT8 first-stage detector can safely handle hard-negative normal calls and rule-based simulated OOD calls using max-softmax confidence thresholding.

## Main Model
- Main model: INT8_dynamic
- Selected threshold: 0.93

## Final Test Summary
|   threshold | split   | model_variant   |   clean_id_samples |   hard_negative_samples |   ood_samples |   clean_id_acceptance_rate |   clean_id_rejection_rate |   ood_rejection_rate |   ood_acceptance_rate |   ood_safe_handled_rate |   hard_negative_fpr |   normal_fpr |   phishing_miss_rate |   phishing_direct_detection_rate |   phishing_failsafe_rate |   objective | meets_constraints   | selected_from_validation   |
|------------:|:--------|:----------------|-------------------:|------------------------:|--------------:|---------------------------:|--------------------------:|---------------------:|----------------------:|------------------------:|--------------------:|-------------:|---------------------:|---------------------------------:|-------------------------:|------------:|:--------------------|:---------------------------|
|        0.95 | test    | FP32_reference  |                219 |                      60 |           234 |                   0.995434 |                0.00456621 |             0.179487 |              0.820513 |                0.760684 |                   0 |            0 |                    0 |                         0.983051 |                0.0169492 |    0.677204 | True                | True                       |
|        0.93 | test    | INT8_dynamic    |                219 |                      60 |           234 |                   0.995434 |                0.00456621 |             0.149573 |              0.850427 |                0.688034 |                   0 |            0 |                    0 |                         0.983051 |                0.0169492 |    0.64729  | True                | True                       |

## OOD AUROC/AUPR
| model_variant   | split      | ood_category              |   id_samples |   ood_samples |   auroc_ood_score |   aupr_ood_score |   mean_id_max_confidence |   mean_ood_max_confidence |
|:----------------|:-----------|:--------------------------|-------------:|--------------:|------------------:|-----------------:|-------------------------:|--------------------------:|
| FP32_reference  | validation | all_rule_based_ood        |          110 |           126 |          0.931566 |         0.942212 |                 0.999745 |                  0.975147 |
| FP32_reference  | validation | ood_general_conversation  |          110 |            42 |          0.940584 |         0.887855 |                 0.999745 |                  0.959424 |
| FP32_reference  | validation | ood_new_financial_inquiry |          110 |            42 |          0.953896 |         0.900682 |                 0.999745 |                  0.971719 |
| FP32_reference  | validation | ood_novel_phishing        |          110 |            42 |          0.900216 |         0.821857 |                 0.999745 |                  0.994298 |
| FP32_reference  | test       | all_rule_based_ood        |          219 |           234 |          0.949577 |         0.943236 |                 0.998067 |                  0.959106 |
| FP32_reference  | test       | ood_general_conversation  |          219 |            78 |          0.958436 |         0.891829 |                 0.998067 |                  0.949164 |
| FP32_reference  | test       | ood_new_financial_inquiry |          219 |            78 |          0.961597 |         0.884291 |                 0.998067 |                  0.939684 |
| FP32_reference  | test       | ood_novel_phishing        |          219 |            78 |          0.928697 |         0.831756 |                 0.998067 |                  0.98847  |
| INT8_dynamic    | validation | all_rule_based_ood        |          110 |           126 |          0.960101 |         0.965936 |                 0.999714 |                  0.974137 |
| INT8_dynamic    | validation | ood_general_conversation  |          110 |            42 |          0.952381 |         0.908515 |                 0.999714 |                  0.950266 |
| INT8_dynamic    | validation | ood_new_financial_inquiry |          110 |            42 |          0.98355  |         0.958751 |                 0.999714 |                  0.97854  |
| INT8_dynamic    | validation | ood_novel_phishing        |          110 |            42 |          0.944372 |         0.885599 |                 0.999714 |                  0.993606 |
| INT8_dynamic    | test       | all_rule_based_ood        |          219 |           234 |          0.967685 |         0.964039 |                 0.998994 |                  0.96154  |
| INT8_dynamic    | test       | ood_general_conversation  |          219 |            78 |          0.965724 |         0.907659 |                 0.998994 |                  0.965234 |
| INT8_dynamic    | test       | ood_new_financial_inquiry |          219 |            78 |          0.985657 |         0.939014 |                 0.998994 |                  0.968347 |
| INT8_dynamic    | test       | ood_novel_phishing        |          219 |            78 |          0.951674 |         0.87734  |                 0.998994 |                  0.951038 |

## OOD Category Summary
|   threshold | split   | model_variant   | ood_category              |   samples |   ood_rejection_rate |   ood_acceptance_rate |   accepted_pred_phishing_rate |   accepted_pred_normal_rate |   mean_max_confidence |
|------------:|:--------|:----------------|:--------------------------|----------:|---------------------:|----------------------:|------------------------------:|----------------------------:|----------------------:|
|        0.95 | test    | FP32_reference  | ood_general_conversation  |        78 |             0.166667 |              0.833333 |                      0.487179 |                    0.346154 |              0.949164 |
|        0.95 | test    | FP32_reference  | ood_new_financial_inquiry |        78 |             0.24359  |              0.75641  |                      0        |                    0.75641  |              0.939684 |
|        0.95 | test    | FP32_reference  | ood_novel_phishing        |        78 |             0.128205 |              0.871795 |                      0.641026 |                    0.230769 |              0.98847  |
|        0.93 | test    | INT8_dynamic    | ood_general_conversation  |        78 |             0.179487 |              0.820513 |                      0.576923 |                    0.24359  |              0.965234 |
|        0.93 | test    | INT8_dynamic    | ood_new_financial_inquiry |        78 |             0.115385 |              0.884615 |                      0.166667 |                    0.717949 |              0.968347 |
|        0.93 | test    | INT8_dynamic    | ood_novel_phishing        |        78 |             0.153846 |              0.846154 |                      0.653846 |                    0.192308 |              0.951038 |

## Interpretation Flags
- [caution] rule_based_ood_used: OOD sets are rule-based simulated data, not independently collected real-world OOD calls.
- [info] hard_negative_fpr_controlled: Hard-negative FPR at the selected threshold is 0.000.
- [info] phishing_miss_rate_controlled: Phishing miss rate at the selected threshold is 0.000.
- [caution] ood_rejection_limited: OOD rejection rate at the selected threshold is 0.150; max-softmax confidence alone may be insufficient for OOD detection.
- [info] ood_score_auc_strong: OOD AUROC using 1 - max confidence is 0.968.

## Suggested Paper Wording
To evaluate operational safety beyond in-distribution classification, the INT8 first-stage detector was tested with hard-negative normal calls and rule-based simulated OOD calls. A confidence threshold was selected on the validation split and then applied to the held-out test split. The analysis reports ID acceptance, OOD rejection, hard-negative false positive rate, phishing miss rate, and AUROC/AUPR for the OOD score defined as 1 minus max softmax confidence. Because the OOD set is rule-based rather than independently collected, the results should be interpreted as a controlled stress test of fail-safe behavior rather than a complete real-world OOD benchmark.

## Recommended Paper Tables
- Main: `paper_table8_final_threshold_test_summary.csv`
- Main: `paper_table9_ood_detection_auroc_aupr.csv`
- Supplement: `paper_table4_validation_threshold_sweep.csv`, `paper_table8b_final_ood_category_test_summary.csv`, `paper_table10_accepted_ood_cases.csv`

## Recommended Paper Figures
- Figure 15: `paper_figure15_confidence_distribution_by_group.png`
- Figure 16: `paper_figure16_threshold_tradeoff_validation.png`
- Figure 17: `paper_figure17_ood_rejection_by_category.png`
- Figure 18: `paper_figure18_ood_detection_auc_aupr.png`