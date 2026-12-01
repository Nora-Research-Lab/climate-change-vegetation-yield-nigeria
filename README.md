<p align="center">
  <a href="https://github.com/Nora-Research-Lab">
    <img src="https://img.shields.io/badge/GitHub-NORA%20Research%20Lab-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://huggingface.co/NoraResearchLab">
    <img src="https://img.shields.io/badge/Hugging%20Face-NoraResearchLab-FFD21E?style=for-the-badge&logo=huggingface&logoColor=yellow" alt="Hugging Face"/>
  </a>
  <a href="https://www.linkedin.com/company/nora-research-lab">
    <img src="https://img.shields.io/badge/LinkedIn-NORA%20Research%20Lab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://x.com/noraresearchlab">
    <img src="https://img.shields.io/badge/X-@noraresearchlab-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
  </a>
</p>

<p align="center">
  🌐 <a href="https://www.noraresearchlab.site">www.noraresearchlab.site</a>
</p>

# Climate Change Impact on Vegetation Yield in Nigeria

> Dataset and analysis of NDVI trends and change detection for Nigeria, 2021‑2025.

## 🔗 Quick Links

- [🌐 Website](https://www.noraresearchlab.site)
- [📰 Project update](https://www.noraresearchlab.site/#/announcement/climate-change-vegetation-yield-nigeria)
- [🤗 Hugging Face](https://huggingface.co/datasets/NoraResearchLab/climate-change-vegetation-yield-nigeria)
- [💻 GitHub](https://github.com/Nora-Research-Lab/climate-change-vegetation-yield-nigeria)
- [💼 LinkedIn](https://www.linkedin.com/company/nora-research-lab)

## Overview
This repository contains the data, figures, and analysis results for the study *How climate change has affected vegetation yield over the past 5 years in Nigeria* (2021‑2025). The analysis uses VIIRS NDVI composites, climate covariates, and change‑detection metrics to quantify vegetation productivity trends across the country.

## Contents
| File | Description |
|------|-------------|
| `how-climate-change-has-affected-vegetation-yield-over-the-past-5-yea-research-report.pdf` | Full PDF report with executive summary, methodology, results, and maps.
| `how-climate-change-has-affected-vegetation-yield-over-the-past-5-yea-report.json` | Structured JSON record of the research.
| `assets/` | PNG maps and charts.
| `charts/` | PNG charts and CSV series files.
| `datasets/csv/` | CSV tables: `timeseries.csv`, `grid_statistics.csv`, `change_detection.csv`, `derived_pixel_sample.csv`, `original_pixel_sample.csv`.
| `datasets/geojson/` | `analysis_grid.geojson`, `study_area.geojson`.
| `datasets/geotiff/` | `raster_composite.tif` – composite NDVI raster.
| `datasets/json/` | `analysis_result.json`, `analysis_statistics.json`, `final_answer.json`, `manifest.json`.
| `datasets/manifest.json` | Repository manifest.
| `datasets/tables/annual-summary-statistics.csv` | Annual statistics of NDVI index.

## Data structure
The primary time‑series data are in `datasets/csv/timeseries.csv`, with columns:
- `timestamp`
- `value` (NDVI index)
- `pixel_count`, `stddev`, `min`, `max`
- `units`, `band`, `dataset`, `dataset_id`, `reducer`, `observation_scope`.

Spatial statistics are provided in `datasets/csv/grid_statistics.csv` with per‑cell mean, min, max, stddev, and count.

Change detection results are in `datasets/csv/change_detection.csv`, listing cell identifiers, coordinates, start and end values, and percent change.

## Usage
```python
import pandas as pd

# Load the NDVI time series
ts = pd.read_csv('datasets/csv/timeseries.csv')
print(ts.head())

# Load change‑detection results
changes = pd.read_csv('datasets/csv/change_detection.csv')
print(changes[changes['percent_change'] > 10].head())
```

## Methodology and sources
The analysis follows the workflow outlined in the PDF report:
1. **Data acquisition** – VIIRS NDVI 16‑day composites (0.5 km), ERA5 monthly air temperature, and GPM IMERG precipitation.
2. **Preprocessing** – reprojection to WGS84, masking with MODIS land‑cover to retain vegetated classes.
3. **Derivation** – annual mean NDVI per pixel, monthly climatology, and spatial distribution.
4. **Change detection** – comparison of start (2021) and end (2025) values per grid cell, computing percent change.
5. **Statistical analysis** – annual mean, median, min, max, standard deviation, and observation counts (see `annual-summary-statistics.csv`).

## Limitations
- The study area polygon is a bounding box, not an administrative boundary.
- Some CSV files (e.g., `derived_pixel_sample.csv`, `original_pixel_sample.csv`) contain no rows.
- The composite raster (`raster_composite.tif`) is 17 MB and may be large for some users.

## Figures
![Map of study area](assets/map_study_area.png)
![Mean NDVI map](assets/map_mean.png)
![Change map](assets/map_change.png)
![Last year NDVI map](assets/map_last_year.png)

![Time‑series chart](assets/chart_timeseries.png)
![Annual trend chart](assets/chart_annual_trend.png)
![Monthly climatology chart](assets/chart_monthly_climatology.png)
![Distribution chart](assets/chart_distribution.png)

---

<p align="center">Published by <a href="https://www.noraresearchlab.site">NORA Research Lab</a></p>
