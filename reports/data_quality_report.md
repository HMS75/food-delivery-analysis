# Data Quality Report

(Detect missing values → investigate them → compare against business status → determine whether they're legitimate → decide treatment)

## 1. Dataset Overview

| Table | Rows | Columns | Grain |
|---|---:|---:|---|
| Customers | 500 | 6 | One row per customer |
| Drivers | 10 | 6 | One row per driver |
| Orders | 2,000 | 16 | One row per order |
| Restaurants | 20 | 7 | One row per restaurant |

(orders increased from 16 to 24 columns after analytical feature engineering. Updated rows in docs - data_inventory)
---

## 2. Missing Values

| Table | Column | Missing Count | Missing % | Treatment |
|---|---|---:|---:|---|
| Customers | None | 0 | 0% | No treatment required |
| Drivers | None | 0 | 0% | No treatment required |
| Orders | `cancellation_reason` | 1,828 | 91.4% | Retain as NULL; validated against order status |
| Orders | `actual_delivery_min` | 172 | 8.6% | Retain as NULL for cancelled orders |
| Orders | `rating` | 172 | 8.6% | Retain as NULL for cancelled orders |
| Restaurants | None | 0 | 0% | No treatment required |

The missing values in the `orders` table were investigated against `status` before determining their treatment. The analysis confirmed that the missingness is structurally related to cancelled orders rather than being caused by random data loss.

---

## 3. Duplicate Records

| Table | Duplicate Rows | Finding |
|---|---:|---|
| Customers | 0 | No duplicate records found |
| Drivers | 0 | No duplicate records found |
| Orders | 0 | No duplicate records found |
| Restaurants | 0 | No duplicate records found |

No duplicate records were identified across any of the four tables.

---

## 4. Primary Key Checks

| Table | ID Column | Unique? | Finding |
|---|---|---|---|
| Customers | `customer_id` | Yes | No duplicate customer IDs |
| Drivers | `driver_id` | Yes | No duplicate driver IDs |
| Orders | `id` | Yes | No duplicate order IDs |
| Restaurants | `restaurant_id` | Yes | No duplicate restaurant IDs |

All identified primary-key columns contain unique values.

---

## 5. Order Status & Missing-Value Validation

### Order Status Distribution

| Status | Count | Percentage |
|---|---:|---:|
| Delivered | 1,828 | 91.4% |
| Cancelled | 172 | 8.6% |
| **Total** | **2,000** | **100%** |

### Missing Values by Order Status

| Status | `cancellation_reason` Missing | `actual_delivery_min` Missing | `rating` Missing |
|---|---:|---:|---:|
| Delivered | 1,828 | 0 | 0 |
| Cancelled | 0 | 172 | 172 |

### Findings

1. The dataset contains 1,828 delivered orders (91.4%) and 172 cancelled orders (8.6%).
2. `cancellation_reason` is populated for all cancelled orders and missing for all delivered orders.
3. `actual_delivery_min` is populated for all delivered orders and missing for all cancelled orders.
4. `rating` is populated for all delivered orders and missing for all cancelled orders in this dataset.
5. The observed missing-value patterns are fully explained by `status`, so no imputation is required for these fields.

---

## 6. Business Validity Checks

| Table | Column | Rule | Violations |
|---|---|---|---:|
| Orders | `actual_delivery_min` | Must not be negative | 0 |
| Orders | `total` | Must not be negative | 0 |
| Orders | `rating` | Must be between 1 and 5 | 0 |
| Orders | `actual_delivery_min` | Values ≥ 120 minutes flagged as unusual | 30 |
| Orders | `total` | Values above 99th percentile flagged as unusual | 20 |
| Restaurants | `cuisine_type` | Check for unexpected/inconsistent categories | 0 |

### Interpretation

No impossible values were identified in the core business-validity checks.

However, 30 deliveries took at least 120 minutes and 20 orders had totals above the 99th percentile. These observations are considered **unusual rather than invalid** and will be retained for further exploratory analysis rather than automatically removed.

This distinction prevents legitimate but unusual business events from being incorrectly treated as data errors.

---

## 7. Referential Integrity

| Relationship | Orders FK Range | Parent ID Range | Apparent Unmatched References |
|---|---:|---:|---:|
| `orders.customer_id` → `customers.id` | 6–7,999 | 1–500 | 1,885 |
| `orders.restaurant_id` → `restaurants.id` | 1–118 | 1–20 | 1,636 |
| `orders.driver_id` → `drivers.id` | 1–45 | 1–10 | 1,541 |

### Interpretation

The initial foreign-key validation identified a large number of apparent unmatched references. Further investigation showed that the related tables contain different ID ranges.

The `orders` table references customers with IDs from 6–7,999, while the available `customers` table contains only IDs 1–500. Similarly, orders reference restaurants with IDs up to 118 while only 20 restaurants are available, and drivers with IDs up to 45 while only 10 drivers are available.

Therefore, these unmatched references should **not be classified as individual corrupt records**. They indicate that the `customers`, `restaurants`, and `drivers` tables represent smaller populations than those referenced by the orders dataset.

No records will be artificially deleted or reassigned based on this check. The limitation will be documented as part of the dataset's scope.

---

## 8. Categorical Consistency

| Table | Column | Finding |
|---|---|---|
| Restaurants | `cuisine_type` | All 20 restaurants are categorized as `American` |
| Orders | `status` | Contains two categories: `delivered` and `cancelled` |
| Orders | `cancellation_reason` | Presence is consistent with cancelled orders |

The `cuisine_type` column contains only `American` across all 20 restaurants. This is not a data-quality violation, but it limits the usefulness of cuisine-level comparative analysis.

The `status` field contains two observed categories: `delivered` and `cancelled`.

---

## 9. Initial Findings

1. The dataset consists of four related tables: customers, drivers, orders, and restaurants.
2. The `orders` table contains 2,000 records, with one row representing one order.
3. No duplicate records were identified across the four tables.
4. All identified primary-key columns passed uniqueness checks.
5. Missing values in `cancellation_reason`, `actual_delivery_min`, and `rating` are structurally explained by cancelled orders and do not require imputation.
6. No negative delivery times, negative order totals, or invalid ratings were detected.
7. Thirty unusually long deliveries and twenty unusually high-value orders were identified for further investigation.
8. All restaurants currently have `American` as their cuisine category, limiting cuisine-level analysis.
9. Initial referential-integrity mismatches were investigated and were found to result from different population sizes between the orders table and the available parent tables. The parent tables contain only subsets of the entities referenced by orders, so the unmatched IDs were not treated as corrupt records.
10. The dataset is suitable for further exploratory analysis, SQL-based business analysis, and dashboard development, with the documented limitation that the available customer, restaurant, and driver tables represent only subsets of the entities referenced by the orders table.

Additionally, 

orders
├── customers:    IDs up to 7,999
├── restaurants:  IDs up to 118
└── drivers:      IDs up to 45

available parent tables
├── customers:    500
├── restaurants:  20
└── drivers:      10