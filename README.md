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
4. **Regression analysis:** Apply machine-learning regression models to predict selected meteorological variables for the following day.
5. **Model evaluation:** Compare the regression models using appropriate evaluation metrics and a chronological division of the data.

The data quality assessment is the central part of the project, while clustering and regression provide additional spatial and predictive analyses.

## 3. Dataset

The project uses meteorological observations from Estonian weather stations covering the years **1991–2025**.

The original dataset is organised in long format, where each observation represents a measured meteorological element for a particular station and date. The dataset includes information such as:

- Weather station name
- Year, month, and day of measurement
- Measured value
- Meteorological element name
- Measurement unit

For the regression analysis, the data are also organised into a wide format, where each row represents a station and date, and different meteorological variables are stored in separate columns.

## 4. Methodology

### 4.1. Data Preparation and Quality Assessment

The first stage involves preparing the meteorological observations for quality assessment. The data are organised, examined, and checked for suspicious measurements.

Statistical and spatial information is used to investigate unusual observations and develop quality-control rules. The purpose is to identify values that may require further investigation rather than automatically assuming that every unusual measurement is incorrect.

The results of this stage provide an overview of suspicious observations and support the development of quality-control procedures for meteorological data.

### 4.2. Geographical Clustering of Weather Stations

The weather stations are grouped according to their geographical locations.

The clustering procedure uses:

- **Coordinate reference system:** WGS84
- **Distance calculation:** Geodesic distance
- **Clustering algorithm:** Hierarchical agglomerative clustering
- **Linkage method:** Complete linkage
- **Distance threshold:** 120 km

This approach groups stations based on geographical proximity and provides station cluster information that can also be used in the regression analysis.

### 4.3. Regression Analysis

Three regression models are used to predict the next day's meteorological measurements:

- K-Nearest Neighbours (KNN)
- Random Forest Regressor
- Support Vector Regression (SVR) with a polynomial kernel

The prediction targets are:

- Average temperature
- Snow depth
- Precipitation

The models use previous meteorological observations, including lagged values from previous days, together with calendar and station-related features.

The data are divided chronologically into three subsets:

- 70% training data
- 15% validation data
- 15% test data

The validation data are used for model selection, while the test data are used for the final evaluation. A mean-prediction baseline is also included as a reference for assessing whether the machine-learning models provide an improvement over a simple prediction strategy.

The models are evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between predicted and observed values.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving more weight to larger errors.
- **R² (Coefficient of Determination):** Measures how much of the variation in the target variable is explained by the model.

## 5. Repository Structure and Files

The following files are used in the project workflow:

| File | Description |
|---|---|
| `1991 - 2025.csv` | Original meteorological dataset in long format. |
| `Estonia_Meteorological_Wide.csv` | Meteorological dataset transformed into wide format, with separate columns for different weather variables. Used as input for the regression analysis. |
| `table.csv` | Contains the geographical cluster assignments of the weather stations, including cluster IDs and station names. |
| `README.md` | Project description, methodology, file explanations, and instructions for reproducing the analysis. |

The Python analysis scripts should also be included in the repository. They should contain the code for:

- Data preparation and quality assessment.
- Geographical clustering of weather stations.
- Regression modelling, baseline comparison, and model evaluation.

The regression workflow generates `Estonia_ML_Model_Results.xlsx`, which contains the model evaluation results.

**Note:** The repository currently displays only `README.md`. The data files, Python scripts, and generated results should be uploaded if the goal is to make the complete analysis reproducible by other users.

## 6. How to Reproduce the Analysis

To repeat the analysis, follow these steps.

### Step 1: Clone the repository

```bash
git clone https://github.com/kreetesu/meteorological-data-quality-assessment.git
cd meteorological-data-quality-assessment
```

### Step 2: Install the required Python packages

The analysis uses Python and common data science and machine-learning libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

Additional packages should be installed if they are imported by the clustering or quality-assessment scripts.

### Step 3: Prepare the input data

Place the original meteorological dataset, the wide-format dataset, and the station cluster table in the appropriate project directory.

The expected input files are:

- `1991 - 2025.csv`
- `Estonia_Meteorological_Wide.csv`
- `table.csv`

If the wide-format dataset or cluster table has not been generated yet, run the corresponding data preparation and clustering scripts first.

### Step 4: Run the quality assessment

Run the data preparation and quality-assessment code to inspect the observations, identify suspicious values, and generate the quality-control results.

### Step 5: Run the station clustering

Run the geographical clustering code to group the weather stations using WGS84 geodesic distances, complete linkage, and the 120 km threshold.

The resulting station cluster assignments are stored in `table.csv` and can be used in the regression workflow.

### Step 6: Run the regression analysis

Run the regression script to:

1. Load the wide-format meteorological dataset.
2. Add the station cluster information.
3. Prepare lagged meteorological features and next-day prediction targets.
4. Divide the data chronologically into training, validation, and test sets.
5. Train and evaluate the baseline, KNN, Random Forest, and polynomial-kernel SVR models.
6. Compare model performance using MAE, RMSE, and R².

### Step 7: Examine the results

After running the regression analysis, inspect the generated Excel file:

`Estonia_ML_Model_Results.xlsx`

It contains the evaluation results for comparing the regression models.

The quality-assessment and clustering outputs can also be examined to understand the identified suspicious observations and the geographical grouping of weather stations.

## 7. Tools and Technologies

The project uses the following tools and technologies:

- **Python** – Main programming language.
- **Pandas** – Data loading, transformation, and manipulation.
- **NumPy** – Numerical operations.
- **Matplotlib and Seaborn** – Data visualisation.
- **Scikit-learn** – Machine-learning models, preprocessing, clustering, and evaluation.
- **OpenPyXL** – Excel file export.

## 8. Conclusion

This project investigates the quality of meteorological observations from Estonian weather stations over the period 1991–2025. Its main contribution is the examination of suspicious meteorological measurements and the development of quality-control rules. Geographical clustering provides additional information about the spatial distribution of weather stations, while regression models explore the prediction of selected meteorological variables.

Together, these analyses provide a workflow for preparing, assessing, and further analysing meteorological observation data.
