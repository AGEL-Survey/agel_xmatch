# Configuration

Settings live in the marked block at the top of `archive_pipeline.py`. The three
paths can also be set on the command line (see
[Running the pipeline](running-the-pipeline.md)); command-line values win.

| Variable | Description |
|---|---|
| `INPUT_CATALOG_PATH`, `INPUT_RA_COL`, `INPUT_DEC_COL`, `INPUT_NAME_COL` | Input catalog and its column names |
| `CATALOG_SLICE` | `(start, end)` row slice, or `None` for all rows |
| `QUERY_PRIMARY_ONLY` | Only query names ending in `A` (primary of compound systems) |
| `PARENT_CATALOG_PATH` and `PARENT_*_COL` | Parent catalog for stamp coordinates and redshifts |
| `MAIN_DIR` | Output root |
| `SEARCH_RADIUS_ARCSEC` | Cross-match radius (default 15) |
| `DEFAULT_ARCHIVES` | Archives queried when `--archive` is omitted |
| `JWST_N_FILTERS`, `INSTRUMENT_PRIORITY` | How many filters per source, and preferred instruments |
| `MAX_WORKERS`, `TEST_LIMIT` | Download threads, and a cap on files for testing |
| `DEFAULT_THUMB_SIZE_ARCSEC`, `CUSTOM_THUMB_SIZES` | Stamp field of view, with per-source overrides |
| `DEFAULT_STRETCH`, `CUSTOM_STRETCHES`, `CUSTOM_RGB_LIMITS` | Image scaling |

The `CUSTOM_*` dictionaries are keyed by AGEL source name and hold the values
used for the AGEL sample. Clear or replace them for other catalogs.
