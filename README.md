# Meteorological Data Quality Assessment

## Authors

- Araz Karimi
- Agnese Maciasa
- Kreete Suve

## 1. Project Overview

This project focuses on the quality assessment and analysis of meteorological observations collected from weather stations across Estonia over the period **1991–2025**.

Reliable meteorological data are essential for weather analysis, climate research, and further statistical or machine-learning applications. However, observational datasets may contain suspicious values, missing observations, inconsistencies, and measurement errors. These issues can affect the reliability of subsequent analyses and predictions.

The main focus of this project is therefore to investigate the quality of the meteorological observations, identify suspicious data, and develop quality-control rules that can help assess the reliability of the measurements. In addition, clustering and regression methods are used to explore the spatial distribution of weather stations and investigate the possibility of predicting selected meteorological variables.

## 2. Motivation and Goals

The motivation for this project is the importance of having reliable meteorological observations before using them for further analysis. Identifying suspicious measurements and understanding the structure of the data are important steps in preparing a dataset for scientific and machine-learning applications.

The main goals are:

1. **Data preparation:** Organise and prepare the meteorological observations for analysis, including handling the original data structure and converting the data into a more convenient format.
2. **Data quality assessment:** Investigate the observations, identify suspicious values, and develop quality-control rules for checking meteorological measurements.
3. **Station clustering:** Group meteorological observation stations according to their geographical locations using WGS84 geodesic distances and complete-linkage hierarchical clustering, with a distance threshold of 120 km.
4. **Regression analysis:** Predict the following day’s mean air temperature and snow depth at each station.
5. **Model evaluation:** Compare the regression models using appropriate evaluation metrics and a chronological division of the data.

The data quality assessment is the central part of the project, while clustering and regression provide additional spatial and predictive analyses.

## 3. Dataset

The project uses meteorological observations from **25 Estonian weather stations** covering the years **1991–2025**.

The original dataset is organised in long format, where each observation represents a measured meteorological element for a particular station and date. The dataset includes information such as:

- Weather station name
- Year, month, and day of measurement
- Measured value
- Meteorological element name
- Measurement unit

For the regression analysis, the data are also organised into a wide format, where each row represents a station and date, and different meteorological variables are stored in separate columns.

## 4. Methodology

### 4.1. Data Preparation and Quality Assessment

The notebook converts the long-format observations to one row per station and date. It checks for duplicate records, counts missing measurements by variable and station, and identifies gaps between the first and last reported dates for each station and variable.

The following checks flag observations for review.

- **Consistency and range checks.** Daily minimum, mean and maximum temperatures should fall in that order. A separate check flags a daily mean more than 4 °C from the midpoint of the minimum and maximum. The notebook also compares mean wind speed with the maximum gust and checks physical bounds, including non-negative precipitation and snow depth.
- **Seasonal checks.** The notebook compares mean air temperature with the same station’s historical values for that calendar day. A second check uses a 15-day window centred on the calendar day to identify unusual values across all 11 weather variables.
- **Spatial and temporal checks.** The spatial check compares each observation’s seasonal Z-score with the median score for its cluster on the same day. The temporal check flags unusually large changes between consecutive days at the same station.

### 4.2. Geographical Clustering of Weather Stations

The weather stations are grouped according to their geographical locations.

The clustering procedure uses:

- **Coordinate reference system:** WGS84
- **Distance calculation:** Geodesic distance
- **Clustering algorithm:** Hierarchical agglomerative clustering
- **Linkage method:** Complete linkage
- **Distance threshold:** 120 km

At the 120 km threshold, the 25 stations form seven clusters. The quality checks use these groups to compare observations from nearby stations. The forecasting models use averages calculated across all stations and across three western coastal stations.

### 4.3. Regression Analysis

Three regression models are used to predict the next day's meteorological measurements:

- K-Nearest Neighbours (KNN)
- Random Forest Regressor
- Support Vector Regression (SVR) with a polynomial kernel

Each model is trained separately to forecast **daily mean air temperature (°C)** and **snow depth at 06:00 UTC (cm)** for the next day. The notebook also checks precipitation during quality assessment and calculates a separate mean baseline for it.

Each target uses 11 numerical inputs derived from its own measurements and the forecast date.

| Inputs | How they are calculated |
|---|---|
| Station history (5) | The target variable measured 1, 2 and 3 calendar days before the forecast date, plus its 7-day and 30-day rolling means. |
| Regional observations (3) | The previous day’s all-station mean, its change from one day earlier, and the previous day’s mean for Ristna, Vilsandi and Sõrve. |
| Seasonal information (3) | The station’s usual value for the forecast date, estimated from training years, plus sine and cosine terms for the forecast day of the year. |

The notebook drops rows with a missing input or target and standardises the inputs using the training data. It assigns observations to the following periods by **forecast date**.

| Training | Validation | Test |
|---|---|---|
| 1991–2015 | 2016–2020 | 2021–2025 |

For each model and target, the notebook selects the settings with the lowest validation root mean squared error (RMSE). Polynomial SVR uses a reproducible sample of up to 15,000 training rows. The selected models are evaluated on all complete test rows for their target. The mean baseline predicts the training-period average and is evaluated on a random sample of up to 20,000 test rows with an observed target.

The notebook reports mean absolute error (MAE), RMSE and the coefficient of determination (R²). It also evaluates how well the forecasts identify days with a mean temperature at or below 0 °C and days with at least 1 cm of snow. For each event, it reports accuracy, area under the ROC curve (AUC) and equitable threat score (ETS).

**Test results.** Polynomial SVR had the lowest test RMSE for temperature, and Random Forest had the lowest for snow depth.

| Forecast target | Model | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| Daily mean air temperature | Polynomial SVR | 1.4631 °C | 1.9620 °C | 0.9467 |
| Snow depth at 06:00 UTC | Random Forest | 0.5274 cm | 1.5189 cm | 0.9468 |

## 5. Repository Structure and Files

The following files are used in the project workflow:

| File | Description |
|---|---|
| `Data cleaning and quality assessment and Regression analysis.ipynb` | Jupyter notebook containing the data preparation, quality checks, station clustering, model training and evaluation. |
| `1991 - 2025.csv` | Original meteorological dataset in long format. |
| `estonia_station_distances_clusters.xlsx` | Source of the WGS84 station distance matrix on the `Geodesic_km` sheet. Used when regenerating the clusters. |
| `table.csv` | Cluster assignments produced by the clustering cell and read by the quality-assessment and regression sections. |
| `Estonia_Meteorological_Wide.csv` | Station-by-date dataset written by the preparation cell and read by the regression section. |
| `README.md` | Project description, methodology, file explanations, and instructions for reproducing the analysis. |

## 6. How to Reproduce the Analysis

To repeat the analysis, follow these steps.

### Step 1: Clone the repository

```bash
git clone https://github.com/kreetesu/meteorological-data-quality-assessment.git
cd meteorological-data-quality-assessment
```

### Step 2: Install the required Python packages

```bash
python -m pip install jupyterlab pandas numpy matplotlib seaborn scipy scikit-learn openpyxl
```

### Step 3: Open the notebook and prepare the input files

Place `1991 - 2025.csv` alongside the notebook. Supply either the existing `table.csv` or the station distance workbook listed above. Open the notebook from the project directory with the following command.

```bash
jupyter lab "Data cleaning and quality assessment and Regression analysis.ipynb"
```

If you need to generate `table.csv`, first run the station-clustering code cell near the end of the notebook. It reads the distance matrix and writes the cluster table used by earlier cells.

### Step 4: Prepare the weather data and run the quality checks

When starting from the raw CSV, skip the opening cell that reads `Estonia_Meteorological_Wide.csv`. Start with the next cell, which reads the raw data and creates the wide CSV. Continue through the quality-assessment cells to inspect missing data, consistency violations, seasonal anomalies and comparisons with nearby stations.

### Step 5: Run the forecasts and examine the results

Under **MODELS**, run the preparation and baseline cell, followed by the model-training cell. Run the figure-export cell and the final comparison-table cell in the same session. If you already have `table.csv`, you can skip the clustering cell between them.

| Output | Contents |
|---|---|
| `Estonia_ML_Model_Results_Temperature_Snow.xlsx` | Test metrics for each trained model, the validation tuning log, and station-level predictions with dates and observed values. |
| `Baseline_vs_Machine_Learning_Comparison.xlsx` | Test MAE, RMSE and R² for the mean baseline and all three models, for both forecast targets. |
| `graphs/rmse_r2_comparison.png` | RMSE and R² for temperature and snow-depth forecasts. |
| `graphs/actual_vs_predicted_svr.png` | Observed versus predicted values for polynomial SVR on both targets. |

The quality-assessment cells also export workbooks for the temperature midpoint, calendar-day Z-score, seasonal Z-score and spatial checks.

## 7. Tools and Technologies

The project uses the following tools and technologies:

- **Python** – Main programming language.
- **Pandas** – Data loading, transformation, and manipulation.
- **NumPy** – Numerical operations.
- **Matplotlib and Seaborn** – Data visualisation.
- **JupyterLab** – Running the analysis notebook.
- **SciPy** – Complete-linkage hierarchical clustering.
- **Scikit-learn** – Machine-learning models, preprocessing, and evaluation.
- **OpenPyXL** – Excel file export.

## 8. Conclusion

This project investigates the quality of meteorological observations from Estonian weather stations over the period 1991–2025. Its main contribution is the examination of suspicious meteorological measurements and the development of quality-control rules. Geographical clustering provides additional information about the spatial distribution of weather stations, while the regression models predict next-day mean air temperature and snow depth.

Together, these analyses provide a workflow for preparing, assessing, and further analysing meteorological observation data.
