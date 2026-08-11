# EDA Findings — Food Delivery Analytics

## 1. Order Value & Delivery Statistics

| Metric | Count | Mean | Std | Min | 25% | Median | 75% | Max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Subtotal | 2,000 | 31.04 | 17.06 | 8.00 | 16.96 | 28.65 | 41.99 | 112.19 |
| Delivery Fee | 2,000 | 4.99 | 0.00 | 4.99 | 4.99 | 4.99 | 4.99 | 4.99 |
| Tip | 2,000 | 5.48 | 4.15 | 0.00 | 2.45 | 4.42 | 7.34 | 27.64 |
| Total | 2,000 | 41.51 | 20.30 | 12.99 | 24.88 | 38.48 | 53.62 | 144.56 |
| Estimated Delivery (min) | 2,000 | 34.40 | 9.61 | 15.00 | 28.00 | 34.00 | 41.00 | 69.00 |
| Actual Delivery (min) | 1,828 | 39.08 | 20.46 | 15.00 | 28.00 | 35.00 | 45.00 | 186.00 |
| Delivery Delay (min) | 1,828 | 4.62 | 17.21 | -22.00 | -2.00 | 1.00 | 5.00 | 140.00 |
| Rating | 1,828 | 3.70 | 0.74 | 1.00 | 3.00 | 4.00 | 4.00 | 5.00 |

### Overall Order Value

| Mean | Median | Std | Min | Max |
|---:|---:|---:|---:|---:|
| 41.51 | 38.48 | 20.30 | 12.99 | 144.56 |

---

## 2. High-Value Orders

| Order ID | Customer ID | Restaurant ID | Item Count | Subtotal | Delivery Fee | Tip | Total |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 113 | 1556 | 91 | 112.19 | 4.99 | 27.38 | 144.56 |
| 1027 | 3536 | 87 | 90.40 | 4.99 | 26.43 | 121.82 |
| 1866 | 353 | 94 | 101.89 | 4.99 | 7.11 | 113.99 |
| 1717 | 6 | 91 | 90.20 | 4.99 | 18.67 | 113.86 |
| 1477 | 1437 | 84 | 82.26 | 4.99 | 26.32 | 113.57 |
| 1803 | 4486 | 67 | 80.33 | 4.99 | 27.64 | 112.96 |
| 9 | 968 | 91 | 88.59 | 4.99 | 17.49 | 111.07 |
| 387 | 1091 | 17 | 88.76 | 4.99 | 17.05 | 110.80 |
| 469 | 2823 | 94 | 91.59 | 4.99 | 14.13 | 110.71 |
| 1790 | 306 | 94 | 87.00 | 4.99 | 16.82 | 108.81 |
| 647 | 1254 | 87 | 76.52 | 4.99 | 27.07 | 108.58 |
| 1716 | 6667 | 17 | 89.10 | 4.99 | 14.36 | 108.45 |
| 1131 | 5230 | 90 | 77.10 | 4.99 | 25.41 | 107.50 |
| 376 | 1979 | 88 | 88.24 | 4.99 | 13.23 | 106.46 |
| 1665 | 2899 | 68 | 74.45 | 4.99 | 25.01 | 104.45 |
| 1165 | 1570 | 94 | 82.74 | 4.99 | 15.32 | 103.05 |
| 1604 | 1507 | 64 | 84.13 | 4.99 | 13.82 | 102.94 |
| 1327 | 1692 | 67 | 80.60 | 4.99 | 17.17 | 102.76 |
| 1010 | 1930 | 6 | 78.20 | 4.99 | 19.15 | 102.34 |
| 170 | 5430 | 51 | 81.50 | 4.99 | 15.83 | 102.32 |

---

## 3. Delivery Delay Distribution

| Statistic | Value |
|---|---:|
| Count | 1,828 |
| Mean | 4.62 min |
| Std | 17.21 min |
| Min | -22.00 min |
| 25th Percentile | -2.00 min |
| Median | 1.00 min |
| 75th Percentile | 5.00 min |
| Max | 140.00 min |

---

## 4. Delivery Performance

| Delivery Performance | Orders |
|---|---:|
| Delayed | 1,044 |
| Early | 622 |
| Not Applicable | 172 |
| On Time | 162 |

---

## 5. Delayed Orders and Customer Ratings

| Delivery Status | Orders | Average Rating |
|---|---:|---:|
| Not Delayed | 784 | 3.75 |
| Delayed | 1,044 | 3.67 |

### Correlation Between Delivery Delay and Rating

| Variable | Delivery Delay | Rating |
|---|---:|---:|
| Delivery Delay | 1.00 | -0.02 |
| Rating | -0.02 | 1.00 |

### Mann-Whitney U Test

- **Mann-Whitney U statistic:** 386,546.0
- **p-value:** 0.0264
- **Significance level:** 0.05

**Finding:** Delayed orders have a slightly lower average rating than non-delayed orders (3.67 vs. 3.75). The Mann-Whitney U test indicates that this difference is statistically significant at the 5% level.

---

## 6. Order Value: Delayed vs. Non-Delayed

| Delivery Status | Orders | Average Order Value | Median Order Value |
|---|---:|---:|---:|
| Not Delayed | 784 | 41.24 | 39.42 |
| Delayed | 1,044 | 41.69 | 37.73 |

**Finding:** Average order value is very similar between delayed and non-delayed orders.

---

## 7. Order Value vs. Delivery Delay

| Variable | Order Value | Delivery Delay |
|---|---:|---:|
| Order Value | 1.00 | -0.02 |
| Delivery Delay | -0.02 | 1.00 |

**Finding:** There is virtually no relationship between order value and delivery delay.

---

## 8. Hourly Demand Analysis

| Order Hour | Total Orders | Average Order Value |
|---:|---:|---:|
| 11 | 165 | 42.17 |
| 12 | 235 | 42.11 |
| 13 | 176 | 39.42 |
| 14 | 86 | 42.01 |
| 15 | 57 | 41.25 |
| 16 | 75 | 40.57 |
| 17 | 165 | 42.73 |
| 18 | 318 | 40.79 |
| 19 | 296 | 44.02 |
| 20 | 225 | 39.98 |
| 21 | 134 | 41.40 |
| 22 | 68 | 38.57 |

### Peak Ordering Hours

| Rank | Order Hour | Total Orders | Average Order Value |
|---:|---:|---:|---:|
| 1 | 18 | 318 | 40.79 |
| 2 | 19 | 296 | 44.02 |
| 3 | 12 | 235 | 42.11 |
| 4 | 20 | 225 | 39.98 |
| 5 | 13 | 176 | 39.42 |

**Finding:** Demand peaks at **6 PM**, with 318 orders, followed by 7 PM with 296 orders.

---

## 9. Daily Demand Analysis

| Day | Total Orders | Average Order Value |
|---|---:|---:|
| Monday | 308 | 42.18 |
| Tuesday | 289 | 40.75 |
| Wednesday | 251 | 42.76 |
| Thursday | 265 | 40.29 |
| Friday | 257 | 40.25 |
| Saturday | 324 | 42.47 |
| Sunday | 306 | 41.62 |

**Finding:** **Saturday** has the highest order volume, with **324 orders**.

---

## 10. Cancellation Analysis

| Cancellation Reason | Orders | Percentage |
|---|---:|---:|
| Customer changed mind | 31 | 18.02% |
| Customer unreachable at delivery | 24 | 13.95% |
| Weather conditions | 24 | 13.95% |
| Item unavailable | 22 | 12.79% |
| Excessive wait time | 22 | 12.79% |
| Restaurant too busy | 21 | 12.21% |
| No drivers available | 18 | 10.47% |
| Restaurant closed unexpectedly | 10 | 5.81% |

**Finding:** The most common cancellation reason is **customer changed mind**, accounting for 18.02% of cancellations.

---

## 11. Driver Analysis

| Driver ID | First Name | Delivered Orders | Avg. Delivery Time | Avg. Delay | Avg. Customer Rating |
|---:|---|---:|---:|---:|---:|
| 1 | Preet | 54 | 35.30 | 2.80 | 3.74 |
| 6 | Diego | 52 | 37.46 | 1.88 | 3.69 |
| 9 | Tyler | 45 | 40.22 | 4.13 | 3.58 |
| 2 | Keisha | 42 | 38.05 | 2.26 | 3.79 |
| 4 | Jordan | 42 | 36.50 | 3.14 | 3.60 |
| 3 | Jordan | 40 | 41.33 | 5.08 | 3.58 |
| 10 | Tyler | 39 | 41.21 | 8.64 | 3.59 |
| 5 | Diego | 37 | 34.00 | 0.78 | 3.68 |
| 8 | Ashley | 36 | 44.17 | 9.83 | 3.83 |
| 7 | Marcus | 29 | 37.31 | 1.69 | 3.66 |

---

## 12. Customer Analysis

| Customer ID | Orders | Total Spend | Average Order Value | Average Rating |
|---:|---:|---:|---:|---:|
| 1179 | 3 | 196.30 | 65.43 | 4.00 |
| 1437 | 2 | 188.42 | 94.21 | 4.00 |
| 859 | 2 | 179.68 | 89.84 | 3.00 |
| 3604 | 3 | 175.24 | 58.41 | 3.67 |
| 6580 | 3 | 166.21 | 55.40 | 3.33 |
| 1281 | 4 | 158.95 | 39.74 | 3.50 |
| 3536 | 2 | 157.08 | 78.54 | 3.50 |
| 6609 | 3 | 151.50 | 50.50 | 3.00 |
| 1881 | 3 | 151.35 | 50.45 | 4.00 |
| 1435 | 2 | 144.57 | 72.28 | 3.50 |

---

## 13. Revenue Concentration

**Top 10% customer revenue share: 21.81%**

**Finding:** The top 10% of customers generate approximately **21.81% of total customer revenue**, indicating that revenue is not extremely concentrated among a small group of customers.

---

## 14. Correlation Matrix

| Variable | Subtotal | Delivery Fee | Tip | Total | Estimated Delivery | Actual Delivery | Delivery Delay | Rating |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Subtotal | 1.00 | NaN | 0.74 | 0.99 | 0.00 | -0.01 | -0.02 | 0.02 |
| Delivery Fee | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| Tip | 0.74 | NaN | 1.00 | 0.82 | -0.01 | -0.01 | -0.00 | 0.03 |
| Total | 0.99 | NaN | 0.82 | 1.00 | 0.00 | -0.01 | -0.02 | 0.02 |
| Estimated Delivery | 0.00 | NaN | -0.01 | 0.00 | 1.00 | 0.55 | 0.09 | -0.01 |
| Actual Delivery | -0.01 | NaN | -0.01 | -0.01 | 0.55 | 1.00 | 0.88 | -0.02 |
| Delivery Delay | -0.02 | NaN | -0.00 | -0.02 | 0.09 | 0.88 | 1.00 | -0.02 |
| Rating | 0.02 | NaN | 0.03 | 0.02 | -0.01 | -0.02 | -0.02 | 1.00 |

---

## 15. Strongest Potentially Interesting Relationships

| Variable | Total | Estimated Delivery | Actual Delivery | Delivery Delay | Rating |
|---|---:|---:|---:|---:|---:|
| Total | 1.00 | 0.00 | -0.01 | -0.02 | 0.02 |
| Estimated Delivery | 0.00 | 1.00 | 0.55 | 0.09 | -0.01 |
| Actual Delivery | -0.01 | 0.55 | 1.00 | 0.88 | -0.02 |
| Delivery Delay | -0.02 | 0.09 | 0.88 | 1.00 | -0.02 |
| Rating | 0.02 | -0.01 | -0.02 | -0.02 | 1.00 |

### Key Relationships

- **Actual delivery time ↔ delivery delay:** 0.88 — strong positive relationship.
- **Estimated delivery time ↔ actual delivery time:** 0.55 — moderate positive relationship.
- **Subtotal ↔ total:** 0.99 — very strong relationship, which is expected because subtotal is a major component of total order value.
- **Tip ↔ total:** 0.82 — strong positive relationship.
- **Delivery delay ↔ rating:** -0.02 — virtually no linear relationship.
- **Order value ↔ delivery delay:** -0.02 — virtually no relationship.

## Rating Difference
Average rating — delayed: 3.67
Average rating — non-delayed: 3.75
Difference: -0.08 rating points

---

## 16. EDA Findings Summary

| Analysis | Business Question | Status |
|---|---|---|
| Order value distribution | Are order values concentrated or skewed? | Completed |
| Delivery delay distribution | How severe are delivery delays? | Completed |
| Delivery performance | How often are orders early, on time, or delayed? | Completed |
| Delay vs. rating | Are delayed orders associated with lower ratings? | Statistical test completed |
| Order value vs. delay | Do high-value orders experience different delays? | Completed |
| Hourly demand | When is demand highest? | Completed |
| Cancellation reasons | What are the main cancellation drivers? | Completed |
| Customer revenue concentration | How concentrated is customer spending? | Completed |

--- 

CONCLUSION SO FAR FOR RATING DIFFERENCE.

Delayed orders received an average rating of 3.67 compared with 3.75 for non-delayed orders, a difference of 0.08 rating points. 
The Mann–Whitney U test indicated that the difference was statistically significant (p = 0.0264). However, the small effect in 
average rating and the very weak correlation between delay duration and rating (r ≈ −0.02) suggest that delivery delay alone has 
limited explanatory power for customer ratings.