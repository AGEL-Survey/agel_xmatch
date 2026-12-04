# Installation

```bash
git clone https://github.com/AGEL-Survey/agel_xmatch.git
cd agel_xmatch
conda env create -f environment.yml
conda activate agel-xmatch
```

Without conda: `pip install -r requirements.txt` (Python 3.9 or newer).

The environment includes Jupyter, which you need for the notebooks in
`archive_matches/`. An internet connection is required for the MAST and HEASARC
queries. A MAST token is only needed for proprietary data.

The repository ships a tiny example catalog in `examples/` so you can check the
install before using your own targets.
