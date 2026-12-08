# Understanding Climate Data: notebooks

Jupyter notebooks for the [Understanding Climate Data](https://climate.copernicus.eu/online-course-understanding-climate-data) online course (MOOC) of the Copernicus Climate Change Service (C3S).

- **Read** the solved notebooks, with all outputs, in the Jupyter Book: <https://ecmwf-training.github.io/2027-c3s-mooc/>
- **Run** the notebooks in Google Colab with the links below, or with the **Open in Colab** badge at the top of each notebook.
- **Or run** them on the [ECMWF Data Store Service (DSS) JupyterHub](https://confluence.ecmwf.int/pages/viewpage.action?pageId=462526111): log in at <https://jupyterhub.ecmwf.int> with your ECMWF account, choose the **ECMWF Data Store Service** environment, clone this repository (`https://github.com/ecmwf-training/2027-c3s-mooc.git`) with the **Git** menu or a terminal, and open the notebook in `content/module-8/`. earthkit and cdsapi are already installed there.

## Module 8: Advanced use of climate data and C3S tools

| Notebook | Learning time | Run in Colab |
|---|---|---|
| Monthly temperature threshold climatologies from ERA5 | ~30 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ecmwf-training/2027-c3s-mooc/blob/main/content/module-8/temperature_monthly_thresholds_climatology.ipynb) |
| Zimbabwe droughts and maize: 2015/16 and 2023/24 | ~90 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ecmwf-training/2027-c3s-mooc/blob/main/content/module-8/zimbabwe_drought_maize_food_security.ipynb) |
| Visualising the Fire Weather Index (FWI) for the European State of the Climate | ~60 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ecmwf-training/2027-c3s-mooc/blob/main/content/module-8/visualising-fwi-for-esotc.ipynb) |

## Repository structure

```text
content/
  index.md                  landing page of the Jupyter Book
  module-8/
    <name>.ipynb            original notebooks, to run yourself (opened in Colab)
    <name>_solved.ipynb     solved notebooks with all outputs, shown in the Jupyter Book
environment.yml             Python environment to run the notebooks locally
myst.yml                    Jupyter Book configuration and table of contents
```

The original and solved versions of each notebook differ only in their title, the *Running this notebook* cell and the saved outputs. Please keep them in sync when you change a notebook.

## Contributing

To add notebooks for another module of the course, or to change an existing notebook, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Build the book locally

Create a conda/mamba environment for building Jupyter Books:

```sh
conda create -y -n jupyter-build -c conda-forge python=3.12
conda activate jupyter-build
conda install "jupyter-book>=2,<3"
```

Then build and render the book:

```sh
jupyter book clean
jupyter book build
jupyter book start
```

The book shows the outputs saved in the solved notebooks; it does not run them.
