📌 Overview
This project explores the House Sales in King County, Washington (USA) dataset with a focus on data cleaning, feature engineering, exploratory data analysis (EDA), and statistical testing. The goal is to uncover insights into what drives property prices and provide a foundation for predictive modeling.

🎯 Objectives
Clean messy data (handle missing values, duplicates, and formatting issues).

Create new features for deeper analysis.

Identify and remove outliers.

Explore trends and correlations in house prices.

Perform statistical analysis to understand key drivers of property value.

📊 Dataset Features
id: Unique listing ID

date: Sale date

price: Selling price

bedrooms, bathrooms: Number of rooms

sqft_living, sqft_lot: House and lot size

floors: Number of floors

yr_built, yr_renovated: Construction and renovation years

zipcode: Property location

🧹 Data Cleaning & Feature Engineering
Filled missing numeric values using median imputation.

Removed duplicates and rows with excessive missing data.

Converted sale dates into proper datetime format.

Added new features:

Total Area = sqft_living + sqft_lot

Property Age = year of sale – yr_built

Price per Square Foot = price / sqft_living

🔎 Exploratory Data Analysis (EDA)
Average house price ≈ $540,000 (right-skewed distribution).

Strongest correlation with price: sqft_living (0.7).

Location (zipcode) plays a crucial role in pricing.

Prices have increased over time with seasonal fluctuations.

Renovated homes retain higher value compared to older, unrenovated ones.

📈 Statistical Insights
Mean Price: $540k | Median Price: $450k | Mode Price: $350k

T-tests show:

Significant difference between 3-bedroom vs. 4-bedroom homes.

Larger total areas strongly linked to higher prices.

✅ Key Takeaways
Size, location, and age are the strongest drivers of house prices.

Living space matters more than bedroom count.

Renovations add value to older homes.

Removing outliers improved reliability of insights.

Findings can guide buyers, sellers, and investors in making informed decisions.

🚀 Next Steps
Apply machine learning models (e.g., regression, tree-based methods) for price prediction.

Explore geospatial analysis to visualize location-based price differences.

Extend analysis to other regions for comparative insights.
