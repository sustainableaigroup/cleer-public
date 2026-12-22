# CLEER Dashboard

Public data and code for the [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/) by
[Sustainable AI Group](https://sustainableaigroup.com/), which estimates the energy and carbon of
AI inference for closed and open models. Methodology: [CLEER Technical Report](https://reports.sustainableaigroup.com/CLEER-Tech-Report).

## Changelog
Data releases follow the CLEER version (e.g. CLEER-Text-0926) with quarterly updates; dashboard
features may be updated between data releases.

### 2026-12-22 · Release 1226 (CLEER-Text-1226, CAIEC-1226, CAIWC-1226)
- **99 models** (72 closed, 27 open), up from 51, with energy, carbon and water from the
  [CLEER Technical Report](https://reports.sustainableaigroup.com/CLEER-Tech-Report/) 1226.
- **Performance is removed** from the model cards, sorting and charts. The score came from the Artificial
  Analysis Intelligence Index, which has changed version several times since August (4.1, 4.3, 5.0 and 5.1).
  Scores from different versions can't be compared, and older models are not rescored, so no single
  score covers every model on the dashboard.
- **Icons for measured and low-confidence models.** A shield marks open models measured directly. A chart
  line that turns to dashes marks closed-model estimates with a confidence score below 0.30 (CLEER
  Technical Report §5.2).
- **The price chart shows a trend line**, the typical value at each price, in place of the lowest value
  at each price. It names the 3 models furthest above and below.
- **The model list opens newest first.**
- **Verbosity** now covers 41 closed models, at each model's highest reasoning setting. Token counts are
  from Intelligence Index version 5.0, or from 4.3 scaled to match it. Models with only older counts
  (GPT-5.1, GPT-5.4 and Claude Opus 4.7) are no longer included.
- **Output prices** now come from [`data/prices.csv`](data/prices.csv), which lists the date each price
  was checked and can be updated between releases.
- Data schema 1.5.0: `intelligence_index` and the `capability_and_cost` fields are removed;
  `pricesChecked` is added.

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
