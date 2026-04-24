# V3-SG-2-BA-ERA5L — Bias-Adjusted 2 km Regional Climate Projections for Singapore

> **Dataset root:** `/scratch/users/gov/nea/glim/V3_L2/V3-SG-2-BA-ERA5L`
> **Produced by:** Centre for Climate Research Singapore (CCRS), National Environment Agency (NEA)
> **Contact:** `NEA_CCRS_Data@nea.gov.sg`
> **Total size on disk:** ~4.3 GB

---

## 1. Overview

This archive holds the **Level‑2 (L2), bias‑adjusted** output of CCRS's V3 regional climate downscaling experiment. CMIP6 Global Climate Model (GCM) fields were dynamically downscaled over the Singapore domain with the **SINGV‑RCM** (Met Office Unified Model v11.1, RA1T‑D2 configuration) to a **~2 km** grid, then statistically bias‑adjusted against **ERA5‑Land** reanalysis using the **ISIMIP3BASD v2.5.1** method.

The name `V3-SG-2-BA-ERA5L` decomposes as:

| Token    | Meaning                                                  |
|----------|----------------------------------------------------------|
| `V3`     | Project identifier (CCRS V3 downscaling programme)       |
| `SG`     | Singapore sub‑domain                                     |
| `2`      | Horizontal resolution ≈ 2 km                             |
| `BA`     | Bias‑adjusted                                            |
| `ERA5L`  | Observational reference used for bias adjustment: ERA5‑Land |

> The NetCDF global attribute `V3_domain = "V3-WMC-2"` in the files refers to the original wider dynamical‑downscaling domain; the distributed product is the Singapore sub‑region (`SGS`) extracted from it.

---

## 2. Spatial coverage

| Property           | Value                                                 |
|--------------------|-------------------------------------------------------|
| Domain             | Singapore (lon‑lat box extracted from V3‑WMC‑2)       |
| Longitude range    | **103.51° E – 104.14° E** (36 grid cells, 0.018° step)|
| Latitude range     | **1.116° N – 1.530° N** (24 grid cells, 0.018° step)  |
| Grid shape         | `lat = 24`, `lon = 36`                                |
| Nominal resolution | ~2 km                                                 |
| Projection         | Regular lat‑lon                                       |

---

## 3. Temporal coverage

| Experiment   | Time windows                              | Frequency files |
|--------------|-------------------------------------------|-----------------|
| `historical` | **1995‑01‑01 – 2014‑12‑31** (20 yr)        | one file        |
| `ssp126`     | **2040‑01‑01 – 2059‑12‑31** (mid‑century) + **2080‑01‑01 – 2099‑12‑31** (end‑century) | two files |
| `ssp245`     | same two 20‑year windows as `ssp126`      | two files       |
| `ssp585`     | same two 20‑year windows as `ssp126`      | two files       |

- **Calendar:** standard (Gregorian).
- **Time units:** `hours since 1994-12-31 00:00:00` (daily files) / `minutes since 1994-12-31` (monthly files).
- **Daily record length:** 7305 time steps per historical file; 7305 per SSP 20‑year file.
- **Monthly record length:** 240 time steps per 20‑year file.

---

## 4. Driving GCMs and ensemble members

Five CMIP6 GCMs were downscaled. Each GCM uses a **single ensemble member**:

| GCM              | Ensemble member | Institution / notes            |
|------------------|-----------------|--------------------------------|
| `ACCESS-CM2`     | `r4i1p1f1`      | CSIRO‑ARCCSS, Australia        |
| `EC-Earth3`      | `r1i1p1f1`      | EC‑Earth consortium            |
| `MPI-ESM1-2-HR`  | `r1i1p1f1`      | MPI‑M, Germany                 |
| `NorESM2-MM`     | `r1i1p1f1`      | NCC, Norway                    |
| `UKESM1-0-LL`    | `r1i1p1f2`      | MOHC/NERC, UK (note: `f2`)     |

---

## 5. Directory layout

The archive uses a strict CMIP6‑style DRS (Data Reference Syntax) hierarchy:

```
V3-SG-2-BA-ERA5L/
└── <institute_id>/               # CCRS
    └── <driving_model_id>/       # ACCESS-CM2 | EC-Earth3 | MPI-ESM1-2-HR | NorESM2-MM | UKESM1-0-LL
        └── <experiment_id>/      # historical | ssp126 | ssp245 | ssp585
            └── <ensemble_member>/# r4i1p1f1 | r1i1p1f1 | r1i1p1f2
                └── <model_id>/   # SINGV-RCM
                    └── <rcm_version>/   # vn5
                        ├── Amon/ # monthly means + ETCCDI/ECA&D indices
                        │   └── <variable>/
                        │       └── <variable>_…_Amon_YYYYMM-YYYYMM.nc
                        └── day/  # daily core variables
                            └── <variable>/
                                └── <variable>_…_day_YYYYMMDD-YYYYMMDD.nc
```

**Concrete example:**

```
CCRS/ACCESS-CM2/ssp585/r4i1p1f1/SINGV-RCM/vn5/day/tas/
    tas_V3-SG-2_ACCESS-CM2_ssp585_r4i1p1f1_SINGV-RCM_vn5_day_20400101-20591231.nc
    tas_V3-SG-2_ACCESS-CM2_ssp585_r4i1p1f1_SINGV-RCM_vn5_day_20800101-20991231.nc
```

---

## 6. File naming convention

```
<variable>_V3-SG-2_<driving_model>_<experiment>_<ensemble>_<model_id>_<rcm_version>_<frequency>_<time_range>.nc
```

| Field             | Example              | Notes                                                  |
|-------------------|----------------------|--------------------------------------------------------|
| `variable`        | `tas`                | See §7                                                 |
| `V3-SG-2`         | fixed                | Project / sub‑domain / resolution tag                 |
| `driving_model`   | `ACCESS-CM2`         | CMIP6 GCM id                                           |
| `experiment`      | `historical`         | `historical`, `ssp126`, `ssp245`, `ssp585`             |
| `ensemble`        | `r4i1p1f1`           | Realisation of the driving GCM                         |
| `model_id`        | `SINGV-RCM`          | Regional model                                         |
| `rcm_version`     | `vn5`                | RCM version string                                     |
| `frequency`       | `day` / `Amon`       | Daily means or monthly aggregates                      |
| `time_range`      | `19950101-20141231`  | `YYYYMMDD-YYYYMMDD` (daily) / `YYYYMM-YYYYMM` (monthly)|

---

## 7. Variables

### 7.1 Daily (`day/`) — core meteorological fields

| Var       | Long name                  | Units   | Cell method           | BA distribution |
|-----------|----------------------------|---------|-----------------------|-----------------|
| `tas`     | Temperature at 1.5 m       | °C      | hourly point → daily mean | normal      |
| `tasmax`  | Daily maximum 1.5 m temp.  | °C      | time: maximum         | normal          |
| `tasmin`  | Daily minimum 1.5 m temp.  | °C      | time: minimum         | normal          |
| `pr`      | Large‑scale rainfall rate  | mm/day  | high‑res mean         | gamma           |
| `hurs`    | Relative humidity at 1.5 m | %       | hourly point          | normal          |
| `sfcWind` | 10 m wind speed            | m s⁻¹   | hourly point          | normal (approx.)|

### 7.2 Monthly (`Amon/`) — means and climate‑change indices

Monthly‑mean versions of the six daily variables above are provided, **plus** ETCCDI/ECA&D indices computed from the bias‑adjusted daily series with **icclim v6.2.0** (see [ATBD](https://knmi-ecad-assets-prd.s3.amazonaws.com/documents/atbd.pdf)):

| Index     | Definition (per month)                                                         | Units |
|-----------|---------------------------------------------------------------------------------|-------|
| `CWD`     | Max consecutive days with precipitation ≥ 1.0 mm/day                           | d     |
| `PRCPTOT` | Sum of daily precipitation on wet days (≥ 1.0 mm/day)                          | mm    |
| `R10mm`   | Number of days with precipitation ≥ 10.0 mm/day                                | d     |
| `R20mm`   | Number of days with precipitation ≥ 20.0 mm/day                                | d     |
| `RX1day`  | Maximum 1‑day precipitation                                                    | mm/d  |
| `RX5day`  | Maximum 5‑day rolling precipitation sum                                        | mm    |
| `TXx`     | Maximum of daily maximum temperature                                           | °C    |
| `TXn`     | Minimum of daily maximum temperature                                           | °C    |
| `TNx`     | Maximum of daily minimum temperature                                           | °C    |
| `TNn`     | Minimum of daily minimum temperature                                           | °C    |

---

## 8. NetCDF structure (per file)

```
dimensions:
    time = UNLIMITED ;   // 7305 (daily, 20 yr)  or  240 (Amon, 20 yr)
    lat  = 24 ;
    lon  = 36 ;
variables:
    float  <var>(time, lat, lon) ;    // _FillValue = 1.e+20f (daily) or NaN (Amon)
    double time(time) ;
    double lat(lat) ;
    double lon(lon) ;
```

- **Conventions:** `CF-1.7` (daily) / `CF-1.6` (Amon).
- **Missing data sentinel:** `1e+20` in daily files, `NaN` in Amon files.
- **Global attributes of interest:** `driving_model_id`, `driving_model_ensemble_member`, `experiment_id`, `frequency`, `model_id`, `rcm_version_id`, `creation_date`, `V3_domain`, plus a full `ba_*` attribute set documenting every bias‑adjustment parameter.

---

## 9. Bias‑adjustment method

- **Implementation:** [ISIMIP3BASD v2.5.1](https://github.com/ssobie/ISIMIP3BASD)
- **Observational reference (`ba_obs_hist`):** ERA5‑Land remapped to the 2 km SGS grid, 1995–2014.
- **Historical simulation (`ba_sim_hist`):** L1 raw SINGV‑RCM output, 1995–2014.
- **Future simulation (`ba_sim_fut`):** L1 raw SINGV‑RCM output for the corresponding future window.
- **Calibration period:** 1995–2014.
- **Quantiles:** 50.
- **Distribution:** `normal` (temperature, humidity, wind) / `gamma` (precipitation).
- **Trend preservation:** additive.
- **Detrend:** `True` for temperature‑like variables.

Exact per‑variable settings are preserved as `ba_*` global attributes on every file.

---

## 10. Data volume

| Level               | Approx. size |
|---------------------|--------------|
| Full archive        | 4.3 GB       |
| Per driving GCM     | ~860 MB      |
| Per historical block| ~124 MB      |
| Per SSP block       | ~247 MB (two 20‑yr windows) |
| Daily `tas` file    | ~16 MB / 20 yr|
| Monthly `tas` file  | ~0.9 MB / 20 yr|

Volume per file combination:

> 5 GCMs × 4 experiments × (1 + 2 + 2 + 2 time windows) × (6 daily vars + 16 monthly vars)

---

## 11. Quick usage

### 11.1 Inspect a file

```bash
ncdump -h /scratch/.../CCRS/ACCESS-CM2/historical/r4i1p1f1/SINGV-RCM/vn5/day/tas/\
tas_V3-SG-2_ACCESS-CM2_historical_r4i1p1f1_SINGV-RCM_vn5_day_19950101-20141231.nc
```

### 11.2 Open in Python (xarray)

```python
import xarray as xr

root = "/scratch/users/gov/nea/glim/V3_L2/V3-SG-2-BA-ERA5L/CCRS"
path = f"{root}/ACCESS-CM2/ssp585/r4i1p1f1/SINGV-RCM/vn5/day/tas"
ds = xr.open_mfdataset(f"{path}/*.nc", combine="by_coords")
print(ds.tas)
```

### 11.3 Concatenate historical + future

```python
paths = [
    f"{root}/ACCESS-CM2/historical/r4i1p1f1/SINGV-RCM/vn5/day/tas/*.nc",
    f"{root}/ACCESS-CM2/ssp585/r4i1p1f1/SINGV-RCM/vn5/day/tas/*.nc",
]
ds = xr.open_mfdataset(paths, combine="by_coords")
```

---

## 12. Caveats & known gotchas

1. **Two disjoint SSP windows.** There is a gap **2015–2039** and **2060–2079** in all SSP experiments; do not assume continuous coverage.
2. **`UKESM1-0-LL` uses `r1i1p1f2`**, not `r1i1p1f1`. Scripts that hard‑code `r1i1p1f1` will silently miss it.
3. **`ACCESS-CM2` uses `r4i1p1f1`**, not `r1i1p1f1`.
4. **`V3_domain = V3-WMC-2`** inside the NetCDFs refers to the original dynamical domain, not the Singapore sub‑domain (`V3-SG-2`) implied by the folder/file names.
5. **Monthly vs. daily time units differ** (`hours since…` vs. `minutes since…`). Decode via CF tools (`xarray`, `cftime`) rather than manually.
6. **Precipitation uses a gamma‑distribution BA**, so bias‑adjusted `pr` is strictly ≥ 0 but the raw L1 field may contain tiny negative values — always start from the L2 product here.
7. **Fill values are inconsistent** across groups: `1e+20` (daily) vs. `NaN` (Amon).
8. The `pr:long_name` is inherited from the UM stash entry and still reads `"LARGE SCALE RAINFALL RATE    KG/M2/S"`, but the actual units have been converted to **mm/day** (see `pr:units`).

---

## 13. Provenance & processing chain

1. SINGV‑RCM (UM v11.1, RA1T‑D2) dynamically downscales each driving GCM to 2 km, hourly (L1).
2. Hourly → daily aggregation via CDO (`daymean`, `daymax`, `daymin`, …).
3. Unit conversion and Singapore sub‑box selection (`sellonlatbox,103.5,104.15,1.1,1.54`).
4. Per‑year files merged to 20‑year blocks (`cdo mergetime`).
5. ISIMIP3BASD v2.5.1 bias adjustment against ERA5‑Land 2 km, yielding the L2 daily product stored under `day/`.
6. ETCCDI/ECA&D indices and monthly means computed from bias‑adjusted daily series with `icclim 6.2.0`, stored under `Amon/`.

Full per‑file provenance is preserved in the NetCDF `history` global attribute.

---

## 14. References

- **SINGV‑RCM / V3 downscaling programme** — Centre for Climate Research Singapore.
- **ERA5‑Land** — Muñoz‑Sabater et al., *Earth Syst. Sci. Data*, 2021.
- **ISIMIP3BASD** — Lange, *Geosci. Model Dev.*, 2019 (v2.5.1 release notes on the ISIMIP3BASD repository).
- **icclim** — [icclim documentation](https://icclim.readthedocs.io/).
- **ETCCDI / ECA&D index definitions** — [ATBD](https://knmi-ecad-assets-prd.s3.amazonaws.com/documents/atbd.pdf).

---

## 15. Contact

Questions, errata, and access requests:
**`NEA_CCRS_Data@nea.gov.sg`**
