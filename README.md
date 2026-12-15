<div align="center">

![SpaceX Data Science Capstone — end-to-end analysis](docs/media/hero.svg)

**IBM Data Science Professional Certificate · Falcon 9 launch analysis**

[Research workflow](#research-workflow) · [Notebook index](#notebook-index) · [Reproduce the analysis](#reproduce-the-analysis) · [Interactive dashboard](https://github.com/TheRealDataBoss/spacex-dash-dashboard)

`Python` · `Jupyter` · `SQL` · `Folium` · `Plotly Dash` · `Machine learning`

</div>

---

## Research question

Which observable launch characteristics are associated with Falcon 9 first-stage landing outcomes, and how can the historical observations be transformed into an exploratory classification workflow?

This capstone organizes the analytical process into acquisition, preparation, exploration, visualization and modeling. The notebooks preserve the original educational work rather than presenting the analysis as an operational forecasting system.

## Research workflow

```mermaid
flowchart LR
    A["API collection"] --> C["Data wrangling"]
    B["Web scraping"] --> C
    C --> D["Exploratory analysis"]
    D --> E["Geographic analysis"]
    D --> F["Interactive dashboard"]
    D --> G["Classification"]
```

## Notebook index

| Stage | Notebook or artifact | Purpose |
|---|---|---|
| 01 · Acquisition | [API data collection](jupyter-labs-spacex-data-collection-api.ipynb) | Retrieve launch records |
| 01 · Acquisition | [Web scraping](jupyter-labs-webscraping.ipynb) | Gather supplementary information |
| 02 · Preparation | [Data wrangling](labs-jupyter-spacex-Data-wrangling.ipynb) | Prepare analysis inputs |
| 03 · Exploration | [SQL analysis](jupyter-labs-eda-sql-coursera_sqllite.ipynb) | Query mission and launch characteristics |
| 03 · Exploration | [EDA and visualization](edadataviz.ipynb) | Examine relationships in the data |
| 04 · Geography | [Map-generation exercises](Exercise-Generating-Maps-in-Python.ipynb) | Geographic visualization |
| 04 · Geography | [Launch-site analysis](lab_jupyter_launch_site_location.ipynb) | Spatial exploration |
| 05 · Interaction | [Dashboard notebook](Revenue%20Data%20and%20Building%20a%20Dashboard.ipynb) | Dashboard development exercise |
| 05 · Interaction | [Dash application](dash_app/README_dash.md) | Local interactive launch-record dashboard |
| 06 · Modeling | [Machine learning prediction](SpaceX_Machine%20Learning%20Prediction_Part_5.ipynb) | Classification and evaluation |

## Reproduce the analysis

Start by reviewing the notebook index in order. GitHub renders notebooks for inspection; running them locally requires a Jupyter environment and the dependencies and data sources used by the relevant notebook.

```bash
git clone https://github.com/TheRealDataBoss/spacex-capstone.git
cd spacex-capstone
python -m pip install jupyterlab
jupyter lab
```

Install additional libraries required by each notebook in an isolated environment. Some acquisition steps may require internet access. Historical remote data and package versions can change; a fully locked end-to-end reproduction is not established by this repository.

The standalone dashboard can be run from [dash_app/](dash_app/) using the instructions in its [README](dash_app/README_dash.md).

## Data and evaluation boundaries

- The source material is historical launch data, not a live launch feed.
- [spacex_launch_geo.csv](spacex_launch_geo.csv) is retained as a geographic analysis artifact.
- Descriptive patterns should not be interpreted as causal effects.
- Model performance should be interpreted in the context of each notebook's data preparation and evaluation protocol. No new performance figures are asserted here.

> [!NOTE]
> This README is an evidence-oriented navigation layer for the existing capstone. Notebook execution and outputs were not changed or independently rerun as part of the documentation redesign.

## Explore the companion project

[**SpaceX Launch Analytics Dashboard**](https://github.com/TheRealDataBoss/spacex-dash-dashboard) packages the interactive Dash application as a focused repository with its bundled dataset and descriptive site-level summary.

---

<div align="center">
<sub>THE REAL DATA BOSS &nbsp; / &nbsp; RESEARCH WORKFLOW &nbsp; / &nbsp; IBM CAPSTONE</sub>
</div>
