# Data cleaning and validation

## 1. Overview

`notebooks/03_data_cleaning.ipynb` transforms five raw City of Toronto datasets into eight cleaned datasets. Raw files are read from `data/raw/` and are not modified. Cleaned outputs are written to `data/cleaned/` when `WRITE_OUTPUTS = True`. Set this flag to `False` to inspect the audit without replacing existing outputs.

The counts below reflect the executed cleaning notebook supplied for the repository validation. Source versions are tracked in [data_inventory.csv](data_inventory.csv).

| Raw dataset | Records |
|---|---:|
| Cycling network | 1,581 |
| Traffic collisions | 825,265 |
| KSI collisions (person records) | 20,946 |
| Turning movement counts (TMC) | 6,459 |
| Neighbourhoods | 158 |

## 2. Cycling network

All 1,581 source segments are retained. Original attributes are preserved and derived fields are added.

### Text and historical attributes

- Strip surrounding whitespace from `INFRA_LOWORDER` and `INFRA_HIGHORDER`; store results in corresponding `_CLEAN` fields. Empty strings, `<Null>` and `&lt;Null&gt;` become missing values.
- Convert `INSTALLED` and `UPGRADED` to nullable integers (`INSTALLED_CLEAN`, `UPGRADED_CLEAN`). Unparseable values become missing. Four upgrade values of `1` are treated as unspecified years, not calendar years.
- Normalize `CONVERTED` to a nullable string and replace the same blank/null markers. Parse numeric values to derive `CONVERTED_FLAG` (greater than zero) and `CONVERTED_YEAR` (greater than one, nullable integer).
- The executed notebook reports 51 true conversion flags, one false flag and 1,529 missing flags; 46 records have conversion years. Missing flags must not be interpreted as evidence of no conversion. The notebook's introductory comment describing unknown flags as false is inconsistent with this execution output. No additional calendar-year range validation is implemented.

### Project-defined infrastructure classification

`COMFORT_TIER` is mapped from `INFRA_LOWORDER_CLEAN`. The ordinal tiers distinguish infrastructure designs by an assumed progression from route guidance to greater physical separation. They are not an official or empirically validated comfort or safety score.

| Tier | Source labels | Segments |
|---|---|---:|
| 1 | Signed Route (No Pavement Markings); Sharrows - Wayfinding | 291 |
| 2 | Sharrows; Sharrows - Arterial; Sharrows - Arterial - Connector | 250 |
| 3 | Bike Lane; Bike Lane - Contraflow | 142 |
| 4 | Bike Lane - Buffered | 15 |
| 5 | Cycle Track; Cycle Track - Contraflow; Bi-Directional Cycle Track | 114 |

Other designs are retained without assigning an ordinal tier. `INFRA_CATEGORY` contains the five tier labels and these additional categories:

| Category | Source labels | Segments |
|---|---|---:|
| Multi-Use Trail | Multi-Use Trail; Multi-Use Trail - Boulevard | 375 |
| Trail Connector | Multi-Use Trail - Entrance; Multi-Use Trail - Existing Connector; Multi-Use Trail - Connector | 202 |
| Park Road | Park Road | 35 |
| Unclassified | Missing or unmapped labels | 157 |

Keeping these designs separate avoids forcing off-road paths and connectors into an on-road comfort hierarchy. Unclassified does not mean infrastructure is absent. Segment counts are not infrastructure lengths. The later analytical availability classification is distinct from this tier mapping.

## 3. Traffic collisions

### Selection and time processing

Retain records where `BICYCLE == "YES"`, yielding 13,173 cyclist-involved collisions. This flag indicates cyclist involvement, not necessarily cyclist injury.

Convert `OCC_DATE` to numeric epoch milliseconds, parse as UTC and convert to `America/Toronto` before deriving `OCC_YEAR_CLEAN` and `OCC_MONTH_CLEAN`. Invalid dates are coerced to missing. Original day-of-week and hour fields are retained rather than recalculated.

Three analytical subsets prevent incomplete years or unusable coordinates from unnecessarily restricting other analyses:

| Subset | Selection | Records |
|---|---|---:|
| All years | All cyclist-involved records | 13,173 |
| Complete years | Local occurrence year 2014–2025 inclusive | 12,714 |
| Spatial | Complete years and valid coordinates | 11,895 |

The all-years subset includes 459 records from incomplete 2026. Complete-year analysis excludes these to avoid comparing partial-year totals with full-year totals.

### Coordinate quality and geometry

Parse `LONG_WGS84` and `LAT_WGS84` as numeric. `HAS_VALID_COORDINATES` is true only if both coordinates are present, nonzero and within global longitude/latitude ranges (−180 to 180 and −90 to 90). Both coordinates are set to missing when the pair fails the check. Nonspatial records are retained in the relevant tabular outputs.

- All years: 12,330 valid coordinate pairs and 843 invalid pairs.
- Complete years: 11,895 valid pairs and 819 invalid pairs.
- The corrected validity check changed zero flags relative to the legacy nonzero-only check in this execution.

Construct point geometry from longitude and latitude in EPSG:4326, then project to EPSG:2952 for metre-based spatial analysis. The checks do not establish that every point lies inside Toronto or that the recorded position is accurate.

### Attribute selection and join keys

The tabular outputs retain 21 fields: `_id`, `OCC_DATETIME`, `OCC_YEAR_CLEAN`, `OCC_MONTH_CLEAN`, `OCC_DOW`, `OCC_HOUR`, `DIVISION`, `FATALITIES`, `INJURY_COLLISIONS`, `FTR_COLLISIONS`, `PD_COLLISIONS`, `HOOD_158`, `NEIGHBOURHOOD_158`, `LONG_WGS84`, `LAT_WGS84`, `AUTOMOBILE`, `MOTORCYCLE`, `PASSENGER`, `BICYCLE`, `PEDESTRIAN`, `HAS_VALID_COORDINATES`. The spatial output adds geometry.

Convert `HOOD_158` to a nullable string, strip whitespace and zero-pad to a minimum width of three characters for neighbourhood joins. No missing neighbourhood codes were reported in these subsets.

## 4. Killed or seriously injured (KSI) collision source

Select `road_user == "cyclist"` and derive `year` from parsed `accdate`. Invalid dates become missing. Two datasets are produced to distinguish people from events.

- **Person level (953 records):** retain all selected cyclist records and their source geometry, projected to EPSG:2952. This preserves individual injury information.
- **Collision level (938 records):** retain one record per `collision_id` to avoid counting an event multiple times when several cyclists are recorded.

Before deduplication, assert that collision IDs are present and check whether any selected event attributes have more than one distinct nonmissing value within a collision. The checked attributes are `accdate`, `stname1`, `stname2`, `stname3`, `longitude`, `latitude`, `acclass`, `accloc`, `traffictl`, `impactype`, `visible`, `light`, `rdsfcond`, `road_class`, `failtorem`, `cyclistype`, `wardname`, `division`, and `neighbourhood`. The notebook stops if conflicts are detected. Otherwise, the first source row per collision is retained for these fields and the collision ID. This is not a missing-value reconciliation procedure: a missing first-row attribute may remain missing even when another row has a value.

Parse `accdate` in both outputs. The collision-level CSV contains coordinates but no geometry or person-level injury field. The 15-row difference between the outputs reflects multiple cyclist records associated with some events, not 15 necessarily distinct multi-cyclist events.

**Interpretation:** cyclist involvement in a collision from the KSI source does not establish that the cyclist personally sustained a major or fatal injury. Injury-specific filtering belongs to the subsequent analysis and must use person-level injury information. No complete-year restriction is applied to these KSI outputs at the cleaning stage.

## 5. Turning movement counts

Retain all 6,459 source records. Parse `latest_count_date` with invalid dates coerced to missing, then derive `COUNT_YEAR`.

Normalize observation duration into nullable integer `COUNT_HOURS`:

| Source `count_duration` | Hours |
|---|---:|
| `14` | 14 |
| `8R` | 8 |
| `8S` | 8 |
| Other or missing | Missing |

No unmapped duration codes were reported in this execution. Mapping the two eight-hour codes to the same duration does not establish that their observation windows or traffic conditions are equivalent. No hourly demand metric, high-demand threshold, date-window filter, location consolidation or spatial join is applied in this notebook. These belong to downstream analysis. No missing count totals are imputed.

During end-to-end reproduction, two TMC count IDs present in earlier analytical outputs were absent from the current raw file. The current cleaned file retained the replacement observations already present in that raw file. The original source snapshot is unavailable, so the exact reason for the source difference cannot be established. See [data_sources.md](data_sources.md) for source-version context.

## 6. Neighbourhoods

Retain all 158 source polygons and attributes. Convert `AREA_SHORT_CODE` to a nullable string, strip whitespace and zero-pad to a minimum width of three characters. This aligns the formatting with collision neighbourhood identifiers. No polygon simplification, boundary repair or spatial reassignment is performed in this notebook.

## 7. Spatial reference and validation

EPSG:2952 is the common projected coordinate reference system for the four cleaned spatial outputs. Traffic collision points and KSI person geometries are explicitly reprojected. Cycling network and neighbourhood geometries retain their source CRS, which is checked against EPSG:2952. This supports subsequent distance and length calculations in metres.

The audit compares row counts with unique nonmissing identifier counts. Equality is enforced by assertion. The notebook also asserts the expected CRS for each spatial output and reports missing, empty and invalid geometries. Geometry counts are diagnostic rather than enforced by assertions.

| Cleaned output (under `data/cleaned/`) | Rows | Unique ID field | Unique IDs |
|---|---:|---|---:|
| `cycling_network_cleaned.gpkg` | 1,581 | `SEGMENT_ID` | 1,581 |
| `traffic_cyclist_all_cleaned.csv` | 13,173 | `_id` | 13,173 |
| `traffic_cyclist_complete_cleaned.csv` | 12,714 | `_id` | 12,714 |
| `traffic_cyclist_spatial_cleaned.gpkg` | 11,895 | `_id` | 11,895 |
| `ksi_cyclists_person_cleaned.gpkg` | 953 | `_id` | 953 |
| `ksi_cyclists_collision_cleaned.csv` | 938 | `collision_id` | 938 |
| `tmc_summary_cleaned.csv` | 6,459 | `latest_count_id` | 6,459 |
| `neighbourhoods_cleaned.gpkg` | 158 | `AREA_SHORT_CODE` | 158 |

All eight identifier checks passed. All four spatial datasets reported zero missing, empty and invalid geometries and EPSG:2952. These checks establish structural integrity, not completeness, positional accuracy or absence of reporting bias.

## 8. Export and reproducibility

GeoPackages preserve geometry and CRS; CSV files provide tabular inputs for downstream notebooks. CSV exports omit the pandas index. The notebook does not explicitly sort all outputs by identifier before export, so row ordering should not be treated as evidence of analytical differences. Compare records using their identifiers and relevant attributes.

Run Notebook 01 for acquisition and source fingerprints, Notebook 02 for exploration and Notebook 03 for cleaning. Review the audit with `WRITE_OUTPUTS = False` before enabling exports. Preserve the raw snapshot and its checksums for exact input-level reproduction. Analytical thresholds, spatial buffers and prioritization rules are documented separately in [methodology.md](methodology.md).
