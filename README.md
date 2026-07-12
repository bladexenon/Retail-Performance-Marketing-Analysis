# Retail-Performance-Marketing-Analysis

## What this project aims to solve
# Business Problem
A retail store wants to understand what's happening in the statistics. How are we gaining money, are we still competitive, driving customer returns, promotion/ad effectiveness
pricing competitiveness, and marketing ROI in order to make better decisions.

## Business Questions
1. Are our promotions driving more customer footfall?
2. Are we pricing competitively against competitors?
3. Is our ad spend actually bringing more customers in?
4. What factors are driving our return rate?
5. Does stock level affect customer sentiment?

# Tools Used
- MySQL - Data storage and SQL querying
- Power BI - interactive dashboard and some dax calculations
- Excel - data exploration to merge into Power BI from Kaggle

## Dataset
Source: Kaggle - Retail Store Sales Dataset
Contains retail transaction data including pricing, 
promotions, ad spend, footfall, stock levels, weather 
index, customer sentiment, and return rates.

## Key Findings
- High promotions drive 40% more footfall than low 
  promotions (265 vs 189 avg daily customers)
- Promotion intensity does NOT significantly increase 
  return rate
- Higher customer sentiment strongly correlates with 
  lower return rates
- Stock level affects customer satisfaction — low stock 
  days show noticeably lower sentiment (0.87 vs 0.98)
- Our pricing closely tracks competitor pricing across 
  all discount levels

## Dashboard Pages
1. Overview — KPI summary across all metrics
2. Promotions Analysis — promotion effectiveness
3. Pricing Analysis — price vs competitor comparison
4. Marketing Analysis — ad spend vs footfall
5. Returns Analysis — return rate drivers

## SQL Queries
-- Create and setup database
CREATE DATABASE retail_analytics; 
USE retail_analytics;

-- Create table
CREATE TABLE product_sales (
    transaction_id INT AUTO_INCREMENT PRIMARY KEY,
    price DECIMAL(10, 2),
    discount DECIMAL(10, 2),
    promotion_intensity DECIMAL(10, 2),
    footfall DECIMAL(10, 2),
    ad_spend DECIMAL(10, 2),
    competitor_price DECIMAL(10, 2),
    stock_level DECIMAL(10, 2),
    weather_index DECIMAL(10, 2),
    customer_sentiment DECIMAL(10, 2),
    return_rate DECIMAL(10, 2)
);

-- Preview data
SELECT *
FROM product_sales
LIMIT 10;

-- Key business metrics overview
SELECT 
    TRUNCATE(AVG(price), 2) AS avg_product_price,
    TRUNCATE(AVG(discount), 2) AS avg_discount_percent,
    TRUNCATE(SUM(ad_spend), 2) AS total_marketing_investment,
    TRUNCATE(AVG(return_rate), 2) AS baseline_return_rate
FROM product_sales;

-- Traffic analysis by footfall category
SELECT 
    CASE 
        WHEN footfall > 250.00 THEN 'High Traffic Day'
        ELSE 'Low Traffic Day'
    END AS traffic_category,
    COUNT(*) AS total_transactions,
    TRUNCATE(AVG(price), 2) AS avg_price_sold,
    TRUNCATE(AVG(customer_sentiment), 2) AS avg_customer_happiness
FROM product_sales
GROUP BY 1;


## Dashboard Preview
### Overview
<img width="1328" height="845" alt="image" src="https://github.com/user-attachments/assets/0c3f5e24-0eb1-4c7d-bb72-f205210478f5" />

### Promotions
<img width="1348" height="798" alt="image" src="https://github.com/user-attachments/assets/93ac6fac-50bd-486b-a451-20327490e6ca" />

### Pricing
<img width="1310" height="752" alt="image" src="https://github.com/user-attachments/assets/d332a2fd-e039-4140-af93-322e6fc20dad" />

### Marketing
<img width="1372" height="729" alt="image" src="https://github.com/user-attachments/assets/80f0fc59-fd81-45b9-bfe3-43f225273f8d" />

### Returns
<img width="1378" height="737" alt="image" src="https://github.com/user-attachments/assets/0a7148d3-3b4c-4989-99d6-8be08dbd40ee" />




