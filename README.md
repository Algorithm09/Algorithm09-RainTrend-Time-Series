# Shiroro Rainfall Trend Analysis Using the Mann-Kendall Test 🌧️

A Python-based climate data analysis project focused on investigating historical rainfall patterns and identifying statistically significant monotonic trends in Shiroro, Niger State, Nigeria.

The project applies the **Mann-Kendall non-parametric statistical test** to historical monthly rainfall observations to determine whether rainfall exhibits significant increasing or decreasing trends over time.

Using Python's data analysis and visualization libraries, the study explores monthly rainfall behaviour, evaluates statistical significance, and provides insights into historical rainfall variability.

---

## 🎯 Project Objectives

- Analyze historical rainfall data from Shiroro.
- Investigate monthly rainfall patterns across the study period.
- Identify statistically significant increasing or decreasing rainfall trends.
- Apply the Mann-Kendall non-parametric statistical test to all 12 calendar months.
- Evaluate trend significance using p-values and Z-statistics.
- Visualize historical rainfall behaviour and statistical findings.
- Explore the implications of rainfall trends for agricultural and water resource management.

---

## 🚀 Key Features

- **Data Cleaning & Preprocessing:** Automated extraction, cleaning, restructuring, and normalization of historical rainfall data from Excel spreadsheets.
- **Exploratory Data Analysis (EDA):** Investigated historical rainfall variations and monthly patterns using statistical visualizations.
- **Mann-Kendall Trend Analysis:** Applied the non-parametric Mann-Kendall test independently to all 12 months.
- **Statistical Significance Testing:** Evaluated trend significance using p-values and standardized Z-statistics at a 5% significance level.
- **Trend Identification:** Classified monthly rainfall trends according to their direction and statistical significance.
- **Data Visualization:** Used Matplotlib and Seaborn to communicate rainfall patterns and statistical results.

---

## 📊 Dataset Overview

The project uses historical monthly rainfall data from Shiroro, Niger State, Nigeria.

| Dataset Property | Description |
|---|---|
| Study Area | Shiroro, Niger State, Nigeria |
| Climate Variable | Rainfall |
| Temporal Resolution | Monthly |
| Original Data Structure | Annual records with 12 monthly columns |
| Historical Observations | 42 annual records |
| Restructured Observations | 504 monthly records |
| Monthly Variables | January – December |

The original dataset was cleaned and transformed from a wide-format structure into a chronological monthly format for statistical analysis.

---

## 🔬 Methodology

### 1. Data Cleaning and Preprocessing

Historical rainfall data was imported and prepared for statistical analysis.

The preprocessing workflow involved:

- Importing rainfall records from Excel.
- Removing unnecessary columns and structural rows.
- Renaming monthly columns for consistency.
- Converting rainfall observations into numerical formats.
- Checking for missing values.
- Restructuring the dataset for monthly analysis.

### 2. Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand historical rainfall behaviour.

This included:

- Monthly rainfall time-series visualizations.
- Examination of rainfall variability.
- Comparison of monthly rainfall patterns.
- Statistical visualizations using Matplotlib and Seaborn.

### 3. Mann-Kendall Trend Analysis

The Mann-Kendall test is a non-parametric statistical method used to identify monotonic trends in time-series data.

It determines whether observations exhibit a statistically significant increasing or decreasing trend over time.

The test was independently applied to rainfall observations for all 12 calendar months.

**Hypotheses:**

- **Null Hypothesis (H₀):** There is no monotonic trend in the rainfall observations.
- **Alternative Hypothesis (H₁):** A monotonic trend exists in the rainfall observations.

A significance level of 0.05 was adopted.

### 4. Statistical Significance Assessment

The p-values and standardized Z-statistics obtained from the Mann-Kendall test were used to evaluate the direction and statistical significance of monthly rainfall trends.

**Decision Rule:**

- p-value < 0.05: Statistically significant trend.
- p-value ≥ 0.05: No statistically significant trend.

---

## 📈 Key Findings

The Mann-Kendall analysis revealed statistically significant increasing rainfall trends in two months.

| Month | P-value | Trend Interpretation |
|---|---:|---|
| September | 0.0112 | Significant Increasing Trend |
| December | 0.000018 | Significant Increasing Trend |

The remaining ten months did not exhibit statistically significant monotonic trends at the 5% significance level.

**Major Observation:** September and December demonstrated statistically significant increasing rainfall trends in the historical Shiroro rainfall records.

These findings provide insights into monthly rainfall variability and potential implications for agricultural planning and water resource management.

---

## 🛠️ Technical Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Statistical Analysis | PyMannKendall |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Data Source Format | Microsoft Excel |

---

## ⚙️ Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/Algorithm09/Algorithm09-RainTrend-Time-Series.git

cd Algorithm09-RainTrend-Time-Series
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn pymannkendall openpyxl jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Analysis

Open `RainfallTrend.ipynb` and execute the notebook cells sequentially.

Ensure the rainfall dataset is available at the file path specified in the notebook.

---

## 🌍 Project Relevance

Understanding historical rainfall trends is important for:

- Agricultural planning and decision-making.
- Climate variability assessment.
- Water resource management.
- Hydrological studies.
- Rainfall monitoring and environmental analysis.
- Climate-informed agricultural development.

---
## 📊 Project Visualizations

### Historical Rainfall Analysis
![Rainfall Trend](images/Historical rainfall_trend.png)

### Mann-Kendall Trend Results
![Mann Kendall Results](images/monthly trend.png)

### Monthly Rainfall Correlation
![Correlation Heatmap](images/correlation heat map.png)
---
## 👨‍💻 Author

**Omofoma Matthew**

Agricultural and Bio-Resources Engineering | Data Science | AI & Machine Learning

GitHub: [Algorithm09](https://github.com/Algorithm09)

---

*This project was completed as part of an academic assignment to investigate historical rainfall patterns and statistically significant trends using Python-based data analysis.*
