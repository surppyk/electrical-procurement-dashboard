# Electrical Equipment Procurement & Inventory Dashboard

An interactive Excel dashboard that tracks procurement spend, supplier delivery performance and stock levels for an electrical equipment distribution business in Nigeria.

> **Data note:** all suppliers, orders and stock figures are **fictional, synthetic practice data** (see the `Data_Dictionary` sheet). Nothing here describes a real company.

![Dashboard](screenshots/dashboard.jpg)

## Business problem

A procurement team needs quick answers to:
- How much are we spending, with whom, and on what?
- Which suppliers deliver late, and by how many days?
- How many orders are still open, and how much stock is outstanding?
- Which items are running low in the stores?

## Dataset

| Sheet | Contents |
|---|---|
| `Procurement_Data` | 500 purchase order lines, Nov 2025 to Oct 2026 (raw) |
| `Cleaned-ProcurementData` | Same data plus calculated columns: delay days, delivery status, outstanding quantity, fulfilment rate, total cost |
| `Supplier_Master` | 12 suppliers with city and region |
| `Inventory_Snapshot` | 30 SKUs, stock position at 31 Oct 2026 |
| `Pivot_analysis` | Pivot tables behind every chart and KPI |
| `Dashboard_analysis` | The finished dashboard |
| `KPI summ`, `Detail1` | Hidden helper sheets |
| `Data_Dictionary` | Field definitions |

## Tools and techniques

Microsoft Excel: formulas (`IF`, `IFERROR`, `GETPIVOTDATA`), named ranges, PivotTables and PivotCharts with the Data Model, slicers (Supplier, Category, Order Status), a Timeline on Order Date, custom number formats (`₦#,##0,,"M"`), and a custom-styled dashboard layout.

## Method

1. Checked the raw data (unique Order IDs, no duplicate rows, every supplier and SKU matches its master sheet).
2. Added calculated columns in `Cleaned-ProcurementData`:
   - `Delivery_Delay_Days = Actual − Expected delivery date`
   - `Delivery_Status = Pending` if no actual date, `Late` if delay > 0, otherwise `On Time`
   - `Outstanding_Quantities = Ordered − Received`
   - `Total_Cost = Quantity_Ordered × Unit_Cost_NGN`
3. Built pivot tables, then the KPI cards, charts, slicers and timeline.

## KPI definitions

| KPI | Value | Definition |
|---|---|---|
| Total Order Value | ₦1.11B | Sum of order value (quantity × unit cost) for all 500 order lines, including cancelled and pending orders |
| Total Orders | 500 | Count of order lines |
| Pending Orders | 86 | Orders with `Order_Status = Pending` |
| Late Delivery Rate | 58.31% | 221 late ÷ 379 orders with an actual delivery date |
| On-Time Rate | 41.69% | 158 on time or early ÷ 379 |
| Outstanding Qty (incl. cancelled) | 1,880 | Units ordered but not received, including 454 units on cancelled orders |

The Delivery Status chart shows **121 Pending** because it is based on a missing delivery date. That group covers the 86 Pending orders, the 32 Cancelled orders and 3 Partially Delivered orders with no recorded date. The Pending Orders card uses `Order_Status`, hence 86.

## Key findings

1. **Late delivery is the main risk.** 221 of 379 deliveries (58.3%) arrived after the expected date. Late orders ran 4.2 days late on average; 90 orders were 5 or more days late.
2. **Spend is concentrated.** Transformers are 65.3% of all spend (₦725M of ₦1.11B order value). The top 3 suppliers (Gridline, Northern Circuit, PowerLink) account for 35.9%.
3. **Spend peaks in April and May** (₦170M and ₦178M, 31% of the year's spend together). January is the lowest at ₦36M.
4. **Supplier delay varies.** Metro Industrial Partners has the highest average delay (2.79 days), BrightSpark Engineering the lowest (1.56). Switchgear Solutions has the highest late rate (65.6%).
5. **Ilorin Regional Store receives the most late deliveries:** 72.1% of its delivered orders were late, against 48.4% at Osogbo.
6. **Stock is thin.** 21 of 30 SKUs are at or below reorder level, including all three transformer SKUs (1 unit each in stock).

Full analysis: [docs/ANALYSIS.md](docs/ANALYSIS.md)

## Data caveats

- **Total Order Value includes cancelled orders** (₦74.5M, 6.7%). Excluding them gives ₦1.036B.
- **Outstanding Qty is labelled "incl. cancelled"** because it counts 454 units from cancelled orders. Excluding them gives 1,426.
- **Average delay (2.12 days) nets early deliveries against late ones.** Late orders alone average 4.2 days.
- **Any delay of 1 day or more counts as Late**, so the 58% late rate is strict. There is no grace period.
- **25 orders have delivery dates after 31 Oct 2026**, the date of the inventory snapshot.
- The dataset is synthetic, so patterns should not be read as real-world benchmarks.

## Repository structure

```
├── README.md
├── data/
│   └── Electrical_Procurement_Inventory_Practice_Dataset.xlsx
├── screenshots/
│   └── dashboard.jpg
└── docs/
    ├── ANALYSIS.md
    └── SOCIAL_POSTS.md
```

## How to use

1. Download the workbook from `data/`.
2. Open it in Excel (desktop version, 2016 or later; slicers and the timeline need desktop Excel).
3. Go to the `Dashboard_analysis` sheet.
4. Use the slicers and the timeline to filter; click the funnel icon to clear.

## Possible next steps

- Exclude cancelled orders from spend and outstanding quantity.
- Add a grace period (for example 2 days) to the late definition.
- Add a stock-vs-reorder-level chart from `Inventory_Snapshot`.
- Rebuild in Power BI or SQL for comparison.

## Author

**[Your Name]** · [LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
