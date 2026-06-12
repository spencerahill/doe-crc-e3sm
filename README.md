# E3SM-NARRM analysis of NYC heat extremes (DOE CRC "Climate Lighthouse")

Spencer Hill's E3SM analysis work for the DOE Climate Resilience Center grant at CCNY (PI: Jimmy Booth), packaged June 2026 for handoff. The science target: heat extremes at the New York City gridpoint of E3SMv2-NARRM (North American Regionally Refined Model), with particular interest in `TDIFF`, the daily 2-m diurnal temperature range (`TREFHTMX - TREFHTMN`).

Questions: Spencer Hill, shill1@ccny.cuny.edu.

## Quick start

```
conda env create -f environment.yml
conda activate doe-crc
jupyter lab
```

The three trend notebooks (items 2-4 below) run immediately: their only input is the small derived netCDF included in this repository. The other three notebooks need the raw model output (see Data).

## Data

**Included.** `data/derived/nyc_T2max_T2min_historical_5mem_198101_201412.nc` (0.6 MB): daily `TREFHTMX` and `TREFHTMN` at the NYC gridpoint for all five historical ensemble members, 1981-2014 (NoLeap calendar, 12,410 days per member), dimensions `(member, time)`. Its global attributes record the source directories and the gridpoint: the target location is City Hall, Lower Manhattan, (lon, lat) = (-74.006, 40.7128), and the nearest native-grid face center is (-74.05, 40.70). Produced by `notebooks/share_jimmy_nyc_t2.ipynb`.

**Not included (get from Jimmy).** The raw E3SMv2-NARRM output, expected under `data/`:

- `northamericax4v1pg2_scrip.nc`: the native-mesh description file, required by uxarray. (A second mesh file, `northamericax4v1pg2.g`, holds only Cartesian geometry and is a dead end for lat-lon work.)
- `v2.NARRM.files/<simulation>/post/atm/native/ts/daily/34yr/`: daily native-grid timeseries. Simulations: AMIP (`v2.NARRM.amip_0101`, `_0201`, `_0301`), historical (five members, `_0101`, `_0151`, `_0201`, `_0251`, `_0301`), and SSP3-7.0 (`v2.0.NARRM.ssp370`). Variables used so far: `TREFHTMX`, `TREFHTMN`, `TREFHT`, `QREFHT`, `Z500`.

**Native grid vs. regridded.** NARRM runs on an unstructured mesh, refined to roughly 25 km over North America. An established result from this project: at the NYC point, the "CONUS" regridded product (`map_northamericax4v1pg2_to_conus_0.23x0.31_aave`) gives values identical to the native grid, while the "CMIP6" regrid differs by up to ~2 K in winter. So work on the native grid with uxarray by default; for analyses that need a global lat-lon grid (teleconnections, comparison to reanalysis), use the CMIP6 map file. `docs/e3sm-regrid-howto.md` documents the `ncremap` workflow, and `notebooks/data-prep_narrm.ipynb` contains the comparison.

## Notebooks

In suggested reading order:

1. `share_jimmy_nyc_t2.ipynb`: extracts the NYC gridpoint from the raw native-grid files with uxarray and writes the derived netCDF above. Its loading and point-extraction pattern (`ux.open_mfdataset` with the scrip file, then `.subset.nearest_neighbor`) is the template for adding more gridpoints.
2. `jja-mean-trends_nyc.ipynb`: JJA (June-July-August) means of Tmax, Tmin, and Tdiff and their 1981-2014 trends across the five historical members.
3. `jja-block-max-trends_nyc.ipynb`: the same, but for JJA block maxima, that is, each summer's single highest daily value.
4. `gev-block-max-trends_nyc.ipynb`: Generalized Extreme Value (GEV) fits to those block maxima. Each member gets a stationary fit and a non-stationary fit whose location parameter varies linearly in time; a likelihood ratio test compares the two.
5. `e3sm-heatwaves-detect.ipynb`: heatwave event detection, applied to AMIP member 0101. Two definitions are implemented: the anomaly-based algorithm of [Chan et al. 2019](https://doi.org/10.1029/2019GL083307) (5-day running mean, seasonal cycle removed, days exceeding 2.3 standard deviations flagged) and an NPCC-style fixed threshold (three or more consecutive days with Tmax > 90 °F). Also computes derived humidity fields (relative humidity, equivalent potential temperature). The 90 °F definition produced the five events given to the WRF group (listed below).
6. `data-prep_narrm.ipynb`: exploratory comparison of native-grid vs. regridded values at NYC; the source of the regridding result above.

All notebooks retain their saved outputs, so they are readable without running anything. Figures save to `docs/log/figs/`.

Notebooks 5 and 6 originally imported helper functions from Spencer's personal [puffins](https://github.com/spencerahill/puffins) package. Those helpers are now inlined in each notebook (the "Helper functions" cell near the top), so the environment file here is the only dependency.

## Results so far

Trends below are 1981-2014, in K per decade. The "forced" (ensemble-mean) trend and its 95% confidence interval come from a one-sample t-test on the five per-member slopes (4 degrees of freedom). Per-member significance uses Santer et al. (2000) AR(1)-corrected OLS for the means, a 10,000-sample bootstrap for the block maxima, and the GEV likelihood ratio test for the GEV fits.

| Quantity | JJA mean | JJA block max (OLS) | GEV location parameter |
|---|---|---|---|
| Tmax  | +0.56 [+0.38, +0.74], p = 0.001 | +0.49 [-0.01, +0.99], p = 0.052 | +0.50 [+0.01, +0.98], p = 0.047 |
| Tmin  | +0.55 [+0.43, +0.67], p < 0.001 | +0.43 [+0.19, +0.68], p = 0.008 | +0.45 [+0.19, +0.71], p = 0.009 |
| Tdiff | +0.01 [-0.10, +0.12], p = 0.81  | -0.12 [-0.30, +0.06], p = 0.13  | -0.24 [-0.40, -0.07], p = 0.016 |

- Summer-mean Tmax and Tmin both warm at ~0.55 K/decade; the mean diurnal range is flat.
- Each summer's hottest day and warmest night warm at similar rates, with the extreme diurnal range narrowing. The GEV test finds that narrowing significant (-0.24 K/decade, p = 0.016) where OLS plus bootstrap does not (-0.12, p = 0.13); the GEV is the more appropriate, and more powerful, model for block-max data.
- Fitted GEV shape parameters are mostly negative (-0.07 to -0.45), meaning a bounded upper tail, physically sensible for surface temperature.
- The block-max Tmax forced trend is barely separable from internal variability with only five members, and member 0201 (+1.17 K/decade) drives much of it.

Corresponding figures are in `docs/log/figs/` (`jja_mean_trends_nyc_5mem.pdf`, `jja_block_max_trends_nyc_5mem.pdf`, `jja_gev_nonstat_trends_nyc_5mem.pdf`).

## Heatwave events provided for the WRF runs

From the 90 °F / 3-day definition applied to AMIP member 0101 (sent to the WRF group, June 2025):

1. 2013-07-30 to 2013-08-07 (9 days; highest max T and 2nd-highest event-average T)
2. 2010-07-18 to 2010-07-26 (9 days; 2nd-highest max T)
3. 1987-07-19 to 1987-07-30 (12 days; longest event)
4. 2003-07-28 to 2003-08-06 (10 days; 2nd-longest event)
5. Either 1994-07-15 to 1994-07-23 (9 days; favoring duration) or 1994-07-31 to 1994-08-02 (favoring intensity)

## Where to pick up

The agreed next step is extending the NYC analyses to the Pittsburgh gridpoint, and possibly one less-urban point between the two cities. The intended approach is deliberately simple: extract each new point using the pattern in `share_jimmy_nyc_t2.ipynb`, then re-run copies of the per-point notebooks, rather than generalizing the code to operate on all gridpoints at once. Beyond that, natural directions include repeating the trend analyses on the SSP3-7.0 run and comparing the historical results to ERA5.
