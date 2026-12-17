# CLEER Dashboard

Public data and code for the [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/) by
[Sustainable AI Group](https://sustainableaigroup.com/), which estimates the energy and carbon of
AI inference for closed and open models. Methodology: [CLEER Technical Report](https://reports.sustainableaigroup.com/CLEER-Tech-Report).

## Changelog
Data releases follow the CLEER version (e.g. CLEER-Text-0926) with quarterly updates; dashboard
features may be updated between data releases.

### 2026-12-17 · Output price in place of cost per session
- The chart's price axis and the model cards now show each model's **output price per 1M
  tokens** (Artificial Analysis), the same for every session type. Cost per session is no
  longer shown or published.
- On the price chart, the "per $" guide lines are replaced by a frontier: the models that no
  cheaper model beats on the metric shown.
- Data schema 1.4.0: `cost_usd` is removed from `results` and `results_verbosity_adjusted`;
  each model has `output_price_usd_per_mtok`. The CSV drops `cost_usd`, `energy_wh_per_usd` and
  their `vadj_` copies.

### 2026-12-17 · Water (CAIWC-1226)
- Added **Water** as a third metric, from the
  [Closed AI Water Calculation](https://reports.sustainableaigroup.com/ai-water/) (CAIWC-1226):
  freshwater consumed per session at the chip factories, in the data center's cooling and at the
  power plants. Defaults are the 2024 US data center average for cooling (0.57 L per kWh of server
  energy) and Electricity Maps' 2025 US grid average (1.27 L per kWh). A Water control sets the
  location (US average or 7 grid regions) and the cooling type; PUE and carbon intensity keep their
  own controls. Model cards show the 3 parts, the total, a scarcity-weighted result (AWARE 2.0) and
  a kitchen comparison. How to read these numbers links the water report and the
  [AI water explorer](https://sustainableaigroup.com/water-explorer).
- Data schema: optional top-level `water` block for the water factors. Nothing else changes.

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
