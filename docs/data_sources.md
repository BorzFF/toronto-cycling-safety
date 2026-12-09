# Data sources

All five inputs are obtained from the [City of Toronto Open Data portal](https://open.toronto.ca/). The project combines reported collisions, cycling infrastructure, observed traffic volumes and neighbourhood boundaries to identify spatial patterns and candidate locations for safety review.

## Source datasets

The resource links below are constructed from the identifiers registered in `01_project_setup.ipynb` and recorded in `data_inventory.csv`. They identify live resources, not immutable snapshots.

### 1. Cycling Network

Mapped cycling infrastructure segments, including infrastructure type and geometry.
- Local file: `data/raw/cycling_network.gpkg`
- Format: GeoPackage
- Resource: [Download](https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/abbe5ee3-e249-4f86-a219-f0022eaddcc9/resource/8cacb2f1-f58e-473d-b5ae-bb0573029b64/download)
- Analytical use: Infrastructure classification, network length and spatial proximity.
- Coverage: Network snapshot; not a complete historical reconstruction.

### 2. Traffic Collisions

Reported motor vehicle collision events, including cyclist-involved collisions.
- Local file: `data/raw/traffic_collisions.gpkg`
- Format: GeoPackage
- Resource: [Download](https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/ec53f7b2-769b-4914-91fe-a37ee27a90b3/resource/dea321e6-a63e-4703-b961-23b29ffdd4d0/download)
- Analytical use: Annual trends, spatial collision counts and neighbourhood comparisons.
- Coverage: 2014–2025 complete-year analysis; 2026 treated separately.

### 3. Killed or Seriously Injured (KSI)

Person-level records associated with serious or fatal traffic collisions.
- Local file: `data/raw/ksi_collisions.gpkg`
- Format: GeoPackage
- Resource: [Download](https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/73a8e475-9683-42e1-ac06-b8690dcba062/resource/5b0b1d91-16e1-4321-b941-ff2bf3229e61/download)
- Analytical use: Cyclist injury severity, collision mechanisms and severe cyclist collision events.
- Coverage: 2006–2026 source coverage; 2014–2025 matched historical analysis.

### 4. Turning Movement Counts (TMC)

Summary observations of bicycle and vehicle volumes at sampled locations.
- Local file: `data/raw/tmc_summary.csv`
- Format: CSV
- Resource: [Download](https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/811c4c10-7e5d-4c76-8d42-dab4e31c8265/resource/d5999173-dd33-4156-a5c7-bbbf2d2763b8/download)
- Analytical use: Hourly cycling demand, infrastructure gaps and priority screening.
- Coverage: 2024–2025 observations with 14-hour counts for final screening.

### 5. Neighbourhoods

Toronto neighbourhood boundary polygons.
- Local file: `data/raw/neighbourhoods.gpkg`
- Format: GeoPackage
- Resource: [Download](https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/fc443770-ef0a-4025-9c2c-2cb558bfab00/resource/bbd28fd8-73dc-4bf9-a310-e4c347230549/download)
- Analytical use: Spatial aggregation and neighbourhood comparisons.
- Coverage: 158 neighbourhoods in the analytical boundary layer.

## Acquisition and version tracking

Run `notebooks/01_project_setup.ipynb` to acquire the registered resources. Downloads are streamed to temporary files, checked for basic format validity and moved into the raw directory. Existing files are preserved when `OVERWRITE = False`.

The reference inventory is stored in [`data_inventory.csv`](data_inventory.csv). It records the filename, dataset identifier, resource identifier, exact byte size, SHA-256 checksum and acquisition status. A checksum identifies the local file contents; it does not establish the publisher’s release date. The original acquisition dates and publisher update schedules are not recorded in the inventory.
| Raw file | Size (bytes) |
| --- | ---: |
| `cycling_network.gpkg` | 1,544,192 |
| `traffic_collisions.gpkg` | 224,989,184 |
| `ksi_collisions.gpkg` | 12,296,192 |
| `tmc_summary.csv` | 1,538,316 |
| `neighbourhoods.gpkg` | 987,136 |



## Source-data reproducibility

During pipeline validation, two TMC count IDs in the original dashboard were absent from the current raw input. The current input contained alternative observations with the same location names and dates. The original raw snapshot was unavailable, so the timing and cause of the source change could not be independently established.
| Location | Original count ID | Current count ID |
| --- | ---: | ---: |
| Lawrence Ave E: Greencedar Crct - Markham Rd | 115043 | 115044 |
| Milliken Blvd: Passmore Ave - McNicoll Ave | 111081 | 111550 |

The two observations remained classified as Other locations. Among 1,745 common observations, 118 had changed demand percentiles; other compared attributes matched. The 29 critical/high-priority locations and 21 robust priority locations were unaffected. Exact byte-level reproduction of the original dashboard was not achieved for all files.

## Source limitations

Collision records represent reported events rather than all incidents. Traffic counts are sampled observations rather than continuous citywide cycling exposure. Infrastructure and neighbourhood layers represent available mapped snapshots and may not reflect conditions at the date of every historical collision. These limitations prevent causal interpretation or comprehensive exposure-adjusted risk estimation.

## Attribution and licensing

Source data are attributed to the City of Toronto Open Data portal and the respective dataset publishers. Consult the [Open Government Licence – Toronto](https://open.toronto.ca/open-data-license/) and each dataset’s applicable terms before redistributing source or derived data. Resource-specific licence metadata has not been independently verified for this document.
