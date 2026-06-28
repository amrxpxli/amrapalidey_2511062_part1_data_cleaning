# Retail Sales Data Cleaning and Validation Project

## Problem Summary

The objective of this project was to transform a raw retail sales dataset into a clean, validated, and analysis-ready dataset. The original data contained inconsistencies in text formatting, missing values, duplicate records, invalid discounts, date issues, and calculation errors that could affect business reporting and decision-making.

The project involved cleaning the dataset, applying business validation rules, creating calculated fields, generating summary reports, and preparing pivot table summaries for business analysis.

---

# Dataset Description

The dataset contains order-level retail sales transactions exported from multiple internal business systems.

Each record includes customer information, product details, order information, shipping details, pricing, discounts, sales values, and profit-related fields.

The dataset was cleaned and validated before being used for reporting and dashboard development.

---

# Tools Used

The following tools and features were used throughout the project:

* Microsoft Excel
* Excel Formulas
* Pivot Tables
* Conditional Formatting
* Sort and Filter
* Find & Replace
* Flash Fill
* TRIM
* SUBSTITUTE
* IF, YEAR, MONTH, TEXT
* Data Validation
* Markdown (.md) documentation

---

# Cleaning Steps Performed

The dataset was cleaned in multiple stages.

### Text Cleaning

The following fields were standardized:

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

Cleaning actions included:

* Removing leading and trailing spaces
* Removing extra internal spaces
* Standardizing capitalization
* Correcting inconsistent text values
* Replacing unwanted characters where appropriate

---

### Date Cleaning

The **order_date** and **ship_date** fields were standardized into a consistent **DD-MM-YYYY** format.

Validation included:

* Missing date detection
* Invalid date detection
* Ship date before order date validation
* Calculation of **shipping_delay_days**

---

### Duplicate Handling

Duplicate records were reviewed using two approaches:

* Exact duplicate rows were removed while retaining a single original record.
* Duplicate **order_id** values containing conflicting information were retained and flagged for manual review.

---

### Calculated Columns

The following calculated columns were added:

* cleaned_discount
* calculated_sales
* calculated_profit
* profit_margin
* shipping_delay_days
* order_month
* order_year
* data_quality_flag

---

# Business Rules Applied

The following business rules were implemented:

* Missing **region** values were replaced with **Unknown**.
* Missing **ship_mode** values were replaced with **Unknown**.
* Missing **discount** values were replaced with **0** only when other sales-related fields were valid.
* Negative discount values were flagged as invalid.
* Discounts exceeding the permitted range were flagged as invalid.
* Cancelled orders were excluded from completed sales summaries.
* Failed payment records were excluded from completed sales summaries.
* Refunded orders were summarized separately.
* Records with ship dates earlier than order dates were flagged as invalid.
* Conflicting duplicate records were retained and marked for manual review.

---

# Summary of Data Quality Issues Found

The data quality assessment identified several issues requiring correction:

* Inconsistent text formatting
* Missing values
* Invalid date formats
* Ship dates before order dates
* Exact duplicate records
* Duplicate order IDs with conflicting information
* Missing and invalid discount values
* Order status inconsistencies
* Sales and profit calculation mismatches

All identified issues were either corrected or clearly flagged for further investigation.

---

# Summary of Final Pivot Reports

The following pivot summaries were created:

1. Sales and Profit by Region
2. Sales and Profit by Category and Sub-Category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded, Cancelled, and Failed Orders by Region
6. Monthly Sales Trend

Sorting and filtering were applied where appropriate to improve readability and highlight key business trends.

---

# Key Business Insights

The cleaned dataset provides several valuable business insights:

* Regional sales performance can be compared accurately after data standardization.
* Product categories and sub-categories with the highest sales and profitability are easily identified.
* Customer segments can be evaluated based on average profit margins.
* Monthly sales trends support seasonal performance analysis.
* Cancelled, refunded, and failed-payment orders are isolated from completed sales reporting, resulting in more accurate business metrics.
* Standardized data improves the reliability of dashboards and management reports.

---

# Assumptions and Limitations

### Assumptions

* Blank discount values represent no discount when all other sales fields are valid.
* Missing region and ship mode values were replaced with **Unknown**.
* Discount values are expected to fall within the defined business range.
* Date calculations are performed only when valid dates are available.

### Limitations

* Some records require manual verification because conflicting business information cannot be resolved automatically.
* Business-specific category mappings may require further refinement if new naming variations are introduced.
* The quality of the final analysis depends on the accuracy of the original source data.
* Business rules are based on the project specification and may differ from production business processes.

---

# Screenshots Included

The project submission includes screenshots demonstrating:

* Cleaned dataset
* Calculated columns
* Data quality report
* Pivot summary report
* Dashboard
* Dashboard story
* Chart selection justification

These screenshots provide visual evidence of the completed data cleaning, validation, reporting, and analysis tasks.

---

# Conclusion

This project successfully transformed the raw retail sales dataset into a structured, validated, and analysis-ready dataset. Data quality issues were systematically identified, corrected, or flagged, ensuring transparency and auditability throughout the cleaning process. The resulting dataset supports reliable reporting, dashboard creation, and business decision-making while adhering to the specified business rules and project requirements.
