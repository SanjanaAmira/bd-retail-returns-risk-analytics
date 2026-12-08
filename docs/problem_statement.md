# Bangladesh Retail Returns Risk Analytics

## 1. Business Problem

Online retail businesses in Bangladesh face operational and financial challenges caused by product returns, failed deliveries, and potentially abusive return behavior.

These issues are particularly difficult to manage in a market where Cash on Delivery (COD) is widely used. Because COD carries no upfront payment commitment, customers can refuse or return parcels more easily. Deliveries outside Dhaka take longer and cost more, which raises the cost of every failed or returned order. Returns may also stem from product-related dissatisfaction and repeated return behavior by a small group of customers.

Without structured analysis, it is difficult to identify which orders, customer segments, payment methods, or product categories are associated with higher return risk.

## 2. Project Objective

This project analyzes simulated Bangladesh retail order data to identify patterns associated with returned orders and to estimate order-level and customer-level return risk.

The analysis will focus on:

- Comparing return rates between COD and prepaid orders.
- Investigating differences between Dhaka and outside-Dhaka deliveries.
- Identifying product categories and promotional campaigns associated with higher return rates.
- Analyzing repeated return behavior among customers.
- Examining address mismatches and other potential risk indicators.
- Estimating the financial impact of returned orders and of one proposed intervention.

## 3. Key Business Questions

1. Do COD orders have a higher return rate than prepaid orders?
2. Are orders delivered outside Dhaka more likely to be returned?
3. Which product categories and campaigns have higher return rates?
4. Do some customers demonstrate unusually frequent return behavior?
5. Are address mismatches associated with increased return risk?
6. What is the estimated revenue impact of returned orders?
7. Can order characteristics available at order time help identify orders with elevated return risk?

## 4. Analytical Approach

The project uses a simulated dataset of at least 10,000 orders.

The workflow includes:

- Data generation, with deliberately injected data-quality issues.
- SQL-based auditing, cleaning, and exploratory analysis.
- Statistical analysis of customer and order patterns.
- Customer-level risk scoring, validated against known planted patterns.
- Order-level predictive modeling and evaluation.
- Financial impact analysis and intervention design.
- Interactive dashboard development in Power BI.
- A one-page business memo.

## 5. Intended Reader

The head of operations at a mid-sized online retailer. They are not technical. They need to know where money is leaking, what is causing it, and what to do first. Every output (dashboard, memo, README) is written for this person.

## 6. What a Good Answer Looks Like

- A ranked list of the segments driving most of the return-related loss.
- A method for flagging high-risk customers, with its precision and recall stated.
- A BDT impact estimate for one specific intervention, shown as a range (conservative, base, optimistic) with stated assumptions.
- A dashboard and a one-page memo that the reader could act on.

## 7. Expected Business Value

The analysis is intended to help a retail business:

- Understand the factors associated with returned orders.
- Identify customer and order segments that may require closer review.
- Improve visibility into return-related financial losses.
- Support more informed delivery, payment, and customer-risk decisions.

## 8. Out of Scope

- Proving fraud. Only return-abuse risk can be flagged, because there are no confirmed fraud labels.
- Real customer data.
- Building or deploying a live production system.
- Causal claims. The analysis finds patterns. Any intervention would need a real A/B test to confirm its effect.

## 9. Dataset Disclaimer

This project uses simulated data designed to represent plausible Bangladesh retail operations. It does not contain real customer records or represent findings from an actual company.

All analytical findings and model results are based on the simulated dataset and should be interpreted accordingly.