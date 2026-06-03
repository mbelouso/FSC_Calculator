# FSC Calculator

A collection of Jupyter notebooks for analysis, visualisation, and teaching of
cryoEM single-particle data.

---

## Conda environments


### 1 · `FSC_Calculator` — FSC analysis and map tools

Used for:
- `FSC_Analysis.ipynb` — Fourier Shell Correlation between 3-D MRC volumes

**Python version:** 3.12

**Create and activate the environment:**

```bash
conda create --name FSC_Calculator python=3.12
conda activate FSC_Calculator
```

**Install required packages:**

```bash
pip install mrcfile numpy scipy matplotlib seaborn pandas ipywidgets
```

**Register the environment as a Jupyter kernel** (so it appears in VS Code / JupyterLab):

```bash
pip install ipykernel
python -m ipykernel install --user --name FSC_Calculator --display-name "FSC_Calculator"
```

**Verify all packages are present:**

```bash
pip show mrcfile numpy scipy matplotlib seaborn pandas
```

---

## Quick Start

```python
# In FSC_Analysis.ipynb, set the maps directory and run all cells:
MAPS_DIR = "maps"        # folder containing *.mrc volumes
XLIM     = (8.0, 2.0)   # resolution axis range in Å
```

All unique pairwise FSC curves are computed automatically. Results are saved to
`fsc_output/` as per-pair CSVs and a `fsc_summary.csv`.

---

## Acknowledgements

Parts of the real-space rigid map-fitting approach used in this project were
inspired by ideas from UCSF ChimeraX:
<https://github.com/RBVI/ChimeraX/>


