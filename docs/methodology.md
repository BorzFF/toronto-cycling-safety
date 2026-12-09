# Analytical methodology

## 1. Research design

This project examines spatial associations between reported cyclist collisions, serious cyclist injuries, mapped cycling infrastructure and observed cycling demand in Toronto. It combines descriptive historical analysis with a rule-based screening of recent traffic-count locations for potential infrastructure improvements. It is not a causal evaluation or an exposure-adjusted collision-risk model.

The principal implementation is `notebooks/05_cycling_safety_analysis.ipynb`. Data acquisition and cleaning are described in [data_sources.md](data_sources.md) and [data_cleaning.md](data_cleaning.md).

## 2. Analysis populations

| Population | Period | Records |
|---|---|---:|
| Historical reported cyclist collisions | 2014–2025 | 12,714 |
| Historical cyclists with Major or Fatal injury | 2014–2025 | 488 |
| Unique historical serious cyclist collision events | 2014–2025 | 486 |
| Recent spatial cyclist collision records | 2024–2025 | 2,506 |
| Recent serious cyclist collision events | 2024–2025 | 76 |
| Recent 14-hour traffic-count observations | 2024–2025 | 1,747 |

The historical period excludes the incomplete 2026 reporting year. Recent collision and traffic-count populations share the same calendar-year window to improve temporal comparability, although counts and collisions need not occur on the same day or under the same infrastructure conditions.

KSI (killed or seriously injured) records are filtered to cyclists with `injury` equal to `Major` or `Fatal`, then deduplicated by `collision_id` for event-level analysis. This avoids counting a collision multiple times when several cyclists are recorded. Cyclist involvement in a KSI collision alone does not establish that the cyclist suffered serious injury.

The TMC sample retains records with `COUNT_YEAR` in 2024–2025 and `COUNT_HOURS == 14`. Using a common count duration improves comparability. The sample contains 1,703 centreline type 2 and 44 type 1 records, no duplicate `(centreline_type, centreline_id)` combinations, and six zero-bicycle observations, which are retained. The notebook filters the supplied summary rather than reconstructing individual count histories.

## 3. Observed cycling demand

For each traffic-count location:

- `BIKES_PER_HOUR = total_bike / COUNT_HOURS`
- `VEHICLES_PER_HOUR = total_vehicle / COUNT_HOURS`
- `DEMAND_PERCENTILE = rank(BIKES_PER_HOUR, pct=True) * 100` (pandas average ranks for ties).

These are averages over the observation period, not peak-hour or annual-average volumes. The demand distribution is right-skewed: median 8.57, mean 38.72 and maximum 549.07 bicycles/hour.

High demand is defined as `BIKES_PER_HOUR >= quantile(0.75)`, using the unrounded sample quantile. The threshold is approximately 30.96 bicycles/hour, yielding 437 locations (25.0% of the sample). A relative upper-quartile threshold provides a transparent way to focus on the busiest sampled locations without imposing an unsupported universal engineering standard. It is a project-defined screening choice, not an official City threshold; alternative demand thresholds were not tested in the final sensitivity analysis.

Vehicle volume is retained for contextual interpretation and group summaries, but does not enter the priority decision rule.

## 4. Spatial matching

TMC longitude and latitude are converted to point geometries in EPSG:4326 and reprojected to EPSG:2952, a projected coordinate system with metre units. The notebook checks that the cleaned spatial inputs use EPSG:2952.

The primary analysis constructs circular 50-metre buffers around count points. Infrastructure lines and recent collision points are matched using GeoPandas spatial joins with the `intersects` predicate. A 50-metre radius is a pragmatic local-area screening choice: it allows for nearby infrastructure and positional offsets while limiting the inclusion of distant streets. It is not a validated intersection influence boundary. The 25- and 100-metre alternatives test sensitivity to this choice.

A segment intersecting a buffer is considered nearby; this does not establish that a cyclist used it or that it serves the same approach or direction. A collision can be counted at more than one location if buffers overlap. Local counts therefore must not be summed to estimate unique citywide collisions.

## 5. Infrastructure classification

The screening classification is distinct from the detailed infrastructure categories and comfort tiers created during cleaning. Both `INFRA_HIGHORDER_CLEAN` and `INFRA_LOWORDER_CLEAN` are independently classified after trimming whitespace and converting to lowercase.

| Class | Implemented matching rule (in order) |
|---|---|
| Unknown | Missing value |
| Separated infrastructure | Contains `cycle track`, or `multi-use trail` without `connector` or `entrance` |
| Other / unclassified | Multi-use trail connector or entrance |
| Dedicated bike lane | Contains `bike lane` (including buffered and contraflow variants) |
| Shared infrastructure | Contains `sharrow`, `signed route` or `park road` |
| Other / unclassified | All remaining values |

For each location, the number of unique nearby `SEGMENT_ID` values is calculated. Presence flags for separated, dedicated and shared infrastructure are true if either classification field on any matched segment indicates that class.

Location-level availability is assigned using first-match precedence:

1. No mapped infrastructure: zero nearby segment IDs.
2. Separated infrastructure nearby: at least one separated match.
3. Dedicated bike lane nearby: at least one dedicated match, with no separated match.
4. Shared infrastructure only: at least one shared match, with neither separated nor dedicated matches.
5. Other / unclassified: remaining locations.

The precedence avoids treating a location with multiple infrastructure types as multiple locations. It represents the strongest mapped provision nearby, not the quality or continuity of every approach. Shared-only can include additional unclassified segments under the baseline rule.

## 6. Infrastructure gaps

The baseline `INFRA_GAP` flag is true for either `No mapped infrastructure` or `Shared infrastructure only`. Dedicated lanes are not classified as gaps under this definition, even if they lack physical separation. Other/unclassified locations are excluded rather than automatically treated as lacking infrastructure.

A high-demand gap requires both `HIGH_DEMAND` and `INFRA_GAP`. At 50 metres, 168 of 437 high-demand locations meet this definition (38.44%). The term gap refers to mapped provision under the screening rule, not a confirmed absence of cycling facilities or an engineering determination.

## 7. Collision history and priority screening

Within each 50-metre buffer, `COLLISIONS_50M` counts distinct recent traffic collision `_id` values, and `KSI_50M` counts distinct recent serious cyclist `collision_id` values. Unmatched counts become zero. The two sources are not added together because they can describe overlapping events.

The priority classification uses ordered conditions (`numpy.select`), with serious injuries taking precedence over general collision frequency. All four review categories require high demand and an infrastructure gap.

| Priority group | Additional condition | Locations |
|---|---|---:|
| Critical review | At least one serious cyclist collision | 6 |
| High priority | No serious cyclist collision; at least three reported cyclist collisions | 23 |
| Moderate priority | No serious cyclist collision; one or two reported cyclist collisions | 59 |
| Proactive review | No recorded collision in either measure | 80 |
| Other locations | Does not meet both eligibility conditions | 1,579 |

The critical rule emphasizes observed injury severity. The three-collision threshold distinguishes repeated reported events from isolated events during the two-year window. It is a heuristic, not a statistically calibrated threshold or official safety standard. Moderate and proactive categories retain locations with less recorded collision evidence rather than treating them as safe.

The combined priority set consists of the critical and high-priority groups: 6 + 23 = 29 locations. This is a screening shortlist for further investigation, not a ranking of expected future harm.

## 8. Spatial sensitivity and robustness

Infrastructure and collision joins are repeated at radii of 25, 50 and 100 metres, while the traffic-count sample and high-demand threshold remain fixed. The smaller radius emphasizes immediate proximity; the larger radius captures a wider surrounding area but can include unrelated roads.

### 8.1 Gap sensitivity

The original sensitivity implementation defines a gap as the absence of both `HAS_DEDICATED` and `HAS_UNKNOWN`. Here `HAS_DEDICATED` includes separated or dedicated infrastructure identified in either classification field. `HAS_UNKNOWN` identifies a matched segment with a higher-order class of Unknown or Other / unclassified.

This is not strictly identical to the baseline precedence: a shared match accompanied by an unknown or unclassified higher-order match may be a baseline gap but not a sensitivity gap. The executed notebook explicitly compares the two flags at 50 metres and reports zero disagreements across all 1,747 locations. The original rules are retained to reproduce the published analysis.

| Radius | High-demand gaps | Share of 437 high-demand locations |
|---:|---:|---:|
| 25 m | 171 | 39.13% |
| 50 m | 168 | 38.44% |
| 100 m | 140 | 32.04% |

`GAP_SCENARIOS` counts the number of radii at which a high-demand location is classified as a gap; `GAP_STABILITY = GAP_SCENARIOS / 3 * 100`. These metrics are computed for high-demand locations only.

### 8.2 Priority sensitivity

For each radius, a location qualifies as a priority if it is high demand, meets the sensitivity gap rule, and has either at least one serious cyclist collision or at least three reported cyclist collisions within that radius.

`PRIORITY_SCENARIOS` counts qualifying radii (0–3). `PRIORITY_STABILITY = PRIORITY_SCENARIOS / 3 * 100`. A robust priority is a location qualifying at all three radii (`ROBUST_PRIORITY = PRIORITY_SCENARIOS == 3`).

| Qualifying scenarios | Locations |
|---:|---:|
| 0 | 1,703 |
| 1 | 15 |
| 2 | 8 |
| 3 | 21 |

The 21 robust locations form a subset of the 29 baseline priorities because the 50-metre flags agree in this run. Robustness means stability under the tested buffer distances only; it does not mean statistical confidence, robustness to other thresholds, or verified infrastructure need.

## 9. Geographic and demand summaries

Count points are assigned to neighbourhood polygons using a left spatial join with the `within` predicate. Four locations remain unmatched and are retained in the location dataset but excluded from the named-neighbourhood groupby summaries. No duplicate location IDs result from the join.

Neighbourhood summaries count sampled locations, high-demand locations, baseline high-demand gaps and robust priorities. Gap and robust-priority percentages use high-demand locations as the denominator. A comparative view restricts neighbourhoods to at least five high-demand locations to reduce the influence of very small denominators; this is a descriptive filter, not a significance test.

Selected corridors (Dundas, Bathurst, Queen, Yonge, King, St Clair, College, Gerrard, Parliament and Ossington) are summarized using case-insensitive literal substring matching against `location_name`. A location can appear under multiple corridors. This is a name-based summary, not a network-based corridor delineation or an exhaustive citywide ranking.

Demand quartiles are created using `pandas.qcut` with labels Low, Moderate, High and Very high. Infrastructure availability is cross-tabulated by quartile, with percentages normalized within each quartile. The quartile labels are descriptive and distinct from the binary `HIGH_DEMAND` rule.

## 10. Validation and outputs

The notebook verifies unique count IDs, required nonmissing coordinates and traffic volumes, common spatial CRS, unique final location IDs and exactly three sensitivity records per location (5,241 records). It also reports the 50-metre gap comparison and headline totals.

Outputs are written to `outputs/validation/processed/` when `VALIDATION_RUN=True`, or `data/processed/` otherwise:

- `cycling_safety_locations.gpkg`
- `neighbourhood_priority_summary.csv`
- `corridor_priority_summary.csv`
- `spatial_sensitivity_analysis.csv`
- `demand_infrastructure_distribution.csv`

Notebook 06 prepares dashboard inputs. The validated run retains 1,747 locations, 437 high-demand locations, 168 baseline gaps, 29 combined priorities and 21 robust priorities. Source snapshot fingerprints are recorded in [data_inventory.csv](data_inventory.csv).

## 11. Interpretation and limitations

Observed traffic counts are short-duration measurements at selected locations, not comprehensive cyclist exposure. Collision counts are reported events, not probabilities or rates. Current mapped infrastructure may differ from infrastructure present when historical collisions occurred. Spatial proximity does not establish facility use, causation or direction of travel. Reporting bias, seasonality, weather, road design, traffic speed and other confounders are not controlled by this screening framework.

The results should support targeted field review, engineering assessment and further data collection. The methodological rationale above explains the practical interpretation of project-defined thresholds; it does not claim that they were externally calibrated or formally optimized.
