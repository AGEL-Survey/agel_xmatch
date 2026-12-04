# Changelog

## 0.1.0 — 2026-12-03
* First public release.
* `archive_pipeline.py`: cross-match a catalog against JWST (MAST) and Chandra, XRISM, XMM-Newton, eROSITA and Swift (HEASARC); filter, download and make postage stamps; `--clean` option.
* `--catalog`, `--parent-catalog` and `--output-dir` options (and `AGEL_XMATCH_DIR`) replace hardcoded paths.
* `archive_matches/`: notebooks for viewing cross-match tables, preview images, summaries and stamps (saved without outputs).
* `examples/`: a four-target catalog and a trimmed sample of results.
* Read the Docs documentation and MIT `LICENSE`.
