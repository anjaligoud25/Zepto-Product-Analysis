Zepto Product and Inventory Analysis (SQL Project)
Project Overview

This project involves analyzing a Zepto-inspired product dataset using SQL to derive insights related to pricing, inventory management, and product performance. The analysis focuses on transforming raw data into meaningful information that can support business decision-making.

Objectives
Clean and prepare raw data for analysis
Analyze pricing, discounts, and product distribution
Evaluate inventory status and stock availability
Generate insights to support revenue and operational decisions
Dataset Description

The dataset contains product-level information, including:

SKU_ID
Category
Product Name
MRP (Maximum Retail Price)
Discount Percentage
Discounted Selling Price
Available Quantity
Weight (in grams)
Stock Status (In Stock / Out of Stock)
Approach
Data Preparation
Created the table structure and inserted data
Identified and handled missing values
Removed invalid records such as zero or inconsistent pricing
Data Transformation
Converted price values from paisa to rupees for consistency
Standardized numeric fields for accurate calculations
Verified data integrity and removed duplicates where necessary
Analysis
Explored category-wise distribution of products
Analyzed stock availability across categories
Evaluated pricing and discount patterns
Key Insights
Several high-value products (MRP greater than 300) were found to be out of stock, indicating potential revenue loss
The top discounted products highlight opportunities for promotional strategies
Revenue estimation by category helps identify high-performing segments
Premium products (MRP greater than 500) with low discounts suggest pricing optimization opportunities
Average discount varies significantly across categories, reflecting different competitive dynamics
Price-per-gram analysis provides a more accurate basis for product comparison
Product segmentation based on weight improves inventory understanding
Total inventory weight by category offers insights useful for supply chain planning
SQL Concepts Used
Data Definition Language (DDL)
Data Manipulation Language (DML)
Aggregation functions (SUM, AVG, COUNT)
GROUP BY and ORDER BY
CASE statements
Filtering using WHERE and HAVING
Business Questions Addressed
Which high-value products are currently out of stock?
What are the most heavily discounted products?
Which categories contribute the most to revenue?
How do discounts vary across categories?
Which products offer the best value based on weight?
Skills Demonstrated
SQL query writing and optimization
Data cleaning and transformation
Analytical thinking and problem solving
Business insight generation
Project File

The complete SQL queries and analysis are available here:


Conclusion

This project demonstrates the practical use of SQL in analyzing structured data and generating actionable insights. It reflects an understanding of both technical querying and business-oriented analysis.
