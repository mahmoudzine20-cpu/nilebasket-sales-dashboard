# Data Dictionary: Nile Basket Markets POS Extract

Nile Basket Markets is a fictional supermarket chain. Every store, product, customer and
transaction in this folder is synthetic. Nothing here comes from a real business.

## Files

| File | Rows | What it is |
| --- | --- | --- |
| `raw_transactions.csv` | 20,000 | The POS export, exactly as a till system would hand it over. Deliberately dirty. This is the only file you import into Power BI. |
| `product_master.csv` | 46 | Product list: clean name, category, subcategory, brand, unit cost. |
| `store_master.csv` | 12 | Store list: clean name, city, region, store format, opening date. |
| `customer_master.csv` | 1,201 | Customer list: clean name, city, segment, join date. Includes one `CUST-00000` row for walk-in sales. |

The three master files are the chain's reference data. A real POS export never carries clean
product or store names, because the till prints whatever the cashier's screen shows. So the
export is joined to the masters on the codes, and the masters win.

---

## raw_transactions.csv

19 columns, no header types, everything read as text on import.

| # | Column | Type in the export | What it means | What is wrong with it |
| --- | --- | --- | --- | --- |
| 1 | `ReceiptNo` | text | Receipt number, `R-<year>-<sequence>`. Unique per receipt across the whole chain. | Clean. Use it to count transactions. |
| 2 | `LineNo` | whole number | Line number inside the receipt. | Clean. |
| 3 | `TxnDate` | text | Date of the sale. | Three formats mixed: `12/02/2025` (12,095 rows), `2025-02-12` (5,987), `11-Jan-2023` (1,909). 9 rows are blank and 21 hold impossible dates such as `31/02/2024` or `2024-13-45`. |
| 4 | `TxnTime` | text | Time of the sale. | Two formats mixed: `18:56:09` (14,415 rows) and `8:43 AM` (5,540). 45 rows are blank. |
| 5 | `StoreCode` | text | Store key, `ST-01` … `ST-12`. | Clean. This is the only reliable store field. |
| 6 | `StoreName` | text | Store name typed at the till. | 43 different spellings for 12 stores: `Nasr City`, `nasr city`, `NASR CITY`, `Nasr City Branch`, `NasrCity`. Do not group on it. |
| 7 | `City` | text | City of the store. | 14 spellings: `Cairo`, `cairo`, `CAIRO`, `Cairo ` (trailing space). |
| 8 | `Region` | text | Region of the store. | Blank in 14,071 of 20,000 rows, and in 1,202 of the 5,929 rows that do have a value it does not match the store's real region, because the value comes from a stale till default. Do not use this column. Region comes from `store_master.csv`. |
| 9 | `Channel` | text | Sales channel: `In-Store`, `Online`, `Delivery App`. | 13 spellings: `in store`, `Instore`, `IN-STORE`, `in-store`, `Online`, `ONLINE`, `online`, `On-line`, `Delivery`, `delivery app`, `DELIVERY APP`. |
| 10 | `CustomerID` | text | Customer key, `CUST-00001` … `CUST-01200`. | Blank for walk-in sales (8,694 rows). 40 rows carry `CUST-99999`, an ID that exists in no customer file. 1,150 rows are lower case (`cust-00108`). |
| 11 | `CustomerName` | text | Customer name typed at the till. | Mixed case. Blank for walk-in. Never used: the name comes from `customer_master.csv`. |
| 12 | `ProductCode` | text | Product key, `P-1001` … `P-1046`. | A few hundred rows have a leading space. |
| 13 | `ProductName` | text | Product name typed at the till. | 184 spellings: `Horus Tea 250g`, `HORUS TEA 250G`, `horus tea 250g`, plus trailing spaces. Never used: the name comes from `product_master.csv`. |
| 14 | `Category` | text | Product category typed at the till. | 25 values for 10 categories, including the typo `Beverges`. Never used: the category comes from `product_master.csv`. |
| 15 | `Quantity` | text | Units sold on the line. | 1,181 rows carry the suffix `pcs` (`2 pcs`). 25 rows are blank. 5 rows hold `9999`, an obvious keying error. 244 rows are negative, which are genuine returns. |
| 16 | `UnitPrice` | text | Price per unit in EGP at the time of sale. | Currency prefix in the text: `EGP 24.50` (10,376 rows), `E£24.50` (4,056), plain `24.50` (5,556), and thousands separators such as `EGP 1,234.50`. 6 rows are `N/A`, 6 rows are `0.00`. |
| 17 | `DiscountPct` | text | Line discount. | Three encodings for the same thing: `10%` (percent), `0.10` (decimal), ` 10% ` (padded with spaces). 4,839 rows are blank, meaning no discount. 15 rows hold `150%`, an impossible discount. |
| 18 | `PaymentMethod` | text | How the customer paid. | 10 spellings: `Cash`, `cash`, `CASH`, `Card`, `card`, `Visa`, `Credit Card`, `credit card`, `Wallet`, `wallet`. |
| 19 | `LineTotal` | text | Line total as the till printed it. | Currency prefix and thousands separators like `UnitPrice`, and in 74 rows it does not equal `Quantity × UnitPrice × (1 − Discount)`. Never trust it. Recompute. |

### Why the export is dirty on purpose

Each defect above maps to one cleaning step in the build guide, and each step has a row count
you can check. That is the point of the project: the cleaning is the work, not an obstacle
before the work.

---

## product_master.csv

| Column | Type | Meaning |
| --- | --- | --- |
| `ProductCode` | text | Join key to the fact table. |
| `ProductName` | text | Clean display name. |
| `Category` | text | One of 10: Beverages, Dairy, Bakery, Snacks, Frozen, Fresh Produce, Meat & Poultry, Household, Personal Care, Baby. |
| `Subcategory` | text | 30 values, e.g. `Carbonated Drinks`, `Cheese`, `Frozen Vegetables`. |
| `Brand` | text | Safa, Zahra, Horus, Wadi, Delta, Nile, Nile Dairy, Local. |
| `UnitCost` | decimal | What the chain pays per unit, in EGP, at today's cost. Not the cost on the sale date, so any margin built on it is indicative. |
| `UnitOfMeasure` | text | Bottle, Can, Carton, Pack, Jar, Tub, Bag, Bar, Box, kg, Tube, Tin. |

## store_master.csv

| Column | Type | Meaning |
| --- | --- | --- |
| `StoreCode` | text | Join key to the fact table. |
| `StoreName` | text | Clean display name. |
| `City` | text | Cairo, Giza, Alexandria, Mansoura. |
| `Region` | text | Greater Cairo, Alexandria, Delta. |
| `StoreFormat` | text | Hypermarket, Supermarket, Express. |
| `OpenDate` | date | When the store opened. All 12 stores were open for the whole period. |

## customer_master.csv

| Column | Type | Meaning |
| --- | --- | --- |
| `CustomerID` | text | Join key to the fact table. `CUST-00000` is the walk-in placeholder. |
| `CustomerName` | text | Clean display name. |
| `City` | text | City on the loyalty record. |
| `Segment` | text | Walk-in, Registered, Loyalty Silver, Loyalty Gold. |
| `JoinDate` | date | First purchase date for customers who bought something, otherwise a registration date. |

---

## The cleaned fact table

After the Power Query steps, `FactSales` holds these columns. This is what the model and every
measure in `dax_measures.txt` expect.

| Column | Type | Source |
| --- | --- | --- |
| `ReceiptNo` | text | `ReceiptNo` |
| `LineNo` | whole number | `LineNo` |
| `TxnDate` | date | parsed from `TxnDate` |
| `TxnTime` | time | parsed from `TxnTime`, blanks set to 00:00:00 |
| `Hour` | whole number | hour of `TxnTime` |
| `StoreCode` | text | `StoreCode` |
| `Channel` | text | `Channel`, standardised to three values |
| `CustomerID` | text | `CustomerID`, blanks and unknown IDs set to `CUST-00000` |
| `ProductCode` | text | `ProductCode` |
| `Quantity` | whole number | parsed from `Quantity`, negatives kept |
| `UnitPrice` | decimal | parsed from `UnitPrice` |
| `DiscountPct` | decimal | parsed from `DiscountPct`, 0 to 1 |
| `GrossAmount` | decimal | `Quantity × UnitPrice` |
| `DiscountAmount` | decimal | `GrossAmount × DiscountPct` |
| `NetAmount` | decimal | `GrossAmount − DiscountAmount` |

19,435 rows, 6,132 receipts, EGP 2,107,314.46 net revenue.
