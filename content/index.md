# Understanding Climate Data: notebooks

This book contains the Jupyter notebooks of the [Understanding Climate Data](https://climate.copernicus.eu/online-course-understanding-climate-data) online course of the Copernicus Climate Change Service (C3S). The notebooks support the learning in the course, so enrol in the course for the context of each exercise.

## How to use the notebooks

Each notebook comes in two versions:

- **Solved version (this book).** All the code has already been run, so you can read the code, the explanations and the outputs (figures, tables and printed results) together, without running anything.
- **Original version (Google Colab).** To run the code yourself, click the **Open in Colab** badge at the top of each notebook. You only need a free Google account. To keep your own changes, use **File > Save a copy in Drive** once the notebook is open in Colab.
- **Original version (ECMWF DSS JupyterHub).** You can also run the notebooks on the [ECMWF Data Store Service JupyterHub](https://confluence.ecmwf.int/pages/viewpage.action?pageId=462526111) with your ECMWF account: log in at <https://jupyterhub.ecmwf.int>, choose the **ECMWF Data Store Service** environment, clone `https://github.com/ecmwf-training/2027-c3s-mooc.git` and open the notebook in `content/module-8/`.

Most notebooks download data from the Copernicus data stores, such as the [Climate Data Store (CDS)](https://cds.climate.copernicus.eu). For these you need a free ECMWF account and must accept the licence of each dataset. Each notebook explains the steps in its *Before you start* section.

## Module 8: Advanced use of climate data and C3S tools

::::{grid} 1 1 2 3

:::{card}
:header: Monthly temperature thresholds from ERA5
:link: ./module-8/temperature_monthly_thresholds_climatology_solved.ipynb
Count frost days, summer days and tropical nights at a location of your choice with ERA5 data.

**About 30 min · Python: beginner**
:::

:::{card}
:header: Zimbabwe droughts and maize
:link: ./module-8/zimbabwe_drought_maize_food_security_solved.ipynb
Link a C3S drought indicator to maize production, trade and prices in Zimbabwe in 2015/16 and 2023/24.

**About 90 min · Python: intermediate**
:::

:::{card}
:header: Fire Weather Index for the European State of the Climate
:link: ./module-8/visualising-fwi-for-esotc_solved.ipynb
Map and compare the number of days with high fire danger in 2022 with the 2016–2020 reference period over Europe, using the Fire Weather Index calculated by CEMS.

**About 60 min · Python: intermediate**
:::

::::
