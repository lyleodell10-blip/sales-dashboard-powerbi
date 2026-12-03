# Analytics portfolio — three interactive case studies

Open or download [analytics-dashboard.html](analytics-dashboard.html) and open it in a browser. Select Sales, Supply chain or Marketing, then filter by year and segment. Export filtered CSV for a reproducible record. No external libraries or services are required.

These are AI-assisted HTML/JavaScript portfolio prototypes based on deterministic synthetic sample data, not native Power BI/Tableau workbooks or evidence of prior employment. Each case uses 96 monthly segment records (4 segments × 24 months, 2025–2026). No proprietary or customer data is included. The dates are simulation periods, not historical actuals.

| Case | Business question | Default full-sample results |
|---|---|---|
| Sales | Improve profitable growth | $9,576,525 revenue; $1,723,861 profit; 18.0% margin; 87.3% target attainment |
| Supply chain | Improve inventory and delivery performance | $5,811,026 COGS; $357,190 average monthly inventory; 16.27x period turnover; 90.9% on-time rate |
| Marketing | Compare channel conversion economics | 1,202,774 sessions; 54,971 conversions; 4.57% conversion rate; 3.72x revenue/spend |

## Native BI practice/rebuild

Export each unfiltered CSV. In Power BI or Tableau, convert month to a month-start date and use segment as a category. Model a unique month dimension and a segment dimension with one-to-many relationships to the corresponding fact table; do not join the three facts directly. The prototypes use a single monthly aggregate per segment, not transaction-level data.

Power BI example measures (rename each fact table to the name shown):
```dax
Revenue = SUM(Sales[Revenue])
Profit = SUM(Sales[Profit])
Profit Margin = DIVIDE([Profit], [Revenue])
Target Attainment = DIVIDE([Revenue], SUM(Sales[Target]))
COGS = SUM(Inventory[COGS])
Avg Inventory = AVERAGEX(VALUES(Inventory[month]), CALCULATE(SUM(Inventory[Inventory value])))
Period Turnover = DIVIDE([COGS], [Avg Inventory])
On Time Rate = DIVIDE(SUM(Inventory[On-time orders]), SUM(Inventory[Orders]))
Conversion Rate = DIVIDE(SUM(Marketing[Conversions]), SUM(Marketing[Sessions]))
Revenue to Spend = DIVIDE(SUM(Marketing[Revenue]), SUM(Marketing[Spend]))
```

Tableau examples: SUM([Profit])/SUM([Revenue]); SUM([Revenue])/SUM([Target]); SUM([On-time orders])/SUM([Orders]); SUM([Conversions])/SUM([Sessions]); SUM([Revenue])/SUM([Spend]). Guard zero denominators.

Build KPI cards, monthly line charts, segment comparison bars, and a segment detail table. Apply year and segment filters across the visuals. Validate unfiltered results against the table above before saving native files in the relevant desktop application.

Inventory turnover is for the selected period, not an annualized rate; inventory is a monthly snapshot, not additive over time. The marketing spend field represents simulated channel costs, including non-paid channels, so revenue/spend is a descriptive ratio rather than strict paid-ad ROAS. These data are not sufficient to infer causal effects, actual supplier lead times, or marketing attribution. Recommendations are follow-up hypotheses.
