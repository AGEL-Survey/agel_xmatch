# Troubleshooting

**Input catalog not found** – pass `--catalog path/to/file.csv`, or run from the
repository root so the relative default resolves.

**Queries are slow or time out** – each target is queried separately. Process
part of the catalog with `CATALOG_SLICE`, and re-run with `--skip-crossmatch`
to reuse saved results.

**Missing or proprietary data** – only observations with `dataRights == PUBLIC`
can be downloaded without a MAST token (`Observations.login(token=...)`).

**Notebook can't find files** – check `AGEL_XMATCH_DIR` points at the folder that
contains `jwst/`.

**Archive help** – MAST: archive@stsci.edu; Chandra: cxchelp@cfa.harvard.edu.
