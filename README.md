
# Analysis of Permanent Emigration of the Romanian Population (1990-2024)

---

## Project Overview

This project was initially developed to explore and visualize the evolution and territorial distribution of permanent emigration from Romania between 1990 and 2024.

The initial objective was to transform official demographic data into an interactive Tableau dashboard, providing insights into historical migration trends, regional disparities, and the main destination countries of Romanian emigrants.

The project was subsequently extended with a spatial econometric analysis focusing on permanent emigration rates in 2024, investigating their relationship with selected socio-economic indicators and spatial dependence across Romanian counties.

The project consists of two main analytical components:

- **Descriptive Analysis (1990–2024):** data preprocessing in Python and interactive visualization in Tableau.
- **Spatial Econometric Analysis (2024):** exploratory spatial data analysis and spatial econometric modeling in Python.

## 1. Descriptive Analysis and Interactive Visualization (1990–2024)

### Interactive Dashboard (Tableau)

An interactive Tableau dashboard was developed to explore the evolution and territorial distribution of permanent emigration from Romania over more than three decades.

The dashboard provides several analytical perspectives:

- historical evolution of permanent emigration between 1990 and 2024,
- territorial distribution of permanent emigration across Romanian counties,
- regional disparities in permanent emigration rates,
- identification of the main destination countries of Romanian emigrants.

Dashboard features:

- dynamic year filter,
- interactive county-level map,
- historical,
- regional comparative visualizations,
- top destination country.

**[👉 View the Dashboard on Tableau Public](https://public.tableau.com/app/profile/vlad.pirvan/viz/PermanentEmigrationfromRomania1990-2024/Dashboard1?publish=yes)**

![Dashboard Preview](tableau_dashboard/Dashboard.png)

### Data Sources

The descriptive analysis is based on official demographic data obtained from:

- National Institute of Statistics (INS / TEMPO Online),
- Demographic Yearbook of Romania (2024).

The datasets cover the period 1990–2024 and provide information on permanent emigration, population, territorial distribution, and destination countries.

### Data Processing (Python)

The raw datasets were processed and transformed using Python in Jupyter Notebook to build the analytical foundation for the Tableau dashboard.

Main preprocessing operations included:

- cleaning and standardizing historical datasets,
- handling historical data inconsistencies,
- aggregating county-level data into regional indicators,
- calculating permanent emigration rates per 1,000 inhabitants,
- standardizing destination country names,
- restructuring datasets for interactive visualization,
- exporting processed datasets to Excel format.

Libraries used:

- Pandas
- NumPy

### Geographic Data Preparation (GIS)

Romanian county shapefiles were downloaded from [geo-spatial.org](https://geo-spatial.org/) and processed using GeoDa.

Unnecessary geographic attributes were removed, and the refined shapefile was integrated with the processed demographic datasets in Tableau using county codes as the common key.

### Main Findings

The descriptive analysis highlights:

- substantial changes in permanent emigration over the analyzed period,
- significant territorial disparities across Romanian counties and regions,
- relatively high permanent emigration rates in the Moldova region in recent years,
- Italy, Germany, and Spain among the main destination countries.

---

## 2. Spatial Econometric Analysis (2024)

### Research Objective

Following the descriptive analysis and the identification of territorial disparities in permanent emigration, the project was extended to investigate the spatial structure of the phenomenon in detail.

The spatial econometric analysis focuses on permanent emigration rates in 2024 and examines their relationship with selected socio-economic indicators while accounting for spatial dependence between neighboring counties.

The analysis is based on a cross-sectional dataset covering 42 territorial units (41 Romanian counties and Bucharest Municipality).

### Socio-Economic Variables and Data Sources

The spatial econometric dataset includes the following variables:

| Variable | Description | Data Source |
|---|---|---|
| `Emigration_rate_2024` | Permanent emigration rate per 1,000 inhabitants | INS / TEMPO Online (POP309A, POP105A) |
| `IMIGEXPER` | Composite index measuring the intensity and diversity of local migration experience, based on the 2002 and 2011 population censuses | Dumitru Sandu (2022), Contributors.ro |
| `LHDI_2018` | Local Human Development Index (2018), weighted by locality population at county level | Dumitru Sandu (2022) Contextul comunitar-regional al autorecenzării la Recensământul Populației și Locuințelor 2022 |
| `SALARY_2024` | Average monthly nominal net salary in RON (2024) | INS / TEMPO Online (FOM106E) |

The selection of the migration experience index and the Local Human Development Index was informed by the research of Dumitru Sandu:
- Sandu, D. (2020). [Actualizarea indicelui dezvoltării umane locale: de ce, cum și cu ce rezultate](https://doi.org/10.13140/RG.2.2.34113.68965).
- Sandu, D. (2022). [Contextul comunitar-regional al autorecenzării la Recensământul Populației și Locuințelor 2022] (https://www.researchgate.net/publication/359488775_Contextul_comunitar-regional_al_autorecenzarii_la_Recensamantul_Populatiei_si_Locuintelor_2022).
- Sandu, D. (2023). [Emigrarea definitivă de dată recentă: de unde și de ce?](https://www.academia.edu/105522513/Emigrarea_definitiva_de_data_recenta_de_unde_si_de_ce).

The permanent emigration rate was logarithmically transformed for econometric modeling.

### Spatial Data Preparation (Python)

The socio-economic dataset was integrated with Romanian county shapefiles using GeoPandas.

Main operations included:

- loading and inspecting geographic and socio-economic datasets,
- merging geographic and socio-economic data,
- validating spatial geometries and coordinate reference systems,
- constructing choropleth maps using the Natural Breaks classification method,
- constructing a Queen contiguity spatial weights matrix,
- applying row standardization to the spatial weights.

### Spatial Statistical and Econometric Methods

The spatial analysis was implemented entirely in Python using GeoPandas and the PySAL ecosystem.

Methods used:

- Global Moran's I,
- permutation-based statistical significance testing,
- Ordinary Least Squares (OLS),
- Spatial Autoregressive Model (SAR / Spatial Lag Model),
- Lagrange Multiplier and Robust Lagrange Multiplier tests,
- multicollinearity diagnostics (VIF),
- heteroskedasticity and normality tests,
- spatial autocorrelation analysis of regression residuals,

**[👉 View the Spatial Econometric Analysis Notebook](spatial_model/spatial_model.ipynb)**

### Exploratory Spatial Data Analysis (ESDA)

Global Moran's I was calculated for permanent emigration rates and the selected socio-economic indicators.

Statistical significance was evaluated using 999 random permutations.

| Variable | Moran's I | Pseudo p-value |
|---|---:|---:|
| Permanent emigration rate | 0.3818 | 0.001 |
| Migration experience | 0.1973 | 0.011 |
| Local Human Development Index | 0.3354 | 0.001 |
| Average salary | 0.0692 | 0.170 |

The results indicate significant positive spatial autocorrelation in permanent emigration rates, migration experience, and local human development.

### Econometric Modeling and Model Comparison

An Ordinary Least Squares regression model was initially estimated as a baseline specification.

The presence of significant spatial autocorrelation in the OLS residuals and the results of the Lagrange Multiplier diagnostic tests supported the selection of a Spatial Autoregressive Model (SAR).

| Metric | OLS | SAR |
|---|---:|---:|
| Log-likelihood | -32.750 | -26.378 |
| AIC | 73.499 | 62.755 |
| BIC | 80.450 | 71.444 |
| Residual Moran's I | 0.2148 | 0.0259 |

The estimated spatial autoregressive coefficient (rho = 0.5967) indicates significant positive spatial dependence in the dependent variable.

The SAR model provides a better fit according to log-likelihood, AIC, and BIC, while substantially reducing residual spatial autocorrelation.

### Main Findings

Key results of the spatial econometric analysis include:

- significant positive spatial autocorrelation in permanent emigration rates,
- a positive association between migration experience and permanent emigration rates,
- a negative association between local human development and permanent emigration rates,
- a positive association between average salary and permanent emigration rates after controlling for the other included variables,
- significant spatial dependence across Romanian counties,
- improved model fit after accounting for spatial dependence,
- a substantial reduction in residual spatial autocorrelation using the Spatial Lag Model,
- spatial spillovers associated with the selected socio-economic indicators.

The estimated relationships represent statistical associations rather than causal effects.

The complete methodology, statistical results, diagnostic tests, spatial impact estimates, visualizations, and interpretations are available in the spatial analysis notebook.

---

## Repository Structure

```text
├── data/
│   ├── raw/
│   ├── processed/
│   └── shapefiles/
│    
│
├── notebooks_processing/
│
├── spatial_model/
│   ├── Counties.zip
│   ├── socio-economic_data.xlsx
│   └── spatial_analysis.ipynb
│
├── tableau_dashboard/
│   ├── Permanent Emigration from Romania 1990-2024.twbx
│   └── Dashboard.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Folder Description

### [data/](data/)

Contains the datasets used in the descriptive analysis and interactive dashboard.

- [`raw/`](data/raw/) → original datasets obtained from INS / TEMPO Online and the 2024 Demographic Yearbook.
- [`processed/`](data/processed/) → processed Excel datasets obtained after data cleaning and transformation in Python.
- [`shapefiles/`](data/shapefiles/) → Romanian county shapefiles used for geographic visualizations in Tableau.

### [notebooks_processing/](notebooks_processing/)

Contains Jupyter Notebook files used for:

- data cleaning,
- preprocessing,
- data aggregation,
- variable construction,
- preparation of datasets for the Tableau dashboard.

### [spatial_model/](spatial_model/)

Contains:

- [`Counties.zip`](spatial_model/Counties.zip) – Romanian county shapefiles,
- [`socio-economic_data.xlsx`](spatial_model/socio-economic_data.xlsx) – county-level socio-economic dataset,
- [`spatial_analysis.ipynb`](spatial_model/spatial_analysis.ipynb) – complete spatial statistical and econometric analysis.

### [tableau_dashboard/](tableau_dashboard/)

Contains:

- the Tableau packaged workbook (`.twbx`),
- [dashboard preview image](tableau_dashboard/Dashboard.png) used in the README.

---

## Project Setup

The spatial econometric analysis was successfully executed using **Python 3.13.7** in an isolated virtual environment on Windows.

### Files

- [`requirements.txt`](requirements.txt)  
  Contains the exact versions of the Python packages installed in the virtual environment used for the spatial econometric analysis.

- [`.gitignore`](.gitignore)  
  Specifies files and folders ignored by Git, including virtual environments, Python cache files, and temporary notebook files.

### Python Environment Setup

It is recommended to use Python 3.13.7 and create a virtual environment.

Run the following commands from the root directory of the repository.

Create the virtual environment:

```powershell
python -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required Python packages:

```powershell
python -m pip install -r requirements.txt
```

Verify package dependency consistency:

```powershell
python -m pip check
```

Expected output:

```text
No broken requirements found.
```

### Running the Spatial Analysis

1. Extract the [`Counties.zip`](spatial_model/Counties.zip) archive located in the `spatial_model/` directory, preserving the folder structure required by the notebook.
2. Open [`spatial_analysis.ipynb`](spatial_model/spatial_analysis.ipynb).
3. Select the virtual environment as the Python kernel.
4. Execute all notebook cells.

The spatial analysis notebook was successfully executed from start to finish, and package dependency consistency was verified using `pip check`.

## Main Technologies Used

### Data Processing

- Python
- Jupyter Notebook
- Pandas
- NumPy

### Geographic and Spatial Analysis

- GeoDa
- GeoPandas
- Matplotlib
- Mapclassify
- Libpysal
- ESDA
- Spreg

### Data Visualization 

- Tableau

## Future Improvements

Possible future extensions:

- spatial panel data econometric models,
- integration of additional socio-economic indicators,
- sensitivity analysis using alternative spatial weights matrices,
- investigation of changes in spatial migration patterns over time,
- predictive migration analysis.
