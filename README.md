# Road surface and the severity of traffic collisions

**Completed CISC7204 group project · Team 05 · Great Britain, 2021–2025**

Among police-reported injury collisions, how does the share involving a death or serious injury differ between dry and wet or damp roads? Does the difference vary with the population density of the area? The overall comparison covers Great Britain. The density analysis covers England and Wales, where the source provides a consistent small-area geography for this study.

## Findings

- Across Great Britain, **25.36%** of reported collisions on wet or damp surfaces involved a death or serious injury, compared with **24.29%** on dry surfaces.
- In England and Wales, the unadjusted wet-minus-dry gap was **−1.47 percentage points** in the lowest-density quarter and **+1.84 percentage points** in the third quarter. The size and direction of the gap changed across the density groups and after model adjustment.

**Limitation.** The dataset covers injury collisions reported to the police and contains no measure of how far people drove under each condition. The percentages describe severity among reported collisions. They cannot establish how likely a collision is per mile driven or whether wet roads caused a change in severity.

## Visualizations

**Great Britain. Share of reported collisions involving a death or serious injury by road surface.**

![The severe-collision share was 25.36% on wet or damp roads and 24.29% on dry roads.](visuals/fig01_surface_ksi.png)

**England and Wales. Unadjusted severe-collision shares for dry and wet or damp roads, by population-density quarter.**

![The wet or damp share was below the dry share in the lowest-density quarter and above it in the third quarter.](visuals/fig02_surface_by_density.png)

See the [adjusted differences](visuals/fig03_adjusted_risk.png), [interaction estimates](visuals/fig04_interaction_forest.png), and [full results summary](analysis/outputs/results_summary.md).

## Data sources and usage permissions

- **Department for Transport (DfT)** provides STATS19 road collision records and the codebook. The project uses the final annual records for 2021–2025. [Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)
- **Office for National Statistics (ONS)** provides mid-2024 small-area population density for England and Wales and a 2011-to-2021 small-area best-fit lookup. [Population density workbook](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/lowersuperoutputareapopulationdensity) · [ONS lookup service](https://services1.arcgis.com/ESMARspQHYMw9BZ9/arcgis/rest/services/LSOA11_LSOA21_LAD22_EW_LU_v2/FeatureServer/0)

The project uses these government data under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/), which permits reuse with attribution, subject to its terms. Contains public sector information from DfT and ONS licensed under that licence. The [source snapshot manifest](docs/source-snapshot.json) records the files and checksums used for the coursework. The download scripts obtain records directly from the publishers and keep them local.

## Methods and tools

The Python pipeline cleans road-surface codes, identifies collisions involving a death or serious injury, and joins England and Wales records to ONS population density after harmonizing small-area boundaries. It compares proportions with confidence intervals, then fits logistic models with a road-surface-by-density interaction. The main model adjusts for year, reporting method, urban or rural status, speed limit, and lighting. The analysis uses pandas, NumPy, SciPy, statsmodels, and Matplotlib.

## Run the analysis

Clone this repository, open a terminal in its root, and use Python 3.14. From an activated virtual environment, run:

```sh
python -m pip install -r requirements.txt
python tools/fetch_data.py --only dft_collisions_last_5_years.csv ons_lsoa_density_mid2024.xlsx
python tools/fetch_lookup.py
python tools/build_dataset.py
python -m analysis.run_analysis
```

The scripts store downloaded inputs in `data/raw/`, prepare them in `data/processed/`, and write output to `analysis/outputs/`. The DfT five-year download rolls forward. If it has advanced past this study period, use the 2021–2025 annual collision files from DfT and combine them into `data/raw/dft_collisions_last_5_years.csv` with one header row before building the dataset. Publishers can revise historical records, so recreated figures may differ slightly from the archived results.

Analysis and original charts by CISC7204 Team 05. Portfolio presentation by Zihan Liu.
