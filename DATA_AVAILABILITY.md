# Data Availability

This public release does not include raw voice-phishing recordings, AI-Hub
counseling data, private call transcripts, processed train/validation/test
splits, case-level predictions, or any text containing personally identifiable
information.

These materials are excluded because they may contain sensitive speech content,
private financial or identity information, or third-party data governed by
licensing restrictions.

Instead, this repository provides:

- executable Colab notebooks for preprocessing, augmentation, model training,
  STT-noise simulation, INT8 quantization, OOD fail-safe evaluation, PII masking,
  and hybrid policy simulation;
- aggregate result tables used in the manuscript;
- manuscript-ready figures;
- experiment summaries and checksums for released assets.

Users who have lawful access to equivalent private datasets can reproduce the
pipeline by placing their data in the paths expected by the notebooks or by
editing the input-path cells.

Synthetic hard-negative generation procedures are included in the notebooks,
but generated examples should be reviewed before redistribution because they
may resemble realistic scam or counseling utterances.
