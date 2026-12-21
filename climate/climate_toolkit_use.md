---
title: "Adding season climate to ERA × Carob with the CGIAR Climate Data Toolkit"
---

## ERA × Carob

ERA × Carob is a merged agronomic dataset. It combines Evidence for Resilient Agriculture (ERA) with Carob, a compilation of harmonised crop trial datasets, under one schema (CGIAR Sustainable Farming Science Program, SF-001). Each observation records where a crop was grown and, where the source reports them, its planting and harvest dates. Those dates make it possible to describe the weather each crop actually experienced. Climate is the main driver of yield variation, so this is what makes the data useful for modelling.

## Why the Climate Data Toolkit

The CGIAR Climate Data Toolkit is an open Python package. It retrieves daily climate data for a point and summarises it for a growing season. It gives direct access to widely used gridded datasets, including CHIRPS rainfall and ERA5-Land temperature, through Google Earth Engine. It also calculates standard agricultural climate indicators, such as dry days, dry spells and heat days, with documented methods.

We used it in place of a custom extraction pipeline. That keeps the climate layer consistent with other CGIAR work, means indicator definitions are maintained by the toolkit team, and makes the process reproducible from published code. Using it on a real dataset also lets us give the toolkit team practical feedback.

## How we used it

We applied the code shown in the toolkit's two training notebooks ("Getting started" and "Key capabilities"), changing only the inputs.

- **Season window.** For each site and season, the window runs from the observed planting date to the observed harvest date. We passed these dates to the toolkit explicitly. Otherwise it estimates the season from rainfall, which is not appropriate for recorded trials.
- **Data sources.** Rainfall comes from CHIRPS v3 (daily, about 5 km, from 1981). Temperature comes from ERA5-Land daily aggregates (about 11 km).
- **Indicators.** Season indicators: rainfall total, rainy days, dry days, longest dry spell, mean, maximum and minimum temperature, hottest day, and days above 35 °C and 40 °C. A pre-season indicator: rainfall in the 30 days before planting.
- **Raw values only.** We do not use the toolkit's crop stress ratings or its soil water-balance outputs. Its crop thresholds cover seven crops, while the dataset has many more, and the water balance assumes rainfed fields. Irrigation is carried as a separate flag.
- **Checks.** Every climate value is linked to its source observation. It is validated by the pipeline's hand-off check, which confirms that each window matches the recorded dates, that coordinates agree, and that no observation with an unresolved date issue is used.

## Where things stand

The full extraction is done and released as version 0.1 (DOI [10.5281/zenodo.25372505](https://doi.org/10.5281/zenodo.25372505)).

The dataset holds 357,270 observations. Of the 9,097 site-seasons with usable coordinates and exact planting and harvest dates, 9,096 are linked to season climate. They cover 94,844 observations from 207 studies and datasets (164 ERA, 43 Carob), at 2,097 sites in 59 countries and across 56 crops. The linked data pass the pipeline's hand-off check.

One eligible site-season is left out: a recorded wheat season in Ethiopia of 509 days, where the harvest year is probably off by one. It affects 12 rows and stays out until the source dates are corrected ([issue #7](https://github.com/CGIAR-Sustainable-Farming/era-carob/issues/7)).

Observations without exact planting and harvest dates are not yet linked to season climate. Distinguishing reported from estimated trial seasons is planned for the next release ([issue #17](https://github.com/CGIAR-Sustainable-Farming/era-carob/issues/17)).

An earlier pilot of 131 site-seasons, before the full run, gave the timing estimate of about 40 to 60 seconds per site-season.

## Feedback to the toolkit team

The notebooks were straightforward to follow, and the outputs are well documented. They record methods, sources and soil parameters, which made provenance easy to keep. The main points we are feeding back:

- **Setup is undocumented.** It needs Earth Engine registration, a terminal sign-in and, on Windows, long-path support.
- **The explicit-season option is hidden.** Supplying your own season dates is possible but not shown in the notebooks.
- **Crop messages contradict each other.** The lists of available crops given for hazard assessment are inconsistent.
- **Day-count stress bands are absolute.** They are not scaled to season length.
- **Large datasets are slow.** Processing many sites takes a long time.

## Links

- ERA × Carob pipeline: https://github.com/CGIAR-Sustainable-Farming/era-carob
- CGIAR Climate Data Toolkit: https://github.com/CGIAR-Climate-Data-Hub/climate-toolkit
- Toolkit documentation: https://CGIAR-Climate-Data-Hub.github.io/climate-toolkit/
