# CS4503 — Experiment 3(A): Statistical Analysis Using Diabetes Datasets (Univariate Analysis)

**Course:** CS4503 — Data Analytics and Visualization
**Institution:** Chennai Institute of Technology (Autonomous)

## Aim
To analyze the UCI Diabetes dataset and the Pima Indians Diabetes dataset using univariate
statistical methods, including Frequency, Mean, Median, Mode, Variance, Standard Deviation,
Skewness, and Kurtosis.

## Software Requirements
- Python 3.13.2
- Jupyter Notebook 7.3.2 (optional, for interactive runs)

## Repository Structure
```
3A-diabetes-univariate-analysis/
├── README.md
├── requirements.txt
├── univariate_analysis.py
└── data/
    ├── uci_diabetes.csv
    └── pima_diabetes.csv
```

## Datasets
- `data/uci_diabetes.csv` — UCI Diabetes dataset (medical predictor variables + Outcome).
- `data/pima_diabetes.csv` — Pima Indians Diabetes dataset (health attributes + Outcome).

Both datasets contain the following columns:
`Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, Outcome`

> Note: The CSVs included here are synthetically generated to mirror the statistical
> characteristics (means/standard deviations) of the datasets used in the CIT DAV lab
> manual, so the script runs end-to-end out of the box. Swap in your own
> `uci_diabetes.csv` / `pima_diabetes.csv` (same column names) if you have the
> original files.

## Setup
```bash
python -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage
```bash
python univariate_analysis.py
```

This will:
1. Load both datasets.
2. Compute Mean, Median, Mode, Variance, Standard Deviation, Skewness, and Kurtosis
   for `Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age`.
3. Print the resulting statistics tables to the console.
4. Save the results as `uci_diabetes_univariate_stats.csv` and
   `pima_diabetes_univariate_stats.csv`.

## Result
The univariate analysis of the UCI Diabetes and Pima Indians Diabetes datasets reveals
differences in central tendency, dispersion, and distribution. Variations in skewness and
kurtosis indicate differences in data patterns between the datasets.
