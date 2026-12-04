# Marine Heatwave Explorers

Interactive companions to Sen Gupta et al., *Linking marine heatwave definitions to scientific purpose* (in preparation).

## Files

- `index.html`: landing page linking the two tools.
- `heat-metric-explorer.html`: simulates organisms that respond to heat in different ways and scores three heat metrics (MHW: marine heatwaves after Hobday et al. 2016; DHW≥4: Degree Heating Weeks of 4 or more; MMM+1: any day above the maximum monthly mean + 1 °C) against the periods when each organism is harmed.
- `mhw-definition-explorer.html`: generates a warming temperature record and shows how marine heatwave statistics depend on the baseline, percentile, minimum duration and gap. Companion to Figure 2.

Each page is a single self-contained file with no build step and no server. The only outside request is for two web fonts; without them the pages fall back to system fonts. Each tool shows an "All tools" link back to the landing page when it is served under its own file name, as here.

## Publishing with GitHub Pages

1. Create a repository and add the three HTML files (and this README) at the top level.
2. In the repository settings, open Pages and choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<user>.github.io/<repository>/`. Add `#explorer` to a tool's address to skip its explainer.

## Archiving with Zenodo

Link the repository to Zenodo (Zenodo > GitHub), then create a GitHub release. Zenodo mints a DOI for that release, which is the version to cite in the paper. One DOI covers both tools.

## Reproducibility

Both tools draw their random numbers from a seeded generator, so results are the same on every load.

### Heat Metric Explorer

The model code is in the page's `<script>` block under `// ===== Model =====`. It uses the same equations as `thermal_model.py`, the Python reference. Given the same temperature series the two give identical scores (checked on the 500-year series used for the original supplement table). With the "Subtropical (paper default)" ocean and record 1, the preset results are:

| Organism | Metric | Hits | Misses | False alarms |
|---|---|---|---|---|
| Spike-sensitive | MHW | 3.6 | 2.7 | 14.5 |
| | DHW≥4 | 1.8 | 4.5 | 4.1 |
| | MMM+1 | 6.3 | 0.0 | 23.1 |
| Accumulator | MHW | 4.5 | 2.7 | 13.7 |
| | DHW≥4 | 4.8 | 2.4 | 1.1 |
| | MMM+1 | 6.3 | 0.8 | 23.0 |
| Seasonally matched | MHW | 10.2 | 2.5 | 7.9 |
| | DHW≥4 | 2.7 | 10.0 | 3.2 |
| | MMM+1 | 5.7 | 7.0 | 23.7 |

(Percentage of all 30-day periods; the remainder are correct negatives.) These differ from the Python table, which used a different random generator, by up to about 2 percentage points.

### MHW Definition Explorer

The record runs from 1950 to 2099 on a 365-day calendar. The seasonal cycle (mean 20.36 °C, three harmonics) and the AR(2) noise (coefficients 1.183 and −0.234, innovation standard deviation 0.209 °C) were recovered from the stationary synthetic series used for Figure 2 (`sst_syn150.npy`). Detection follows Hobday et al. (2016): 11-day window, 31-day smoothing.

A 250-record ensemble from the page's model was compared with the 500-member Python ensembles behind Figure 2 (`ens_c.npy`, `ens_chunk_0.npy`):

| Quantity (default definition unless stated) | Page model | Figure 2 files |
|---|---|---|
| Heatwave days per year, 1950s / 2000s / 2040s | 1.6 / 35.7 / 158.2 | 1.5 / 35.4 / 159.2 |
| First year with half the days in heatwave | 2052 | 2052 |
| Same, baseline 1951 to 1980 | 2017 | 2018 |
| Maximum intensity, 1950s to 2090s (°C) | 1.56 to 3.72 | 1.55 to 3.72 |
| Mean peak intensity, 1950s to 2090s (°C) | 1.54 to 2.97 | 1.52 to 2.96 |
| Background warming, 1950s to 2090s (°C) | −0.86 to 1.93 | −0.86 to 1.94 |
| Share of 1950s years with an event | 17% | 17% |
