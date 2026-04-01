# AI-Assisted Data Wrangler & Visualizer

## Overview
This project is a Streamlit application developed for the Data Wrangling and Visualization coursework. It allows users to upload a dataset, inspect its structure and quality, clean and transform the data, create visualizations, and export the final cleaned dataset together with a transformation report.

The app is designed to support a repeatable workflow by keeping a transformation log of all applied steps.

## Features
### Page A — Upload & Overview
- Upload datasets in CSV, Excel (.xlsx), and JSON formats
- View dataset shape, column names, and inferred data types
- See numeric and categorical summary statistics
- Check missing values by column
- View duplicate row count
- Reset the session

### Page B — Cleaning & Preparation
- Handle missing values using multiple methods
- Detect and remove duplicates
- Convert data types
- Clean dirty numeric strings
- Standardize categorical values
- Apply mapping/replacement rules
- Group rare categories
- Apply one-hot encoding
- Detect and handle outliers
- Scale numeric columns using Min-Max or Z-score
- Rename, drop, create, and bin columns
- Define validation rules and export violations

### Page C — Visualization Builder
- Create charts dynamically
- Supported chart types:
  - Histogram
  - Box plot
  - Scatter plot
  - Line chart
  - Grouped bar chart
  - Correlation heatmap
- Apply category and numeric range filters
- Limit bar charts to top N categories

### Page D — Export & Report
- Export cleaned dataset
- Export transformation report
- Export workflow recipe/log for reproducibility

## Technologies Used
- Python
- Streamlit
- Pandas
- NumPy
- Matplotlib
- scikit-learn

## Supported File Types
- CSV
- Excel (.xlsx)
- JSON

## How to Run the App
Install the required packages:

```bash
pip install -r requirements.txt