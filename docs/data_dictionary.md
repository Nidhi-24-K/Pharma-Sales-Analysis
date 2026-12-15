# Data Dictionary — Aurevia Sales Workbook

> The dataset is synthetic and represents a fictional company.

## Main transaction table

The workbook includes a raw sales sheet (`Sales_Raw`) and a cleaned/analysis sheet (`Sales(copy)`). The cleaned sheet includes original fields alongside standardised and calculated fields.

| Field | Description |
|---|---|
| `order_id` | Synthetic transaction/order identifier |
| `order_date` | Original order date value |
| `order_date_clean` | Standardised order date |
| `Year` | Calendar year derived from the cleaned order date |
| `Quarter` | Calendar quarter derived from the cleaned order date |
| `product_name` | Original product label |
| `product_name_clean` | Standardised product name |
| `category` | Original product category |
| `category_clean` | Standardised product category |
| `region` | Original region label |
| `Region_clean` | Standardised region |
| `city` | City associated with the order |
| `channel_old` | Original channel label |
| `Channel` | Standardised sales channel |
| `sales_rep_id` | Synthetic sales representative identifier |
| `sales_rep_name` | Original representative name |
| `Sales_Representative_Name` | Standardised representative name |
| `quantity` | Original quantity value |
| `quantity_clean` | Cleaned quantity |
| `unit_price` | Original unit price |
| `unit_price_clean` | Cleaned unit price |
| `discount_pct` | Original discount percentage |
| `discount_pct_clean` | Cleaned discount percentage |
| `Sales` | Calculated sales amount after discount |
| `Customer_ID` / `customer_id2` | Customer identifier fields |

## Supporting sheets

- `Product_Master`: product IDs, product names, and categories.
- `Name_Map`: mapping tables for product/channel naming corrections and city/state/region mapping.
- `Rep_Roster`: sales representative ID, name, region, and hire year.
- `Analysis`: PivotTable summaries and calculations.
- `Dashboard`: interactive executive dashboard.

## Calculation note

Sales is calculated from the values of fields from quantity, unit price, and discount.
