# Limitations and interpretation

This document describes the boundaries of the Toronto cycling safety analysis. It complements [data sources](data_sources.md), [data cleaning](data_cleaning.md) and [analytical methodology](methodology.md). The results are intended for descriptive analysis and preliminary infrastructure screening, not causal inference or engineering certification.

## 1. Collision reporting and coverage

The traffic collision and KSI datasets represent recorded events. Unreported collisions, near misses and incidents outside the reporting scope may be absent. Reporting completeness may vary by severity, location and year. A location with no recorded collisions is not necessarily safe.

The historical analysis uses complete calendar years 2014–2025 rather than comparing the incomplete 2026 year directly with full years. Complete calendar coverage does not guarantee complete reporting. Changes in reporting practices, travel patterns and data collection may affect historical comparisons.

Of the 12,714 complete-year cyclist collision records, 11,895 are retained in the spatial subset. The remaining 819 (6.4%) cannot contribute to spatial analyses under the coordinate eligibility rules. If excluded records are geographically or systematically different, mapped patterns may be biased. Valid geometry and unique identifiers do not establish positional accuracy or reporting completeness.

The KSI source is person-level. A cyclist involved in a KSI event is not necessarily the person who suffered a major or fatal injury. The serious cyclist collision analysis therefore filters individual injury severity before deduplicating collision IDs. General collision and serious cyclist collision counts are not independent and should not be added together.

## 2. Cycling demand and exposure

The screening sample comprises 1,747 recent 14-hour traffic-count observations from 2024–2025. These are selected observation locations rather than a random or exhaustive sample of Toronto streets. Findings about the share of locations with infrastructure gaps apply to this sample, not all intersections or road kilometres in Toronto.

Dividing bicycle and vehicle totals by observation hours standardizes the measurement duration but does not control for season, weekday, weather, special events, time-of-day composition or changes in travel behaviour. A 14-hour average is neither a peak-hour count nor an annual average. The supplied latest-count summary does not reconstruct continuous location-level traffic histories.

Bicycle counts are used as a proxy for observed demand. They do not measure latent demand, unique cyclists, trip distance or total cyclist exposure over the collision observation period. Low observed cycling volumes may partly reflect infrastructure conditions that discourage cycling.

Consequently, collision counts cannot be interpreted as collisions per trip, per cyclist or per kilometre travelled. Dividing two-year collision totals by a short-duration traffic count would not produce a defensible exposure-adjusted risk estimate without additional assumptions and data.

## 3. Temporal alignment

The recent screening aligns traffic counts and collision records to 2024–2025, but observations are not necessarily contemporaneous. A count may occur before or after a collision, and the mapped network may represent infrastructure installed or modified after either event.

The historical collision analysis spans 2014–2025, while infrastructure proximity is based on the available network snapshot. A collision near a currently mapped cycle track does not establish that the track existed when the collision occurred. Installation and upgrade dates, where available, do not by themselves reconstruct a complete historical network.

This limits before-and-after interpretation and prevents attributing historical collision changes to particular infrastructure installations.

## 4. Spatial matching and geographic aggregation

The primary screening uses circular 50-metre buffers around traffic-count points in EPSG:2952. Euclidean proximity is not equivalent to network connectivity, route distance or actual facility use. Nearby infrastructure may serve another street, approach or direction; grade separation and intersection design are not represented by the proximity rule.

A collision may intersect multiple overlapping buffers. Counts are deduplicated within each location, but summing local counts across locations can double-count events. The same issue applies to overlapping corridor summaries.

The neighbourhood assignment uses a point-within-polygon join. Four unmatched count locations remain in the location dataset but are excluded from named-neighbourhood summaries. Neighbourhood comparisons depend on sampled locations and boundary definitions; they do not establish neighbourhood-wide risk. Small denominators can produce unstable percentages, even with the descriptive minimum of five high-demand locations used in comparative views.

Selected corridor summaries rely on literal street-name matching rather than network topology. A location may belong to several named corridors, and spelling or naming differences may affect inclusion. These summaries are not an exhaustive corridor ranking.

## 5. Infrastructure classification

The project-defined comfort tiers and screening classes simplify heterogeneous infrastructure. They do not measure physical condition, continuity, intersection protection, maintenance, traffic speed, accessibility or actual perceived comfort.

The availability rule assigns the strongest mapped infrastructure class within the buffer. This can obscure weaker or unprotected approaches at the same location. Dedicated lanes are not considered gaps under the baseline rule, even when they lack physical separation. Unknown or unclassified infrastructure is not automatically treated as absent.

“No mapped infrastructure” means that no qualifying mapped segment was found within the specified buffer. It is not confirmation that no cycling facility exists. Field verification and current network information are required before recommending a specific intervention.

## 6. Thresholds and priority rules

High demand is defined using the sample's 75th percentile (approximately 30.96 bicycles/hour). This is a relative screening threshold, not an official engineering standard or an optimized risk cutoff. It can change with the source snapshot or sampling frame.

The priority rules require both high demand and an infrastructure gap, then distinguish locations using recorded serious injuries and collision frequency. The threshold of three general collisions is a heuristic. The framework does not estimate future collision probability, incorporate statistical uncertainty or optimize intervention benefits.

Locations outside the high-demand gap population are classified as Other locations, even if they have serious collision histories. This category must not be interpreted as safe or as having no need for investment. Vehicle volumes provide context but do not directly determine priority.

## 7. Sensitivity analysis

The 25-, 50- and 100-metre scenarios assess sensitivity to spatial radius. The 21 robust priorities qualify under all three tested radii; they are not necessarily robust to alternative demand percentiles, collision thresholds, time windows, infrastructure classifications or source updates.

The sensitivity gap rule differs slightly from baseline availability precedence: unknown or unclassified higher-order matches can prevent a sensitivity gap even when shared infrastructure is present. The executed analysis reported zero gap-flag disagreements at 50 metres. This agreement is specific to the observed data and should be rechecked after updates.

Robustness here is rule stability, not a confidence interval, significance test or validation against independent safety outcomes.

## 8. Confounding and causal interpretation

Road geometry, traffic speeds, motor vehicle volumes, turning movements, land use, population, weather, enforcement and cyclist behaviour can influence both infrastructure provision and collision occurrence. Infrastructure may also be installed preferentially on historically busy or hazardous roads. The descriptive screening does not control for these factors or establish a counterfactual.

Higher collision counts near a particular facility type may reflect higher cycling exposure rather than greater risk. Conversely, fewer recorded collisions may reflect low cycling demand or underreporting rather than effective protection. The analysis cannot establish that one infrastructure class causes more or fewer injuries than another.

## 9. Reproducibility and source changes

The City resources are live datasets. The [data inventory](data_inventory.csv) records identifiers, file sizes and SHA-256 fingerprints for the available raw snapshot. Resource identifiers alone do not guarantee immutable content.

During end-to-end validation, two earlier TMC count IDs were replaced by observations already present in the current raw source. The original raw snapshot was unavailable, so the cause and timing of the discrepancy could not be established. The affected observations were classified as Other locations, and the headline priority results and corridor-priority and spatial-sensitivity exports remained unchanged. Some demand percentile ranks changed. The KSI spatial export also differed in row order, but identifier-aligned geometries were identical.

Exact reproduction of earlier exports requires the corresponding original inputs. Comparisons should use stable identifiers and relevant attributes rather than relying exclusively on file hashes or row order. Structural checks and reproduction of headline results do not independently validate the accuracy of the source data.

## 10. Appropriate use and future work

The 29 baseline critical/high-priority locations and 21 robust priorities are candidates for further review, not confirmed engineering recommendations. The screening can support targeted site inspections, more detailed traffic studies and discussions about cycling network continuity.

Future work could incorporate repeated seasonal counts, historical infrastructure snapshots, cyclist trip or distance exposure, approach-level geometry, vehicle speeds and turning conflicts. Alternative threshold testing and independent field validation would strengthen the screening. A causal evaluation would require an appropriate comparison design, temporally aligned exposure and infrastructure data, and explicit treatment of confounding and uncertainty.

The project should be interpreted as a transparent, reproducible descriptive screening framework within the stated data and methodological constraints.
