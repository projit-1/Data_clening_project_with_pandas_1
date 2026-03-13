Data Cleaning Project using Pandas and NumPy

Project Overview

This project demonstrates a complete data cleaning workflow using Python. The objective is to transform a messy sales dataset into a clean, structured dataset suitable for analysis and visualization.
The cleaning process was implemented using Pandas and NumPy, two widely used Python libraries for data manipulation and numerical computing.
The dataset contains approximately 5,000+ rows and multiple columns, including customer information, order details, and transaction attributes. The project focuses on identifying and resolving common data quality issues such as missing values, duplicates, inconsistent formatting, and incorrect data types.

Tools and Technologies
•	Python
•	Pandas
•	NumPy
•	Jupyter Notebook

Dataset Description
The dataset represents transactional sales records and includes fields related to:
•	Order information
•	Customer details
•	Product or transaction attributes
•	Priority or feedback information
The dataset initially contained several data quality issues that required cleaning before analysis.

Data Cleaning Tasks Performed
1. Data Inspection
Initial exploration was performed to understand the dataset structure, column names, and data types.
Key checks included:
•	Viewing the first few records
•	Inspecting column names
•	Understanding data types
•	Generating summary statistics

2. Column Name Standardization
Column names were cleaned to ensure consistency by:
•	Converting all names to lowercase
•	Removing leading and trailing spaces
•	Replacing spaces with underscores
Example transformation:
Original	Cleaned
Customer Name	customer_name
Order Date	order_date

3. Handling Missing Values
Missing values were identified and handled appropriately.
Methods used:
•	Filling numeric columns with the mean value
•	Filling categorical columns with "Unknown"
•	Dropping columns with excessive missing values

4. Removing Duplicate Records
Duplicate rows were detected and removed to ensure data integrity.

5. Data Type Correction
Incorrect data types were converted to appropriate formats.
Examples:
•	Date columns converted to datetime
•	Numeric fields converted to appropriate numeric types

6. Text Data Cleaning
Text fields were standardized by:
•	Removing extra spaces
•	Applying consistent capitalization
•	Correcting inconsistent category labels

7. Outlier Detection
Outliers in numeric columns were identified using the Interquartile Range (IQR) method.
Extreme values that could distort analysis were either investigated or removed.

8. Feature Engineering
Additional variables were created to improve analytical capability.
Examples include:
•	Extracting year and month from order dates
•	Creating categorical segments based on transaction values
•	Creating indicator variables for priority levels

9. Data Validation
After cleaning, the dataset was validated by:
•	Checking unique values in categorical columns
•	Ensuring no remaining duplicates
•	Verifying data consistency across fields

10. Exporting Clean Dataset
The cleaned dataset was exported as a new CSV file for further analysis and visualization.

Project Structure
data-cleaning-project
│
├── data
│   ├── messy_sales_dataset.csv
│   └── clean_sales_dataset.csv
│
├── notebooks
│   └── data_cleaning.ipynb
│
├── scripts
│   └── cleaning_script.py
│
└── README.md

Key Skills Demonstrated
This project highlights several essential data analyst skills:
•	Data cleaning and preprocessing
•	Handling missing data
•	Data validation and quality control
•	Feature engineering
•	Python data manipulation using Pandas
•	Numerical operations using NumPy
•	Preparing datasets for business intelligence tools

Author
Projit Mondol

