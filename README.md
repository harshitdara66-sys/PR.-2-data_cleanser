# Patient Health Records -- Data Cleaning & Exploratory Data Analysis

A practical Python data-cleaning project that demonstrates how to
inspect, clean, transform, and visualize a synthetic patient health
records dataset using **Pandas, NumPy, Matplotlib, and Seaborn**.

## Project Overview

This project works with patient-level health indicators and a binary
disease-risk target. The notebook follows a reproducible
data-preparation workflow: initial profiling, missing-value treatment,
IQR-based outlier detection and capping, BMI category creation, and
exploratory visualizations.

The dataset is synthetic and intended for educational and portfolio
demonstration purposes only. It is not real patient information and must
not be used for clinical decisions.

## Objectives

-   Inspect dataset dimensions, columns, data types, and summary
    statistics.
-   Identify duplicate records and missing values.
-   Impute missing numerical values using the mean.
-   Impute missing categorical values using the mode.
-   Detect potential outliers using the Interquartile Range (IQR)
    method.
-   Visualize numerical distributions with boxplots.
-   Cap detected extreme values using lower and upper IQR bounds.
-   Engineer a BMI category feature.
-   Explore the distribution of the disease-risk target.
-   Examine numerical relationships using a correlation heatmap.

## Dataset Description

The notebook reads `patient_health_records_dataset.csv`.

  Column             Description
  ------------------ --------------------------------------------
  `patient_id`       Unique patient identifier
  `age`              Patient age in years
  `gender`           Patient gender
  `region`           Region of residence
  `bmi`              Body Mass Index
  `blood_pressure`   Systolic blood pressure
  `cholesterol`      Cholesterol level
  `glucose`          Fasting glucose level
  `disease_risk`     Binary target: 0 = Low Risk, 1 = High Risk

The notebook creates an additional feature, `bmi_category`, from `bmi`.

## Tools & Technologies

-   **Python** -- core programming language
-   **Pandas** -- data loading, inspection, cleaning, and transformation
-   **NumPy** -- numerical operations
-   **Matplotlib** -- plotting
-   **Seaborn** -- statistical visualizations
-   **Jupyter Notebook** -- interactive development environment

## Project Workflow

### 1. Load the Dataset

Load the CSV file into a Pandas DataFrame.

### 2. Initial Data Profiling

Inspect sample records, dataset shape, column names, data types,
duplicate count, DataFrame information, and descriptive statistics.

### 3. Missing-Value Analysis

Use `isnull().sum()` to inspect missing values by column.

### 4. Simple Imputation

-   Numerical columns (`age`, `bmi`, `cholesterol`, `glucose`): fill
    missing values with the column mean.
-   Categorical columns (`gender`, `region`): fill missing values with
    the most frequent category (mode).

### 5. Outlier Detection Using IQR

For each selected numerical column, calculate: - `Q1`: 25th percentile -
`Q3`: 75th percentile - `IQR`: `Q3 - Q1` - Lower bound:
`Q1 - 1.5 × IQR` - Upper bound: `Q3 + 1.5 × IQR`

Values outside these bounds are flagged as potential outliers.

### 6. Outlier Visualization

Use Seaborn boxplots to inspect the selected numerical columns.

### 7. Outlier Handling

Apply `clip()` to cap values below the lower IQR bound or above the
upper IQR bound.

### 8. BMI Category -- Feature Engineering

Create `bmi_category` using `pandas.cut()` with the notebook's
configured categories: - Underweight - Normal - Overweight - Obese

### 9. Exploratory Data Visualization

-   Countplot of `disease_risk`
-   Correlation heatmap for numerical columns

## Repository Structure

``` text
patient-health-records-data-cleaning/
│
├── data_cleanser.ipynb
├── patient_health_records_dataset.csv
└── README.md
```

Keep the notebook and CSV dataset in the same project directory, or
update the CSV path in the notebook to match your local setup.

## Getting Started

### Prerequisites

Install Python 3.x and Jupyter Notebook.

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd patient-health-records-data-cleaning
```

### 2. Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Place the dataset

Ensure `patient_health_records_dataset.csv` is available in the project
directory.

### 4. Update the dataset path

In the notebook, replace the machine-specific path:

``` python
df = pd.read_csv("/Users/dara/Downloads/patient_health_records_dataset.csv")
```

with a portable relative path:

``` python
df = pd.read_csv("patient_health_records_dataset.csv")
```

### 5. Launch Jupyter Notebook

``` bash
jupyter notebook
```

Open `data_ cleanser.ipynb` and run the cells from top to bottom.

## Key Python Techniques Demonstrated

``` python
# Check missing values
df.isnull().sum()

# Mean imputation
df['age'] = df['age'].fillna(df['age'].mean())

# Mode imputation
df['gender'] = df['gender'].fillna(df['gender'].mode()[0])

# IQR bounds
q1 = df['bmi'].quantile(0.25)
q3 = df['bmi'].quantile(0.75)
iqr = q3 - q1

lower = q1 - 1.5 * iqr
upper = q3 + 1.5 * iqr

# Cap values
df['bmi'] = df['bmi'].clip(lower, upper)

# Create BMI categories
df['bmi_category'] = pd.cut(
    df['bmi'],
    bins=[0, 18.5, 25, 30, np.inf],
    labels=['Underweight', 'Normal', 'Overweight', 'Obese']
)
```

## Notes & Limitations

-   Mean and mode imputation are simple baseline techniques; the most
    appropriate method depends on the data and analysis objective.
-   IQR flags statistical extremes, not necessarily incorrect
    measurements. In healthcare-related data, investigate unusual values
    before capping or removing them.
-   IQR capping changes extreme observations and may affect downstream
    analysis.
-   BMI categories are general screening groupings and are not a medical
    diagnosis.
-   The notebook is an educational data-cleaning exercise, not a
    validated clinical risk model.
-   The notebook currently reads the CSV from a machine-specific
    absolute path; update it as described above before sharing or
    running it on another computer.

## Future Improvements

-   Add a before-and-after data-quality summary.
-   Compare mean and median imputation.
-   Record the number of outliers before and after capping.
-   Add distribution plots before and after cleaning.
-   Export the cleaned dataset to a separate CSV file.
-   Add a reproducible validation checklist and automated tests.

## Author

**Harshit Dara**\
Data Analytics \| Python \| Pandas \| NumPy \| Data Visualization

------------------------------------------------------------------------

If you find this project useful, feel free to ⭐ the repository.
