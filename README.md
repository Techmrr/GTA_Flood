# HAND-Based Flood Susceptibility Analysis for the Greater Toronto Area

A terrain-index approach to urban flood susceptibility mapping and precipitation trend sensitivity assessment, combining HydroSHEDS digital elevation data with GIRAFE satellite precipitation observations.

## Overview

This project develops an exploratory flood susceptibility framework for the Greater Toronto Area (GTA) using the **Height Above Nearest Drainage (HAND)** terrain index. Rather than relying on computationally expensive hydraulic modelling, HAND quantifies each terrain cell's vertical distance to its nearest drainage channel — the primary geomorphological control on flood inundation. The analysis extends the static baseline susceptibility map with 21 years of satellite precipitation data to produce trend-based future sensitivity projections through 2100.

## Methodology

| Step | Description |
|------|-------------|
| **DEM preprocessing** | HydroSHEDS 3-arcsecond conditioned DEM (`na_con_3s`), Lake Ontario masked via elevation-based connected-component algorithm |
| **HAND computation** | BFS traversal of D8 flow direction graph; drainage network defined at 12,500-cell accumulation threshold (~108 km²) |
| **Reference stage H_REF** | Data-driven: H_REF = σ(HAND) ≈ 28.4 m; flood-susceptible fraction ≈ 37.6% of valid land cells |
| **GEV fitting** | `scipy.stats.genextreme` MLE fit to spatial depth index; outputs are **spatial exceedance quantiles**, not temporal return levels |
| **OLS regression** | Five terrain-predictor pairs: HAND and flood depth against DEM elevation, slope, and TWI |
| **Precipitation trends** | GIRAFE annual maximum monthly precipitation (2002–2022) reprojected to 3-arcsecond grid; pixel-wise OLS trend fitting |
| **Future sensitivity** | Conservative / Central / Liberal trend extrapolation cases through 2100; cumulative probability curves for 2030, 2040, 2050, 2075, 2100 |

## Datasets

| Dataset | Source | Resolution |
|---------|--------|-----------|
| `na_con_3s` — Conditioned DEM | [HydroSHEDS](https://www.hydrosheds.org/) | 3 arcsec (~93 m) |
| `na_acc_3s` — Flow accumulation | HydroSHEDS | 3 arcsec |
| `na_dir_3s` — D8 flow direction | HydroSHEDS | 3 arcsec |
| GIRAFE precipitation | [Copernicus CDS](https://cds.climate.copernicus.eu/) | 1 degree, monthly, 2002–2022 |

## Key Results

- **Baseline susceptibility**: H_REF ≈ 28.4 m; ~37.6% of GTA land cells fall within the flood-susceptible zone
- **GEV spatial quantiles**: fitted to the HAND-derived depth index across susceptible cells; all values physically truncated at H_REF
- **OLS regression**: DEM elevation is the strongest linear predictor of HAND (R² = 0.40); slope and TWI contribute negligible additional explanatory power
- **Trend sensitivity**: Under the Liberal case, the susceptible fraction is projected to increase to ~49% by 2100, subject to the high uncertainty in extrapolating a marginally significant 21-year trend

> **Important**: Outputs are terrain-based relative inundation susceptibility indices, not validated estimates of real-world flood depths. The susceptibility maps have not been compared against observed flood extents or Conservation Authority floodplain products. They should be used for exploratory screening purposes only.

## Repository Structure

```
GTA_FloodDepth_Analysis.ipynb   # Main analysis notebook (outputs stripped for size)
README.md
```

## Requirements

```
python >= 3.10
numpy
scipy
rasterio
xarray
matplotlib
pandas
scikit-image
cdsapi          # for GIRAFE download
```

Install with:
```bash
pip install numpy scipy rasterio xarray matplotlib pandas scikit-image cdsapi
```

A valid [Copernicus CDS API key](https://cds.climate.copernicus.eu/api-how-to) is required to download the GIRAFE precipitation data. Place your key in `~/.cdsapirc`.

## Study Domain

Bounding box: **43.50°N – 43.90°N, 79.70°W – 79.10°W**  
Covers the City of Toronto and surrounding GTA municipalities, including the Don, Humber, and Etobicoke river valleys and the northern Lake Ontario shoreline.

## References

- Rennó et al. (2008). HAND, a new terrain descriptor using SRTM-DEM. *Remote Sensing of Environment*, 112(9), 3469–3481.
- Nobre et al. (2011). Height Above the Nearest Drainage. *Journal of Hydrology*, 404(1–2), 13–29.
- Lehner et al. (2008). New global hydrography derived from spaceborne elevation data. *EOS*, 89(10), 93–94.
- CM SAF (2023). GIRAFE v1.0. EUMETSAT SAF on Climate Monitoring. DOI: 10.5676/EUM_SAF_CM/GIRAFE/V001.
- Coles, S. (2001). *An Introduction to Statistical Modeling of Extreme Values*. Springer.

## Author

**Master's Research Project** — Department of Earth and Space Science and Engineering, York University, Toronto, Canada (2026)
