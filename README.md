# 📚 Student Performance Analysis

A data analysis project exploring academic performance patterns across 1,000 students. Using Python, pandas, NumPy, and Matplotlib, the project performs a complete EDA pipeline — from data quality checks through univariate and bivariate analysis to group-based comparisons — to understand how demographic and socioeconomic factors relate to student scores in math, reading, and writing.

---

## 📁 Project Structure

```
student-performance-analysis/
│
├── StudentsPerformance.csv               # Raw dataset (1,000 students, 8 columns)
└── student_performance_analysis.ipynb   # Full analysis notebook (EDA + visualizations)
```

---

## 📊 Dataset

| Property | Value |
|---|---|
| Source | `StudentsPerformance.csv` |
| Records | 1,000 students |
| Features | 8 (5 categorical + 3 numerical) |
| Missing Values | None |
| Duplicates | None |

### Features

| Feature | Type | Description |
|---|---|---|
| `gender` | Categorical | Female / Male |
| `race/ethnicity` | Categorical | Groups A through E |
| `parental level of education` | Categorical | From some high school to master's degree |
| `lunch` | Categorical | Standard or free/reduced |
| `test preparation course` | Categorical | Completed or none |
| `math score` | Numerical | Score out of 100 |
| `reading score` | Numerical | Score out of 100 |
| `writing score` | Numerical | Score out of 100 |

### Score Summary

| Subject | Mean | Std | Min | Max |
|---|---|---|---|---|
| Math | 66.1 | 15.2 | 0 | 100 |
| Reading | 69.2 | 14.6 | 17 | 100 |
| Writing | 68.1 | 15.2 | 10 | 100 |

---

## 🔍 Notebook Walkthrough

### `student_performance_analysis.ipynb`

The notebook follows a structured analysis pipeline with conclusions written after each step.

**1. Data Loading & Structure**
- Loaded CSV into a pandas DataFrame
- Verified shape (1,000 rows × 8 columns), data types, and non-null counts

**2. Data Quality Checks**
- Confirmed zero missing values across all columns
- Confirmed zero duplicate rows
- Validated score ranges (all between 0–100)
- Inspected categorical columns for label consistency — no anomalies found

**3. Descriptive Statistics**
- Summary stats (mean, std, min/max, quartiles) for all three score columns
- Value counts for all five categorical columns

**4. Feature Engineering**
- Created `total_score`: sum of math + reading + writing scores
- Created `avg_score`: mean of the three subject scores
- These derived features are used throughout the rest of the analysis

**5. Univariate Analysis**
- Overlapping histograms showing score distributions across all three subjects
- Boxplots comparing medians, spreads, and outliers per subject

**6. Bivariate Analysis**
- Scatter plot: Reading vs. Writing scores — strong positive relationship
- Scatter plot: Math vs. Reading scores — moderate positive relationship

**7. Group-Based Performance Analysis**
- Average scores computed and compared across four demographic groups:
  - Gender
  - Lunch type
  - Test preparation course completion
  - Parental level of education
- Bar charts visualize average score per group for each factor

**8. Correlation Analysis**
- Correlation matrix across math, reading, writing, total, and average scores
- Visualized as a color-mapped heatmap

**9. Summary & Conclusions**
- Auto-generated key findings printed programmatically
- Final written interpretation consolidating all insights

---

## 📈 Key Findings

- **Reading and writing** are most strongly correlated — students who excel in one almost always excel in the other.
- **Female students** outperform male students on average overall, though male students score slightly higher in math.
- **Standard lunch** students score notably higher than free/reduced lunch students — a proxy for socioeconomic status.
- **Test preparation course** completion is consistently associated with higher scores across all subjects.
- **Parental education level** shows a clear positive trend: higher parental education correlates with higher student scores.
- All three subjects are strongly intercorrelated, suggesting that academic performance tends to be consistent across subjects rather than subject-specific.

---

## ⚙️ How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib
```

### Steps

1. Place `StudentsPerformance.csv` in the same folder as the notebook.
2. Open `student_performance_analysis.ipynb` in Jupyter.
3. Run all cells from top to bottom.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | All visualizations |
| Jupyter Notebook | Interactive analysis environment |
