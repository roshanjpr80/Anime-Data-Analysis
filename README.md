# Anime Data Analysis & Feature Engineering

## Project Overview

This project focuses on **Data Cleaning, Exploratory Data Analysis (EDA), and Feature Engineering** on an Anime dataset using Python and Pandas.

The main objective is to transform raw anime data into meaningful features that can be used for:

- Data Analysis
- Machine Learning
- Recommendation Systems
- Data Visualization
- Statistical Analysis

# Features

- Data Cleaning
- Missing Value Handling
- Duplicate Removal
- Episode Extraction
- Airing Time Extraction
- Feature Engineering
- Score Categorization
- Episode Categorization
- Duration Calculation
- Start Year & End Year Extraction
- Anime Age Calculation
- Episode Density Calculation
- Score per Episode
- Exploratory Data Analysis (EDA)
- GroupBy Analysis
- Statistical Summary

# Data Cleaning

The project performs:

- Removing duplicates
- Handling missing values
- Resetting index
- Data type conversion
- String preprocessing
- Data validation

# Feature Engineering

## Episode Feature

Extracts:

```
TV (64 eps)
        ↓

64
```

Creates:

- Episodes

---

## Time Feature

Extracts:

```
Apr 2009 - Jul 2010
```

Creates:

- Time

---

## Date Features

Generated:

- Start Date
- End Date
- Start Year
- End Year

---

## Duration Feature

Calculates:

```
Duration Months

Start Date
      ↓

End Date
      ↓

Total Months
```

---

## Episode Category

Creates:

| Episodes | Category |
| -------- | -------- |
| 1-12     | Short    |
| 13-50    | Medium   |
| 50+      | Long     |

---

## Score Category

| Score | Category  |
| ----- | --------- |
| 9+    | Excellent |
| 8-9   | Good      |
| 7-8   | Average   |
| <7    | Low       |

---

# Exploratory Data Analysis

Performed analysis includes:

- Dataset Shape
- Data Types
- Missing Values
- Duplicate Values
- Score Distribution
- Episode Distribution
- Average Score
- Maximum Score
- Longest Running Anime
- Correlation Analysis
- GroupBy Analysis
