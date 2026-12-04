# Running the pipeline

All commands are run from the repository root.

## 1. Prepare your catalog

A CSV with one row per target and columns for name, RA and Dec (decimal
degrees). The default column names are `objname`, `ra`, `dec`; see
`examples/example_catalog.csv`. If your columns are named differently, change
`INPUT_NAME_COL`, `INPUT_RA_COL` and `INPUT_DEC_COL` at the top of
`archive_pipeline.py`.

Optionally supply a *parent catalog* (see `examples/example_parent_catalog.csv`)
with `RAJ2000`, `DECJ2000` and redshift columns. It supplies stamp coordinates
and redshift titles. Without one (`--parent-catalog none`) the stamps use the
cross-match coordinates.

## 2. Run it

Try the bundled example first (four targets, JWST only). Stage 3 downloads
real JWST FITS files, which can be large; set `TEST_LIMIT = 3` in the
configuration block to fetch only a few:

```bash
python archive_pipeline.py --archive jwst
```

Then run your own targets by pointing the path options at your files:

```bash
python archive_pipeline.py --archive jwst chandra \
    --catalog my_targets.csv \
    --parent-catalog my_parent_catalog.csv \
    --output-dir results
```

| Option | Meaning | Default |
|---|---|---|
| `--catalog` | Input catalog CSV | `examples/example_catalog.csv` |
| `--parent-catalog` | Parent catalog CSV, or `none` | `examples/example_parent_catalog.csv` |
| `--output-dir` | Where all results go | `output/` (or `$AGEL_XMATCH_DIR`) |
| `--archive` | One or more of `jwst chandra xrism xmm erosita erosmaster swift` | `DEFAULT_ARCHIVES` in the script |

Relative paths are resolved from the folder you run the command in.

## 3. The four stages

1. **Cross-match** – query each archive around every target (default radius
   15 arcsec) and save the matches as CSV.
2. **Filter** – for JWST, choose the best one to three imaging filters per source.
3. **Download** – fetch the JWST FITS files; for X-ray archives, write a shell
   script of download commands instead.
4. **Stamps** – make grayscale, two-colour or RGB postage stamps with a
   scalebar.

Skip or repeat stages with `--skip-crossmatch`, `--skip-filter`,
`--skip-download`, `--skip-stamps` or `--only-stamps`. `--clean` deletes the
large full-field FITS files after the stamps are written.

Large runs take a long time because each target is queried separately. Use
`CATALOG_SLICE` or `TEST_LIMIT` in the configuration block to try a small
piece first.
