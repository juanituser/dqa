# OSM Data Quality Assessment (DQA)

Intrinsic quality assessment of OpenStreetMap data, developed as my MSc thesis in Geospatial Technologies (Münster · UJI · NOVA). The topic was proposed by the United Nations, and the parameters and weights were agreed in meetings with the UN team.

"Intrinsic" means the quality is measured from OSM itself and its full edit history, with no official reference dataset. This is useful where authoritative data does not exist.

## Pipeline

```
history file (.osh.pbf) + AOI
        │
        ▼
00_settings ── ingestion ──► history_table.parquet   (one row per version)
                             snapshot.gpkg          (roads, buildings, POIs today)
        │
        ├─► 01_completeness          feature completeness (growth curves) + attribute completeness
        ├─► 02_thematic              tag stability over time + plausibility checks
        ├─► 03_domain_consistency    tag values vs the OSM wiki rulebook
        ├─► 04_topology              topological consistency (not in the repo yet)
        ▼
05_dqi ── weighted Data Quality Index per class (roads, buildings, POIs) and in total
```

The analysis notebooks (01–05) only read the common format (Parquet + GeoPackage), never the raw `.pbf`.

## Quality dimensions and weights

| Dimension | Weight |
| --- | --- |
| Feature completeness | 0.25 |
| Topological consistency | 0.25 |
| Attribute completeness | 0.20 |
| Domain consistency | 0.20 |
| Thematic accuracy | 0.10 |

Weights confirmed with the UN team on 2026-11-11.

## Validation

The snapshot was compared with HOT Export Tool extracts of the same AOI: 99.98% of buildings match, roads differ by 2.6% (date and clipping rule), POIs match exactly.

## How to run

Python 3.11.

```bash
pip install -r requirements.txt
```

1. Put the history file in `data/history_file.osh.pbf` and the area of interest in `data/aoi.geojson`.
2. Run the notebooks in order: `00_settings` → `01` → `02` → `03` → `05`.

The `_italy` notebooks run the same workflow for an Italian test area.

## Roadmap

The code is research code in notebooks. Next steps:

- [ ] Move the functions into a Python package (`ingest`, `completeness`, `thematic`, `domain`, `dqi`).
- [ ] Adapter pattern: an abstract `OSMSource` with one adapter per data source (local history file, already processed files, and later the ohsome API), so the analysis never changes when the source does.
- [ ] One configuration file per area instead of duplicated notebooks.
- [ ] Unit tests with pytest for the quality rules.
