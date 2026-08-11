# Compilation of `04_mainMySQL.ipynb` Outputs

## Q1 — How large is the business?

| Metric              |     Value |
| ------------------- | --------: |
| Total orders        |     2,000 |
| Delivered orders    |     1,828 |
| Cancelled orders    |       172 |
| Total order value   | 83,018.73 |
| Average order value |     41.51 |

## Q2 — What percentage of orders are cancelled?

| Metric            | Value |
| ----------------- | ----: |
| Total orders      | 2,000 |
| Cancelled orders  |   172 |
| Cancellation rate | 8.60% |

## Q3 — Why were orders cancelled?

| Cancellation reason              | Cancelled orders | % of cancellations |
| -------------------------------- | ---------------: | -----------------: |
| Customer changed mind            |               31 |             18.02% |
| Customer unreachable at delivery |               24 |             13.95% |
| Weather conditions               |               24 |             13.95% |
| Item unavailable                 |               22 |             12.79% |
| Excessive wait time              |               22 |             12.79% |
| Restaurant too busy              |               21 |             12.21% |
| No drivers available             |               18 |             10.47% |
| Restaurant closed unexpectedly   |               10 |              5.81% |

## Q4 — Which restaurants generate the most business?

| Restaurant ID | Restaurant name        | Total orders | Total order value | Avg. order value |
| ------------: | ---------------------- | -----------: | ----------------: | ---------------: |
|             7 | Sushi Express #7       |           28 |          1,237.67 |            44.20 |
|            17 | Ramen Lab #17          |           24 |          1,140.88 |            47.54 |
|             1 | Dragon Palace #1       |           23 |            956.76 |            41.60 |
|            12 | Tokyo Grill #12        |           20 |            935.64 |            46.78 |
|             9 | Spice Route #9         |           22 |            902.95 |            41.04 |
|             6 | Pizza Planet #6        |           18 |            889.25 |            49.40 |
|             4 | Pad Thai Palace #4     |           22 |            887.86 |            40.36 |
|            11 | Wok This Way #11       |           21 |            882.02 |            42.00 |
|            19 | Napoli's #19           |           19 |            879.14 |            46.27 |
|            20 | The Smokehouse #20     |           18 |            868.80 |            48.27 |
|             8 | Thai Orchid #8         |           15 |            809.52 |            53.97 |
|            10 | Wok This Way #10       |           18 |            808.41 |            44.91 |
|             2 | The Breakfast Club #2  |           16 |            784.12 |            49.01 |
|            13 | Masala Kitchen #13     |           20 |            763.73 |            38.19 |
|            18 | Sushi Express #18      |           16 |            684.11 |            42.76 |
|            14 | Wok This Way #14       |           13 |            577.60 |            44.43 |
|             5 | Wing Stop #5           |           15 |            556.51 |            37.10 |
|            16 | Tokyo Grill #16        |           10 |            501.47 |            50.15 |
|            15 | The Breakfast Club #15 |           13 |            482.30 |            37.10 |
|             3 | Wing Stop #3           |           13 |            452.55 |            34.81 |

## Q5 — How much order activity is actually covered by the restaurant table?

| Metric                          |  Value |
| ------------------------------- | -----: |
| Total orders                    |  2,000 |
| Orders with restaurant match    |    364 |
| Orders without restaurant match |  1,636 |
| Restaurant match rate           | 18.20% |

## Q6 — Which customers order most frequently?

| Customer ID | Total orders | Total spend | Avg. order value |
| ----------: | -----------: | ----------: | ---------------: |
|        1281 |            4 |      158.95 |            39.74 |
|        1179 |            3 |      196.30 |            65.43 |
|        6043 |            3 |       66.38 |            22.13 |
|        6609 |            3 |      151.50 |            50.50 |
|        4369 |            3 |       94.69 |            31.56 |
|        6580 |            3 |      166.21 |            55.40 |
|        3604 |            3 |      175.24 |            58.41 |
|        7970 |            3 |      141.75 |            47.25 |
|        2744 |            3 |       99.65 |            33.22 |
|        6854 |            3 |      149.01 |            49.67 |

## Q7 — Which customers are high-value?

**Note:** A threshold of 2,000 is too high for this dataset because the highest observed customer spend is only 196.30. Therefore, the results below use a threshold of 150.

| Customer ID | Total orders | Total spend | Avg. order value |
| ----------: | -----------: | ----------: | ---------------: |
|        1179 |            3 |      196.30 |            65.43 |
|        1437 |            2 |      188.42 |            94.21 |
|         859 |            2 |      179.68 |            89.84 |
|        3604 |            3 |      175.24 |            58.41 |
|        6580 |            3 |      166.21 |            55.40 |
|        1281 |            4 |      158.95 |            39.74 |
|        3536 |            2 |      157.08 |            78.54 |
|        6609 |            3 |      151.50 |            50.50 |
|        1881 |            3 |      151.35 |            50.45 |

## Q8 — When are customers ordering?

| Order hour | Total orders | Avg. order value |
| ---------: | -----------: | ---------------: |
|         11 |          165 |            42.17 |
|         12 |          235 |            42.11 |
|         13 |          176 |            39.42 |
|         14 |           86 |            42.01 |
|         15 |           57 |            41.25 |
|         16 |           75 |            40.57 |
|         17 |          165 |            42.73 |
|         18 |          318 |            40.79 |
|         19 |          296 |            44.02 |
|         20 |          225 |            39.98 |
|         21 |          134 |            41.40 |
|         22 |           68 |            38.57 |

## Q9 — Which day has the highest order volume?

| Day       | Total orders | Avg. order value |
| --------- | -----------: | ---------------: |
| Saturday  |          324 |            42.47 |
| Monday    |          308 |            42.18 |
| Sunday    |          306 |            41.62 |
| Tuesday   |          289 |            40.75 |
| Thursday  |          265 |            40.29 |
| Friday    |          257 |            40.25 |
| Wednesday |          251 |            42.76 |

## Q10 — How does delivery performance look?

| Delivery performance | Order count | % of orders |
| -------------------- | ----------: | ----------: |
| Delayed              |       1,044 |      52.20% |
| Early                |         622 |      31.10% |
| Not Applicable       |         172 |       8.60% |
| On Time              |         162 |       8.10% |

## Q11 — What is the average delivery delay?

| Metric                       | Minutes |
| ---------------------------- | ------: |
| Avg. actual delivery time    |   39.08 |
| Avg. estimated delivery time |   34.46 |
| Avg. delivery delay          |    4.62 |

## Q12 — How many orders were significantly delayed?

| Metric                | Value |
| --------------------- | ----: |
| Long-delivery orders  |    30 |
| % of delivered orders | 1.64% |

## Q13 — Does delivery performance affect customer ratings?

| Delivery performance | Rated orders | Avg. rating |
| -------------------- | -----------: | ----------: |
| On Time              |          162 |        3.65 |
| Delayed              |        1,044 |        3.67 |
| Early                |          622 |        3.77 |

## Q14 — Compare delayed vs. non-delayed orders

| Delivery group | Orders | Avg. rating | Avg. order value |
| -------------- | -----: | ----------: | ---------------: |
| Delayed        |  1,044 |        3.67 |            41.69 |
| Not Delayed    |    784 |        3.75 |            41.24 |

## Q15 — Which drivers handle the most deliveries?

| Driver ID | First name | Assigned orders | Avg. delivery time | Avg. customer rating |
| --------: | ---------- | --------------: | -----------------: | -------------------: |
|         1 | Preet      |              54 |              35.30 |                 3.74 |
|         6 | Diego      |              52 |              37.46 |                 3.69 |
|         9 | Tyler      |              45 |              40.22 |                 3.58 |
|         4 | Jordan     |              42 |              36.50 |                 3.60 |
|         2 | Keisha     |              42 |              38.05 |                 3.79 |
|         3 | Jordan     |              40 |              41.33 |                 3.58 |
|        10 | Tyler      |              39 |              41.21 |                 3.59 |
|         5 | Diego      |              37 |              34.00 |                 3.68 |
|         8 | Ashley     |              36 |              44.17 |                 3.83 |
|         7 | Marcus     |              29 |              37.31 |                 3.66 |

## Q16 — Which drivers have the best delivery performance?

| Driver ID | First name | Delivered orders | On-time/early orders | On-time/early rate |
| --------: | ---------- | ---------------: | -------------------: | -----------------: |
|         2 | Keisha     |               42 |                   25 |             59.52% |
|         6 | Diego      |               52 |                   28 |             53.85% |
|         1 | Preet      |               54 |                   27 |             50.00% |
|         5 | Diego      |               37 |                   18 |             48.65% |
|        10 | Tyler      |               39 |                   18 |             46.15% |
|         4 | Jordan     |               42 |                   19 |             45.24% |
|         7 | Marcus     |               29 |                   13 |             44.83% |
|         9 | Tyler      |               45 |                   20 |             44.44% |
|         8 | Ashley     |               36 |                   13 |             36.11% |
|         3 | Jordan     |               40 |                   14 |             35.00% |

## Q17 — Rank restaurants by revenue

| Restaurant ID | Total orders | Total sales | Revenue rank |
| ------------: | -----------: | ----------: | -----------: |
|            91 |           20 |    1,371.84 |            1 |
|            87 |           17 |    1,285.30 |            2 |
|             7 |           27 |    1,180.62 |            3 |
|            67 |           17 |    1,109.86 |            4 |
|            90 |           19 |    1,093.36 |            5 |
|           ... |          ... |         ... |          ... |
|           116 |           13 |      351.98 |          114 |
|            15 |           10 |      333.15 |          115 |
|            99 |           11 |      324.88 |          116 |
|            27 |           12 |      317.80 |          117 |
|            77 |            7 |      207.49 |          118 |

**Total: 118 restaurants**

## Q18 — Find the top 10% of customers

| Customer ID | Total spend | Spending decile |
| ----------: | ----------: | --------------: |
|        1179 |      196.30 |               1 |
|        1437 |      188.42 |               1 |
|         859 |      179.68 |               1 |
|        3604 |      175.24 |               1 |
|        6580 |      166.21 |               1 |
|         ... |         ... |             ... |
|        7299 |       79.23 |               1 |
|        6633 |       79.20 |               1 |
|         375 |       79.15 |               1 |
|        6838 |       78.97 |               1 |
|        4561 |       78.94 |               1 |

**165 customers in the displayed result**

## Q19 — What percentage of revenue comes from the top customers?

| Metric                |      Value |
| --------------------- | ---------: |
| Top 10% revenue share | **21.81%** |

**Interpretation:** The top 10% of customers account for **21.81% of total delivered revenue**.

## Q20 — Monthly business performance

**Note:** This dataset contains data for only one month (January 2024), so this query does not provide a meaningful month-over-month trend.

| Month   | Total orders | Delivered orders | Cancelled orders | Total order value | Avg. order value |
| ------- | -----------: | ---------------: | ---------------: | ----------------: | ---------------: |
| 2024-01 |        2,000 |            1,828 |              172 |         83,018.73 |            41.51 |
