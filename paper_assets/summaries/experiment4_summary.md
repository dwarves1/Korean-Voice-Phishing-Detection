# Experiment 4 Final INT8 On-Device Proxy Profiling Summary

## Task
Binary first-stage voice-phishing detection using KLUE-RoBERTa. FP32 and INT8 dynamic quantization are compared under the same split, clean test, hard-negative test, and target-WER20 STT stress-test set.

## Important Reporting Notes
- STT stress test target WER: 0.20
- Actual mean approx WER: 30.06%
- CPU latency repeats: 3 repeats x 80 samples
- CPU/RAM profiling is a Colab CPU proxy, not a physical smartphone benchmark.

## Main Quantization Effect
| comparison           | stt_test_label                                             |   stt_target_wer |   stt_actual_mean_approx_wer |   stt_actual_mean_approx_wer_pct |   latency_repeats |   latency_samples_per_repeat |   fp32_weight_size_mb |   int8_weight_size_mb |   weight_size_reduction_pct |   fp32_cpu_mean_latency_ms |   fp32_cpu_mean_latency_std_ms |   int8_cpu_mean_latency_ms |   int8_cpu_mean_latency_std_ms |   cpu_mean_latency_reduction_pct |   fp32_cpu_p95_latency_ms |   fp32_cpu_p95_latency_std_ms |   int8_cpu_p95_latency_ms |   int8_cpu_p95_latency_std_ms |   cpu_p95_latency_reduction_pct |   fp32_rss_delta_mb_proxy |   int8_rss_delta_mb_proxy | rss_proxy_note                                                                                     |   fp32_clean_combined_f1 |   int8_clean_combined_f1 |   clean_f1_preservation_pct |   fp32_stt_stress_f1 |   int8_stt_stress_f1 |   stt_stress_f1_preservation_pct |   fp32_hard_negative_fpr |   int8_hard_negative_fpr |   fp32_clean_normal_fpr |   int8_clean_normal_fpr |
|:---------------------|:-----------------------------------------------------------|-----------------:|-----------------------------:|---------------------------------:|------------------:|-----------------------------:|----------------------:|----------------------:|----------------------------:|---------------------------:|-------------------------------:|---------------------------:|-------------------------------:|---------------------------------:|--------------------------:|------------------------------:|--------------------------:|------------------------------:|--------------------------------:|--------------------------:|--------------------------:|:---------------------------------------------------------------------------------------------------|-------------------------:|-------------------------:|----------------------------:|---------------------:|---------------------:|---------------------------------:|-------------------------:|-------------------------:|------------------------:|------------------------:|
| FP32_to_INT8_dynamic | STT stress test (target WER20; actual approx WER reported) |              0.2 |                     0.300614 |                          30.0614 |                 3 |                           80 |               422.004 |               177.431 |                      57.955 |                    394.805 |                         26.488 |                    268.781 |                        7.27887 |                          31.9206 |                   906.206 |                       99.8299 |                   647.465 |                       26.8654 |                         28.5521 |                   5.32812 |                   237.973 | Process-level Colab RSS delta is noisy and should not be interpreted as physical-device RAM usage. |                        1 |                        1 |                         100 |                    1 |                    1 |                              100 |                        0 |                        0 |                       0 |                       0 |

## Device Feasibility Checks
| criterion                                 | threshold   |   observed | passed   | paper_note                                                                                               |
|:------------------------------------------|:------------|-----------:|:---------|:---------------------------------------------------------------------------------------------------------|
| CPU proxy p95 latency below 500 ms        | < 500 ms    |    647.465 | False    | Repeated Colab CPU proxy result; real smartphone measurement should be reported separately if available. |
| Weight size reduction above 50%           | >= 50%      |     57.955 | True     | Relative compression effect of INT8 dynamic quantization.                                                |
| Absolute INT8 weight size below 150 MB    | < 150 MB    |    177.431 | False    | Strict low-storage deployment criterion; failure means additional compression may be needed.             |
| Clean F1 preservation above 95%           | >= 95%      |    100     | True     | Compared on clean_combined_test.                                                                         |
| STT stress-test F1 preservation above 95% | >= 95%      |    100     | True     | Target WER20; actual mean approx WER 30.1%.                                                              |
| Hard negative FPR below 5%                | < 5%        |      0     | True     | False positive rate on synthetic hard-negative normal calls.                                             |

## STT Noise Audit
| test_set                 |   target_wer |   samples |   mean_approx_wer |   std_approx_wer |   min_approx_wer |   max_approx_wer | stt_source                | target_wer_label   |   actual_mean_approx_wer_pct | interpretation_label                                   |
|:-------------------------|-------------:|----------:|------------------:|-----------------:|-----------------:|-----------------:|:--------------------------|:-------------------|-----------------------------:|:-------------------------------------------------------|
| target_wer20_stress_test |          0.2 |       279 |          0.300614 |        0.0435744 |           0.1875 |         0.445755 | realistic_korean_stt_rule | target WER20       |                      30.0614 | target WER20 stress test; actual mean approx WER 30.1% |

## Interpretation Flags
- [info] clean_f1_preserved_after_int8: INT8 preserves 100.00% of FP32 clean-combined F1.
- [info] stt_stress_f1_preserved_after_int8: INT8 preserves 100.00% of FP32 STT stress-test F1.
- [info] model_size_reduced: INT8 reduces model weight size by 57.96%.
- [caution] absolute_size_target_not_met: INT8 weight size is 177.43 MB, which exceeds the strict 150 MB deployment target. Additional compression may be needed for low-storage devices.
- [info] cpu_latency_reduced: INT8 reduces repeated Colab CPU proxy mean latency by 31.92%.
- [caution] actual_stt_noise_above_target: The STT stress set was generated with target WER20, but actual mean approx WER is 30.1%. Report it as a stress test, not simply WER20.
- [caution] colab_cpu_proxy_not_real_device: Latency and RAM are measured on Colab/local CPU, not on a real smartphone NPU/CPU. Phrase this as proxy profiling unless a physical device benchmark is added.
- [caution] synthetic_stt_noise_used: STT stress-test evaluation uses realistic Korean STT error rules rather than real STT transcripts.

## Suggested Paper Wording
INT8 dynamic quantization was applied to the KLUE-RoBERTa binary first-stage detector to evaluate whether the proposed model can be compressed for on-device execution. Compared with the FP32 model, the INT8 model was evaluated on identical clean, hard-negative, and target-WER20 STT stress-test sets. The generated stress-test set had an actual mean approximate WER reported in the experiment table. The results report model size, repeated CPU batch-size-1 mean and p95 latency, process-level RAM proxy usage, and F1 preservation rate. Because profiling was conducted on Colab/local CPU rather than a physical smartphone, the latency result should be interpreted as an on-device feasibility proxy rather than a definitive mobile benchmark.

## Recommended Paper Tables
- Table 5: `paper_table4_quantization_effect_summary.csv`
- Table 6: `paper_table5_device_feasibility_summary.csv`
- Supplement: `paper_table2_fp32_int8_performance_all_sets.csv`, `paper_table3_fp32_int8_profile_latency_size_ram.csv`, `paper_table3c_latency_repeat_summary.csv`, `paper_table6_error_cases.csv`

## Recommended Paper Figures
- Figure 10: `paper_figure10_fp32_vs_int8_cpu_proxy_latency_repeated.png`
- Figure 11: `paper_figure11_size_and_f1_preservation_final.png`
- Supplement: `paper_figure12_performance_latency_tradeoff_final.png`, `paper_figure13_stt_stress_confusion_matrices.png`, `paper_figure14_false_positive_rate_final.png`