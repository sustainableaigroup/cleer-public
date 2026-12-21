# CLEER Implementation Specification

Preview for release 1226. This copy of the CLEER Implementation Specification has every licensed value removed, and its example values come from the synthetic rows in this folder. Licensees receive the full specification with each quarterly release.

This specification tells you how to turn AI token usage into energy, greenhouse gas emissions and water with the CLEER factor tables. You build the joins and the calculation in your own system; the reference script `cleer_reference.py` implements everything here and lets you check your results row by row. Where the script and this specification differ, the specification applies.

The methods behind the factors are in three public reports. This specification cites them by section (for example CAIEC §6.3):

- [CLEER Technical Report](https://reports.sustainableaigroup.com/CLEER-Tech-Report/): how the per-token energy factors are estimated
- [Closed AI Emissions Calculation](https://reports.sustainableaigroup.com/ai-emissions/): facility energy, emissions, and the provider and regional factors
- [Closed AI Water Calculation](https://reports.sustainableaigroup.com/ai-water/): the water factors

The package is licensed to your organization under your CLEER License Agreement. `LICENSE.md` summarizes what you can and cannot do with it.

## 1. Overview

We supply three tables, each a CSV with a version string:

| Table | Key | Refreshed |
| --- | --- | --- |
| `cleer_model_factors.csv` | `cleer_model_id` | Every quarterly release |
| `provider_factors.csv` | `provider` | Reviewed every release; a new version when a factor or its evidence changes |
| `regional_factors.csv` | `data_center_region` | Shipped in every release; revised only when its sources change |

You supply the usage data, run the join and the calculation, and own the results. A result depends only on its usage row and the versions of the tables it used, so any row can be reproduced and recalculated later.

Every usage row produces two footprints. The inference footprint is the energy and emissions of answering your requests. The inventory footprint adds your share of the energy the provider spent developing the models you used. Both are on every output row, with water in liters beside the emissions. §6 says which to use in which report.

## 2. Usage data

### 2.1 Fields

One row per model per day is recommended. Daily rows roll up to any reporting period.

| Field | Required | Use |
| --- | --- | --- |
| `activity_date` | Yes | Passed through |
| `model_name` | Yes | Matched to `cleer_model_id` (§3) |
| `provider` | Yes | Join key to the provider table. For a closed model, the company that built it (anthropic, google, openai), not the platform that billed it: Claude on Amazon Bedrock is anthropic, and OpenAI models on Azure are openai. For an open-weight model (`open_weight` = TRUE), the provider row is chosen from `tool` (below) |
| `tool` | For open-weight models | The platform or product the usage came from. Identifies the serving provider of open-weight models; otherwise passed through |
| `uncached_input_tokens` | Yes | Input tokens processed in full. Excludes cache reads and cache writes |
| `cached_input_tokens` | Yes | Input tokens read from a prompt cache |
| `cache_creation_input_tokens` | Yes | Input tokens written to a prompt cache. Counted at the full input factor (§5, Step 1) |
| `output_tokens` | Yes | Output tokens, including reasoning or thinking tokens |
| `data_center_region` | No | The region where inference ran, only where the platform confirms it (§2.3). Written as platform and region code: `aws:us-east-1`, `azure:swedencentral`, `gcp:us-central1` |
| `inference_scope` | No | How far the request could be routed: `region`, `geo:us`, `geo:eu`, `geo:apac`, `geo:jp`, `geo:au` or `global` (§2.3). Not used in the calculation today |
| `customer_id` | No | Your own identifier for a customer, business unit or team, if you calculate for more than one. Passed through |
| `product` | No | Passed through |
| `input_tokens`, `total_tokens` | No | Used only for the identity checks in §7 |
| `requests`, `cost_usd` | No | Not used. Token counts fully describe the activity |

Blank token fields count as zero. Keep any other identifiers you hold (API key, project, team, user) for your own allocation; the calculation does not use them.

Serving provider for open-weight models, matched as a case-insensitive substring of `tool`:

<!-- cleer:check serving-providers -->
| `tool` contains | Serving provider |
| --- | --- |
| bedrock | amazon |
| azure | microsoft |
| cursor | cursor |

An open-weight row whose `tool` matches none of these joins the default provider row and is flagged.

### 2.2 Mapping provider telemetry

Providers count cached and reasoning tokens differently. Check each source against §2.1 before the first run.

- **Anthropic** reports input excluding cache reads and cache writes, and gives those as separate counts. Map them directly. Claude on Amazon Bedrock and Google Vertex AI follows the same convention.
- **OpenAI** reports input including cached tokens, so `uncached_input_tokens` is input minus the cached count. Output already includes reasoning tokens. Azure OpenAI follows the same convention.
- **Google** reports input including cached tokens and thinking tokens separately. `output_tokens` = `candidatesTokenCount` + `thoughtsTokenCount`, and `toolUsePromptTokenCount` (tool results fed back to the model) is added to `uncached_input_tokens`. `totalTokenCount` is the sum of the prompt, candidate, tool-use prompt and thinking counts, so the mapped fields reconcile to it. Do not derive output as total minus prompt: that counts tool-use prompt tokens as output.
- **Other tools**, such as Cursor: check the export against §2.1.

Where a source does not separate cache writes from uncached input, no adjustment is needed (CAIEC §4.2). Where it gives no cache breakdown at all, count all input as uncached. Do not borrow a cache rate from another source (CAIEC §3.3).

### 2.3 Serving region

A billing export usually shows the region a request was sent to or billed in. That is often not where the model ran: cross-region inference, global and data-zone deployments and global endpoints send each request to any data center with capacity, within a geography or worldwide. Set `data_center_region` only where the platform confirms the region of inference; otherwise leave it null and record `inference_scope`. The provider documentation behind each row, with the date it was last checked, is in our public [inference scope table](https://github.com/sustainableaigroup/ai-emissions/blob/main/data/regions/inference-scope.csv).

| Platform and setup | How it shows in usage data | Where inference runs | `data_center_region` | `inference_scope` |
| --- | --- | --- | --- | --- |
| Amazon Bedrock, model ID with no prefix | Region in the usage type or line item: `…Nova Lite-input-tokens in us-east-1 (N. Virginia)` | The region called | `aws:us-east-1` | `region` |
| Amazon Bedrock, geographic profile (`us.`, `eu.`, `jp.`, `au.`, `apac.`) | Source region in the ARN or line item: `arn:aws:bedrock:eu-central-1:…:inference-profile/eu.anthropic.claude-sonnet-5`; `…\|eu-central-1\|Million Input Tokens Regional CRIS` | Any region in the profile's geography | Null, unless confirmed per request (below) | `geo:eu` |
| Amazon Bedrock, global profile (`global.`) | Source region, as above | Any supported commercial region | Null, unless confirmed per request | `global` |
| Azure OpenAI or Foundry, Standard or Regional Provisioned | Resource location at the end of the meter: `…text-embedding-3-large-regional Tokens - SE Central` | The deployment region | `azure:swedencentral` | `region` |
| Azure, Data Zone | `DZ`, `Dz`, `DZone` or `Data Zone` in the meter: `…gpt 4.1 cached Inp Data Zone Tokens - SE Central` | Anywhere in the data zone (US, EU or APAC) | Null | `geo:eu` |
| Azure, Global | `Gl`, `Glbl` or `glbl` in the meter: `…gpt 4.1 Inp glbl Tokens - US East` | Any Azure region where the model is deployed | Null | `global` |
| Google Vertex AI, regional endpoint | Location in the endpoint: `us-central1` | The country or multi-region of that location, not necessarily that region | Null | `geo:us` (European locations: `geo:eu`) |
| Google Vertex AI, multi-region or global endpoint | Location `us`, `eu` or `global` | The multi-region, or anywhere | Null | `geo:us`, `geo:eu` or `global` |
| Claude API and Claude Platform on AWS | `inference_geo` on the request (or the workspace default) and in the response's usage | `"us"`: US only; `"global"` (default): anywhere | Null | `geo:us` or `global` |
| OpenAI API | Regional domain (`eu.api.openai.com`) and the project's residency region | That region where it offers regional processing; otherwise anywhere | Null | `geo:eu` and so on, or `global` |
| Tools and exports with no location (Cursor, OpenAI usage export) | None | Unknown | Null | Null |

Read the setup from the model ID or deployment type, not from the price tier. In Bedrock line items, "Regional" names the geographic price tier, as opposed to the global one; the request did not necessarily stay in the region on the line. Azure meter suffixes are display names: convert them to region codes (`SE Central` = `swedencentral`, `US East 2` = `eastus2`, `DE West Central` = `germanywestcentral`, `EU West` = `westeurope`).

Claude on Amazon Bedrock, Google Vertex AI and Microsoft Foundry ignores `inference_geo`; the platform's own row above applies. On Foundry, a US Data Zone deployment keeps inference in the US.

Bedrock cross-region inference records the region that processed each request in AWS CloudTrail, as `additionalEventData.inferenceRegion` in the source region's log. Where you build usage from those logs, set `data_center_region` from that field and `inference_scope` to `region`.

### 2.4 Out of scope

Image models (GPT Image, ChatGPT Image), audio and transcription, realtime and embedding models, and non-inference charges such as storage and data transfer are outside the current scope. Exclude them and report their volume separately. Tools that report only requests or seats, with no token counts, such as chat assistants inside productivity suites, need an activity bridge, which we build under a separate engagement.

## 3. Model matching

### 3.1 Naming convention

CLEER model IDs are lowercase and hyphen-separated, in the order family, version, weight class:

```
claude-4.6-sonnet   claude-5-fable   claude-4.1-opus
gpt-4o              gpt-5.3          gpt-5.4-mini
gemini-2.5-pro      gemini-3-flash   gemini-3.1-flash-lite
```

IDs leave out date stamps and reasoning-level suffixes. A reasoning level changes how many tokens a model generates, which the output token count already captures; the energy per token is the same.

OpenAI and Google already name models family-version-class (gpt-4o-mini, gemini-2.5-flash-lite), so their names need only suffixes removed. Anthropic names models family-class-version (claude-sonnet-4-6), so Claude names are also reordered. Open-weight models keep their published names (gpt-oss-120b, qwen3-30b-a3b, kimi-k2.6).

### 3.2 Matching steps

Apply these steps in order, and stop at the first match against a `cleer_model_id` or an `alias`.

1. **Platform wrapper.** Remove the provider prefix and the platform version suffix, as in `anthropic.claude-sonnet-4-5-20250929-v1:0` on Bedrock or `claude-sonnet-4-5@20250929` on Vertex AI. The same pattern removes Bedrock profile prefixes (`us.`, `eu.`, `apac.`, `global.`). Azure usage can show a deployment name you chose instead of the model name: map each deployment to its model once, from your Azure configuration.

<!-- cleer:check wrapper-re -->
```
(?i)^(?:[a-z]+\.)?(?:anthropic|openai|google)[./]|(?:-v\d+(?::\d+)?|-\d+:\d+|@[\w-]+)$
```

2. **Codex variants.** Remove the `-codex` token. A Codex model is a fine-tune of the base model with the same version and weight class, so it takes that model's factors (gpt-5.1-codex-mini resolves to gpt-5.1-mini).

<!-- cleer:check codex-re -->
```
(?i)-codex(?=-|$)
```

3. **Suffixes.** Remove date stamps, version numbers and reasoning-level tokens. Weight-class words such as mini, nano and lite stay. Review unmatched names after the first run.

<!-- cleer:check stage-a-re -->
```
(?i)-(preview|exp|xhigh|high|thinking|max|low|minimal|spark|chat|latest|medium|\d{4}-\d{2}-\d{2}|\d{3,}(?![a-z])).*
```

4. **Lookup.** Look the result up among the `cleer_model_id` values and the aliases. An alias maps a name that does not identify its model, such as Cursor's Composer models, to the model behind it.

5. **Reorder.** If the name contains a weight-class word that is not last, move it to the end, and join adjacent numeric version fragments with a period. Look it up again.

<!-- cleer:check weight-classes -->
| Provider | Weight-class words |
| --- | --- |
| anthropic | haiku, sonnet, opus, fable, mythos |
| openai | mini, nano, luna, sol, terra |
| google | flash-lite, flash, pro |

| Raw `model_name` | Source | After step 3 | CLEER ID |
| --- | --- | --- | --- |
| us.anthropic.claude-sonnet-4-5-20250929-v1:0 | Bedrock | claude-sonnet-4-5 | claude-4.5-sonnet |
| eu.anthropic.claude-sonnet-4-20250514-v1:0 | Bedrock | claude-sonnet-4 | claude-4-sonnet |
| anthropic.claude-3-7-sonnet-20250219-v1:0 | Bedrock | claude-3-7-sonnet | claude-3.7-sonnet, not covered (§3.3) |
| gpt-4o-2024-08-06 | Azure OpenAI | gpt-4o | gpt-4o |
| gpt-4.1-mini-2025-04-14 | Azure OpenAI, OpenAI API | gpt-4.1-mini | gpt-4.1-mini |
| gpt-5-chat-latest | OpenAI API | gpt-5 | gpt-5 |
| gpt-5.1-codex-max | OpenAI API | gpt-5.1 | gpt-5.1 |
| o4-mini-2025-04-16 | OpenAI API | o4-mini | o4-mini |
| gpt-5.2-high | Cursor | gpt-5.2 | gpt-5.2 |
| claude-4.5-opus-high-thinking | Cursor | claude-4.5-opus | claude-4.5-opus |
| gemini-3.1-pro-preview | Cursor | gemini-3.1-pro | gemini-3.1-pro |
| openai.gpt-oss-120b-1:0 | Bedrock | gpt-oss-120b | gpt-oss-120b |
| composer-2.5 | Cursor | composer-2.5 | kimi-k2.6 (alias) |

### 3.3 Models not covered

A model needs public benchmark data or a provider energy disclosure before we can cover it. Send a Coverage Request for any model you use that is missing; we aim to add it in the first quarterly release at least 30 days after the request. Until then, apply the fallback (CAIEC §3.4):

1. Where the provider and weight class can be identified, use the highest-intensity covered model of the same provider and weight class. If Claude Opus 6 is not covered, use the highest-intensity Claude Opus model.
2. Otherwise, use the highest-intensity model in the table.

Highest intensity means the highest `energy_per_output_token_wh_mean`. Track the share of token volume matched by name or alias in each period, and disclose it. CAIEC targets at least 99.9%; below that, request coverage for the largest unmatched models.

Each release lists here every model it covers, by provider. The current list of models is on the [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/).

## 4. Factor tables

All emissions factors are in gCO₂e per kWh. CAIEC gives grid intensity in kg; keeping every factor in grams avoids thousand-fold unit errors. Convert to tonnes once, at the end.

### 4.1 Model factors

`cleer_model_factors.csv` has one row per model.

| Field | Example (synthetic) | Meaning |
| --- | --- | --- |
| `cleer_version` | CLEER-Text-SAMPLE | Version of the table: modality (text) and release (MMYY) |
| `cleer_model_id` | example-large | Join key for `model_name` (§3) |
| `provider` | lab-a | The company that built the model. Join key to the provider table for closed models only (§2.1) |
| `hardware_class` | gpu-served | Checked against the provider row (§7) |
| `energy_per_input_token_wh_mean` | 2.61E-06 | Estimate, Wh per uncached input token. Use it in every calculation |
| `energy_per_input_token_wh_lo` | 1.70E-06 | Low end of the 1 standard deviation range. Blank on open-weight rows |
| `energy_per_input_token_wh_hi` | 3.52E-06 | High end of the 1 standard deviation range. Blank on open-weight rows |
| `energy_per_input_token_gsd` | 1.440 | Geometric standard deviation, which sets the range. Blank on open-weight rows |
| `energy_per_input_token_wh_sd` | 9.85E-07 | Standard deviation in Wh, for adding up uncertainty (§6.2). Blank on open-weight rows |
| `energy_per_cached_input_token_wh_mean` | 2.53E-07 | Estimate, Wh per cached input token. Use it in every calculation |
| `energy_per_cached_input_token_wh_lo` | 1.64E-07 | Low end of the range. Blank on open-weight rows |
| `energy_per_cached_input_token_wh_hi` | 3.41E-07 | High end of the range. Blank on open-weight rows |
| `energy_per_cached_input_token_gsd` | 1.440 | Geometric standard deviation. Blank on open-weight rows |
| `energy_per_cached_input_token_wh_sd` | 9.54E-08 | Standard deviation in Wh (§6.2). Blank on open-weight rows |
| `energy_per_output_token_wh_mean` | 7.51E-05 | Estimate, Wh per output token. Use it in every calculation |
| `energy_per_output_token_wh_lo` | 3.19E-05 | Low end of the range. Blank on open-weight rows |
| `energy_per_output_token_wh_hi` | 1.16E-04 | High end of the range. Blank on open-weight rows |
| `energy_per_output_token_gsd` | 1.910 | Geometric standard deviation. Blank on open-weight rows |
| `energy_per_output_token_wh_sd` | 5.41E-05 | Standard deviation in Wh (§6.2). Blank on open-weight rows |
| `proxy_confidence` | 0.700 | How closely the open models used as proxies match this model's architecture, from 0 to 1. Blank where no proxy is used |
| `alias` | composer-2.5 | Other names that take this row's factors, lowercase, separated by \|. Empty for most models |
| `open_weight` | FALSE | The model's weights are public. Joins on the serving provider (§2.1) |

Each factor is an estimate with a range. The error in projecting open-model measurements onto closed models is proportional: a factor is as likely to be 1.5 times too high as 1.5 times too low. Each factor is therefore a log-normal spread, written as four columns:

- `_mean` is the expected value. Use it in every calculation so that totals add up correctly.
- `_lo` and `_hi` are the 1 standard deviation range: the median divided and multiplied by the geometric standard deviation. The range never reaches zero. Quote it when you show a single model's factor, as "[estimate] Wh per output token (range [low] to [high])".
- `_gsd` is the geometric standard deviation behind the range.
- `_sd` is the ordinary standard deviation in Wh. Use it to add up uncertainty across rows. Ranges cannot be added.

Cached input has its own factor; use it as given.

`proxy_confidence` is a relative signal of match quality, not a probability, and adds nothing to the uncertainty, which the range already describes. Two groups of models leave it blank: Gemini models, whose estimates use Google's published accelerator-energy disclosure (CLEER Technical Report, Annex A), and open-weight models, which are measured directly.

Open-weight rows have no range either. CLEER's ranges describe the error of projecting one model's measurements onto another, and a model measured directly involves no projection. The factor is still not exact, because your serving provider's hardware and batching can differ from our benchmark, and that difference is not quantified. A rollup that includes open-weight usage therefore has a slightly narrower range than its full uncertainty.

An alias can change between releases, for example when the model behind it gets its own row. Any alias change gives the table a new `cleer_version`.

### 4.2 Provider factors

`provider_factors.csv` has one row per provider, joined on `provider`. The infrastructure and emissions factors are:

| Field | Meaning |
| --- | --- |
| `CAIEC_version` | Version of the Closed AI Emissions Calculation |
| `provider` | Join key |
| `hardware_class` | Checked against the model row (§7) |
| `host_uplift` | Server energy beyond the accelerator: CPU, memory, networking, power supply losses |
| `idle_uplift` | Machines provisioned but not serving requests |
| `pue` | Power usage effectiveness: cooling and power distribution |
| `pue_rung` | Evidence tier of `pue`, 1 best, 3 default (§8.2) |
| `grid_ci_gco2e_per_kwh` | Carbon intensity of the electricity, location-based, lifecycle |
| `grid_ci_rung` | Evidence tier of the grid factor, 1 best; 4 = behind-the-meter gas generation (§8.1) |
| `construction_gco2e_per_kwh` | Data-center building and plant, amortized |
| `embodied_gco2e_per_kwh_accel` | Hardware manufacturing, amortized |

The model development factors are:

| Field | Meaning |
| --- | --- |
| `dev_ratio` | Development accelerator energy per unit of inference accelerator energy, for this provider |
| `dev_ratio_rel_sd` | Relative standard deviation of `dev_ratio`. 0.00 in the current version: CAIEC covers its uncertainty with scenarios (CAIEC §11.2), and the field is ready for a statistical value |
| `dev_ratio_rung` | Evidence tier (§8.3) |
| `dev_idle_uplift` | Idle uplift for development compute |

Development energy covers training, experiments, failed runs, models that never ship, and research. For the providers in these tables it exceeds the energy used to answer requests, so leaving it out would understate an inventory. The ratio is set per provider because providers report this evidence only at company level (CAIEC §9).

The inference chain uses a 1.10 idle uplift for machines kept powered so requests are answered without queueing. Development work is scheduled and needs no such standby, so `dev_idle_uplift` is 1.00. All other factors apply to both chains at the same values: development runs on the same class of hardware in the same class of facility.

For open-weight models, the company that built the model usually has no commercial relationship with you, so there is nothing to allocate its development energy against. The serving provider's `dev_ratio` applies instead (CAIEC §9.5). Amazon, Microsoft and Cursor also build models, so their rows take the sector ratio (1.6, rung 4). If you want the builder's training energy in your inventory, estimate it separately; otherwise report it as an excluded source, with the reason.

Google's row differs from the default values in two places, both because its models run on TPUs: host uplift 1.43 is Google's own measurement for Gemini serving (CAIEC §5.2), and embodied intensity 145 g/kWh comes from Google's life-cycle assessment of TPU v6e machines (CAIEC §7). The amazon, microsoft and cursor rows serve open-weight models (§2.1). The default row applies to any provider without its own row; flag every row that joins it.

Each release shows its provider table here. The values are those of the [CAIEC report](https://reports.sustainableaigroup.com/ai-emissions/) for that release.

### 4.3 Water factors

The water factors in `provider_factors.csv` convert the same energies into freshwater consumption: water withdrawn and not returned to its source, mostly through evaporation. They are location-based; replenishment projects and other contractual instruments are not netted against the result.

| Field | Meaning |
| --- | --- |
| `CAIWC_version` | Version of the Closed AI Water Calculation |
| `wue_site_l_per_kwh_it` | Water consumed on site, mostly for cooling, per kWh of IT equipment energy |
| `wue_rung` | Evidence tier of the on-site factor: 1 = site figure, 2 = provider figure covering this capacity, 3 = default |
| `ewif_l_per_kwh` | Water consumed at power plants per kWh of electricity the facility draws |
| `ewif_rung` | Evidence tier of the generation factor: 1 = regional factor for the serving region, 2 = provider disclosure, 3 = default |
| `emb_water_l_per_kwh_accel` | Water used to manufacture the hardware, per accelerator kWh |
| `emb_water_rung` | Evidence tier of the manufacturing factors: 1 = provider figure, 2 = published data for this hardware class, 3 = proxy from another class |
| `aware_cf_onsite` | AWARE 2.0 scarcity factor where the data center draws its water, in liters world-equivalent per liter |
| `aware_cf_generation` | AWARE 2.0 scarcity factor where the power plants draw their water, in liters world-equivalent per liter |
| `emb_water_aware_l_eq_per_kwh_accel` | Scarcity-weighted manufacturing water per accelerator kWh, in liters world-equivalent |

Saline and reclaimed water count as zero. The scarcity factors weight each volume by water stress where it is used (AWARE 2.0, non-agricultural, annual): a liter used where water is as scarce as the world average counts as 1 liter world-equivalent, and a liter in a more stressed basin counts as more. Manufacturing water has its own scarcity-weighted factor because hardware life-cycle assessments publish it in that form.

### 4.4 Regional factors

`regional_factors.csv` gives factors for the cloud regions that serve AI models. It joins on `data_center_region` and applies only to rows whose region is confirmed (§2.3). Its values change only when its sources or rules change, so `regional_CAIEC_version` and `regional_CAIWC_version` show when they were last revised. The examples below are illustrative.

| Field | Example (synthetic) | Meaning |
| --- | --- | --- |
| `regional_CAIEC_version` | CAIEC-SAMPLE | CAIEC version in which the grid and PUE values were last revised |
| `regional_CAIWC_version` | CAIWC-SAMPLE | CAIWC version in which the water values were last revised |
| `data_center_region` | cloud-a:region-1 | Join key, in the form given in §2.1 |
| `grid_zone` | ZONE-A | Electricity grid zone the region draws on (Electricity Maps zone). For reference |
| `onsite_gas_documented` | FALSE | TRUE where the cloud provider that runs this region has behind-the-meter gas generation operating in the region's grid zone. The provider table's gas factor (rung 4) then stays in place of the regional grid factor |
| `grid_ci_lb_gco2e_per_kwh` | 350 | Location-based grid intensity for the region: lifecycle (generation plus upstream fuel supply) and including grid losses, as in CAIEC §6.3. Given on every row, including rows where `onsite_gas_documented` is TRUE |
| `grid_ci_rung` | 1 | Evidence tier of the grid factor |
| `pue` | 1.18 | PUE reported for this region or the campus serving it. Blank where none is reported |
| `pue_rung` | 1 | Evidence tier of `pue`. Blank with it |
| `wue_site_l_per_kwh_it` | 0.30 | On-site water reported for this region or facility, liters per IT kWh. Blank where none is reported |
| `wue_rung` | 1 | Evidence tier of `wue_site_l_per_kwh_it`. Blank with it |
| `ewif_l_per_kwh` | 2.40 | Generation water of the grid zone, liters per facility kWh |
| `ewif_rung` | 1 | Evidence tier of `ewif_l_per_kwh` |
| `aware_cf_onsite` | 0.90 | AWARE scarcity factor where the data center draws its water |
| `aware_cf_generation` | 0.90 | AWARE scarcity factor where the zone's power plants draw their water |
| `source` | synthetic | Where the row's values come from. On rows where `onsite_gas_documented` is TRUE it names the gas site, with links to the evidence for the generation and for the provider's link to it |

How a regional row applies:

- It applies to the inference leg only, and only to rows with a confirmed `data_center_region`. Development keeps the provider table values, because development does not run in the region that served your requests. Rows with only a geography or `global` scope keep the provider table values; no average is taken across the regions that might have served them.
- It replaces the grid factor, PUE and water factors (§5, Steps 3, 4 and 8). Host and idle uplifts, construction, embodied hardware and manufacturing water keep the provider table values. A blank regional value falls back to the provider table value for that factor alone.
- Where `onsite_gas_documented` is TRUE, the inference leg keeps the provider's gas factor (rung 4) for carbon, while its PUE and water factors stay regional.
- A Google Cloud row applies only where in-region processing is confirmed for the request. A Vertex AI regional endpoint alone does not confirm it (§2.3).
- A row whose region has no entry in the table keeps the provider table values and is flagged `region_without_factor`.

The table fills fields that are already in the output (`grid_ci_gco2e_per_kwh`, `grid_ci_rung`, `pue_rung`, `wue_rung`, `ewif_rung`), so it needs no change to your usage or output schema.

US regions use the region's eGRID subregion with the same generation-plus-upstream method as the national default (CAIEC §6.3). Other regions use Ember's lifecycle intensity for the country. Québec, which Ember does not cover, uses its own generation mix with Ember's Canadian intensity for each source. All include grid losses at the CAIEC national rate. In the current table:

- `pue` is given at rung 1 where the provider reports a measured PUE for the region or the campus serving it (AWS and Google regions). Azure regions keep the provider table value, because Microsoft reports only continent-wide figures.
- `wue_site_l_per_kwh_it` is given for AWS regions, converted from reported withdrawal to consumption as in CAIWC §7.
- `ewif_l_per_kwh` is given where the region's grid zone has a CAIWC regional factor (CAIWC §4.2), including rows where `onsite_gas_documented` is TRUE, because for water the grid factor is the conservative case (CAIWC §4.5).
- The scarcity factors are blank, so they come from the provider table.
- `onsite_gas_documented` is TRUE for Azure `eastus` and `eastus2`: Microsoft takes dedicated capacity at a site in the same grid zone (PJM) where gas generation operates on site. The test is at grid-zone level, because Microsoft does not say which of its regions the site serves.

## 5. Calculation

Keep every intermediate value as an output column, so each result can be traced through the steps. From Step 2 on, the calculation runs twice: once on inference accelerator energy and once on development accelerator energy. The two legs use the same factors except the idle uplift, stay in separate columns, and are added only in Step 7.

### Step 1: accelerator energy

The energy drawn by the AI chips.

```
accel_kwh_input_uncached = (uncached_input_tokens + cache_creation_input_tokens) × energy_per_input_token_wh_mean / 1000
accel_kwh_input_cached   = cached_input_tokens × energy_per_cached_input_token_wh_mean / 1000
accel_kwh_output         = output_tokens × energy_per_output_token_wh_mean / 1000
accel_energy_kwh         = accel_kwh_input_uncached + accel_kwh_input_cached + accel_kwh_output

accel_kwh_sd = ( (uncached_input_tokens + cache_creation_input_tokens) × energy_per_input_token_wh_sd
               + cached_input_tokens × energy_per_cached_input_token_wh_sd
               + output_tokens × energy_per_output_token_wh_sd ) / 1000
relative_sd  = accel_kwh_sd / accel_energy_kwh
```

Cache writes count at the full input factor. A cache read skips most of the computation; a cache write processes the tokens in full before storing them, and providers price it at or above the base input rate.

Use the ordinary standard deviations (`_sd`), never the range columns. Where the model row has none (open-weight models), leave `accel_kwh_sd` and every standard deviation derived from it null, not zero: zero would say the estimate is exact.

### Step 2: model development energy

Your share of the energy the provider spent building its models.

```
dev_accel_energy_kwh = accel_energy_kwh × dev_ratio
dev_relative_sd      = relative_sd + dev_ratio_rel_sd
dev_accel_kwh_sd     = dev_accel_energy_kwh × dev_relative_sd
```

The allocation follows your tokens: your tokens are your share of the provider's output, and `dev_ratio` relates its development energy to its inference energy. This is the supplier-total-and-share method of the GHG Protocol Scope 3 Standard (Box 8.2), with tokens as the unit of production (CAIEC §9.2). The two relative uncertainties are added, because `dev_ratio` and the CLEER estimate rest on related assumptions and cannot be treated as independent (CAIEC §11.1).

### Step 3: facility energy

Scales chip energy up to the whole data center.

```
facility_uplift_factor     = host_uplift × idle_uplift × pue
facility_energy_kwh        = accel_energy_kwh × facility_uplift_factor

dev_facility_uplift_factor = host_uplift × dev_idle_uplift × pue
dev_facility_energy_kwh    = dev_accel_energy_kwh × dev_facility_uplift_factor
```

Where a regional row gives a `pue` (§4.4), the inference leg uses it and records its `pue_rung`; the development leg keeps the provider table PUE.

Each release shows here the uplift factors that result from its provider table.

### Step 4: operational emissions

```
operational_gco2e_lb     = facility_energy_kwh × grid_ci_gco2e_per_kwh
dev_operational_gco2e_lb = dev_facility_energy_kwh × grid_ci_gco2e_per_kwh (provider table value)
```

`grid_ci_gco2e_per_kwh` in the output is the factor applied to the inference leg: the provider table value, or `grid_ci_lb_gco2e_per_kwh` where a regional row applies and `onsite_gas_documented` is FALSE.

CLEER gives location-based emissions only. Do not label a CLEER figure market-based, and do not copy it into a market-based column: a residual-mix factor is usually higher than the location-based one, so the copy would understate market-based emissions. If you report market-based Scope 3 emissions, calculate them from `facility_energy_kwh` and `dev_facility_energy_kwh`:

- Apply contractual instruments that you hold, or that the provider attributes to you, where they cover the facility serving you and meet the GHG Protocol Scope 2 quality criteria.
- Otherwise use a residual-mix factor for the region.
- Keep the gas factor on rows at rung 4. Behind-the-meter generation is the provider's own fuel combustion on site, and renewable certificates do not reduce it.
- Do not use a cloud provider's own market-based figure. It nets the provider's renewable purchases against its electricity use across its whole fleet, which does not meet the quality criteria.

### Step 5: data-center construction

Building and plant, amortized, on facility energy.

```
construction_gco2e     = facility_energy_kwh × construction_gco2e_per_kwh
dev_construction_gco2e = dev_facility_energy_kwh × construction_gco2e_per_kwh
```

### Step 6: embodied hardware

Chip and server manufacturing, amortized, on accelerator energy.

```
embodied_gco2e     = accel_energy_kwh × embodied_gco2e_per_kwh_accel
dev_embodied_gco2e = dev_accel_energy_kwh × embodied_gco2e_per_kwh_accel
```

Embodied carbon belongs to the hardware. Cooling and power distribution add no hardware within this boundary, so applying the factor to facility energy would overstate it by the full facility uplift.

### Step 7: totals

```
inference_kgco2e   = (operational_gco2e_lb + construction_gco2e + embodied_gco2e) / 1000
development_kgco2e = (dev_operational_gco2e_lb + dev_construction_gco2e + dev_embodied_gco2e) / 1000
inventory_kgco2e   = inference_kgco2e + development_kgco2e

inference_kgco2e_sd   = inference_kgco2e × relative_sd
development_kgco2e_sd = development_kgco2e × dev_relative_sd
inventory_kgco2e_sd   = inference_kgco2e_sd + development_kgco2e_sd

inventory_ratio = inventory_kgco2e / inference_kgco2e
```

Steps 3 to 6 multiply by constants, so the relative standard deviation does not change between them. Every emissions total names its footprint; no field is called `total`, because it would be unclear which footprint it meant. Keep `inventory_ratio` on each row so readers can convert between the two footprints.

### Step 8: water

The same energies, converted to water. Where a regional row applies (§4.4), the inference leg uses its `pue`, `wue_site_l_per_kwh_it`, `ewif_l_per_kwh`, `aware_cf_onsite` and `aware_cf_generation` where they are not blank, and records their rungs. The development leg and manufacturing water keep the provider table values.

```
it_energy_kwh     = facility_energy_kwh / pue
dev_it_energy_kwh = dev_facility_energy_kwh / pue (provider table value)

water_onsite_l     = it_energy_kwh × wue_site_l_per_kwh_it
water_generation_l = facility_energy_kwh × ewif_l_per_kwh
water_embodied_l   = accel_energy_kwh × emb_water_l_per_kwh_accel
(dev_water_onsite_l, dev_water_generation_l and dev_water_embodied_l: the same on the development leg)

inference_water_l   = water_onsite_l + water_generation_l + water_embodied_l
development_water_l = dev_water_onsite_l + dev_water_generation_l + dev_water_embodied_l
inventory_water_l   = inference_water_l + development_water_l

inference_water_l_sd   = inference_water_l × relative_sd
development_water_l_sd = development_water_l × dev_relative_sd
inventory_water_l_sd   = inference_water_l_sd + development_water_l_sd

water_onsite_scarcity_l_eq     = water_onsite_l × aware_cf_onsite
water_generation_scarcity_l_eq = water_generation_l × aware_cf_generation
water_embodied_scarcity_l_eq   = accel_energy_kwh × emb_water_aware_l_eq_per_kwh_accel
(dev_ versions of the three, on the development leg)

inference_water_scarcity_l_eq   = sum of the 3 inference results
development_water_scarcity_l_eq = sum of the 3 development results
inventory_water_scarcity_l_eq   = inference_water_scarcity_l_eq + development_water_scarcity_l_eq
```

On-site water uses IT energy, because WUE is defined per kWh of IT equipment energy (ISO/IEC 30134-9). Generation water uses facility energy, because power plants supply all of the facility's electricity. Manufacturing water uses accelerator energy, like embodied carbon.

Never add a scarcity-weighted result to a volume: one measures water, the other its local scarcity. Water uncertainty comes from the energy estimate alone; the water factors add none of their own.

### Output fields

| Field | Source |
| --- | --- |
| `activity_date`, `customer_id`, `tool`, `provider`, `model_name`, `product` | Usage row |
| `join_provider` | The provider row joined (§2.1) |
| `activity_rung` | 1 on every row: direct token telemetry (CAIEC §3.1) |
| `cleer_model_id`, `crosswalk_method` (name, alias or fallback), `proxy_confidence`, `open_weight` | §3, model table |
| `cleer_version`, `CAIEC_version` | Tables |
| `accel_kwh_input_uncached`, `accel_kwh_input_cached`, `accel_kwh_output`, `accel_energy_kwh`, `accel_kwh_sd` | Step 1 |
| `dev_ratio`, `dev_ratio_rung`, `dev_accel_energy_kwh`, `dev_accel_kwh_sd`, `dev_relative_sd` | Step 2 |
| `facility_uplift_factor`, `facility_energy_kwh`, `dev_facility_uplift_factor`, `dev_facility_energy_kwh` | Step 3 |
| `data_center_region`, `inference_scope` | Usage row |
| `grid_ci_gco2e_per_kwh`, `grid_ci_rung`, `pue_rung` | Factors applied to the inference leg |
| `operational_gco2e_lb`, `dev_operational_gco2e_lb` | Step 4 |
| `construction_gco2e`, `dev_construction_gco2e` | Step 5 |
| `embodied_gco2e`, `dev_embodied_gco2e` | Step 6 |
| `inference_kgco2e`, `inference_kgco2e_sd`, `relative_sd` | Step 7 |
| `development_kgco2e`, `development_kgco2e_sd` | Step 7 |
| `inventory_kgco2e`, `inventory_kgco2e_sd`, `inventory_ratio` | Step 7 |
| `CAIWC_version`, `wue_rung`, `ewif_rung`, `emb_water_rung` | Water factors applied |
| `it_energy_kwh`, `dev_it_energy_kwh` | Step 8 |
| `water_onsite_l`, `water_generation_l`, `water_embodied_l` and their `dev_` versions | Step 8 |
| `inference_water_l`, `inference_water_l_sd`, `development_water_l`, `development_water_l_sd`, `inventory_water_l`, `inventory_water_l_sd` | Step 8 |
| `water_onsite_scarcity_l_eq`, `water_generation_scarcity_l_eq`, `water_embodied_scarcity_l_eq` and their `dev_` versions | Step 8 |
| `inference_water_scarcity_l_eq`, `development_water_scarcity_l_eq`, `inventory_water_scarcity_l_eq` | Step 8 |
| `data_quality_flags` | §7, separated by semicolons |

## 6. Reporting

### 6.1 Which footprint

Model development is a fixed cost: one more request does not change it.

| Use | Footprint | Why |
| --- | --- | --- |
| Corporate GHG inventory | Inventory | An inventory shares fixed costs across output. Development is part of what the provider spent to serve you |
| Cost and carbon telemetry, model choice | Inference | Choosing between models needs the cost of one more request, and development energy does not move with that choice |
| Model comparisons, such as the CLEER Dashboard | Inference | A provider-level ratio would make two models differ for a reason unrelated to either model |
| Supplier engagement and disclosure requests | Both | The gap between them is the part only the provider can reduce, and only the provider can evidence |

Label every figure inference footprint or inventory footprint, including in assurance files, and show `inventory_ratio` beside an inference figure. Water figures take the same labels.

Each release states here the share of development in the inventory footprint and the resulting `inventory_ratio`, from its provider table (CAIEC §10.2).

### 6.2 Rolling up uncertainty

Sum the absolute standard deviations when you aggregate rows, and calculate the relative value only at the end. Relative standard deviations cannot be added.

```
rollup_kg          = SUM(inference_kgco2e)
rollup_sd_kg       = SUM(inference_kgco2e_sd)      -- a linear sum, not root-sum-square
rollup_relative_sd = rollup_sd_kg / rollup_kg
```

Do the same for the inventory footprint and for water, each on its own columns. CAIEC sums linearly as the bounding case (CAIEC §11.1): the model estimates share methods and calibration data, so their errors cannot be assumed independent, and combining them in quadrature would narrow the range without support.

Turn a rolled-up total and its standard deviation into a range only at the end, in the same form as the factors (§4.1):

```
s2         = ln(1 + (rollup_sd_kg / rollup_kg)²)
median     = rollup_kg / exp(s2 / 2)
gsd        = exp(√s2)
range_low  = median / gsd
range_high = median × gsd
```

Never add up `_lo` or `_hi` columns or per-row ranges: the result is not the range of the total.

SUM skips nulls, so the rolled-up standard deviation covers only rows that have one. Record its coverage, and state it beside the range when it is below 100%. Report no range when it is 0%.

```
rollup_sd_coverage = SUM(inference_kgco2e WHERE inference_kgco2e_sd IS NOT NULL) / SUM(inference_kgco2e)
```

### 6.3 Labels

Give the estimate with its range, and label the range "1 standard deviation". The share of outcomes it covers depends on how model errors correlate, which is not known: with perfectly correlated errors it is about 68%, and with independent errors more. Do not give it a confidence percentage, and do not widen it to 1.96 standard deviations to suggest 95%. The figures below are illustrative.

- Report: "Inventory footprint 342.2 tCO₂e (range 150.9–525.7 tCO₂e, 1 standard deviation), of which model development 199.6 tCO₂e"
- Report: "Inference footprint 142.6 tCO₂e (range 94.6–190.3 tCO₂e, 1 standard deviation)"
- Where coverage is below 100%: "Inference footprint 142.6 tCO₂e (range 94.6–190.3 tCO₂e, 1 standard deviation, quantified for 99.6% of the total)"
- Avoid: "342.2 tCO₂e" with no footprint named
- Avoid: "142.6 tCO₂e (68% confidence interval 94.6–190.3)"
- Avoid: "142.6 ± 51.4 tCO₂e", which misstates the shape of the uncertainty and can reach below zero
- Avoid: calling a CLEER figure market-based (§5, Step 4)

Report the estimate and give its range beside it. Do not add the uncertainty to the estimate: the factor choices already lean conservative, and adding it would count that twice.

### 6.4 Publishing and attribution

Your agreement sets how much detail you can publish; `LICENSE.md` summarizes it. In every case, do not publish factor values, and do not publish results in a form that lets a reader work them out. A per-model figure next to its token count, for example, gives away the factor. When you publish results, cite the source:

"AI energy and emissions estimates calculated using CLEER factors from Sustainable AI Group (Release CLEER-Text-MMYY)."

## 7. Validation

### 7.1 Checks

The reference script writes each failed check to `data_quality_flags`.

| Check | Rule | Flag | On failure |
| --- | --- | --- | --- |
| Input identity | uncached + cached + cache creation = `input_tokens` | `input_identity` | Flag; do not correct |
| Total identity | `input_tokens` + `output_tokens` = `total_tokens`, after the mapping in §2.2 | `total_identity` | Check the mapping before correcting |
| Non-negative | Token, request and cost fields ≥ 0 | `negative_value` | Flag |
| Reasoning tokens | Thinking tokens reported separately are included in `output_tokens` | `thinking_tokens_separate` | Add them, then recalculate |
| Model coverage | Every model matched by name or alias | `fallback_provider_tier`, `fallback_table` | Fallback applied (§3.3); request coverage |
| Default provider | The row joins the default provider row | `default_provider` | Check `provider` |
| Open-weight tool | An open-weight row's `tool` matches a serving provider (§2.1) | `open_weight_tool_unmapped` | Check `tool` |
| Provider | The usage row's `provider` equals the provider row joined | `provider_mismatch` | Check `provider` |
| Hardware class | For closed models, the model and provider rows have the same `hardware_class` | `hardware_class_mismatch` | Flag |
| Development factors | The provider row has `dev_ratio` and `dev_idle_uplift` | `development_factors_missing` | Do not default silently |
| Standard deviations | Closed-model rows have standard deviations | `sd_missing_closed` | Flag |
| Region | A row with `data_center_region` finds it in the regional table | `region_without_factor` | Provider table values applied |
| Footprint identity | inference + development = inventory | `footprint_identity` | Flag |
| Water factors | The provider row has every water factor | `water_factors_missing` | Water fields left null |
| Water identity | inference + development water = inventory water | `water_identity` | Flag |
| Out of scope | Image, audio, video, realtime and embedding usage (§2.4) | Row excluded | Report separately |

Two checks apply to the tables when you load them: each alias appears on one row only and matches no `cleer_model_id`, and closed-model rows have standard deviations while open-weight rows have none. The script prints a warning if either fails.

### 7.2 Reference test case

Run these three rows through your implementation and compare with the values below, at four significant figures. Each row has 100,000,000 uncached input, 400,000,000 cached input, 50,000,000 cache creation input and 20,000,000 output tokens. The second row tests the TPU-served provider path; the third tests an open-weight model joined on its serving provider, with null standard deviations. `python cleer_reference.py --selftest` reproduces all three from `reference_case.json`.

Each release gives here the expected values of the reference test case for its tables. They come with the licensed package, with the reference script that reproduces them.

Then run the script and your implementation on the same extract of your own usage, join the outputs on `activity_date`, `customer_id`, `tool` and `model_name`, and compare column by column. Matching differences show first in `cleer_model_id` and `crosswalk_method`, and provider join differences in `join_provider`.

## 8. Defaults and evidence tiers

Each provider factor comes from the best evidence available, on a ladder of tiers ("rungs"). Most providers disclose little, so several factors use documented defaults today. Each ladder shows what replaces the default when better evidence appears.

### 8.1 Grid intensity

```
inference leg:
  IF serving region confirmed:
       on-site gas operating in that region's grid zone -> rung 4  provider gas factor
       ELSE                                             -> rung 1  regional factor (§4.4)
  ELIF provider fleet factor applies                    -> rung 2  provider disclosure
  ELIF on-site gas documented                           -> rung 4  636 g/kWh   <- today
  ELSE                                                  -> rung 3  429 g/kWh
```

Grid intensity = 636 gCO₂e/kWh (rung 4) is a lifecycle factor for natural gas generation, blended across the technologies of behind-the-meter generation ordered for US AI data centers (CAIEC §6.4). It is about 1.5 times the US lifecycle grid default of 429 gCO₂e/kWh. Public evidence documents behind-the-meter gas generation serving the US AI labs and hyperscalers in the provider table: Anthropic, Google, OpenAI, xAI, Amazon and Microsoft. None discloses the share of its serving load that this generation supplies, so the factor is applied unblended. Other provider rows and the default row take the same factor as a conservative fallback, because their serving locations are not known.

The gas factor is the largest source of conservatism in the calculation and the one most likely to change. A provider can replace it by disclosing generation data.

### 8.2 PUE

```
  IF facility PUE disclosed            -> rung 1  site figure
  ELIF fleet PUE covers this capacity  -> rung 2  provider figure
  ELSE                                 -> rung 3  1.45   <- today
```

PUE = 1.45 (rung 3) is the 2024 US data-center average from LBNL's 2025 update (CAIEC §5.4). Purpose-built AI campuses can do better; Google reports 1.09 across its fleet. Frontier providers increasingly serve from contracted third-party capacity, whose efficiency is neither published by the operator nor covered by the provider's fleet figure, so the default stays until that capacity is covered.

### 8.3 Model development ratio

```
  IF provider discloses its energy split   -> rung 1  provider disclosure
  ELIF provider LCA separates them         -> rung 2  provider life-cycle assessment
  ELIF audited financial disclosure        -> rung 3  provider accounts   <- today (anthropic)
  ELSE                                     -> rung 4  sector ratio        <- today (all other providers)
```

No provider discloses its development and inference energy, so `dev_ratio` uses a ratio of compute spending. The sector ratio of 1.6 comes from Anthropic's audited 2025 compute costs (CAIEC §9.3), and two independent estimates support its size. It is rung 3 for Anthropic and rung 4 for every other provider. Spending is not energy, and CAIEC §9.6 discusses the two effects this has, in opposite directions. A provider can replace the ratio by disclosing its development and inference split.

### 8.4 Water

```
on-site water:
  IF facility WUE disclosed            -> rung 1  site figure
  ELIF fleet WUE covers this capacity  -> rung 2  provider figure
  ELSE                                 -> rung 3  US default (LBNL)

generation water:
  IF serving region confirmed          -> rung 1  regional factor
  ELIF provider disclosure applies     -> rung 2  provider figure
  ELSE                                 -> rung 3  US annual default

manufacturing water:
  IF provider discloses hardware water  -> rung 1  provider figure
  ELIF data cover this hardware class   -> rung 2  published data   <- today (GPU-served)
  ELSE                                  -> rung 3  proxy            <- today (TPU-served)
```

The defaults are the 2024 US data-center WUE from LBNL, the US annual water intensity of electricity from Electricity Maps, and foundry water per wafer for the accelerator package, all described in CAIWC.

Carbon and water treat behind-the-meter gas in opposite ways. For carbon, gas generation is the conservative assumption. Most behind-the-meter gas technologies use little water, so for water the grid factor is the conservative one. Until providers disclose the share of serving load supplied on site, each metric takes its own conservative case.

### 8.5 Your own data

You can apply regional grid factors of your own. Use a location-based lifecycle factor (generation plus upstream fuel supply, including grid losses) to stay consistent with CAIEC §6.3, set `grid_ci_rung` to 1, apply the on-site gas rule in §4.4, and record the factor you used in `data_quality_flags`.

You can also replace `embodied_gco2e_per_kwh_accel` with your provider's product carbon footprint data. Convert the footprint per machine to an intensity per accelerator kWh (CAIEC §7.3):

```
I_emb = M / (L × 8,760 × P_acc)
```

where M is embodied emissions per serving machine, L its service life in years and P_acc average accelerator power in kW. The current values assume:

| | GPU-served | TPU-served |
| --- | --- | --- |
| Reference machine | HGX H100, 8 × H100 SXM | 8 × TPU v6e |
| Boundary | Baseboard × 3.62 host tray × 1.12 distribution | Full machine including transport |
| M | ≈5,325 kgCO₂e | ≈4,664 kgCO₂e |
| P_acc | 2.24 kW (40% of 5.6 kW tray TDP) | 1.22 kW (measured) |
| L | 3 years | 3 years |

Keep the host tray and distribution inside the boundary, and apply the new value to both legs. Blackwell-class hardware would raise GPU embodied intensity by about 20% (CAIEC §7.3). Record the value and its source on each row, for example in `data_quality_flags`, so the result can be reproduced.

## 9. Versions and updates

Store the table versions on every output row and on each run.

| Version | Example | Changes when |
| --- | --- | --- |
| `cleer_version` | CLEER-Text-1226 | The model table changes: a model added or re-benchmarked, a factor, range or alias revised |
| `CAIEC_version` | CAIEC-1226 | The provider table's emissions or development factors change, or a provider is added |
| `CAIWC_version` | CAIWC-1226 | The water factors change |

When a factor changes, the versions show which past rows it affects, so you can recalculate only those and decide whether to restate the period. Fields and calculation logic can change between releases; any change that affects your integration is described in the release's `README.md` and in this specification. Earlier releases stay usable for the periods they covered.
