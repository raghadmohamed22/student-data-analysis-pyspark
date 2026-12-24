# Student Performance Analysis with PySpark

A hands-on project to learn distributed data analysis using **PySpark** and **SparkSession** in **Google Colab** on `student_performance_updated_1000.csv`.

## What It Does
- Initializes a `SparkSession` and loads the CSV with `inferSchema=True`.
- Audits missing values (`NULL`) in `FinalGrade` and creates `clean_df`.
- Filters high achievers (`FinalGrade >= 80`), computes total vs. valid counts, and calculates average `FinalGrade`.
- Selects `Name` and `FinalGrade`, then exports filtered output to `filtered_students/` (`coalesce(1)`, `overwrite`).

## Files
- `StudentDataAnalysis.ipynb` — Code and outputs
- `student_performance_updated_1000.csv` — Dataset
- `filtered_students/` — Exported CSV (`part-*.csv`)
- `screenshots_report.pdf` — Execution screenshots

## Run in Colab
1. Open the notebook and upload the CSV to `Files` (runtime storage resets on disconnect).
2. Run all cells (`Runtime > Run all`).
