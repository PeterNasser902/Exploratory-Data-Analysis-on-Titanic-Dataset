# Exploratory Data Analysis on Titanic Dataset

## Project Overview
This project explores the famous Titanic dataset to uncover survival patterns among passengers. The analysis focuses on cleaning, preprocessing, and visualizing the data to identify key factors influencing survival.

## Steps Performed
- Imported and explored the dataset using **Pandas, NumPy**.
- Handled missing values:
  - Filled missing `Age` with median age.
  - Filled missing `Embarked` with mode.
  - Dropped the `Cabin` column due to excessive missing data.
- Converted categorical variables (`Sex`, `Embarked`) into category data types.
- Conducted exploratory analysis to identify survival trends across passenger class, gender, and age.

## Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn

## Key Insights
- Female passengers and younger age groups had higher survival rates.
- First-class passengers were more likely to survive compared to third-class passengers.
