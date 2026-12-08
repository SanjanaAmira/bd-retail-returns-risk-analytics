# Dataset Assumptions & Business Rules

**Rule:** every number or rule I invent is recorded here, with a reason. Nothing in the dataset should exist without an entry in this file.

**Status key:** SET = decided | TBD = not decided yet | VERIFY = needs a real source

## 1. Dataset Overview

- The dataset represents a simulated Bangladesh-based retail business selling online.
- It contains at least 10,000 order records covering 12 months.
- Each row in the orders table represents one order, with a unique order ID.
- Each order contains one product line (one product, with a quantity).
- The dataset is synthetic and does not represent actual company transactions or customer behavior.

## 2. Simulation Design (planted patterns)

The simulation deliberately plants known patterns so that detection methods can be validated against ground truth. For example, COD orders and outside-Dhaka orders are given a higher return probability, and a small group of customers is designed to behave as serial returners.

Findings therefore show that the **methods work**, not that real customers behave this way. Models trained on this data partly rediscover rules I wrote, and this is stated openly in the README.

## 3. Geographic Assumptions

- Delivery locations are grouped into two zones: Dhaka and Outside Dhaka.
- Dhaka represents deliveries within the Dhaka metropolitan area.
- Outside Dhaka represents deliveries to other districts in Bangladesh.
- Each customer has a home district. Each order has a shipping district. Address mismatch means the shipping district differs from the home district.
- Geographic classification is simplified for analytical purposes.

## 4. Payment Method Assumptions

- `payment_type` has two values: **COD** (Cash on Delivery) and **Prepaid**.
- `payment_method` gives detail: COD, bKash, Nagad, or Card. (If this adds too much complexity, drop it and keep `payment_type` only.)
- The simulation plants a higher return probability for COD. This is a modeled assumption, not an established finding.

## 5. Order Status and Return Rate Definition

Order statuses: **Delivered**, **Returned**, **Cancelled**.

- Returned and Cancelled are separate outcomes. Cancellations are not counted as returns.
- **Return rate = Returned ÷ (Delivered + Returned).**
- Cancelled orders are excluded from the return rate unless a specific analysis states otherwise.

## 6. Customer Behavior Assumptions

- A customer may place multiple orders.
- A small group of customers (about 2-3%) are designed as serial returners: high return rate, mostly expensive items, mostly COD, frequent address mismatch, and quick returns.
- Customer return history is used to calculate customer-level risk indicators.
- A high historical return frequency is a risk signal for investigation, not proof of fraud.
- Customers with very few orders are not scored, because a rate based on one or two orders is unreliable. The minimum order count is set during analysis.

## 7. Product & Campaign Assumptions

- Categories: Fashion, Electronics, Beauty, Home & Living, Grocery (add Mobile Accessories if wanted).
- Some orders fall inside promotional campaign windows (Eid ul-Fitr, Pohela Boishakh, Eid ul-Adha, 11.11, 12.12).
- Campaign periods increase both order volume and return probability in the simulation.

## 8. Columns in the Dataset

| Table | Columns |
|---|---|
| customers | customer_id, home_district, signup_date |
| products | product_id, category, unit_price |
| orders | order_id, customer_id, product_id, order_date, quantity, unit_price, payment_type, payment_method, delivery_zone, shipping_district, courier, delivery_charge, order_status, delivery_date, campaign_flag |
| returns | return_id, order_id, return_date, return_reason, refund_amount |

(Adjust as the design firms up on Day 2.)

## 9. Data Quality Issues Introduced On Purpose

The following are injected into a copy of the data. The number of rows affected by each is logged so the cleaning can be checked afterward.

- Inconsistent payment labels (e.g. "COD", "cod", "Cash on Delivery").
- Inconsistent district spellings (e.g. "Chattogram" and "Chittagong").
- Mixed date formats.
- Missing values in selected columns.
- Duplicate order rows.
- Negative or impossible prices.
- Returns dated before their order date.
- Returns that reference an order ID that does not exist.

## 10. Statistical & Modeling Assumptions

- Statistical relationships do not establish causation.
- Customer risk scores and order-level predictions are analytical estimates, not fraud labels.
- Models use only information available at order time. Anything known only after delivery or return is excluded to prevent target leakage.
- Train and test sets are split by time, not randomly.
- Performance is evaluated with precision, recall, and a precision-recall curve, not accuracy, because returns are the minority outcome.

## 11. Parameters (fill in on Day 2)

### Scale
| Parameter | Value | Why / source | Status |
|---|---|---|---|
| Number of orders | 10,000+ | Large enough for stable segment rates | SET |
| Number of customers | ~3,000 | Gives repeat orders per customer | SET |
| Time period | 12 months | Covers all main campaigns | SET |
| Number of products | TBD | | TBD |
| Number of couriers | TBD | Different failure rates per courier | TBD |

### Payment and geography
| Parameter | Value | Why / source | Status |
|---|---|---|---|
| COD share, Dhaka | TBD | | VERIFY |
| COD share, outside Dhaka | TBD (higher than Dhaka) | | VERIFY |
| Order share by zone | TBD | | TBD |

### Return behavior
| Parameter | Value | Why / source | Status |
|---|---|---|---|
| Base return rate by category | TBD | Fashion highest, grocery lowest | VERIFY |
| COD multiplier | TBD | No upfront commitment | TBD |
| Outside-Dhaka multiplier | TBD | Longer delivery, more time to change mind | TBD |
| Campaign multiplier | TBD | Impulse buying | TBD |
| Serial returner share | 2-3% of customers | Small group, large impact | SET |
| Serial returner return rate | TBD | | TBD |
| Cancellation rate | TBD | | TBD |
| Days from delivery to return | TBD | | TBD |

### Costs (BDT)
| Parameter | Value | Why / source | Status |
|---|---|---|---|
| Delivery charge, Dhaka | TBD | Courier rate card | VERIFY |
| Delivery charge, outside Dhaka | TBD | Courier rate card | VERIFY |
| Reverse shipping cost | TBD | Share of forward cost | TBD |
| Handling cost per return | TBD | Inspection and restocking | TBD |
| Share of returned items resellable | TBD | Damaged items are a total loss | TBD |

### Prices and calendar
| Parameter | Value | Why / source | Status |
|---|---|---|---|
| Price range by category | TBD | Check real marketplace listings | VERIFY |
| Campaign dates | TBD | Confirm the 2025 dates | VERIFY |

## 12. Limitations

- The dataset is simulated, not collected from a real business.
- Assumed return patterns may not reflect actual Bangladesh retail behavior.
- Cost figures are estimates, so financial results are reported as ranges.
- Results cannot be generalized to all retailers or customers.
- Business recommendations are insights from a simulated case study.

## 13. Sources

(Add a link or note here for every VERIFY row as you resolve it.)