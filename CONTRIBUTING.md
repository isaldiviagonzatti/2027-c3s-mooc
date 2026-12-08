# Contributing

## Adding notebooks for another module

Notebooks for other modules of the course can be added to the same book. Changes to this repository are made through pull requests:

1. Fork this repository and clone your fork.
2. Add a folder `content/module-N/` (with `N` the module number) with your notebooks. Follow the same format as Module 8:
   - Provide each notebook in two versions: `<name>.ipynb` to run yourself, and `<name>_solved.ipynb` with all outputs saved. The book shows the saved outputs and does not run the notebooks.
   - Add a *Running this notebook* cell with an **Open in Colab** badge near the top of each notebook. The badge links to the original version, as `https://colab.research.google.com/github/ecmwf-training/2027-c3s-mooc/blob/main/content/module-N/<name>.ipynb`.
   - In the same cell, add the short steps to run the notebook on the [ECMWF DSS JupyterHub](https://confluence.ecmwf.int/pages/viewpage.action?pageId=462526111). You can copy the text of an existing notebook.
   - Add an *At a glance* cell after the *About* cell, with the estimated learning time, the Python level and the prerequisites.
   - Use filenames that describe the content (lowercase, no version numbers).
3. Add a section for the module to the `toc` in `myst.yml`, listing the `_solved` notebooks only.
4. Add a section with a card for each notebook to `content/index.md`, and a row for each notebook to the table at the top of the [README](README.md).
5. Add any new Python packages your notebooks need to `environment.yml`.
6. Check the book locally (see [Build the book locally](README.md#build-the-book-locally)) and follow the ECMWF [Jupyter Book template guidelines](https://ecmwf-training.github.io/jupyterbook-template/) for notebook structure and code style.
7. Open a pull request to `ecmwf-training/2027-c3s-mooc` and fill in the pull request template.

## Changing an existing notebook

The original and solved versions of each notebook differ only in their title, the *Running this notebook* cell and the saved outputs. When you change a notebook, make the same change in both versions, and re-run the solved version so that its outputs match the code.
