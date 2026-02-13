# Transaction Data Analysis

## Overview
This project contains a comprehensive analysis of transaction data from a sports and fitness retail business. The analysis explores sales patterns, customer behavior, product performance, and geographic trends to provide actionable business insights.

## Dataset
- **File**: `transactions.csv`
- **Key Columns**: 
  - `cust_id`: Customer identifier
  - `t_amt`: Transaction amount
  - `t_date`: Transaction date
  - `t_details`: Payment method (credit/debit)
  - `services`: Service category
  - `products_used`: Product category
  - `state`: Customer state
  - `city`: Customer city

## Analysis Structure

### 1. Sales Overview
- Total sales amount across all transactions
- Highest single transaction amount
- Monthly sales trends and peak months
- Quarterly sales performance

### 2. Customer Analysis
- Average transaction amount per customer
- Unique customer count
- Top spending customers
- Average transactions per customer
- Repeat purchase analysis
- Multi-category purchase behavior

### 3. Product & Service Performance
- Service categories contributing to revenue
- Product categories generating highest revenue
- Average transaction amounts by service and product
- Most popular services by transaction count
- Service-product correlation analysis
- High-performing vs underperforming categories

### 4. Geographic Insights
- State-wise total sales ranking
- City-level transaction counts
- Popular services by state
- State-specific product preferences (e.g., Outdoor Recreation)
- Comparison between California and Texas customers

### 5. Payment Method Analysis
- Credit vs debit transaction counts
- Total revenue from credit transactions
- Average spending differences between payment methods

### 6. Business Recommendations
The analysis addresses key strategic questions:
- Target markets for high-value products
- Inventory optimization for popular items (Exercise & Fitness)
- Product categories with high sales but low transaction values
- Underperforming service categories needing promotion

## Key Findings
The notebook (Task-2.ipynb) contains 35 analytical questions covering:
- Sales trends and patterns
- Customer segmentation and behavior
- Product/service performance metrics
- Geographic market analysis
- Payment preference insights
- Strategic business recommendations

## Requirements
```python
pandas
numpy
```

## Usage
1. Ensure `transactions.csv` is in the same directory
2. Open `Task-2.ipynb` in Jupyter Notebook or VS Code
3. Run all cells sequentially to reproduce the analysis

## Analysis Workflow
1. **Data Loading**: Import transaction data using pandas
2. **Data Preprocessing**: Convert date columns and prepare for temporal analysis
3. **Exploratory Analysis**: Execute 35+ analytical queries
4. **Insights Generation**: Extract actionable business intelligence

## Notes
- Date formats are handled with mixed parsing for flexibility
- Groupby operations are extensively used for aggregation
- Analysis covers multiple dimensions: temporal, geographic, categorical, and customer-based

