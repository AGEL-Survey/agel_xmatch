# Viewing results with the notebooks

The notebooks in `archive_matches/` read the files the pipeline writes. They
are saved without outputs, so you see results only after you run them.

| Notebook | Use it to |
|---|---|
| `preview_image_retrieval.ipynb` | Browse the cross-match tables, download MAST/Chandra quick-look JPEGs, and view them in a grid or per source |
| `jwst_chandra_retrieval_complete.ipynb` | Explore observations by instrument and filter, review the filtered selection, write per-target summary CSVs, and inspect downloaded FITS |
| `jwst_postage_stamps.ipynb` | Build and preview postage stamps (grayscale and RGB) for individual targets |

## Pointing a notebook at your results

Each notebook reads the output folder from the `AGEL_XMATCH_DIR` environment
variable and falls back to `../output` (the pipeline's default). To look at the
bundled example data:

```bash
export AGEL_XMATCH_DIR=$PWD/examples/example_output
jupyter lab archive_matches/
```

For your own run, set it to the `--output-dir` you used, for example
`export AGEL_XMATCH_DIR=$PWD/results`. You can also edit the `MAIN_DIR` line in
the first configuration cell.

The stamps notebook also reads an optional parent catalog, via
`AGEL_PARENT_CATALOG` (default `examples/example_parent_catalog.csv`).

## Suggested order

1. Run the pipeline through stage 1 (`--skip-download --skip-stamps`).
2. Open `preview_image_retrieval.ipynb` to see what exists for each target.
3. Open `jwst_chandra_retrieval_complete.ipynb` to review the filter selection
   and summaries.
4. After downloading, open `jwst_postage_stamps.ipynb` to tune the thumbnail
   size and stretch for a target, then copy the values into
   `CUSTOM_THUMB_SIZES`, `CUSTOM_STRETCHES` or `CUSTOM_RGB_LIMITS` in
   `archive_pipeline.py`.

The Chandra cross-match file is optional: if
`chandra/chandra_agel_archive_matches.csv` is missing, the notebooks carry on
with JWST only.
