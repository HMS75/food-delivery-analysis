# Cleaning Log

## 1. ID Relationships

The orders table references customer, restaurant, and driver IDs
that extend beyond the available parent-table populations.

The mismatch was investigated and determined to represent a
dataset-scope limitation rather than individual corrupt records.

No IDs were artificially remapped and no orders were deleted.

## 2. Missing Values

Cancellation reason, actual delivery time, and rating were retained
as NULL where they were structurally not applicable based on order
status.

No imputation was performed.

## 3. Text Standardization

Leading/trailing whitespace was removed from text fields.

Order status values were standardized to lowercase.

## 4. Date Transformation

[Document your actual date conversion.]

## 5. Analytical Features

[List the features you actually created.]

## 6. Outlier Treatment

Long deliveries and high-value orders were retained because they
represent potentially legitimate business events.

Binary flags were created for downstream analysis.

## 7. Validation

Row counts remained unchanged.

Duplicate checks passed.

Business validity checks passed.'