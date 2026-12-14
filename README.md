# CLEER Dashboard

Public data and code for the [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/) by
[Sustainable AI Group](https://sustainableaigroup.com/), which estimates the energy and carbon of
AI inference for closed and open models. Methodology: [CLEER Technical Report](https://reports.sustainableaigroup.com/CLEER-Tech-Report).

## Changelog
Data releases follow the CLEER version (e.g. CLEER-Text-0926) with quarterly updates; dashboard
features may be updated between data releases.

### 2026-12-14 · Dashboard update
- Added **Account for model development?** toggle. When on, each session includes its share of
  the provider's training, research and experimentation, using the development ratio from the
  Closed AI Emissions Calculation (§9; see Beyond Inference). Open models get the same ratio,
  for comparison. Model cards list the multiplier for each phase.


### 2026-10-30 · Dashboard update
- Added **Account for verbosity variation?** toggle. When on, each model's output tokens are
  scaled by its verbosity relative to the median model, based on Artificial Analysis
  Intelligence Index output tokens per task. Models without verbosity data are hidden while
  the toggle is on.

### 2026-09-29 · Launch (CLEER-Text-0926)
- Public launch of the CLEER Dashboard: 51 models (35 closed, 16 open) across chat and agentic
  workloads, with energy and carbon per session and adjustable PUE and grid intensity.

## License

This repository uses separate licenses for software and data:

- Software in `/app` and `/scripts` is licensed under the
  [Apache License 2.0](LICENSE).
- Data in `/data` is licensed under the
  [Creative Commons Attribution-NonCommercial 4.0 International License](data/LICENSE).

Commercial use of the data requires separate written permission from
[Sustainable AI Group](https://sustainableaigroup.com/).

Unless explicitly stated otherwise, documentation and other repository content
are licensed under the Apache License 2.0.
