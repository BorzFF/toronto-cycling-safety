# Data dictionary

This reference describes the fields used in the Toronto Cycling Safety analysis and all twelve Tableau exports. It is based on the executed cleaning and safety-analysis notebooks and the revised Tableau preparation notebook. Types below are logical types, not guaranteed storage dtypes: CSV readers may infer identifiers, nullable integers and booleans differently. Source attributes not used by the analysis are outside the scope of this dictionary.

## 1. Conventions

- Identifiers are keys, not quantities; preserve leading zeros in neighbourhood codes.
- Counts are non-negative integers; rates and percentages are numeric. Percentages are on a 0–100 scale.
- Missing values mean unavailable or not applicable, not zero, unless a documented aggregation explicitly fills missing counts with zero.
- Spatial analysis uses EPSG:2952 (metres); Tableau GeoJSON exports use EPSG:4326 (longitude/latitude in degrees).
- Historical analysis uses 2014–2025; recent location screening uses 2024–2025 and 14-hour traffic counts.

## 2. Cycling network

Source: `cycling_network.gpkg`; cleaned: `cycling_network_cleaned.gpkg`; dashboard: `cycling_network.geojson` (1,581 segments).

| Field | Logical type | Definition / units |
|---|---|---|
| SEGMENT_ID | Identifier | Cycling network segment key |
| STREET_NAME | Text | Street associated with segment |
| FROM_STREET | Text | Segment start street |
| TO_STREET | Text | Segment end street |
| INFRA_LOWORDER | Text | Original detailed infrastructure type |
| INFRA_HIGHORDER | Text | Original broader infrastructure type |
| INFRA_LOWORDER_CLEAN | Nullable text | Trimmed detailed type; blank and null placeholders removed |
| INFRA_HIGHORDER_CLEAN | Nullable text | Trimmed broader type; blank and null placeholders removed |
| INSTALLED | Source value | Installation year as supplied |
| UPGRADED | Source value | Upgrade year as supplied |
| CONVERTED | Source value | Conversion information as supplied |
| INSTALLED_CLEAN | Nullable integer | Numeric installation year |
| UPGRADED_CLEAN | Nullable integer | Numeric upgrade year; sentinel 1 replaced with missing |
| CONVERTED_CLEAN | Nullable text | Cleaned conversion source value |
| CONVERTED_FLAG | Nullable boolean | Numeric conversion value greater than zero; unknown may remain missing |
| CONVERTED_YEAR | Nullable integer | Numeric conversion value greater than 1, interpreted as year |
| COMFORT_TIER | Nullable integer | Project-defined tier 1–5; missing for types outside tier mapping |
| INFRA_CATEGORY | Category | Tier 1–5, Multi-Use Trail, Trail Connector, Park Road, Unclassified |
| LENGTH_KM | Decimal | Segment geometry length in metres divided by 1,000, calculated before geographic reprojection |
| geometry | Line geometry | Mapped segment |

### Comfort tier values

| Tier | Detailed types |
|---|---|
| 1 | Signed Route (No Pavement Markings); Sharrows - Wayfinding |
| 2 | Sharrows; Sharrows - Arterial; Sharrows - Arterial - Connector |
| 3 | Bike Lane; Bike Lane - Contraflow |
| 4 | Bike Lane - Buffered |
| 5 | Cycle Track; Cycle Track - Contraflow; Bi-Directional Cycle Track |

Multi-Use Trail and Multi-Use Trail - Boulevard map to Multi-Use Trail; trail entrances and connectors map to Trail Connector. Park Road remains separate. Other or missing detailed types map to Unclassified. These tiers are project-defined, not official safety ratings.

## 3. Traffic collisions

Cleaned files: `traffic_cyclist_all_cleaned.csv`, `traffic_cyclist_complete_cleaned.csv`, `traffic_cyclist_spatial_cleaned.gpkg`. Each row represents a reported cyclist-involved collision (`BICYCLE = YES`).

| Field | Logical type | Definition |
|---|---|---|
| _id | Identifier | Collision record key |
| OCC_DATE | Source timestamp | Unix milliseconds; converted to local time |
| OCC_DATETIME | Datetime | Occurrence timestamp in America/Toronto |
| OCC_YEAR_CLEAN | Integer | Local occurrence year |
| OCC_MONTH_CLEAN | Integer | Local occurrence month, 1–12 |
| OCC_DOW | Source category | Occurrence day of week |
| OCC_HOUR | Integer | Occurrence hour |
| DIVISION | Source category | Police division |
| FATALITIES | Source numeric | Fatalities field supplied by source |
| INJURY_COLLISIONS | Source numeric | Injury collision field supplied by source |
| FTR_COLLISIONS | Source numeric | Fail-to-remain collision field supplied by source |
| PD_COLLISIONS | Source numeric | Property-damage collision field supplied by source |
| HOOD_158 | Text identifier | Neighbourhood code padded to three characters |
| NEIGHBOURHOOD_158 | Text | Neighbourhood name |
| LONG_WGS84 | Nullable decimal | Longitude, degrees |
| LAT_WGS84 | Nullable decimal | Latitude, degrees |
| AUTOMOBILE | Source category | Automobile involvement |
| MOTORCYCLE | Source category | Motorcycle involvement |
| PASSENGER | Source category | Passenger involvement |
| BICYCLE | Source category | Bicycle involvement; YES in retained records |
| PEDESTRIAN | Source category | Pedestrian involvement |
| HAS_VALID_COORDINATES | Boolean | Both coordinates numeric, nonmissing, nonzero and within global geographic bounds |
| geometry | Point | Spatial subset only; constructed from longitude and latitude |

The complete-year CSV retains records without valid coordinates; the spatial file excludes them. Source collision fields are not interpreted as cyclist-specific injury counts.

## 4. Killed or seriously injured (KSI) records

Cleaned files: `ksi_cyclists_person_cleaned.gpkg` (953 cyclist records) and `ksi_cyclists_collision_cleaned.csv` (938 unique cyclist-involved events). The latter is not automatically a dataset of serious cyclist injuries: the analysis filters person-level `injury` to Major or Fatal before deduplicating events.

| Field | Logical type | Definition |
|---|---|---|
| collision_id | Identifier | Collision event key; may repeat in person-level data |
| road_user | Category | Road user type; cyclist retained |
| injury | Category | Person injury severity; Major and Fatal define serious/fatal cyclist subset |
| accdate | Datetime | Collision date |
| year | Integer | Year derived from accdate in person-level data |
| stname1, stname2, stname3 | Text | Source street names |
| longitude, latitude | Decimal | Geographic coordinates in degrees |
| acclass | Category | Collision classification |
| accloc | Category | Collision location type |
| traffictl | Category | Traffic control |
| impactype | Category | Impact type |
| visible | Category | Visibility condition |
| light | Category | Lighting condition |
| rdsfcond | Category | Road surface condition |
| road_class | Category | Road classification |
| failtorem | Source category | Fail-to-remain attribute |
| cyclistype | Category | Cyclist collision mechanism |
| wardname | Text | Ward name |
| division | Source category | Police division |
| neighbourhood | Text | Source neighbourhood attribute |
| geometry | Point | Person-level spatial geometry |

## 5. Turning movement counts

Cleaned file: `tmc_summary_cleaned.csv`. The final screening sample contains 1,747 count records. Uniqueness is checked on `latest_count_id`, not on street name.

| Field | Logical type | Definition / units |
|---|---|---|
| latest_count_id | Identifier | Latest count record key |
| centreline_id | Identifier | Associated road centreline key |
| centreline_type | Source code | Centreline type; code meanings not inferred here |
| location_name | Text | Count location label |
| latest_count_date | Datetime | Date of latest count |
| longitude, latitude | Decimal | Count coordinates, degrees |
| total_bike | Integer | Bicycles counted during observation |
| total_vehicle | Integer | Vehicles counted during observation |
| total_heavy_pct | Decimal | Source heavy-vehicle percentage |
| count_duration | Category | Source duration code: 14, 8R, 8S |
| COUNT_YEAR | Integer | Year of latest count |
| COUNT_HOURS | Nullable integer | 14 → 14 hours; 8R and 8S → 8 hours; unmapped values missing |

## 6. Location-level analytical dataset

`cycling_safety_locations.gpkg` and Tableau `cycling_safety_locations.csv` / `.geojson`. The Tableau exports contain the count ID, name, date, coordinates, AREA_NAME, total_bike, total_vehicle and the following derived fields (excluding intermediate flags explicitly marked below). GeoJSON additionally contains point geometry.

| Field | Logical type | Definition / calculation |
|---|---|---|
| AREA_NAME | Text | Neighbourhood assigned by spatial matching |
| BIKES_PER_HOUR | Decimal | total_bike / COUNT_HOURS |
| VEHICLES_PER_HOUR | Decimal | total_vehicle / COUNT_HOURS |
| DEMAND_PERCENTILE | Decimal | Percentage rank of BIKES_PER_HOUR, using average ranks for ties |
| DEMAND_GROUP | Category | Quartile labels: Low, Moderate, High, Very high |
| HIGH_DEMAND | Boolean | BIKES_PER_HOUR ≥ sample 75th percentile (approximately 30.96) |
| NEARBY_SEGMENTS | Integer | Unique mapped segment IDs intersecting 50 m buffer |
| INFRA_AVAILABILITY | Category | Baseline infrastructure availability, see below |
| INFRA_GAP | Boolean | No mapped infrastructure or Shared infrastructure only |
| COLLISIONS_50M | Integer | Unique reported cyclist collision IDs in 50 m buffer, 2024–2025 |
| KSI_50M | Integer | Unique events with Major/Fatal cyclist injury in 50 m buffer, 2024–2025 |
| PRIORITY_GROUP | Category | Ordered screening classification, see below |
| GAP_SCENARIOS | Nullable integer | Number of 25/50/100 m scenarios meeting sensitivity gap rule; calculated only for high-demand locations |
| GAP_STABILITY | Nullable decimal | GAP_SCENARIOS / 3 × 100; missing for non-high-demand locations |
| PRIORITY_SCENARIOS | Integer | Number of scenarios satisfying high-priority screening, 0–3 |
| PRIORITY_STABILITY | Decimal | PRIORITY_SCENARIOS / 3 × 100 |
| ROBUST_PRIORITY | Boolean | PRIORITY_SCENARIOS = 3 |
| HAS_SEPARATED | Boolean | Intermediate flag: separated class present in either cleaned infrastructure type |
| HAS_BIKE_LANE | Boolean | Intermediate flag: dedicated bike lane present |
| HAS_SHARED | Boolean | Intermediate flag: shared infrastructure present |
| HIGH_DEMAND_GAP | Boolean | Intermediate flag: HIGH_DEMAND and INFRA_GAP |

Availability precedence: No mapped infrastructure (zero segments), Separated infrastructure nearby, Dedicated bike lane nearby, Shared infrastructure only, Other / unclassified. Separated includes cycle tracks and multi-use trails excluding entrances/connectors; dedicated includes bike lanes; shared includes sharrows, signed routes and park roads. Both source classification levels are evaluated.

| PRIORITY_GROUP | Rule (first matching rule wins) |
|---|---|
| Critical review | High demand and gap; KSI_50M > 0 |
| High priority | High demand and gap; COLLISIONS_50M ≥ 3; no KSI event |
| Moderate priority | High demand and gap; 1–2 collisions; no KSI event |
| Proactive review | High demand and gap; no collisions or KSI events |
| Other locations | Not eligible under baseline demand and gap rules |

## 7. Spatial sensitivity

`spatial_sensitivity_analysis.csv`: one row per count ID and buffer radius (5,241 rows).

| Field | Logical type | Definition |
|---|---|---|
| latest_count_id | Identifier | Count record key |
| BUFFER_M | Integer | Radius in metres: 25, 50, 100 |
| HIGH_DEMAND | Boolean | Fixed sample-based demand flag |
| HAS_DEDICATED | Boolean | Separated or dedicated class present in either source type |
| HAS_UNKNOWN | Boolean | Mapped segment present with unknown or unclassified higher-order class |
| INFRA_GAP | Boolean | Neither HAS_DEDICATED nor HAS_UNKNOWN |
| COLLISIONS | Integer | Unique recent cyclist collision records intersecting buffer |
| KSI_EVENTS | Integer | Unique recent Major/Fatal cyclist collision events intersecting buffer |
| ELIGIBLE | Boolean | HIGH_DEMAND and INFRA_GAP |
| HIGH_PRIORITY | Boolean | ELIGIBLE and (KSI_EVENTS > 0 or COLLISIONS ≥ 3) |

The sensitivity gap rule differs from baseline availability precedence. The 50 m comparison found zero gap flag disagreements in the analyzed sample. Stability is scenario agreement, not a probability or confidence interval.

## 8. Geographic and dashboard summary fields

### Neighbourhoods and corridors

`neighbourhood_priority_summary.csv`, `neighbourhood_priorities.csv`, `neighbourhood_priorities.geojson`, `corridor_priority_summary.csv`, `corridor_priorities.csv`.

| Field | Logical type | Definition |
|---|---|---|
| AREA_SHORT_CODE | Identifier | Neighbourhood code from boundary data |
| AREA_NAME | Text | Neighbourhood name |
| CORRIDOR | Text | Selected street-name substring used to group count locations |
| SAMPLED_LOCATIONS | Integer | Count records in group |
| HIGH_DEMAND_LOCATIONS | Integer | Count of HIGH_DEMAND records |
| INFRASTRUCTURE_GAPS | Integer | Count of high-demand baseline gaps |
| ROBUST_PRIORITIES | Integer | Count of ROBUST_PRIORITY records |
| MEDIAN_BIKES_PER_HOUR | Decimal | Median hourly cycling count for corridor |
| GAP_PERCENTAGE | Decimal | INFRASTRUCTURE_GAPS / HIGH_DEMAND_LOCATIONS × 100 (corridor export) |
| geometry | Polygon geometry | Neighbourhood boundary, GeoJSON only |

Neighbourhood exports retain all 158 boundaries and fill missing summary counts with zero. Corridor membership uses case-insensitive literal street-name matching; groups may overlap and are not complete road-network inventories. A zero denominator makes a percentage undefined.

### Buffer summary: `spatial_sensitivity.csv`

Contains BUFFER_M, SAMPLED_LOCATIONS, HIGH_DEMAND_LOCATIONS, INFRASTRUCTURE_GAPS (sum of ELIGIBLE), PRIORITY_LOCATIONS (sum of HIGH_PRIORITY), GAP_PERCENTAGE (gaps divided by high-demand locations × 100). All counts are integers and percentages decimal.

### Annual trends: `annual_collision_trends.csv`

| Field | Logical type | Definition |
|---|---|---|
| YEAR | Integer | Calendar year, 2014–2025 |
| CYCLIST_COLLISIONS | Integer | Reported cyclist collision records, including those without valid coordinates |
| KSI_COLLISIONS | Integer | Unique events with Major or Fatal cyclist injury |

### Collision maps

`cyclist_collisions.geojson`: `_id`, `OCC_YEAR_CLEAN`, `OCC_MONTH_CLEAN`, `NEIGHBOURHOOD_158`, `INJURY_COLLISIONS`, `geometry` (definitions in section 3).

`cyclist_ksi_collisions.geojson`: `collision_id`, `year`, `geometry` (definitions in section 4); filtered to Major/Fatal cyclist injury and 2014–2025, one record per collision.

### Network distribution: `infrastructure_distribution.csv`

| Field | Logical type | Definition |
|---|---|---|
| INFRA_CATEGORY | Category | Project network category |
| SEGMENTS | Integer | Unique segment IDs per category |
| LENGTH_KM | Decimal | Summed mapped segment length in kilometres |
| NETWORK_PERCENTAGE | Decimal | Category length / total mapped length × 100 |

### Demand distribution: `demand_infrastructure_distribution.csv`

| Field | Logical type | Definition |
|---|---|---|
| DEMAND_GROUP | Category | Demand quartile label |
| INFRA_AVAILABILITY | Category | Baseline availability category |
| LOCATION_COUNT | Integer | Count of locations in quartile/category combination |
| TOTAL_GROUP_LOCATIONS | Integer | Total count of locations in quartile |
| PERCENTAGE | Decimal | LOCATION_COUNT / TOTAL_GROUP_LOCATIONS × 100 |
| DEMAND_ORDER | Integer | Low=1, Moderate=2, High=3, Very high=4 |

The processed file of the same name is a wide cross-tab of counts, not the long-format Tableau export.

## 9. Interpretation and provenance

Hourly volumes are averages over observed count periods, not annual exposure estimates. Collision counts, demand flags and priority labels are screening indicators, not causal estimates or official engineering risk ratings. Nearby infrastructure is not proof that a cyclist used it. Overlapping buffers can count the same event at different locations. Consult [methodology.md](methodology.md) for the analytical rationale, [data_cleaning.md](data_cleaning.md) for transformations and [data_sources.md](data_sources.md) for source provenance. For unused original attributes and authoritative source code lists, consult the publisher metadata; this document does not invent meanings for unverified source codes.
