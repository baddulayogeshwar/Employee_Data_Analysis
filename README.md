# Employee Data Cleaning & Exploratory Data Analysis

A reproducible exploratory data analysis (EDA) project using Python, Pandas, Matplotlib and Seaborn. The project examines an employee retention dataset, checks data quality, removes exact duplicate records, investigates potential outliers and creates visual summaries.

> **Project type:** Data cleaning and exploratory data analysis (EDA). This is not a machine-learning prediction model, so no predictive accuracy score is claimed.

## Project at a glance

| Metric | Verified result |
|---|---:|
| Original records | 4,653 |
| Columns | 9 |
| Exact duplicate rows identified | 1,889 |
| Records after exact-duplicate removal | 2,764 |
| Missing cells in the supplied source CSV | 0 |

The figures above were checked against the CSV files currently stored in this repository. Run the notebook to reproduce the checks.

## Objectives

- Inspect dataset structure, data types and summary statistics.
- Measure missing values and exact duplicate records.
- Remove exact duplicate rows without dropping legitimate observations based on statistical thresholds.
- Detect potential outliers in continuous fields using the interquartile range (IQR) method.
- Explore employee characteristics and the `LeaveOrNot` target/status field.
- Create and save seven visualizations.
- Export a cleaned CSV and a data-quality summary.

## Dataset

The source file is [`Employee.csv`](Employee.csv). It contains these nine fields:

| Column | Description |
|---|---|
| `Education` | Education category |
| `JoiningYear` | Year the employee joined |
| `City` | City category |
| `PaymentTier` | Encoded payment tier (not a salary amount) |
| `Age` | Employee age |
| `Gender` | Gender category |
| `EverBenched` | Whether the employee was ever benched |
| `ExperienceInCurrentDomain` | Experience in the current domain |
| `LeaveOrNot` | Binary leave-status field (0/1) |

**Interpretation note:** `PaymentTier` is a tier code, not a numeric salary. `LeaveOrNot` is treated as a coded status. Correlations involving encoded categories should be interpreted cautiously and do not establish causation.

## Data-cleaning approach

1. Load the original CSV and validate the expected columns.
2. Inspect shape, data types, missing values, and duplicate rows.
3. Apply a transparent missing-value strategy only if missing values are present.
4. Remove exact duplicate rows using all columns.
5. Use IQR bounds to flag potential outliers in `Age` and `ExperienceInCurrentDomain`.
6. Keep potential outliers unless investigation shows they are invalid; unusual values are not automatically data errors.
7. Export the cleaned dataset and quality report.

## Visualizations

The notebook generates and saves these charts in `visualizations/`:

| Chart | File |
|---|---|
| Employee age distribution | [age_distribution.png](visualizations/age_distribution.png) |
| Employee count by city | [city_distribution.png](visualizations/city_distribution.png) |
| Employees by joining year | [joining_year.png](visualizations/joining_year.png) |
| Leave-status distribution | [leave_status.png](visualizations/leave_status.png) |
| Gender distribution | [gender_distribution.png](visualizations/gender_distribution.png) |
| Experience distribution | [experience_distribution.png](visualizations/experience_distribution.png) |
| Numeric-feature correlation heatmap | [correlation_heatmap.png](visualizations/correlation_heatmap.png) |

### Age distribution
![Employee age distribution](visualizations/age_distribution.png)

### Employee distribution by city
![Employee distribution by city](visualizations/city_distribution.png)

### Employees by joining year
![Employees by joining year](visualizations/joining_year.png)

### Leave-status distribution
![Employee leave status](visualizations/leave_status.png)

### Gender distribution
![Employee gender distribution](visualizations/gender_distribution.png)

### Experience distribution
![Experience distribution](visualizations/experience_distribution.png)

### Correlation heatmap
![Correlation heatmap](visualizations/correlation_heatmap.png)

## Repository structure

```text
Employee_Data_Analysis/
├── Employee.csv
├── cleaned_employee_data.csv
├── Employee_Data_Analysis.ipynb
├── requirements.txt
├── README.md
├── data_quality_summary.csv
└── visualizations/
    ├── age_distribution.png
    ├── city_distribution.png
    ├── joining_year.png
    ├── leave_status.png
    ├── gender_distribution.png
    ├── experience_distribution.png
    └── correlation_heatmap.png
```

## Run the project locally

### 1. Clone the repository

```bash
git clone https://github.com/baddulayogeshwar/Employee_Data_Analysis.git
cd Employee_Data_Analysis
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use the VS Code terminal with Command Prompt:

```bat
.venv\Scripts\activate.bat
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
python -m jupyter notebook
```

Open `Employee_Data_Analysis.ipynb` and run the cells from top to bottom. Keep `Employee.csv` in the repository root so the notebook can find it.

## Outputs

Running the notebook creates or refreshes:

- `cleaned_employee_data.csv` — cleaned tabular data.
- `data_quality_summary.csv` — before/after row counts and data-quality checks.
- `visualizations/*.png` — seven saved charts.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Author

**Baddula Yogeshwar**  
B.Tech — Computer Science and Engineering (Data Science)

[GitHub profile](https://github.com/baddulayogeshwar)
