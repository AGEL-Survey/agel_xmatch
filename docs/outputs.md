# Output structure

```
<output-dir>/
├── jwst/
│   ├── jwst_agel_archive_matches.csv   # raw cross-match results
│   ├── jwst_filtered.csv               # observations selected for download
│   ├── preview_files/                  # downloaded FITS + source_file_mapping.csv
│   └── postage_stamps/                 # PNG stamps (+ individual_filters/)
└── chandra/                            # and one folder per other archive
    ├── chandra_agel_archive_matches.csv
    ├── chandra_filtered.csv
    └── preview_files/download_chandra_files.sh
```

`examples/example_output/jwst/jwst_agel_archive_matches.csv` is a trimmed
sample (public observations of three targets) showing the cross-match format.
Key columns include `Source_ID`, `obs_id`, `instrument_name`, `filters`,
`calib_level`, `dataRights` and `jpegURL`.
