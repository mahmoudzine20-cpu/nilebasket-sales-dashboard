# NileBasket Markets — Sales Performance

A five-page Power BI report built on three years of point-of-sale data from a 12-store grocery chain in Egypt. It answers four questions: is the business growing, when does demand happen, what sells, and who is actually buying.

![Home](images/01-home.jpg)

## The finding

**44.2% of revenue is walk-in trade, and the top five customers are under 1% of revenue.**

That changes the strategy. Loyalty is not the growth lever for this business — timing and product mix are. The report is built to prove that rather than assert it.

## The data

About 20,000 raw POS transaction rows, cleaned down to **19,435 valid line items** and 30,960 units.

| Metric | Value |
| --- | --- |
| Net revenue | EGP 2,107,314 |
| Discounts applied | EGP 66,098 |
| Baskets | 6,132 |
| Average basket | EGP 343.66 |
| Lines per basket | 3.17 |
| Revenue per unit | EGP 68.07 (up from 52.84 in 2023) |
| Products / stores / registered customers | 46 / 12 / 1,140 |

Revenue grew from EGP 511,224 in 2023 to EGP 694,448 in 2024 and EGP 901,642 in 2025 — **+76% over two years**.

## Cleaning the data

The raw extract is 20,000 POS lines, exported the way the till actually wrote them: mixed date formats, numbers stored as text, three spellings for every channel. The cleaning runs entirely in Power Query, so every step is visible in `powerbi/` and re-runnable.

1. **Text columns.** Every text field is trimmed and stripped of non-printable characters, and customer names are uppercased, so `"Cairo "` and `"cairo"` are not two different cities.
2. **Duplicates.** Fully duplicated rows are removed.
3. **Dates.** `TxnDate` arrives in three formats at once: `2023-01-31`, `31-Jan-2023` and `31/01/2023`. Each is parsed with its own explicit format. A row whose date matches none of them is dropped rather than guessed, because a wrong date quietly moves revenue into the wrong month and takes the year-on-year comparison with it.
4. **Numbers stored as text.** `Quantity` and `UnitPrice` carry stray characters. Digits are extracted, non-numeric and non-positive unit prices are dropped, and quantities are sanity-bounded to plus or minus 1000 to kill data-entry typos.
5. **Missing discounts.** A null `DiscountPct` becomes 0, so it does not fall out of an average.
6. **Channel.** Three channels appear under several spellings: `in store`, `Instore`, `IN-STORE`, `in-store`, `On-line`, `On-Line`, `Delivery`, `Delivery App`. All are normalised to In-Store, Online and Delivery App.
7. **Redundant columns.** `Region` is dropped. The store master owns geography, and duplicating it in the fact table only invites the two copies to disagree.
8. **Anonymous customers.** Blank and `CUST-99999` customer IDs are mapped to `CUST-00000`, the walk-in pseudo-customer.

That leaves **19,435 valid line items** from 20,000. The 565 that fell out along the way were duplicates, unparseable dates or impossible prices.

## The model and its relationships

![Star schema](images/star-schema.png)

One fact table, five dimensions, and every relationship many-to-one from `FactSales` on a single text key, filtering one way only. Nothing in the model leaves you guessing which direction a filter travels.

| From | To | Key |
| --- | --- | --- |
| `FactSales` | `DimDate` | `TxnDate` to `Date` |
| `FactSales` | `DimProduct` | `ProductCode` |
| `FactSales` | `DimStore` | `StoreCode` |
| `FactSales` | `DimCustomer` | `CustomerID` |
| `FactSales` | `DimChannel` | `Channel` |

Measures live in separate `KPI`, `Ratio`, `Ranking` and time-intelligence tables instead of being piled onto the fact table, so the field list stays readable and the measures are reusable across pages.

Two analytical decisions worth calling out:

- `CUST-00000` is a walk-in pseudo-customer, not a person. It is excluded from every top-customer ranking. Leaving it in produces a "best customer" who is actually the anonymous majority of the business.
- `FactSales.Hour` is stored as text for readability, so a hidden numeric `HourNumber` column carries the sort order. Without it the hour axis sorts alphabetically and 10am lands before 2am.

## The pages

| | |
| --- | --- |
| ![Overview](images/02-overview.jpg) | **Overview** — three years of growth, and where revenue concentrates by category and store. |
| ![Time and Channel](images/03-time-channel.jpg) | **Time & Channel** — which day, which hour, and how much Ramadan changes the shape of demand. |
| ![Products](images/04-products.jpg) | **Products** — a long tail: the top five products carry about a third of revenue. |
| ![Customers](images/05-customers.jpg) | **Customers** — walk-in versus registered, and the top customers table. |

## Numbers worth knowing

- Friday is the busiest day at **18.1%** of revenue.
- **17:00 to 21:00** carries **42.1%** of revenue.
- Ramadan days run **22.7%** more revenue per day than non-Ramadan days.
- The top five products are **35.7%** of revenue.
- Walk-in share is **44.2%**; the top five customers are **0.9%**.

## What I would do next with this

1. Staff the 17:00–21:00 window to the volume it actually carries, instead of to opening hours.
2. Build a Ramadan stock and staffing plan, since the per-day lift is measurable.
3. Convert walk-in to registered at the till — the 44.2% is the single biggest untapped data source.

## Built with

Power BI Desktop (PBIP project format), DAX, Power Query. Custom report theme, a designed HTML cover page, and a star schema built from a flat POS extract.

## The project

The full Power BI project is in [`powerbi/`](powerbi/) in the PBIP project format. Open `Nile Basket2.pbip` in Power BI Desktop (it needs **File → Options → Preview features → Power BI Project (.pbip) save option** enabled).

The queries point at a local folder for the source CSVs. On your machine, open Power Query and repoint the `data` source to the `data/` folder in this repo. The four files keep the same names.
