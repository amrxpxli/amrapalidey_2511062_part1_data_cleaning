# Cleaning Log

## Overview

This document records the data cleaning and validation activities performed on the retail orders dataset. The objective was to improve data quality, ensure consistency, and prepare the dataset for reliable business analysis and reporting.

---

## Text Standardization

The following text fields were cleaned and standardized:

* customer_name
* segment
* region
* state
* city
* category
* sub_category
* ship_mode
* payment_status
* order_status

The cleaning process included removing leading and trailing spaces, eliminating extra internal spaces, standardizing capitalization, correcting inconsistent text values, and replacing unwanted characters where necessary. Similar category names were also standardized to ensure consistent reporting.

---

## Date Validation

The **order_date** and **ship_date** fields were converted into a consistent **DD-MM-YYYY** format.

During validation:

* Missing dates were identified.
* Invalid or unrecognized date values were flagged.
* Records with a ship date occurring before the corresponding order date were marked as invalid shipping records.
* A new field, **shipping_delay_days**, was created to calculate the number of days between the order date and the ship date.

---

## Duplicate Handling

Duplicate records were reviewed before any removal was performed.

Exact duplicate rows were identified, and duplicate copies were removed while preserving a single original record.

For records sharing the same **order_id** but containing conflicting information, no records were deleted. Instead, these records were clearly flagged for manual review to avoid accidental data loss and to maintain data integrity.

---

## Business Rules Applied

Several business rules were enforced to improve the quality and reliability of the dataset.

Missing values in the **region** field were replaced with **"Unknown"** to maintain completeness.

Missing values in **ship_mode** were also replaced with **"Unknown"** and documented for reporting purposes.

Missing **discount** values were replaced with **0** only when the remaining sales-related fields contained valid information.

Negative discount values and discounts exceeding the permitted business range were identified as invalid and flagged for further review.

Orders with a status of **Cancelled** and transactions with a **Failed** payment status were retained in the dataset for audit purposes but excluded from the completed sales summary.

Orders marked as **Refunded** were retained and identified separately so they could be summarized independently from completed sales.

Records where the **ship_date** occurred before the **order_date** were classified as invalid shipping records.

---

## Outcome

The dataset has been successfully cleaned, standardized, and validated according to the specified business requirements. Data inconsistencies were corrected wherever appropriate, while records requiring manual verification were preserved and clearly flagged instead of being removed. The resulting dataset is suitable for downstream analysis, dashboard creation, and business reporting.
