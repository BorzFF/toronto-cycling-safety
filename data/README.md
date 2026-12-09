# Data

This directory contains the data pipeline for the Toronto Cycling Safety project. The source datasets are obtained from the City of Toronto Open Data portal. Large source files and intermediate datasets are excluded from Git version control to keep the repository manageable.

## Directory structure

| Directory | Purpose | Version control policy |
| --- | --- | --- |
| `raw/` | Original downloaded datasets | Excluded |
| `cleaned/` | Validated and standardized datasets | Excluded |
| `processed/` | Analytical results and derived metrics | Excluded |
| `tableau/` | Dashboard-ready CSV and GeoJSON exports | Intended for inclusion, subject to file size and redistribution checks |

## Source datasets

| Local filename | Dataset |
| --- | --- |
| `cycling_network.gpkg` | Cycling Network |
| `traffic_collisions.gpkg` | Traffic Collisions |
| `ksi_collisions.gpkg` | Killed or Seriously Injured collision records |
| `tmc_summary.csv` | Turning Movement Counts |
| `neighbourhoods.gpkg` | Toronto Neighbourhoods |

See [Data sources](../docs/data_sources.md) for resource identifiers and acquisition details, and [Data inventory](../docs/data_inventory.csv) for reference file sizes and SHA-256 checksums.

## Reproduce the data pipeline

From the repository root, install the dependencies listed in `requirements.txt` and open the notebooks in a Jupyter environment. Run the notebooks in numerical order:

| Notebook | Purpose |
| --- | --- |
| `01_project_setup.ipynb` | Create directories, acquire source files and validate downloads |
| `02_data_exploration.ipynb` | Inspect source data and investigate quality issues |
| `03_data_cleaning.ipynb` | Clean and standardize the five source datasets |
| `04_exploratory_analysis.ipynb` | Explore collision patterns, infrastructure and cycling demand |
| `05_cycling_safety_analysis.ipynb` | Generate demand, infrastructure gap, priority and sensitivity metrics |
| `06_tableau_preparation.ipynb` | Prepare dashboard-ready exports |

Check the configuration cells before execution:

- Keep `OVERWRITE = False` in Notebook 01 to reuse existing valid source files. Enable overwriting only when intentionally refreshing the source snapshot.
- Set `WRITE_OUTPUTS = True` in Notebook 03 when regenerating cleaned files.
- Set `VALIDATION_RUN = False` in Notebooks 05 and 06 when generating the standard production outputs. Use `True` in both notebooks for an isolated validation run under `outputs/validation/`.
- Run all cells in each notebook before moving to the next notebook. Do not mix validation and production outputs.

These settings refer to the revised notebook workflow. Confirm the configuration in the checked-out version before running it.

## Dashboard outputs

The canonical dashboard data directory is `data/tableau/`. It contains annual collision trends, cycling infrastructure, collision geometries, demand and infrastructure distributions, priority locations, neighbourhood summaries and spatial sensitivity results. CSV files contain tabular metrics; GeoJSON files contain spatial features for mapping.

If Tableau cannot locate a data source after cloning the repository, reconnect it to the corresponding file in `data/tableau/` rather than an archived or experimental export directory.

## Reproducibility and source updates

The City publishes live resources rather than guaranteed immutable snapshots. A new download may contain revised records even when the resource identifiers are unchanged. Compare downloaded file hashes against the reference inventory before expecting exact reproduction of the published results.

During project validation, two traffic-count observations differed between the original dashboard inputs and the regenerated inputs. Both replacement observations remained outside the priority groups. The priority and spatial sensitivity exports were unchanged. The original raw snapshot was unavailable for direct comparison, so the precise cause of the differences could not be established.

When updating the project, retain the reference inventory separately, record acquisition dates and new checksums, regenerate dependent outputs and review changes before replacing the published dashboard.

## Data interpretation and reuse

The outputs are intended for descriptive spatial analysis and screening of potential infrastructure improvement locations, not causal inference or exposure-adjusted risk estimation.

Source data remain subject to the applicable City of Toronto Open Data licence and dataset-specific terms. Consult the original dataset pages before redistributing data. Repository code licensing does not automatically change the terms governing third-party data.

## Related documentation

- [Data cleaning](../docs/data_cleaning.md)
- [Methodology](../docs/methodology.md)
- [Data dictionary](../docs/data_dictionary.md)
- [Limitations](../docs/limitations.md)
