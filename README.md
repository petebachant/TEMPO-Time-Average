# TEMPO-Time-Average

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24574891.svg)](https://doi.org/10.5281/zenodo.24574891)

Code and data for estimating NOx emissions from TEMPO NO₂ observations. This code is used for the paper "Quantifying AI data center nitrogen oxide (NOx) emissions from space" by Kevin D. Gauld, Daniel J. Varon, Nicholas Balasus, and Daniel H. Cusworth.

Release v1.0.0 is archived on Zenodo: [10.5281/zenodo.24574891](https://doi.org/10.5281/zenodo.24574891) (all versions: [10.5281/zenodo.24574890](https://doi.org/10.5281/zenodo.24574890)).

This is a [Calkit](https://calkit.org) project. `calkit.yaml` defines the environments and the pipeline that goes from the processed TEMPO data in `tempo_output/` to the emission rates, the figures, and the paper in `paper/`. The paper takes every figure, table, and number from pipeline outputs, so they can't go out of sync with the analysis.

## Reproduce the results and the paper

With [Calkit](https://docs.calkit.org/installation) installed:

```bash
calkit run
```

This creates the Python environment (uv, `pyproject.toml`) and the TeX Live environment, then runs only the stages whose inputs changed:

| Stage            | What it does                                                                                       | Outputs                                         |
| ---------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `compute-erates` | `compute_erates.py`: plume-mask emission rates for the seven CEMS plants                          | `results/erates_pbl_layer.{npz,csv}`            |
| `figure-1`       | `Figure1.ipynb`: NO₂ before and after the Colossus 2 buildout                                      | `FIGURES/Figure1.{pdf,png}`                     |
| `figure-2`       | `Figure2.ipynb`: TEMPO vs. CEMS calibration                                                         | `FIGURES/Figure2.{pdf,png}`, `tables/site_calibration.csv` |
| `figure-3`       | `Figure3.ipynb`: Colossus 2 plume maps and emission time series                                    | `FIGURES/Figure3.{pdf,png}`                     |
| `build-paper`    | Compiles `paper/paper.tex`                                                                          | `paper/paper.pdf`                               |

Values the paper quotes are saved from notebook cells when the pipeline runs them (see `cell_outputs` in `calkit.yaml`) and cited in the LaTeX with `\ckvalue`; figures and tables are included with `\ckfigure` and `\cktable`.

`calkit status` shows what's out of date.

## Rebuild the processed data from scratch

The composites in `tempo_output/` are made outside the pipeline, since they need NASA Earthdata and EPA CAMPD credentials and several hundred cluster jobs:

```bash
calkit xenv -n main -- python run_avgs.py --run       # TEMPO averages (needs NASA Earthdata login); --sbatch for SLURM
calkit xenv -n main -- python backfill_cems.py --dir tempo_output   # adds EPA CAMPD emissions (needs CAMPD_API_KEY)
calkit run                                            # everything downstream
```

## Data sources

TEMPO NO₂ L2 V04 (NASA), HRRR (NOAA), EPA CAMPD, ESA WorldCover 2021.
