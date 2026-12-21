# CLEER Factors: Sample Package

CLEER Factors are the data behind the [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/): per-token energy factors for closed and
open AI models, and the provider factors that turn energy into greenhouse gas emissions and water. They let
you calculate the footprint of your own AI usage from the token counts in your usage data or billing export,
for GHG inventories and engineering telemetry.

This folder shows the structure of a licensed release, for release 1226, so you can judge the
integration work before you buy. **Every number in it is synthetic.** The model names (`example-large`,
`example-small`, `example-flash`, `example-open-120b`) and providers (`lab-a`, `lab-b`, `lab-c`) are made up,
and the version strings read `CLEER-Text-SAMPLE`, `CAIEC-SAMPLE` and `CAIWC-SAMPLE`. Do not use these values
in a calculation.

View it online: <https://cleerdash.sustainableaigroup.com/factors-sample/>

## In this folder

| File | What it is |
| --- | --- |
| [`README.md`](README.md) | This page, as Markdown |
| [`spec-preview.md`](spec-preview.md) | The CLEER Implementation Specification, with licensed values removed |
| [`schema.json`](schema.json) | Every column of the three factor tables, with its type and meaning |
| [`cleer_model_factors.sample.csv`](cleer_model_factors.sample.csv) | Model factor table: synthetic rows in the release format |
| [`provider_factors.sample.csv`](provider_factors.sample.csv) | Provider factor table: synthetic rows in the release format |
| [`regional_factors.sample.csv`](regional_factors.sample.csv) | Regional factor table: synthetic rows in its format |
| [`sample_usage.csv`](sample_usage.csv) | Usage input, one row per model and day, as the specification defines it |
| [`sample_results.csv`](sample_results.csv) | What the reference implementation calculates from that usage and the sample tables |
| [`cleer-factors-sample.zip`](cleer-factors-sample.zip) | Everything above in one file |

The sample tables have 4 models, 4 provider rows and 3 rows of the
regional table (§4.4 of the spec). A release covers every closed and
open model on the [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/), and the provider rows for each closed-model provider, the
serving providers of open-weight models and a default.

## What a licensee receives each quarter

| File | Contents |
| --- | --- |
| `README.md` | What is in the package, a quick start, report links and the changes in the release |
| `LICENSE.md` | Terms of use, in brief |
| `spec.md` | The CLEER Implementation Specification: usage fields, model matching, the calculation, reporting and validation |
| `cleer_model_factors.csv` | Energy per input, cached input and output token for every model covered: each an estimate with a range, and a proxy-quality score |
| `provider_factors.csv` | Per provider: server and idle uplifts, PUE, grid carbon intensity, construction and hardware emissions, model-development ratio and water factors, each with its evidence tier |
| `regional_factors.csv` | Location-based grid, PUE and water factors by cloud region, for usage with a confirmed serving region |
| `changelog.csv` | Each model's estimates in this release and the previous one, with the % change |
| `cleer_reference.py` | A reference implementation in Python, standard library only |
| `sample_usage.csv` | Sample usage covering each path through the calculation |
| `reference_case.json` | A test case with expected values, to check your own implementation end to end |
| `manifest.json` | Versions, row counts and file checksums |

Releases come out quarterly and are named by month and year (0926, 1226, 0327). Each release is complete:
it replaces the previous one, and released files are never changed afterwards.

## Methods

- Per-token energy: [CLEER Technical Report](https://reports.sustainableaigroup.com/CLEER-Tech-Report/)
- Emissions accounting: [Closed AI Emissions Calculation (CAIEC)](https://reports.sustainableaigroup.com/ai-emissions/)
- Water: [Closed AI Water Calculation (CAIWC)](https://reports.sustainableaigroup.com/ai-water/)

## Licensing

To license CLEER Factors, [contact Sustainable AI Group](https://sustainableaigroup.com/#contact).
