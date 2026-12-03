# Household Electricity Power Consumption Analysis

## 1. Project Overview

This project focuses on analyzing real-world household electricity consumption data to understand electricity usage patterns, statistical relationships and consumption behaviour.

The analysis mainly focuses on **Global Active Power** and applies data preprocessing, Exploratory Data Analysis (EDA), statistical analysis, vector and matrix operations, probability, sampling techniques and the Central Limit Theorem.

## 2. Problem Statement

Household electricity consumption varies across different times of the day and depends on various electrical measurements.

This project explores electricity consumption patterns, identifies relationships between electrical variables and applies statistical techniques to derive meaningful insights from real-world household electricity data.

## 3. Project Objectives

- Analyze household electricity consumption patterns.
- Perform data cleaning and preprocessing.
- Apply descriptive statistics and Exploratory Data Analysis.
- Understand relationships between electrical variables using correlation and covariance.
- Perform vector and matrix operations.
- Calculate probabilities for different electricity consumption levels.
- Analyze sampling distributions for different sample sizes.
- Demonstrate the Central Limit Theorem (CLT).
- Identify meaningful insights from household electricity consumption.

## 4. Dataset Description

**Dataset:** Individual Household Electric Power Consumption

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

| Description | Details |
|---|---|
| Observations | 2,075,259 |
| Original Features | 9 |
| Recording Frequency | One-minute intervals |
| Main Variable | Global Active Power |
| Data Type | Time-series household electricity data |

### Important Features

- Date and Time
- Global Active Power
- Global Reactive Power
- Voltage
- Global Intensity
- Sub Metering 1
- Sub Metering 2
- Sub Metering 3

**Note:** The original CSV dataset is not included in this repository because its file size exceeds GitHub's standard 100 MB individual file limit. Download it from the UCI source above before running the notebook.

## 5. Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 6. Project Methodology

### Step 1: Data Collection
Collected the household electricity consumption dataset from the UCI Machine Learning Repository.

### Step 2: Data Loading and Inspection
Loaded the dataset using Pandas and examined its dimensions, data types, statistical summaries and initial records.

### Step 3: Data Preprocessing
- Identified 25,979 missing observations.
- Checked duplicate records; no duplicates were found.
- Handled missing values using forward filling.
- Combined Date and Time into a Datetime feature.
- Extracted Year, Month, Day, Hour and Day of Week.
- Standardized numerical features using StandardScaler.

### Step 4: Exploratory Data Analysis
Analyzed the distribution, mean, median, standard deviation, outliers and electricity consumption patterns across different time periods.

### Step 5: Vector and Matrix Analysis
Performed vector representation, matrix representation, transpose, matrix multiplication, correlation analysis and covariance analysis.

### Step 6: Probability Analysis
Calculated empirical probabilities for electricity consumption exceeding 2 kW, exceeding 3 kW and falling between 0.5 kW and 2 kW.

### Step 7: Sampling Analysis
Generated repeated random samples with sample sizes of 30 and 100 and compared their sampling distributions.

### Step 8: Central Limit Theorem
Demonstrated how the sampling distribution of the sample mean becomes more concentrated around the population mean as sample size increases.

## 7. Key Findings and Results

### Electricity Consumption Statistics

| Metric | Result |
|---|---:|
| Mean | 1.086 kW |
| Median | 0.598 kW |
| Standard Deviation | 1.053 kW |
| Minimum | 0.076 kW |
| Maximum | 11.122 kW |

### Important Observations

1. Global Active Power follows a right-skewed distribution, indicating that most observations have relatively low consumption.

2. Global Active Power has an extremely strong positive correlation with Global Intensity (approximately 0.9989).

3. Global Active Power has a moderate negative correlation with Voltage (approximately -0.396).

4. Average electricity consumption is highest around 20:00 (8 PM), at approximately 1.887 kW.

5. Saturday has the highest average electricity consumption among the days of the week.

### Probability Analysis

| Event | Probability |
|---|---:|
| Consumption above 2 kW | 14.75% |
| Consumption above 3 kW | 6.05% |
| Consumption between 0.5 and 2 kW | 38.45% |

### Sampling and CLT Results

The project generated 500 random samples for each sample size.

| Metric | Sample Size 30 | Sample Size 100 |
|---|---:|---:|
| Mean of sample means | 1.089 kW | 1.090 kW |
| Standard deviation of sample means | 0.194 | 0.112 |

The results demonstrate that increasing sample size reduces the variability of sample means.

## 8. Real-World Applications

- Understanding household electricity usage patterns.
- Identifying periods of high electricity consumption.
- Supporting better household energy management.
- Estimating consumption using statistical sampling.
- Understanding relationships between electrical measurements.

## 9. How to Run the Project

### Prerequisites
- Python 3
- Jupyter Notebook
- Required Python libraries

### Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd household-electricity-power-consumption-analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Download the dataset from the UCI Machine Learning Repository and place `household_power_consumption.csv` in the same directory as the notebook.

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Household_power_compsumption_analysis.ipynb` and run the cells sequentially.

## 10. Conclusion

This project demonstrates how Data Science and statistical techniques can be applied to real-world household electricity consumption data.

Through preprocessing, exploratory analysis, mathematical operations, probability and sampling techniques, meaningful patterns and relationships were identified.

The Central Limit Theorem experiment further demonstrated how larger sample sizes provide more stable estimates of the population mean.

---

## Author

**B.Tech – Computer Science and Engineering**

GitHub: https://github.com/veerareddy9989