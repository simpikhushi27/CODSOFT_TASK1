# CODSOFT – Data Analytics Internship

## Task 1: Data Cleaning and Preprocessing

### Project Title

Retail Sales Data Cleaning and Preprocessing

### Project Overview

This project focuses on cleaning and preprocessing a retail sales dataset using Python, Pandas and NumPy.

The raw dataset is inspected to identify missing values, duplicate records, inconsistent data formats and incorrect data types.

Various data cleaning and preprocessing techniques are applied to improve data quality, accuracy, consistency and reliability.

The cleaned dataset is prepared for further exploratory data analysis, visualization and business intelligence reporting.

### Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Detect and handle duplicate records.
- Correct inconsistent data formats.
- Convert columns into appropriate data types.
- Standardize date and text formats.
- Identify invalid and inconsistent records.
- Improve overall data quality and reliability.
- Export the cleaned dataset for further analysis.

### Dataset Information

- Dataset: Retail Sales Dataset
- Total Records: 9,800
- Total Attributes: 18
- Analysis Period: 2015–2018
- Original File Format: CSV

| Attribute | Description |
|---|---|
| Row ID | Unique record identifier |
| Order ID | Unique order identifier |
| Order Date | Date when the order was placed |
| Ship Date | Date when the order was shipped |
| Ship Mode | Shipping method |
| Customer ID | Unique customer identifier |
| Customer Name | Name of the customer |
| Segment | Customer segment |
| Country | Country of purchase |
| City | Customer city |
| State | Customer state |
| Postal Code | Postal code of the location |
| Region | Geographical sales region |
| Product ID | Unique product identifier |
| Category | Main product category |
| Sub-Category | Product sub-category |
| Product Name | Name of the product |
| Sales | Sales amount |

### Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

### Project Methodology

1. Importing required Python libraries
2. Loading the retail sales dataset
3. Understanding dataset structure
4. Performing initial data inspection
5. Generating descriptive statistical summaries
6. Identifying missing values
7. Handling missing values
8. Detecting duplicate records
9. Correcting data types
10. Standardizing date formats
11. Cleaning text-based columns
12. Validating sales and shipping information
13. Performing final data quality checks
14. Exporting the cleaned dataset

### Data Cleaning and Preprocessing Performed

- Dataset inspection using head(), tail(), shape and info().
- Descriptive statistical analysis using describe().
- Missing value identification and treatment.
- Duplicate record detection.
- Data type conversion.
- Date format standardization.
- Postal code formatting.
- Removal of unnecessary whitespace.
- Validation of sales values.
- Validation of order and shipping dates.
- Final dataset quality verification.

### Missing Value Treatment

Missing values were identified in the Postal Code column.

The missing postal codes were replaced with "Unknown" to retain the corresponding sales records without introducing incorrect geographical information.

Postal codes were converted into string format to preserve leading zeros and maintain consistency.

### Data Type Conversion

- Order Date and Ship Date were converted into datetime format.
- Postal Code was converted into string format.
- Numerical sales values were maintained in an appropriate numeric format.
- Text-based attributes were standardized for consistency.

### Data Validation

The following validation checks were performed:

- Missing value detection
- Duplicate record detection
- Invalid date identification
- Shipping date consistency
- Non-positive sales value detection
- Data type verification
- Final dataset integrity checks

### Key Findings

- Successfully processed 9,800 retail sales records with 18 attributes.
- Identified and handled 11 missing postal code values.
- No exact duplicate records were detected.
- Standardized order and shipping date formats.
- Preserved postal code formatting and leading zeros.
- Checked sales values and shipping date consistency.
- Improved dataset quality, accuracy and consistency.
- Prepared a structured dataset suitable for further analysis.

### Data Cleaning Results

| Parameter | Result |
|---|---|
| Original Records | 9,800 |
| Cleaned Records | 9,800 |
| Total Attributes | 18 |
| Original Missing Values | 11 |
| Remaining Missing Values | 0 |
| Exact Duplicate Records | 0 |
| Data Format | Standardized |
| Dataset Status | Cleaned and Validated |

### Data Export

The cleaned and preprocessed dataset was exported into CSV format using Pandas.

The final dataset is suitable for:

- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Dashboard Development
- Business Intelligence
- Further Data Analytics Projects

### Project Files

| File | Description |
|---|---|
| task_1.ipynb | Complete data cleaning and preprocessing notebook |
| train.csv | Original retail sales dataset |
| cleaned_train.csv | Cleaned and preprocessed retail sales dataset |
| README.md | Project documentation |

### Skills Developed

- Data Collection and Inspection
- Data Cleaning
- Data Preprocessing
- Missing Value Treatment
- Duplicate Record Detection
- Data Type Conversion
- Data Standardization
- Data Validation
- Data Quality Management
- Python Programming
- Pandas and NumPy
- CSV Data Processing

### Conclusion

This project successfully demonstrates the complete workflow of data cleaning and preprocessing using Python, Pandas and NumPy.

The original retail sales dataset was inspected, cleaned, standardized and validated to improve its overall quality and reliability.

Missing values, data formats and inconsistencies were addressed using appropriate preprocessing techniques.

The final cleaned dataset provides a reliable foundation for exploratory data analysis, statistical analysis, data visualization and business intelligence reporting.

This project highlights the importance of data cleaning and preprocessing in transforming raw data into accurate, consistent and meaningful information for data-driven decision-making.

### Author

**Khushi Simpi**

Data Analytics Intern – CODSOFT

### Project Status

Completed Successfully
