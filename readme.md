
# Healthcare & Insurance Analysis Dashboard

## 1. Project Overview

The **Healthcare & Insurance Analysis Dashboard** is a data analytics project developed using Microsoft Power BI. The main purpose of this project is to analyse health insurance data and understand the factors that influence insurance charges.

The project focuses on customer demographics, age groups, BMI categories, smoking habits, geographical regions, number of children, and medical insurance charges.

Using interactive dashboards and data visualization, this project helps identify important patterns and insights related to healthcare insurance costs.

## 2. Project Objectives

The main objectives of this project are:

- Analyse the total number of insurance customers.
- Compare insurance charges between smokers and non-smokers.
- Understand the relationship between age and insurance charges.
- Analyse insurance charges based on gender.
- Study customer distribution across different age groups.
- Examine BMI categories and their impact on insurance costs.
- Identify regions and states with higher insurance charges.
- Analyse the relationship between the number of children and insurance charges.
- Understand customer risk patterns through data visualization.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Microsoft Excel | Dataset storage and inspection |
| Power Query | Data cleaning and transformation |
| DAX | Calculated columns and measures |
| CSV / Excel | Data source management |

## 4. Project Structure

The project contains the following files:

```text
Healthcare-Insurance-Analysis/
│
├── insurance.xlsx
├── 3 project.pbix
└── README.md
```

## 5. Dataset Description

**Dataset Name:** insurance.xlsx

The dataset contains healthcare insurance information about customers.

### Dataset Information

| Description | Details |
|---|---|
| Total Records | 1,338 |
| Total Columns | 14 |
| Unique Customer IDs | 1,337 |
| Geographical Coverage | 50 US States |
| Data Format | Excel (.xlsx) |

### Column Description

| Column Name | Description |
|---|---|
| age | Age of the customer |
| sex | Gender of the customer |
| bmi | Body Mass Index of the customer |
| children | Number of children/dependents |
| smoker | Smoking status of the customer |
| region | Geographical region |
| charges | Medical insurance charges |
| gender | Gender-related image URL used in the report |
| Group | Categorized customer age group |
| Age Group Sort | Numeric sorting column for age groups |
| Charges Range | Categorized insurance charge range |
| US State | US state assigned to the customer |
| BMI Category | Categorized BMI level |
| Customer ID | Unique customer identification number |

## 6. Data Categories

### Gender
- Male
- Female

### Smoking Status
- Smoker
- Non-Smoker

### Age Groups
- 18–25
- 26–35
- 36–45
- 46–55
- 56–64

### BMI Categories
- Underweight
- Normal
- Overweight
- Obese

### Geographical Regions
- Northeast
- Northwest
- Southeast
- Southwest

### Insurance Charges Range
- 0–5K
- 5K–10K
- 10K–15K
- 15K–20K
- 20K–30K
- 30K+

## 7. Data Cleaning and Preparation

The following data preparation activities are considered in the project:

- Checked the dataset structure and column names.
- Reviewed missing values.
- Checked duplicate records.
- Verified numerical and categorical data types.
- Created customer age groups.
- Categorized BMI values.
- Created insurance charge ranges.
- Prepared US state information for geographical analysis.
- Added customer IDs for identification.
- Prepared image URLs for gender-based report visuals.

### Data Quality Summary

| Data Quality Check | Result |
|---|---|
| Total Records | 1,338 |
| Missing Values | 0 |
| Duplicate Rows | 1 |
| Unique Customer IDs | 1,337 |
| Unique US States | 50 |

**Note:** The dataset contains one fully duplicated row. The duplicate should be reviewed before calculating customer-level metrics.

## 8. Key Business Calculations

The following measures can be used in Power BI for insurance analysis.

### Total Customers

```DAX
Total Customers = DISTINCTCOUNT('insurance'[Customer ID])
```

### Total Insurance Charges

```DAX
Total Charges = SUM('insurance'[charges])
```

### Average Insurance Charges

```DAX
Average Charges = AVERAGE('insurance'[charges])
```

### Total Smokers

```DAX
Total Smokers =
CALCULATE(
    COUNTROWS('insurance'),
    'insurance'[smoker] = "yes"
)
```

### Total Non-Smokers

```DAX
Total Non-Smokers =
CALCULATE(
    COUNTROWS('insurance'),
    'insurance'[smoker] = "no"
)
```

### Average Customer Age

```DAX
Average Age = AVERAGE('insurance'[age])
```

### Average BMI

```DAX
Average BMI = AVERAGE('insurance'[bmi])
```

## 9. Dashboard Analysis

The dashboard can provide insights into the following areas:

### 1. Customer Overview
- Total customers
- Total insurance charges
- Average insurance charges
- Customer distribution by gender

### 2. Smoking Analysis
- Smoker and non-smoker distribution
- Average charges of smokers
- Average charges of non-smokers
- Smoking status by region

### 3. Age Analysis
- Customer distribution by age group
- Insurance charges by age
- Age-wise customer segmentation
- Average charges across age groups

### 4. BMI Analysis
- BMI category distribution
- BMI versus insurance charges
- Customer distribution by BMI category

### 5. Regional Analysis
- Insurance charges by US state
- Average charges by region
- Customer distribution across regions
- Geographical insurance charge comparison

### 6. Insurance Charges Analysis
- Insurance charge distribution
- Top 10 highest insurance charges
- Charges by gender
- Charges by number of children

## 10. How to Run the Project

Follow these steps to access the Power BI dashboard:

1. Download the project files.
2. Install and open Microsoft Power BI Desktop.
3. Open the `3 project.pbix` file.
4. If required, update the Excel file path in Power Query.
5. Verify the dataset and data model.
6. Click on **Refresh** to update the data.
7. Explore the dashboard using available filters and interactive visuals.

## 11. Key Insights and Business Benefits

The project helps understand:

- How smoking habits relate to medical insurance costs.
- How age differences influence insurance charges.
- How BMI categories are distributed among customers.
- How insurance charges vary across geographical regions.
- How customer demographics affect healthcare insurance patterns.
- Which customer groups contribute to higher insurance expenses.

These insights can help insurance companies understand customer risk patterns and support better data-driven decision-making.

## 12. Conclusion

The Healthcare & Insurance Analysis Dashboard demonstrates the practical application of data analytics and business intelligence using Microsoft Power BI.

By analysing customer demographics, smoking habits, BMI, geographical information, and insurance charges, the project transforms raw healthcare data into meaningful visual insights.

This project provides an interactive way to explore healthcare insurance patterns and understand the factors associated with insurance costs.

---

## Project Information

| Details | Information |
|---|---|
| Project Name | Healthcare & Insurance Analysis Dashboard |
| Domain | Healthcare and Insurance |
| Tool | Microsoft Power BI |
| Dataset | insurance.xlsx |
| Report File | 3 project.pbix |
| Data Format | Excel |
| Dashboard Type | Interactive Data Analytics Dashboard |

**Developed using Microsoft Power BI.**
