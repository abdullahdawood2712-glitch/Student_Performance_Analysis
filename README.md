# Student Performance Analysis

## Purpose
Analyze university student performance (attendance, study hours, assignment,
quiz and final marks), visualize it, and prepare the data for a future
Pass/Fail machine learning task. No model is trained in this project.

## Tools / Libraries
Python 3, Pandas, Matplotlib, Scikit-learn

## Features
- 18-student dataset built as a Pandas DataFrame with basic statistics
- Five charts: line, vertical bar, horizontal bar, scatter, histogram
- Interpretation of results (top/bottom students, low attendance, trends)
- `Pass` column (Final_Marks >= 60 -> 1), feature matrix `X`, target `y`
- Train/test split (75/25, random_state=42) with verification

## How to Run
```bash
pip install pandas matplotlib scikit-learn
python student_performance_analysis.py
```
Charts are saved in the `images/` folder.

## Output
Running the script prints the dataset, statistics, Pass/Fail labels and the
train/test split sizes in the terminal, and saves 5 PNG charts to `images/`.
Author: abdullah dawood
