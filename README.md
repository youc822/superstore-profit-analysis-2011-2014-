# superstore-profit-analysis-2011-2014-
An end-to-end Excel profitability dashboard and discount sensitivity analysis across **51,290 global retail orders** (2011–2014), identifying how high discounting erodes margins, which regions face the steepest risk, and where growth is strongest.

## Summary

| Metric | Value |
| **Total Orders** | 51,290 |
| **Total Sales** | $12,642,905 |
| **Total Profit** | $1,469,035 |
| **Overall Profit Margin** | 11.62% |
| **Avg. Profit per Order** | $28.64 |

---

## Key Findings

### 1. The Exact Discount Tipping Point (~27%+)
Margins decline steadily as discounts rise, and net profitability turns **negative once discounts reach ~27%**:
- **0% Discount (29,009 orders):** **$1,770,695** profit | **25.32%** margin | **$61.04** avg. profit/order
- **1%–20% Discount (10,953 orders):** **$513,022** profit | **13.79%** margin | **$46.84** avg. profit/order
- **21%–40% Discount (4,367 orders):** **-$187,271** loss | **-17.28%** margin | **-$42.88** avg. profit/order
- **40%+ Discount (6,961 orders):** **-$627,411** loss | **-74.13%** margin | **-$90.13** avg. profit/order

*Granular breakdown:* Orders at **20% discount** still average **+$23.24** profit (9.60% margin), and **25%** barely breaks even (+$4.04/order, 0.91% margin). At **27%**, orders flip negative (-$4.32/order, -1.87% margin), plunging to **-26.16% margin at 40% discount**, **-48.94% at 50%**, **-89.08% at 60%**, and **-188.72% at 80%**.

### 2. Discount Sensitivity by Category (`SUMIFS` Matrix)
Combined, orders discounted **21%+** generate **-$814,682 in net losses**—wiping out more than a third of the profit earned on full-price orders:

| Discount Tier | Furniture | Office Supplies | Technology | Total Profit |
| :--- | ---: | ---: | ---: | ---: |
| **0%** | $465,613 | $608,725 | $696,357 | **$1,770,695** |
| **1%–20%** | $140,932 | $147,507 | $224,582 | **$513,022** |
| **21%–40%** | -$98,584 | -$36,051 | -$52,635 | **-$187,271** |
| **40%+** | -$221,178 | -$201,707 | -$204,525 | **-$627,411** |
| **Grand Total** | **$286,782** | **$518,474** | **$663,779** | **$1,469,035** |

- In the **21%–40%** tier, **Furniture** suffers the steepest loss (**-$98.6K**). At the sub-category level, **Tables** is the only sub-category operating at an overall net loss (**-$64,083**).
- Above **40%**, all three categories lose over **$200K each**.

### 3. Year-over-Year Growth Trend (2011–2014)
Revenue nearly doubled over four years, while average discount rates stayed remarkably stable (~14.0%–14.8%):

| Year | Orders | Sales | Sales YoY | Profit | Profit YoY | Margin | Avg. Discount |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **2011** | 8,998 | $2,259,511 | — | $248,941 | — | 11.02% | 14.82% |
| **2012** | 10,962 | $2,677,493 | +18.5% | $307,415 | +23.5% | 11.48% | 14.13% |
| **2013** | 13,799 | $3,405,860 | +27.2% | $408,513 | +32.9% | 11.99% | 14.03% |
| **2014** | 17,531 | $4,300,041 | +26.3% | $504,166 | +23.4% | 11.72% | 14.33% |

- **2013** saw the strongest profit surge (**+32.9% YoY**) and peak margin (**11.99%**), coinciding with the lowest average discount (**14.03%**).
- In **2014**, order volume grew sharply (+27.0% YoY), but a slight uptick in discounting (14.03% → 14.33%) trimmed the overall profit margin by **27 bps** (11.99% → 11.72%).

### 4. Regional Performance & Most Pronounced Shifts
Discounting policy is the strongest differentiator of regional profitability:
- **Highest Margin Regions (Low Discounting):**
  - **Canada:** **26.62%** margin (**0.00%** avg. discount) — small scale ($66.9K sales) but profit grew **+231.6%** (2011–2014).
  - **North Asia:** **19.52%** margin (**4.87%** avg. discount) — $165.6K profit.
  - **Central Asia:** **17.60%** margin (**6.75%** avg. discount) — $132.5K profit.
- **Lowest Margin Regions (Heavy Discounting):**
  - **Southeast Asia:** Only **2.02%** margin ($17.9K profit on $884.4K sales) due to the highest average discount (**27.21%**—right at the loss tipping point).
  - **EMEA:** **5.45%** margin ($43.9K profit on $806.2K sales) with a **19.61%** avg. discount.
- **Most Pronounced Profit Changes (2011 → 2014):**
  - **Largest Dollar Gain:** **Central** (**+$45.0K**, +85.5% to $97.7K) and **South** (**+$33.9K**, +190.1% to $51.8K).
  - **Fastest Percentage Growth:** **EMEA** (**+328.0%**, $5.3K → $22.6K), **Africa** (**+259.4%**, $10.9K → $39.3K), and **Canada** (**+231.6%**).
  - **Only Region to Dip in 2014:** **Oceania** peaked at **$39.1K** profit in 2013 but declined **-19.7%** to **$31.4K** in 2014.

---

## Strategic Recommendations
1. **Cap Routine Discounts at 20%:** Require manager sign-off for any discount above **20%** (and block automated 40%+ markdowns), eliminating the -$814.7K drag from loss-making tiers.
2. **Audit High-Discount Regions First:** Prioritize pricing guardrails in **Southeast Asia** (27.21% avg. discount, 2.02% margin) and **EMEA** (19.61% avg. discount, 5.45% margin), where bringing average discounts closer to North Asia/Central levels unlocks immediate profit upside.
3. **Fix Furniture & Tables Pricing:** Re-evaluate cost structure, shipping, and promotional limits for **Tables** (-$64.1K net loss) and review Furniture promotions in the 21%–40% tier.
4. **Investigate Oceania's 2014 Pullback:** Audit 2014 order mix and discounting trends in Oceania to reverse the drop from $39.1K (2013) to $31.4K (2014).

---
## Observations

To test whether capping discounts would actually work in practice, I added a sensitivity model comparing four discount caps (15%, 20%, 25%, and 30%) against four volume retention rates (70%, 80%, 90%, and 100%). Here, retention rate simply means the share of high discount orders that customers are still willing to buy after we lower the maximum discount.

<img width="3222" height="1732" alt="TP" src="https://github.com/user-attachments/assets/808a2228-3840-4ea1-a14a-44bb3c0d7b83" />


Looking at the simulation results, a few practical takeaways stand out. First, capping discounts at 20% still raises both net profit and profit margin even if we lose some price sensitive customers. Under a realistic base case of a 20% cap and 80% retention (meaning 20% of those heavily discounted orders walk away), total profit grows from $1.47M to $2.46M. That is an extra $989K in profit, or a 67.3% jump, and it pushes the overall profit margin from 11.62% up to 18.79%. Total sales even increase slightly from $12.64M to $13.08M because we stop giving away so much revenue on deep markdowns. Across all 16 tested scenarios, every single line sits well above the purple historical profit line of $1.47M, with profit gains ranging from 45.9% to 88.4%.

Second, the slope of each line shows why chasing volume with deep discounts does not pay off. At a 15% or 20% cap, the lines slope upward because keeping more customers brings in more profit. At a 25% cap, the line is almost completely flat, meaning those orders are basically just breaking even. At a 30% cap, the line actually slopes slightly downward. Because a 30% discount still leaves those orders unprofitable on average, keeping more of those buyers ends up reducing total profit by about $12K for every 10% increase in retention. Even if we lose 30% of high discount buyers under a 20% cap ($2.44M profit), the company still makes almost $300K more than it would by keeping 100% of them at a 30% cap ($2.14M profit).

## Tools & Repository Files
- **Excel Techniques:** Structured Tables, Calculated Columns (`Profit_Margin`, `Discount_Tier`, `Base_Sale`, `Cost`), PivotTables, Interactive Slicers (`Region`, `Segment`), and a `SUMIFS` Discount Sensitivity Matrix.
- **`SuperStoreOrders.xlsx`:** Complete workbook containing cleaned data, 3 PivotTables, interactive Dashboard, and Sensitivity Matrix.
- **`SuperStoreOrders_Analysis.pdf`:** Concise 2-page visual report (Dashboard + Sensitivity Matrix).

*Note: Based on 51,290 historical orders (2011–2014). Actual profit excludes unallocated overhead, returns beyond recorded data, and price-elasticity shifts.*
