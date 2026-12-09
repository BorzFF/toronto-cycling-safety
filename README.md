# Toronto Cycling Safety

**A spatial analysis of cyclist collisions, cycling demand and infrastructure gaps in Toronto.**

This project integrates five City of Toronto Open Data datasets to identify busy cycling locations where mapped infrastructure provision and recorded collision history suggest a need for further safety review. It combines historical collision analysis, geospatial data processing, rule-based prioritization and an interactive Tableau dashboard.

[Explore the interactive Tableau dashboard](https://public.tableau.com/views/TorontoCyclingSafety/TorontoCyclingSafetyStory)

[Download the Tableau workbook](tableau/Toronto_Cycling_Safety.twbx)

## Key findings

| Indicator | Result |
| --- | ---: |
| Reported cyclist collisions, 2014–2025 | 12,714 |
| Traffic-count locations analyzed, 2024–2025 | 1,747 |
| High-demand locations | 437 |
| High-demand locations with infrastructure gaps | 168 (38.4%) |
| Critical and high-priority locations | 29 |
| Priority locations consistent across all three spatial scenarios | 21 |

Of the 29 priority locations, six qualify for critical review based on serious cyclist collision history, and 23 qualify as high priority based on repeated reported cyclist collisions. The 21 robust priorities remain eligible at buffer distances of 25, 50 and 100 metres.

These findings identify candidates for further investigation, not proven dangerous locations or estimates of future collision risk.

## Research questions

- How have reported cyclist collisions and serious cyclist injuries changed over time?
- How are reported collisions distributed relative to mapped cycling infrastructure and neighbourhoods?
- Which high-demand cycling locations lack mapped dedicated or separated infrastructure under the project's screening definition?
- Which priority locations remain consistent when the spatial matching distance changes?

## Data sources

All five source datasets are from the [City of Toronto Open Data portal](https://open.toronto.ca/).

| Dataset | Analytical role |
| --- | --- |
| Traffic Collisions | Historical trends and recent reported cyclist collision counts |
| Killed or Seriously Injured (KSI) records | Serious cyclist injury and fatality analysis |
| Turning Movement Counts | Observed bicycle and motor vehicle volumes |
| Cycling Network | Infrastructure classification and spatial coverage |
| Neighbourhoods | Geographic aggregation and comparison |

See [data sources](docs/data_sources.md) and the [source inventory](docs/data_inventory.csv) for resource identifiers and file fingerprints.

## Methodology

1. **Acquire and validate:** Download source files, record checksums and inspect schemas and data quality.
2. **Clean and standardize:** Filter cyclist records, validate coordinates and geometries, distinguish person-level and event-level collision records, and standardize infrastructure categories.
3. **Explore:** Examine annual trends, collision mechanisms, infrastructure distribution and geographic patterns. Historical trends use complete years 2014–2025.
4. **Estimate observed demand:** Retain 14-hour traffic counts from 2024–2025 and calculate average bicycles per hour. Define high demand using the sample's 75th percentile (approximately 30.96 bicycles/hour).
5. **Identify gaps:** Match count locations to mapped infrastructure within 50 metres using a projected coordinate system (EPSG:2952). Classify locations with no mapped infrastructure or shared infrastructure only as gaps.
6. **Prioritize:** Combine high demand, infrastructure gaps and unique recent collision counts using transparent decision rules.
7. **Test spatial sensitivity:** Repeat the screening at 25, 50 and 100 metres and identify locations that qualify in all three scenarios.
8. **Visualize:** Export analytical tables and spatial features for Tableau.

### Priority classification

All four review categories require both high observed cycling demand and an infrastructure gap.

| Category | Additional criterion | Locations |
| --- | --- | ---: |
| Critical review | At least one serious cyclist collision | 6 |
| High priority | No serious cyclist collision; at least three reported cyclist collisions | 23 |
| Moderate priority | No serious cyclist collision; one or two reported cyclist collisions | 59 |
| Proactive review | No recorded collision in either measure | 80 |
| Other locations | Does not meet both eligibility conditions | 1,579 |

### Spatial sensitivity

| Buffer radius | High-demand gaps | Share of high-demand locations |
| ---: | ---: | ---: |
| 25 m | 171 | 39.1% |
| 50 m | 168 | 38.4% |
| 100 m | 140 | 32.0% |

The baseline and sensitivity gap implementations differ slightly but produced no classification disagreements at 50 metres in the validated run. The complete definitions, formulas and rationale are documented in [methodology.md](docs/methodology.md).

## Technical implementation

- **Python, pandas and NumPy:** data cleaning, transformation, aggregation and rule-based classification.
- **GeoPandas, Shapely, PyProj and Pyogrio:** spatial joins, buffers, geometry processing, coordinate transformations and geospatial file I/O.
- **Matplotlib:** exploratory visualization.
- **Jupyter:** reproducible notebook workflow.
- **Tableau Public:** interactive maps, trends, comparisons and priority screening results.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_project_setup.ipynb
│   ├── 02_data_exploration.ipynb
│   ├── 03_data_cleaning.ipynb
│   ├── 04_exploratory_analysis.ipynb
│   ├── 05_cycling_safety_analysis.ipynb
│   └── 06_tableau_preparation.ipynb
├── docs/
│   ├── data_inventory.csv
│   ├── data_sources.md
│   ├── data_cleaning.md
│   ├── methodology.md
│   ├── data_dictionary.md
│   └── limitations.md
└── data/
    └── README.md
```

The pipeline generates `data/raw/`, `data/cleaned/`, `data/processed/` and `data/tableau/`. Large source files and intermediate datasets are excluded from version control. See [data directory documentation](data/README.md) for output details.

## Reproduce the analysis

The reference environment uses Python **3.14.10**. Package versions are recorded in `requirements.txt`.

From the repository root, create and activate a virtual environment (macOS/Linux):

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open the notebooks in a Jupyter-compatible editor using the virtual environment as the Python kernel. If needed, install JupyterLab separately with `python -m pip install jupyterlab`.

Run notebooks 01 through 06 in numerical order. Notebook 01 downloads the source datasets automatically. Before execution, check the following configuration settings:

| Notebook | Setting | Purpose |
| --- | --- | --- |
| 01 | `OVERWRITE = False` | Reuse existing valid source files |
| 03 | `WRITE_OUTPUTS = True` | Generate cleaned datasets |
| 05 and 06 | `VALIDATION_RUN = False` | Generate standard analytical and Tableau outputs |

For an isolated validation run, set `VALIDATION_RUN = True` in both notebooks 05 and 06. See [data/README.md](data/README.md) for details.

The dependency versions reflect the working analysis environment; installation in a fresh environment has not yet been independently tested. Source resources are live and may change. During reproducibility validation, two traffic-count observations differed from the original dashboard inputs, but both remained outside the priority groups and the priority and spatial sensitivity exports were unchanged.

## Limitations

The study is descriptive and does not establish causal effects of cycling infrastructure or estimate exposure-adjusted collision risk. Short-duration traffic counts are not comprehensive measures of cycling exposure. Reported collisions may omit unreported events, and the mapped infrastructure snapshot may not reflect conditions at the time of each historical collision.

Spatial proximity does not establish facility use or road-level connectivity. Priority thresholds are project-defined screening rules rather than official engineering standards. Robustness refers only to the three tested buffer distances.

See [limitations.md](docs/limitations.md) for the full discussion.

## Documentation

| Document | Contents |
| --- | --- |
| [Data sources](docs/data_sources.md) | Acquisition, resource identifiers and source details |
| [Data cleaning](docs/data_cleaning.md) | Transformations, filters and validation |
| [Methodology](docs/methodology.md) | Analytical rules, formulas and rationale |
| [Data dictionary](docs/data_dictionary.md) | Variables, units and derived metrics |
| [Limitations](docs/limitations.md) | Interpretation, bias and reproducibility constraints |
| [Data directory](data/README.md) | Pipeline execution and output organization |

## Data attribution

Source datasets are provided by the City of Toronto through its Open Data portal and remain subject to applicable source licences and dataset-specific terms. Consult the original dataset pages before redistribution.

## Dashboard Preview

![Toronto Cycling Safety Overview](assets/screenshots/map_overview.webp)

## Infrastructure Availability

![Infrastructure Availability by Cycling Demand](assets/screenshots/infrastructure_gaps.webp)

## Priority Intersections

![Robust Safety Priority Intersections](assets/screenshots/safety_priorities.webp)

## License

The original code, notebooks and documentation are
licensed under the [MIT License](LICENSE).

Third-party datasets remain subject to their
respective source licenses. The MIT License does
not override these conditions.

Contains information licensed under the
[Open Government Licence – Toronto](https://open.toronto.ca/open-data-licence/).

This independent project is not endorsed by the City of Toronto.