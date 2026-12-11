# Student Performance Data Analysis and Missing Value Imputation

## 1. Project Overview

This project focuses on analysing student performance data and handling missing values using Python. Missing values were intentionally introduced in the `midterm_marks` column to study and compare different statistical imputation techniques.

## 2. Objectives

- Generate statistical measures such as Mean, Median, Minimum and Maximum.
- Perform Exploratory Data Analysis (EDA).
- Visualize the original and noisy datasets using different plots.
- Handle missing values using statistical imputation methods.
- Compare the results obtained from different imputation techniques.

## 3. Dataset Description

The dataset contains student academic performance information, including:

- Student ID
- Age and Gender
- Quiz Marks
- Assignment Details
- Midterm Marks
- Final Marks
- Previous GPA
- Lecture Attendance
- Lab Attendance

**Target Column:** `midterm_marks`

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 5. Statistical Analysis

The following statistical measures were calculated for both original and noisy datasets:

- Mean
- Median
- Minimum
- Maximum
- Standard Deviation

## 6. Data Visualization

The following visualizations were generated:

1. Histogram
2. Boxplot
3. KDE Plot
4. Violin Plot
5. ECDF Plot
6. Strip Plot
7. Mean Comparison Bar Chart
8. Imputation Error Boxplot

## 7. Missing Value Imputation

Four statistical imputation techniques were implemented:

| Method | Description |
|---|---|
| Mean Imputation | Replaces missing values with the mean |
| Median Imputation | Replaces missing values with the median |
| Minimum Imputation | Replaces missing values with the minimum |
| Maximum Imputation | Replaces missing values with the maximum |

## 8. Results and Comparison

The statistical measures and visualizations were compared before and after imputation to understand the impact of different techniques on the distribution of midterm marks.

Imputation accuracy was also evaluated by comparing the estimated values with the actual values from the original dataset.

## 9. Google Colab Notebook

[Open Google Colab Notebook]((https://colab.research.google.com/drive/1OIq4s3yKCIpYsozBKqNUXnRvI0TvcV78?usp=sharing))

## 10. Conclusion

This project demonstrates the importance of missing value handling in data preprocessing. Different statistical imputation methods were applied and compared to understand their effect on the dataset and their ability to estimate missing observations.

---

**Project developed using Python and Google Colab.**
