# Task-1
done the data cleaning and preprocessing on raw data from dataset downloaded from kaggle. And analyze the data and processed the raw data. Set the date format, grouped the data.
# Marketing Campaign Data Cleaning

This project cleans and prepares a customer marketing campaign dataset (`marketing_campaign.csv`) using Python and Pandas.

## What Was Done

1. Loaded & Inspected the Data
   - Imported the tab-separated dataset (2,240 rows and 29 columns).
   - Checked data types, summary info, and missing values.

2. Handled Duplicates & Missing Values
   - Removed any duplicate rows.
   - Filled 24 missing values in the Income column using the median income.

3. Fixed Date Formats
   - Converted Dt_Customer from plain text into a proper datetime format (DD-MM-YYYY).

4. Standardized Categories
   - Marital Status: Grouped values into two clean categories: Partner (Married, Together) and Alone (Single, Divorced, Widow, Absurd, YOLO).
   - Education: Simplified into three levels: Undergraduate (Basic, 2n Cycle), Graduate (Graduation), and Postgraduate (Master, PhD).

5. Cleaned Column Names & Exported
   - Standardized all column headers to lowercase with underscores (e.g., Year_Birth → year_birth).
   - Saved the final cleaned dataset to cleaned_marketing_campaign.csv.

## Tools Used
- Python
- Pandas
