# Full Analysis

All figures are recomputed from `Procurement_Data` and `Inventory_Snapshot` and match the dashboard pivots. Data is synthetic.

## 1. Data checks

| Check | Result |
|---|---|
| Rows | 500 orders, 30 SKUs, 12 suppliers |
| Duplicate Order_IDs or rows | None |
| Missing values | Only `Actual_Delivery_Date` (121 blanks, valid per dictionary) |
| Supplier and SKU matches to master sheets | All match |
| Quantity received above ordered | None |
| Inventory formula (Opening + Received − Issued = Current) | Correct for all 30 SKUs |
| Inventory `Qty_Received` vs procurement received | Reconciles for all 30 SKUs |
| Delivery dates after the 31 Oct 2026 snapshot | 25 orders (latest 28 Nov 2026) |

## 2. Spend

- **Total order value: ₦1,110,655,400** across 500 lines.
- By order status: Delivered ₦682.6M · Partially Delivered ₦216.0M · Pending ₦137.5M · Cancelled ₦74.5M.
- Excluding cancelled orders: **₦1,036,134,100**.

**By category**

| Category | Spend (₦M) | Share |
|---|---|---|
| Transformers | 724.9 | 65.3% |
| Switchgear | 119.0 | 10.7% |
| Poles & Accessories | 70.2 | 6.3% |
| Meters | 45.8 | 4.1% |
| Cable Accessories | 44.1 | 4.0% |
| Cables | 32.3 | 2.9% |
| Distribution Equipment | 30.8 | 2.8% |
| Protection | 23.0 | 2.1% |
| Earthing | 11.0 | 1.0% |
| Test Equipment | 5.8 | 0.5% |
| Insulators | 3.7 | 0.3% |

Transformers are only 49 of 500 orders but 65% of spend. The 500kVA transformer alone is ₦392.8M (35%).

**By supplier**

| Supplier | Spend (₦M) | Orders |
|---|---|---|
| Gridline Industrial Ltd | 144.6 | 46 |
| Northern Circuit Ltd | 131.1 | 42 |
| PowerLink Distribution | 123.3 | 30 |
| ElectroHub Systems | 116.2 | 51 |
| BrightSpark Engineering | 114.2 | 43 |
| VoltEdge Technologies | 95.9 | 54 |
| Metro Industrial Partners | 81.1 | 33 |
| Switchgear Solutions | 69.0 | 38 |
| CopperCore Trading | 66.3 | 40 |
| Reliable Energy Mart | 64.8 | 42 |
| PrimePower Nigeria | 60.6 | 41 |
| Apex Electrical Supplies | 43.7 | 40 |

The top spenders are the ones supplying the most transformers (each of the top 3 supplied about ₦100M of them), so supplier ranking by spend mostly reflects product mix.

**By month (₦M):** Nov 78.3 · Dec 63.0 · Jan 36.0 · Feb 71.9 · Mar 96.7 · **Apr 170.2 · May 177.9** · Jun 55.9 · Jul 58.4 · Aug 126.0 · Sep 68.2 · Oct 108.4.

## 3. Delivery performance

- 379 orders have an actual delivery date: **221 late (58.3%)**, **158 on time or early (41.7%)**.
- 121 orders have no delivery date: 86 Pending, 32 Cancelled, 3 Partially Delivered.
- Delay range: 3 days early to 11 days late. Of the 379: 74 early, 84 exactly on time, 221 late.
- **Late orders average 4.2 days late.** 90 orders were 5+ days late and 62 were 7+ days late.
- The dashboard's average delay of **2.12 days** is across all 379 and includes early deliveries as negative days.

**By supplier**

| Supplier | Late rate | Avg delay (all) | Avg delay (late only) |
|---|---|---|---|
| Switchgear Solutions | 65.6% | 2.44 | 3.9 |
| VoltEdge Technologies | 63.4% | 2.41 | 4.6 |
| Reliable Energy Mart | 63.0% | 1.81 | 3.3 |
| CopperCore Trading | 62.1% | 2.48 | 4.4 |
| Gridline Industrial Ltd | 61.5% | 2.08 | 4.0 |
| Metro Industrial Partners | 58.6% | 2.79 | 5.2 |
| PrimePower Nigeria | 58.6% | 2.14 | 4.0 |
| ElectroHub Systems | 56.4% | 1.90 | 3.7 |
| Northern Circuit Ltd | 56.2% | 1.75 | 4.1 |
| Apex Electrical Supplies | 55.2% | 2.14 | 4.6 |
| BrightSpark Engineering | 50.0% | 1.56 | 4.1 |
| PowerLink Distribution | 42.9% | 1.86 | 5.4 |

Reading: **PowerLink is late least often but, when late, is late longest (5.4 days)**. Metro Industrial has the worst average delay and the second-longest late delays (5.2 days). Differences between suppliers are modest and sample sizes are small (21 to 41 deliveries each), so treat rankings as indicative.

**By warehouse:** Ilorin 72.1% late · Ibadan 57.4% · Lagos 53.1% · Osogbo 48.4%.

**By category (highest late rates):** Earthing 75.9% · Poles & Accessories 66.7% · Protection 62.2% · Transformers 61.0%.

**By channel:** Direct Purchase 65.5% late · Request for Quotation 61.2% · Framework Agreement 55.7% · Competitive Tender 52.0%.

**By department:** Stores 63.5% · Projects 61.9% · Network Operations 58.2% · Maintenance 51.4%.

**By month (orders placed):** worst Feb 2026 (75.0% late), best Jun 2026 (41.2%).

## 4. Open orders and outstanding quantity

- Order status: Delivered 316 · Partially Delivered 66 · Pending 86 · Cancelled 32.
- **Outstanding quantity 1,880 units:** Pending 1,035 · Cancelled 454 · Partially Delivered 391.
- Excluding cancelled orders, **real outstanding quantity is 1,426**.
- Highest outstanding by supplier: Apex Electrical Supplies 205, PrimePower Nigeria 193, BrightSpark Engineering 192, ElectroHub Systems 181.
- Highest outstanding by category: Cables 424, Poles & Accessories 377, Meters 300.

## 5. Inventory (31 Oct 2026)

- 30 SKUs, total stock value about **₦31.4M** at base unit cost.
- **19 SKUs are below reorder level and 2 more are exactly at it (21 of 30, 70%).** No SKU has zero stock.
- All 3 transformer SKUs hold 1 unit against reorder levels of 2 to 3.
- Categories with every SKU at or below reorder level: Transformers, Distribution Equipment, Earthing, Insulators.
- Largest gaps to target: Copper Cable 70mm² (27 vs 120), Copper Cable 95mm² (22 vs 100), Aluminium Cable 150mm² (51 vs 150).
- Stores issue about 89% of stock on average (opening plus received), so stock turns over quickly.

## 6. Recommendations

1. **Chase the high-value late suppliers first.** Gridline, Northern Circuit and PowerLink hold the biggest transformer orders; delays there affect the largest value.
2. **Set a delivery SLA with penalties** for repeat late suppliers (Switchgear Solutions, VoltEdge, CopperCore, Reliable Energy Mart).
3. **Review Ilorin Regional Store's inbound logistics.** Its late rate is 24 points above Osogbo's.
4. **Replenish transformers and cables now.** Transformers are at 1 unit each, and cables carry the largest outstanding quantity.
5. **Review Direct Purchase orders**, which have the highest late rate of any channel.
6. **Split spend and delay reporting** into cancelled, pending and delivered to avoid overstatement.
7. **Plan for the April and May spending peak** (31% of annual spend) with early supplier booking.

## 7. Limitations

- Synthetic data: patterns may be artificial.
- One year of data; no seasonality can be confirmed.
- "Spend" is order value, not payments made.
- Late is defined as 1 or more days after the expected date.
- Supplier samples are small.
