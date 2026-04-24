# Tutorials â€” CCRS V3 climate-statistics notebooks

Three Jupyter notebooks that walk from *"what does this dataset look like?"* to *"is the trend I see actually a trend?"* using the CCRS **V3-SG-2-BA-ERA5L** bias-adjusted 2 km regional climate projections for Singapore.

Every notebook is **self-contained** and renders in full on GitHub â€” open the link, scroll, read. To run it yourself, clone the repo on a machine that has access to the dataset and edit `DATA_ROOT` in the Â§ 0 cell.

---

## At a glance

| # | Notebook | Focus | Statistical toolkit | Prereq |
|---|----------|-------|---------------------|--------|
| 1 | [**Climate statistics intro**][nb1] | Distributions, climatology, anomalies, extremes, climate-change signal â€” single GCM, single point, then Singapore-wide spatial average | histogram, Q-Q plot, `groupby("time.month")`, `resample(...).max()` | â€” |
| 2 | [**Multi-model ensemble**][nb2] | Loop over 5 GCMs; spaghetti, ensemble mean + min-max envelope, per-model warming, model agreement on sign | `xr.concat` with `model` dim, ensemble mean/Ïƒ, sign-agreement count | 1 |
| 3 | [**Trends & significance**][nb3] | Fit a trend, quote uncertainty, test for significance, understand why 20 years is short | OLS (`scipy.stats.linregress`), Mann-Kendall (`kendalltau`), Monte-Carlo power | 1 |

[nb1]: https://github.com/yujianjun0011/CCRS-V3/blob/main/01_climate_statistics_intro.ipynb
[nb2]: https://github.com/yujianjun0011/CCRS-V3/blob/main/02_multi_model_ensemble.ipynb
[nb3]: https://github.com/yujianjun0011/CCRS-V3/blob/main/03_trends_and_significance.ipynb

---

## Notebook 1 â€” Fundamental Climate Statistics with Singapore 2 km Projections

**[Open on GitHub â–¸][nb1]**

The on-ramp. Uses a single GCM (`ACCESS-CM2`) at a single grid cell near **Changi** (â‰ˆ 103.98Â° E, 1.36Â° N), then widens to a Singapore-wide spatial average. The "main character" throughout is `tas` (daily mean 1.5 m air temperature); other variables are brought in only when the concept demands it.

### Learning objectives

1. Open a NetCDF climate file with `xarray` and inspect its dimensions, coordinates, and metadata.
2. Compute and interpret **distributions**, **climatologies**, and **anomalies**.
3. Produce the two core climate plots: a **time series** and a **bar chart**.
4. Compare historical (1995â€“2014) with future (2040â€“2059) scenarios and describe the **climate-change signal** using Singapore-wide spatial averages.
5. Reproduce and verify a precomputed climate index (`RX1day`).

### Structure

- **Â§ 0 Setup**
  - 0.1 Imports and plot style (with an `integer_year_axis()` helper that forces whole-number year ticks on every plot in the series)
  - 0.2 Pointing to the data (`DATA_ROOT`, `ENSEMBLE` dict, `data_dir()`, `open_var()`)
  - 0.3 Open your first file
- **Â§ 1 Distributions at a single grid cell** â€” histogram, summary statistics (mean/median/SD/percentiles), Q-Q plot against a normal
- **Â§ 2 Climatology and anomalies** â€” annual cycle via monthly groupby, annual time series, anomaly time series
- **Â§ 3 Extremes and climate indices** â€” compute `RX1day` with `resample("1MS").max()`, cross-check against the dataset's precomputed `Amon/RX1day`
- **Â§ 4 The climate-change signal â€” using spatial averages** â€” build Singapore-wide time series, hist vs ssp585 mid-century annual means, monthly Î”tas bar chart
- **Â§ 5 Where next**
- **Appendix A â€” Plotting cookbook** â€” rolling mean, two-panel histogram+timeseries, hist-vs-future climatology, save-figure recipe

### Your-turn exercises (5 total)

> **0.1** â€” Open daily `pr` for the same GCM and experiment. What are its units?
>
> **1.1** â€” Build the same histogram and Q-Q plot for daily `pr` at Changi. Why is a normal distribution a terrible model for daily rainfall?
>
> **2.1** â€” Which year was the warmest and which was the coolest at Changi in this model? By how many Â°C do they differ from the 20-year mean?
>
> **3.1** â€” Count the number of wet days per year (days with `pr â‰¥ 1 mm/day`) at Changi, and plot it as a bar chart. Is the record trending up, down, or flat?
>
> **4.1** â€” Repeat the monthly Î” analysis for `pr` using the Singapore spatial average. Is the sign of the change uniform across months, or does the monsoon pattern shift?

### Takeaway

A compact reference table of core xarray patterns the notebook exercises:

| Concept | xarray pattern | Plot |
|---|---|---|
| Distribution | `.values`, `.quantile` | histogram, Q-Q |
| Climatology | `groupby("time.month").mean()` | line |
| Anomaly | `x.groupby(m) - clim` | time series |
| Spatial aggregation | `.mean(["lat", "lon"])` | time series |
| Extremes | `.resample(time="1MS").max()` | bar |
| Change signal | difference of two spatial-mean climatologies | bar |

---

## Notebook 2 â€” Multi-Model Ensembles: Quantifying Model Uncertainty

**[Open on GitHub â–¸][nb2]**

One GCM is one realisation of a plausible future â€” different models respond differently to the same forcing. Ensembles are how the community quantifies that **structural uncertainty**. This notebook loops over all five driving GCMs (`ACCESS-CM2`, `EC-Earth3`, `MPI-ESM1-2-HR`, `NorESM2-MM`, `UKESM1-0-LL`) and stacks the results into a canonical `(model, year)` DataArray.

### Learning objectives

1. Build a stacked xarray DataArray with a `model` dimension by looping over the 5 driving GCMs.
2. Read a **spaghetti plot** and understand what it does â€” and does not â€” tell you.
3. Compute an **ensemble mean** and an **envelope of spread**.
4. Compare **per-model warming** and report the ensemble-mean signal with its uncertainty range.
5. Diagnose **model agreement** on the *sign* of a change â€” essential for precipitation, where GCMs often disagree.

### Structure

- **Â§ 0 Setup** â€” reuses the `ENSEMBLE` dict and `open_var()` from notebook 1; introduces an `annual_sg()` helper that returns a year-indexed Singapore-wide annual mean, with optional `pick_year` glob for SSP 20-year windows.
- **Â§ 1 Build the multi-model historical series** â€” `xr.concat(..., dim=pd.Index(GCMS, name="model"))` â†’ shape `(model=5, year=20)`
- **Â§ 2 The spaghetti plot** â€” one coloured line per GCM
- **Â§ 3 Ensemble mean and envelope** â€” black line for mean, shaded min-max band, faint spaghetti underneath
- **Â§ 4 Add the future scenario** â€” ssp585 2040â€“2059 on the same axes; explains the 2015â€“2039 visual gap as a sampling artefact of how the dataset is packaged
- **Â§ 5 Per-model warming** â€” 20-year future minus 20-year historical, bar chart with ensemble mean (dashed) and Â±1 Ïƒ band
- **Â§ 6 Model agreement on precipitation change** â€” monthly Î”pr across 5 GCMs, bottom panel counts how many models agree with the ensemble-mean sign (0â€“5)
- **Â§ 7 Where next**

### Your-turn exercise

> **6.1** â€” Repeat Â§ 5 (per-model warming bar chart) for `ssp245` (mid-century). Is the ensemble-mean warming smaller than under `ssp585`? By how much? Is the model-to-model spread smaller too?

### Takeaway

Three ways of compressing a multi-model ensemble into a single picture:

| Goal | Plot |
|---|---|
| See each model's trajectory | spaghetti |
| Show central tendency + spread | ensemble mean + envelope |
| Summarise the change | per-model bar + ensemble mean |
| Flag robust vs uncertain signals | agreement count bar chart |

---

## Notebook 3 â€” Trends and Statistical Significance

**[Open on GitHub â–¸][nb3]**

Zoom in on any one GCM's 20-year historical series and the obvious question follows: *is the temperature actually going up, or is what I see just noise?* This notebook turns that question into a statistical test.

### Learning objectives

1. Fit a **linear trend** to a climate time series with ordinary least squares (OLS).
2. Read and report the **slope, confidence interval, and p-value** of an OLS fit.
3. Apply a **non-parametric trend test** (Mann-Kendall via Kendall's Ï„) when normality is in doubt.
4. Understand why **short records make weak trends** â€” the signal-vs-noise problem.
5. Compare trends across the **5-GCM ensemble** and over a **longer future window**.

### Structure

- **Â§ 0 Setup**
- **Â§ 1 Look before you fit** â€” plot the series first; eyeball the slope and the noise
- **Â§ 2 Ordinary least squares (OLS)** â€” `scipy.stats.linregress` â†’ slope, intercept, 95 % CI, p-value, RÂ²; fit line with CI band
  - *How to read these numbers* â€” what "significant at p < 0.05" actually means
- **Â§ 3 A non-parametric alternative: Mann-Kendall (Kendall's Ï„)** â€” rank-based test via `scipy.stats.kendalltau`, robust to non-normal residuals and outliers
- **Â§ 4 Signal vs. noise â€” why 20 years is so short** â€” Monte-Carlo: simulate 20-year series at different *true* slopes and count how often the test reliably detects the trend (statistical power)
- **Â§ 5 Historical trend across the 5-GCM ensemble** â€” per-GCM slope bar with error bars, coloured by whether p < 0.05
- **Â§ 6 A longer window: ssp585 end-century (2080â€“2099)** â€” same fit on a stronger-signal period; CI tightens, p shrinks
- **Â§ 7 Where next**

### Your-turn exercise

> **6.1** â€” Compute OLS slope + MK p-value for ssp585 annual `RX1day` (precipitation extremes, one number per year) at Changi for the 2040â€“2059 window. Is the trend in extreme rainfall distinguishable from noise in this model/scenario/period?

### Takeaways

- **Report slope + CI + p-value, always â€” never just the slope.**
- Use both OLS and a non-parametric test; agreement between them is reassuring.
- Short records have low statistical power even for real signals. Longer windows, bigger domains, or ensembles boost power.
- When the window is short, a **period-to-period difference** (as in notebook 2) is usually a stronger statistic than a within-window slope.

---

## How to run

```bash
git clone https://github.com/yujianjun0011/CCRS-V3.git
cd CCRS-V3
jupyter lab
```

In each notebook's Â§ 0 cell, check that `DATA_ROOT` points to your copy of the dataset:

```python
DATA_ROOT = Path("/scratch/users/gov/nea/glim/V3_L2/V3-SG-2-BA-ERA5L/CCRS")
```

**Minimum environment:** `python â‰¥ 3.10`, `xarray`, `netCDF4`, `numpy`, `pandas`, `matplotlib`, `scipy`, `jupyterlab`.

The dataset itself is not redistributed with this repo â€” contact CCRS/NEA for access.

---

## Suggested learning path

| Audience | Path | Approx. time |
|----------|------|-------------|
| New to climate data | 1 â†’ 2 | one afternoon |
| Comfortable with xarray, new to statistics | 1 (skim) â†’ 3 | one afternoon |
| Research / policy | 1 â†’ 2 â†’ 3 | one full day with the exercises |

A three-hour workshop can comfortably cover notebooks 1 and 2. A full-day workshop covers all three with time for the *Your turn* exercises.

---

## Where this series ends

Complete the three notebooks and you have the core skills for turning gridded climate data into defensible statements about Singapore's climate:

1. **Describe a distribution** (notebook 1).
2. **Summarise an ensemble** (notebook 2).
3. **Test a trend** (notebook 3).

With these three moves you can answer most everyday questions that come across a climate-services desk. Natural next steps â€” extreme value analysis (GEV, return levels), non-stationary trends, spatial pooling, compound extremes â€” build directly on the same three habits.
