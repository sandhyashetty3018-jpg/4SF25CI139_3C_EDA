# EDA and Feature Engineering – Google Play Store Dataset

## 1. Project Overview

This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering using the Google Play Store Apps dataset.

The main objective is to understand app-related information, clean the dataset, identify useful patterns through visualizations and create new meaningful features.

## 2. Dataset Information

- **Dataset Name:** Google Play Store Apps
- **File Name:** `googleplaystore.csv`
- **Domain:** Mobile Applications
- **Original Dataset:** 10,841 rows and 13 columns
- **Cleaned Dataset:** 10,357 rows and 13 columns
- **Final Dataset:** 10,357 rows and 23 columns

### Dataset Source

[Google Play Store Dataset – GitHub](https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv)

The dataset contains information such as app name, category, rating, reviews, size, installations, type, price, content rating and last updated date.

## 3. Tools and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Tasks Performed

### Task 1: Dataset Selection and Understanding
- Selected the Google Play Store dataset.
- Loaded the dataset using Pandas.
- Examined rows, columns, data types and sample records.
- Checked statistical information and memory usage.

### Task 2: Data Quality Assessment and Cleaning
- Identified missing values and duplicate records.
- Handled missing values.
- Removed duplicate records.
- Corrected data types and inconsistent values.
- Detected outliers using the IQR method.

### Task 3: Exploratory Data Analysis
- Performed univariate analysis.
- Performed bivariate analysis.
- Performed multivariate analysis.
- Created histograms, bar charts, scatter plots and a correlation heatmap.
- Identified and documented 10 observations.

### Task 4: Feature Engineering
Created 10 new features:

1. Update_Year
2. Update_Month
3. Days_Since_Latest_Update
4. Is_Paid
5. Review_Category
6. Install_Category
7. Rating_Category
8. Reviews_Per_Install
9. Category_Average_Rating
10. App_Name_Length

The final processed dataset was saved as `processed_googleplaystore.csv`.

### Task 5: Final Analysis and Conclusion
- Summarised the analysis findings.
- Verified the final dataset dimensions.
- Checked missing values and duplicate records.
- Documented assumptions and limitations.
- Presented the final conclusion.

## 5. Final Dataset Results

| Description | Result |
|---|---:|
| Original rows | 10,841 |
| Cleaned rows | 10,357 |
| Original columns | 13 |
| New features created | 10 |
| Final columns | 23 |
| Final missing values | 0 |
| Final duplicate rows | 0 |

## 6. Project Files

- `EDA_and_Feature_Engineering.ipynb` – Complete Python notebook containing all five tasks.
- `googleplaystore.csv` – Original dataset.
- `processed_googleplaystore.csv` – Cleaned dataset with 10 new features.
- `README.md` – Project description and documentation.

## 7. Conclusion

The Google Play Store dataset was successfully explored, cleaned and analysed using Python. Different visualizations were used to identify patterns and relationships in the data. Ten meaningful features were created to provide additional information about mobile applications. The final processed dataset was saved as a CSV file for further analysis.
