# Amazon-SQL-Dataset-Analysis

## Project Overview
This project involves a comprehensive analysis of Amazon product data to uncover trends in pricing strategies, discount effectiveness, and customer sentiment. Using SQL for data extraction and analysis, the study explores how various factors like ratings and product features (e.g., fast charging) influence consumer trust and purchasing behavior across different categories.

## Repository Structure
Amazon Dataset Analysis project_ppt.pdf: 
A detailed presentation deck summarizing the project goals, methodology, visual data insights, and final business conclusions.

AmazonSales_SQL_Queries.sql:
The complete collection of SQL scripts used to create the database, import data, and perform complex queries for market analysis.

README.md: Documentation providing an overview of the project, technical details, and key findings.

## Technical Workflow
1. Database Setup and Data Ingestion
Created a dedicated database schema in MySQL Workbench.

Imported the raw Amazon dataset ensuring correct data types for pricing and rating columns.

Cleaned and prepared data for querying by addressing inconsistencies in product naming and category structures.

2. SQL Analysis Techniques
Filtering and Segmentation: Used WHERE clauses and comparison operators to isolate premium products (price > ₹1,000) and highly-rated items (4+ stars).

Pattern Matching: Applied the LIKE operator to perform text-based searches, such as identifying all items in the "Accessories" category or finding specific mentions of "fast charging" in reviews.

Aggregations: Utilized functions like AVG() and arithmetic operators to calculate the spread between actual prices and discounted prices across various categories.

Sentiment Analysis via SQL: Filtered customer reviews for specific negative keywords (e.g., "worst", "waste", "poor") to correlate sentiment with product price points.

## Key Insights and Results
Pricing and Discounts
Competitive Landscape: High price competitiveness was observed across all categories, with the "Accessories" segment showing the highest price volatility.

The Discount Sweet Spot: Analysis revealed that products offered with a 20% to 40% discount generated the highest level of customer interest and conversion rates compared to deeper or shallower discounts.

Customer Sentiment and Quality
Performance Drivers: Positive customer trust is significantly tied to specific performance features, such as "fast charging" for electronics.

Quality Correlations: Negative reviews and poor ratings were found to be predominantly associated with low-priced budget items, highlighting recurring quality inconsistencies in that segment.


## Tools Used
Database Management: MySQL Workbench

## Author

Divya Sharma
Email: divya649sharma99@gmail.com
GitHub: github.com/Divya9916
LinkedIn: www.linkedin.com/in/divya9916

## License

This project is open source and available under the MIT License.

## Business Conclusion
The analysis suggests that Amazon’s marketplace successfully balances the needs of value-driven and premium customers through diverse pricing and review dynamics. For sellers, maintaining quality in the budget segment and targeting the 20-40% discount range are key strategies for success.
