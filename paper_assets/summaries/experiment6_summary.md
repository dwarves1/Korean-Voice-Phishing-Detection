
# Experiment 6 Final Policy Summary

## Input and validation

- Prediction file: `/content/drive/MyDrive/vp/experiment5_ood_hardnegative_outputs/predictions/experiment5_predictions_with_confidence.csv`
- Main model: `INT8_dynamic`
- Main threshold: `0.93`
- Representative test samples: `513`
- Scenario-all test samples: `792`
- Merge validation: `{'PASS': 6}`

## PII masking

- Overall precision: `0.9797`
- Overall recall: `1.0000`
- Overall F1: `0.9897`
- Leakage rate: `0.0000`

## Selected policy configurations

```text
        policy_name policy_family  low_conf_threshold  cloud_phishing_threshold  novel_override_threshold  domain_normal_threshold  benign_guard_block_threshold  low_conf_margin  risk_trigger_min_hits  use_domain_trigger  use_simple_risk_trigger  use_novel_trigger  require_strong_risk_for_phishing_override  allow_domain_safety_normal_override selected_from_candidate  selection_objective
Hybrid_safety_first      selected                0.93                       0.6                      0.45                     0.30                          0.75             0.18                    2.0                True                     True               True                                      False                                 True                     NaN                  NaN
    Hybrid_balanced      selected                0.90                       0.7                      0.55                     0.25                          0.80             0.20                    2.0                True                    False               True                                       True                                 True          candidate_0124             0.664082
Hybrid_conservative      selected                0.85                       0.6                      0.45                     0.25                          0.70             0.20                    2.0               False                    False               True                                       True                                 True          candidate_0000            -0.012092
```

## Representative strategy comparison

```text
               strategy          group_name  samples  normal_samples  phishing_samples  ood_samples  hard_negative_samples  accuracy  precision  recall     f1  normal_fpr  phishing_fnr  hard_negative_fpr  ood_pred_phishing_rate  ood_safe_handled_rate  cloud_escalation_rate  tn  fp  fn  tp
Cloud_proxy_only_masked representative_test      513             376               137          234                     60    0.7057     0.4703  0.8102 0.5952      0.3324        0.1898             0.8667                  0.3333                 1.0000                 1.0000 251 125  26 111
   Cloud_proxy_only_raw representative_test      513             376               137          234                     60    0.7057     0.4703  0.8102 0.5952      0.3324        0.1898             0.8667                  0.3333                 1.0000                 1.0000 251 125  26 111
        Hybrid_balanced representative_test      513             376               137          234                     60    0.9669     0.8947  0.9927 0.9412      0.0426        0.0073             0.0000                  0.3889                 0.9444                 0.3489 360  16   1 136
    Hybrid_conservative representative_test      513             376               137          234                     60    0.8694     0.6716  1.0000 0.8035      0.1782        0.0000             0.0000                  0.6154                 0.7179                 0.1852 309  67   0 137
    Hybrid_safety_first representative_test      513             376               137          234                     60    0.8148     0.5963  0.9489 0.7324      0.2340        0.0511             0.3833                  0.3889                 0.9444                 0.7719 288  88   7 130
          SLM_only_INT8 representative_test      513             376               137          234                     60    0.8226     0.6237  0.8467 0.7183      0.1862        0.1533             0.0000                  0.5427                 0.6111                 0.0000 306  70  21 116
```

## Recommended thesis wording

Experiment 6 evaluates a privacy-preserving hybrid fail-safe architecture in which an on-device INT8 SLM handles high-confidence cases locally, while selected uncertain or risky cases are reviewed by a masked-input cloud reviewer proxy. Validation-based policy selection shows that the proposed hybrid architecture can be operated in safety-first, balanced, or conservative modes. The result should be interpreted as a trade-off analysis of an architectural fail-safe design because the cloud reviewer is a deterministic rule-based proxy rather than a deployed Cloud LLM.
