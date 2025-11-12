Project: Ecommerce Sales Analysis Using SQL

This project demonstrates how to perform sales data analysis for an e-commerce business using SQL. The database contains transactional data including product details, sales, and customer purchase behavior.

Database
- Database Name: `ecommerce`
- Table Name: `ecom`
- Columns:
  - `Transaction ID` – Unique identifier for each transaction
  - `Date` – Date and time of the transaction
  - `Product Category` – Category of the product sold
  - `Product Name` – Name of the product
  - `Unit Sold` – Quantity sold
  - `Unit Price` – Price per unit
  - `Total Revenue` – Revenue generated per transaction
  - `Region` – Geographic location of the customer
  - `Payment Method` – Mode of payment used

Dataset
The dataset used is a CSV file named `Online Sales Data.csv`. It includes detailed transactional information for analysis.

SQL Analysis Performed
1. Data Loading – Import CSV data into the MySQL database.
2. Overview Queries – Fetch all records, describe table structure.
3. Revenue Analysis
   - Total revenue
   - Average revenue per transaction
   - Monthly sales trends
   - Identify dates with highest revenue
4. Product Analysis
   - Most sold product category
   - Best selling product by revenue
   - Products with the highest price variations
   - Product category revenue contribution percentage
5. Customer & Region Analysis
   - Transactions per payment method
   - Most popular payment method by region
   - Region with highest average revenue per order
   - Region with most transactions


Author: Priti Gala
