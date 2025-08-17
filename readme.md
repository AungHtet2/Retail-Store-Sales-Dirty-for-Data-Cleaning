# Data Cleaning & Transformation Of Retail Store Sales
## Overview

The raw retail_store_sales table had several issues: inconsistent item names, missing prices, null values, and no clear discount flag.
I cleaned and standardized the data before inserting into the bronze_retail_store_sales table.

## 1. Standardizing Missing / Inconsistent Item Names

Some rows didn’t have a consistent item field. To fix this, I mapped category + price_per_unit to unique standardized codes:
```sql
CASE 
    WHEN rss.category = 'Patisserie' AND price_per_unit = 41.00 THEN 'Item_25_PAT'
    WHEN rss.category = 'Beverages'  AND price_per_unit = 41.00 THEN 'Item_25_BEV'
    WHEN rss.category = 'Butchers'  AND price_per_unit = 41.00 THEN 'Item_25_BUT'
    WHEN rss.category = 'Milk Products' AND price_per_unit = 39.50 THEN 'Item_24_MILK'
    WHEN rss.category = 'Furniture' AND price_per_unit = 41.00 THEN 'Item_25_FUR'
    -- …continued for all categories
END AS item
```
This ensures every transaction has a consistent item code instead of blanks or mismatched labels.

## 2. Handling Missing price_per_unit

Some records had a null price even though total_spent and quantity were available.
I fixed this by recalculating the price:
```sql
CASE 
    WHEN price_per_unit IS NULL THEN total_spent / ABS(quantity)
    ELSE price_per_unit
END AS price_per_unit
```
This fills missing prices with a derived value instead of leaving them null.

## 3. Filtering Out Invalid Records
Rows with null quantity or total_spent were not useful and could break calculations, so I excluded them:
```sql
WHERE quantity IS NOT NULL AND total_spent IS NOT NULL
```
Only valid transactions are kept in the cleaned table.

## 4. Fixing Nulls in discount_applied
The discount_applied column was missing values. I added a simple business rule:
if a customer spent more than $100, it is marked as True.
```sql
CASE 
    WHEN rss.total_spent >= 100 THEN 'True'
    ELSE 'False'
END AS discount_applied
```
This prevents null values and creates a clear Yes/No flag for analysis.

### Final Outcome

- Consistent item codes across all categories

- Missing prices recalculated instead of left blank

- Invalid/null records removed

- Discount flag standardized (True / False)


### Sql Querry
[Bronze Retail Store Sales](/1%20-%20%20Data%20Cleaning/bronze_retail_store_sales.sql)

[Silver Retail Store Sales(Final and Clean Datasets)](/1%20-%20%20Data%20Cleaning/silver_retail_store_sales.sql) 