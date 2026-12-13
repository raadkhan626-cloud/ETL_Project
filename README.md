README.md created successfully!

with open(readme_path, 'r', encoding='utf-8') as file:
    print(file.read())
     
# Used Cars ETL Project

**Student Name:** Rahat Ullah

## Project Overview
This project performs a Mini ETL Pipeline using Python and Pandas on a Pakistan Used Cars dataset.

The dataset contains 10,589 used car listings and 17 original columns. After cleaning, 10,589 records with 15 columns were prepared for analysis.

## Dataset Information
- Dataset Name: Pakistan Used Cars Dataset – Prices and Specs 2026
- Source: Kaggle
- Dataset Link: https://www.kaggle.com/datasets/danishjmeo/pakistan-used-cars-dataset-prices-and-specs-2026/data
- File Name: pakwheels_used_cars_2026_clean.csv
- Format: CSV

## Data Cleaning
1. Removed two columns with excessive missing values.
2. Filled missing variant values with Unknown.
3. Filled missing fuel type values with Unknown.
4. Filled missing mileage values using the median.
5. Filled missing engine capacity values using the median.
6. Converted scraped_at into datetime format.
7. Checked duplicate records; no duplicates were found.
8. Verified that no missing values remained.

Price outliers were retained because they may represent genuine luxury cars.

## Analysis Questions
1. Which car brands have the highest number of listings?
2. Which cities have the most used car listings?
3. Which fuel type is most common?
4. Which transmission type is more common?
5. What are the most popular car brands in the dataset?

## Top 3 Findings
1. Toyota has the highest number of used car listings, followed by Suzuki and Honda.
2. Lahore has the highest number of listings, followed by Karachi and Islamabad.
3. Petrol is the most common fuel type, followed by Hybrid and Diesel.

## Output Files
- output/cleaned_data.csv
- output/cleaned_data.json

## Visualizations
- images/brand_chart.png
- images/city_chart.png
- images/fuel_chart.png

## How to Run
1. Install Python.
2. Install required libraries using: pip install pandas matplotlib
3. Open etl_analysis.ipynb in Google Colab.
4. Run the notebook cells from top to bottom.

## Tools Used
- Python
- Pandas
- Matplotlib
- Google Cola
