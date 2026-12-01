# Forecasting the Lagos 5 kg LPG refill price (NUTDTS 816 Group C project)

**Group C:** Adeleke Ibukunoluwa (252325001) and Beecroft Oluwatobiloba (252325004)
**Course:** NUTDTS 816 Time Series Analysis, NUTM MSc Data Science
**Date:** 1st December, 2026

## Problem
How much cash should a Lagos LPG retailer budget for buying 5 kg refills over the next three months, before those months' prices are known?
We forecast the monthly retail price of a 5 kg LPG refill in Lagos one to three months ahead, with prediction intervals, and turn the forecasts into a budget at the 75th percentile (a 3:1 cost of running short versus holding spare cash).

## Data and provenance
- `Data/lpg 5kg dataset.csv`: 124 monthly prices, January 2016 to April 2026, in naira per 5 kg refill (columns `Month / Year`, `Price (5kg)`).
- Source: National Bureau of Statistics (NBS), *Monthly LPG (Cooking Gas) Price Watch* reports, Lagos row of the 5 kg refill table ([NBS catalogue](https://microdata.nigerianstat.gov.ng/index.php/catalog/160)). Every month was checked against its NBS report.
- `Data/lpg_price.PROVENANCE.txt` describes the source and how the data were extracted.
- `Data/fx_monthly.csv`: 128 monthly values, September 2015 to April 2026, of the average naira per US dollar, used only by the exploratory exchange-rate model in Appendix A.5. Source: the [BIS bilateral exchange-rate dataset](https://data.bis.org/topics/XRU) (series M.NG.NGN.A), downloaded once on 1 December 2026 and stored in this repository, so the notebook does not call BIS when it runs.
- `Data/fx_monthly.PROVENANCE.txt` describes the BIS source, the download and the (formatting-only) processing.
- NBS and BIS data are public and are used here with attribution.

## Methods (summary)
- Models: naive (last value, the benchmark), ETS on the log price, Chronos-Bolt small (pretrained, zero-shot) and the ETS + Chronos average.
- Hard split before any exploration: training data January 2016 to February 2024; holdout March 2024 to April 2026.
- Evaluation: rolling origin with an expanding window, 24 origins (February 2024 to January 2026), horizons 1 to 3 months; MASE, RMSE, 80% coverage, Winkler score, pinball loss and Diebold-Mariano tests, plus a backtest of the budget decision.
- Output: point forecasts and widened 80% ranges for May to July 2026, and monthly and 3-month budgets.
- Appendix A of the notebook holds supporting checks: market events, ARIMA and seasonal-naive benchmarks, robustness checks, the holdout description, an exploratory exchange-rate regression and budget backtests.

## How to run
1. Open `notebook/ng_lpg_forecast.ipynb` in Google Colab (File → Open notebook → GitHub, or upload the file).
2. Runtime → Run all. The first cell installs the pinned packages; the full run takes about 5 minutes on a CPU runtime.
3. The notebook reads both datasets (LPG prices and the stored BIS exchange-rate snapshot) from this repository, so no upload is needed and no external site is contacted. Figures and tables are saved to a `results/` folder.

Package versions used in our run are pinned in `requirements.txt`.

## Repository contents
| Path | What it is |
| --- | --- |
| `Data/` | The LPG dataset, the BIS exchange-rate snapshot and their provenance notes |
| `Notebook/` | The analysis notebook (runs top to bottom in Colab) |
| `requirements.txt` | Pinned package versions |
| `LICENSE` | MIT licence for the code |

## Licence
The code is released under the MIT licence (see `LICENSE`). The data remain the property of NBS and BIS and are used with attribution.

## Colab link to notebook
https://colab.research.google.com/github/Teenold/NUDTS816---GROUP-C-PROJECT/blob/main/notebook/ng_lpg_forecast.ipynb
