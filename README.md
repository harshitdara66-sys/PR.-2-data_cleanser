# Patient Health Records \| Data Cleaning & Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Project](https://img.shields.io/badge/Project-Portfolio%20%7C%20Learning-informational)

A reproducible Python data-cleaning and exploratory analysis project
using a synthetic patient health records dataset. The notebook
demonstrates data profiling, missing-value imputation, IQR-based outlier
analysis, BMI feature engineering, and visual exploration.

> **Data notice:** This project uses synthetic educational data. It
> contains no real patient records and is not intended for diagnosis,
> clinical use, or medical decision-making.

------------------------------------------------------------------------

## 1. Business / Project Context

Real-world analytics workflows begin with data quality. Missing
observations, extreme values, inconsistent distributions, and raw
numeric fields can make analysis harder to interpret.

This project applies a beginner-friendly, documented cleaning workflow
to patient health indicators and prepares additional information for
exploratory analysis.

## 2. Project Objectives

-   Understand the structure and quality of a tabular dataset.
-   Inspect dimensions, column names, data types, duplicates, and
    descriptive statistics.
-   Identify missing values by column.
-   Impute numerical values with the mean and categorical values with
    the mode.
-   Detect potential outliers using the Interquartile Range (IQR).
-   Review distributions with boxplots.
-   Apply IQR-bound capping to selected numerical features.
-   Create a categorical BMI feature.
-   Explore disease-risk distribution and numeric correlations.

## 3. Dataset Overview

**Dataset file:** `patient_health_records_dataset.csv`\
**Notebook:** `data_ cleanser.ipynb`\
**Dataset size:** 100 records × 9 original columns.

  Column             Data type          Description
  ------------------ ------------------ -----------------------------------
  `patient_id`       Categorical / ID   Patient record identifier
  `age`              Numeric            Age in years
  `gender`           Categorical        Gender category
  `region`           Categorical        Region category
  `bmi`              Numeric            Body Mass Index
  `blood_pressure`   Numeric            Blood pressure measurement
  `cholesterol`      Numeric            Cholesterol measurement
  `glucose`          Numeric            Glucose measurement
  `disease_risk`     Binary             Dataset target indicator (0 or 1)

The notebook adds `bmi_category` as an engineered feature.

## 4. Technology Stack

  Tool / Library     Purpose
  ------------------ ----------------------------------------------------
  Python             Programming language
  Pandas             Data loading, inspection, cleaning, transformation
  NumPy              Numerical operations
  Matplotlib         Plotting
  Seaborn            Statistical visualization
  Jupyter Notebook   Interactive workflow

## 5. Workflow

``` text
Load Dataset
     ↓
Initial Data Profiling
     ↓
Missing-Value Analysis
     ↓
Simple Imputation
     ↓
IQR Outlier Detection
     ↓
Outlier Visualization & Capping
     ↓
BMI Category Feature Engineering
     ↓
Exploratory Data Visualization
```

### 5.1 Data Profiling

The notebook uses common Pandas methods to inspect the data:

``` python
df.head()
df.tail()
df.shape
df.columns
df.dtypes
df.duplicated().sum()
df.info()
df.describe()
```

### 5.2 Missing-Value Analysis

``` python
df.isnull().sum()
```

The original dataset contains missing observations in `age`, `gender`,
`region`, `bmi`, `cholesterol`, and `glucose`.

### 5.3 Simple Imputation

Numerical columns are filled with their mean:

``` python
df['age'] = df['age'].fillna(df['age'].mean())
df['bmi'] = df['bmi'].fillna(df['bmi'].mean())
df['cholesterol'] = df['cholesterol'].fillna(df['cholesterol'].mean())
df['glucose'] = df['glucose'].fillna(df['glucose'].mean())
```

Categorical columns are filled with their mode:

``` python
df['gender'] = df['gender'].fillna(df['gender'].mode()[0])
df['region'] = df['region'].fillna(df['region'].mode()[0])
```

Verify the result:

``` python
df.isnull().sum()
```

### 5.4 Outlier Detection -- IQR Method

For each selected numeric feature:

-   `Q1` = 25th percentile
-   `Q3` = 75th percentile
-   `IQR` = `Q3 - Q1`
-   Lower bound = `Q1 - 1.5 × IQR`
-   Upper bound = `Q3 + 1.5 × IQR`

``` python
cols = ['age', 'bmi', 'blood_pressure', 'cholesterol', 'glucose']

for col in cols:
    Q1 = df[col].quantile(0.25)
    Q3 = df[col].quantile(0.75)
    IQR = Q3 - Q1

    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR

    outliers = df[(df[col] < lower) | (df[col] > upper)]
    print(col, "Outliers:", len(outliers))
```

### 5.5 Outlier Visualization and Treatment

Boxplots are used to visually inspect potential extreme values. The
notebook then applies IQR-bound capping to the selected numerical
columns.

Example:

``` python
df[col] = df[col].clip(lower, upper)
```

An IQR outlier is a statistical flag, not automatically an error.
Extreme healthcare-related measurements should be investigated before
being capped or removed.

### 5.6 BMI Category -- Feature Engineering

The notebook derives a category from BMI using `pandas.cut()`:

  BMI range          Category
  ------------------ -------------
  Below 18.5         Underweight
  18.5 to below 25   Normal
  25 to below 30     Overweight
  30 and above       Obese

``` python
df['bmi_category'] = pd.cut(
    df['bmi'],
    bins=[0, 18.5, 25, 30, np.inf],
    labels=['Underweight', 'Normal', 'Overweight', 'Obese'],
    right=False
)
```

### 5.7 Exploratory Visualization

The notebook includes visual analysis such as:

-   Boxplots for numerical feature distributions.
-   A count plot for `disease_risk`.
-   A correlation heatmap for numerical columns.

These charts help explore distributions and relationships; correlation
does not establish causation.

## 6. Repository Structure

``` text
patient-health-records-data-cleaning/
│
├── data_ cleanser.ipynb
├── patient_health_records_dataset.csv
└── README.md
```

## 7. Setup and Execution

### Prerequisites

-   Python 3.x
-   Jupyter Notebook or JupyterLab

### Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd patient-health-records-data-cleaning
```

### Run the notebook

Keep the CSV file in the same folder as the notebook. Update the
notebook's machine-specific CSV path to a relative path:

``` python
df = pd.read_csv("patient_health_records_dataset.csv")
```

Launch Jupyter:

``` bash
jupyter notebook
```

Open `data_ cleanser.ipynb` and run the cells in order.

## 8. Key Skills Demonstrated

-   Python for data analysis
-   Data inspection and profiling
-   Data quality assessment
-   Missing-value handling
-   Mean and mode imputation
-   Statistical outlier detection with IQR
-   Outlier capping
-   Feature engineering with `pd.cut()`
-   Exploratory data analysis
-   Data visualization with Matplotlib and Seaborn

## 9. Limitations and Responsible Use

-   The dataset is synthetic and small; results should not be
    generalized to real populations.
-   Mean imputation is sensitive to extreme values. Median or
    model-based approaches may be more appropriate for some datasets.
-   IQR thresholds are heuristics and do not prove that a value is
    erroneous.
-   Capping changes the original measurements and should be justified
    and documented.
-   BMI bands are general screening categories, not a medical diagnosis.
-   `disease_risk` is a supplied binary field, not a clinically
    validated prediction outcome. This project does not train or
    validate a medical prediction model.

## 10. Potential Enhancements

-   Compare mean, median, and model-based imputation.
-   Add before-and-after data-quality and outlier summaries.
-   Compare feature distributions before and after capping.
-   Add automated data-validation checks.
-   Export the cleaned dataset as a separate file.
-   Add a documented analysis report and reproducibility checklist.

## Author

**Harshit Dara**\
Aspiring Data Analyst \| Python \| SQL \| Pandas \| NumPy \| Data
Visualization

------------------------------------------------------------------------

*Built as a hands-on data analytics portfolio project.*
