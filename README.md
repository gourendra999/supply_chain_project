# Global Supply Chain Risk & Resilience Command Center

> Have global supply chains really recovered since 2021, and which industries should invest in resilience first?

**Tools:** Power BI Desktop · DAX · Data Modeling (star-style schema)
**Author:** Gourendra Singh
**Status:** Data model and DAX measures complete; dashboard pages in progress *(update this line when finished)*

![Executive Command Center](image/globle_supply_chain.png)
*Screenshot placeholder: replace with your Executive Command Center page.*

---

## 1. Business Problem

A procurement and supply chain leadership team needs to decide **where to invest in resilience**: inventory buffers, nearshoring and supplier diversification. This project answers three questions:

1. Have supply chains returned to normal since the 2021 crisis, or is there a new baseline?
2. Which industries and trade corridors are most exposed?
3. Which kinds of disruption do the most lasting damage?

> *Note:* the stakeholder scenario is framed by me on a public-style dataset. It is not a real client engagement.

---

## 2. Data

About **118,700 records across 7 tables** (plus a 9,831-row calendar table), covering macro indicators from roughly 2000 to 2024.

| Table | Rows | What it holds |
|---|---:|---|
| `commodity_prices_supply_chain` | 110,515 | Daily commodity prices across 6 categories (energy, industrial metals, battery metals, critical minerals, precious metals, softs) |
| `port_congestion` | 6,260 | Weekly port wait days, berth delay, throughput, congestion index |
| `trade_flows` | 1,250 | Bilateral trade value, effective tariff rate, YoY growth, concentration risk (50 corridors per year) |
| `shipping_rates` | 300 | Monthly container, air, tanker and bulk rates, Baltic Dry Index, pressure index, on-time delivery |
| `industry_exposure` | 250 | Vulnerability, inventory days, JIT dependency, nearshoring score and exposure types for 10 industries |
| `tariff_timeline` | 71 | Individual tariff actions with rate, estimated trade value and policy flags |
| `disruption_events` | 58 | Major events with type, severity, duration, trade and GDP impact, recovery months |
| `DimDate` / `DimYear` | 9,831 / 27 | Calendar and year dimensions I built for filtering |

---

## 3. Data Model & Cleaning

### Fixes I made to the model
| Problem found | Fix |
|---|---|
| `shipping_rates` joined to the calendar on a **text month field, in the wrong direction** | Rebuilt as a clean many-to-one join on the actual date |
| `disruption_events` joined to the calendar as **one-to-one and bi-directional** | Rebuilt as many-to-one, single direction |
| `industry_exposure` joined on year as **many-to-many and bi-directional** (can inflate numbers) | Created a `DimYear` table so it is a normal one-to-many join |
| `trade_flows` had **no link to the calendar** (year only) | Connected it to `DimYear` |
| Tariff policy type split across **five separate Yes/No columns** | Combined into one `policy_type` column (Section 232, Section 301, IEEPA, Retaliation, Other) |

### Data quality notes
- **WTI Crude's 2019 average price is $0.01**, which is almost certainly a data error. I excluded it from the analysis and did not alter the source.
- Tariff rates are **not averaged across years**: years with no tariff actions would show 0% and mislead. Counts and trade value are used instead.

*(Add here the results of your missing-value and duplicate checks once you have run them.)*

---

## 4. Methodology & Design Choices

- **Star-style schema with single-direction filters**, chosen over bi-directional joins for predictable results.
- **44 DAX measures** organised in display folders (Shipping, Ports, Trade, Tariffs, Disruptions, Industry Risk, Commodities), so every KPI has one consistent definition.
- **"Active major disruption"** is defined as a high or extreme severity event whose start date plus duration still covers the period end.
- **Rebased indices (Base = 100)** for container, air, tanker and bulk rates, so modes with very different units can share one axis.
- **Range-based price variance**, defined as (high − low) ÷ average over a trailing 30 or 90 days. It is simple to explain and comparable across commodities with different units.
- **Trade-off:** I kept the model lean and removed measures that no visual needed.

---

## 5. Dashboard Design (5 Views)

| View | Purpose | Key visuals |
|---|---|---|
| **1. Executive Command Center** | Snapshot of supply chain health | KPI cards (BDI, on-time delivery, total trade, active disruptions); container rates vs pressure index with disruption markers; trade corridors |
| **2. Trade Flows & Tariff Impact** | Dependencies and protectionism | Exporter–importer matrix with conditional formatting; tariff value by policy type; tariff rate vs YoY growth scatter |
| **3. Freight, Logistics & Port Congestion** | Bottlenecks and freight costs | Throughput vs wait days; port × month congestion heatmap; multi-mode rate trends |
| **4. Risk & Industry Vulnerability** | Benchmark industries | Exposure comparison; inventory days vs vulnerability scatter sized by JIT dependency; disruption timeline |
| **5. Commodity Volatility** | Input cost pressure | Price trend with 30/90-day moving averages; variance cards; category and commodity slicers |

---

## 6. Key Findings

**Headline:** supply chains recovered from the 2021 peak, but now run at a **higher cost and slower speed** than before 2020, with more frequent disruptions.

| Metric | 2019 | 2021 (peak) | 2024 |
|---|---:|---:|---:|
| Supply chain pressure index | 0.99 | 2.52 | 1.17 |
| Container rate (40ft) | $2,824 | $9,852 | $3,508 |
| Avg port wait (days) | 16.0 | 75.6 | 23.2 |
| On-time delivery | 91.1% | 75.9% | 88.3% |
| Disruption events | 2 | 7 | 9 |

- **New baseline:** by 2024, container rates were 24% above 2019, port waits 45% longer and on-time delivery 2.8 points lower.
- **More frequent disruptions:** 9 events in 2015–19 versus 33 in 2020–24.
- **Policy shocks last longest:** tariff events averaged about 15 months to recover and policy events about 23 months, versus 1–2 months for natural and labor events.
- **US–China tariffs:** the effective rate rose from 2.5% (2017) to 22% (2019 onward). By 2024, China-to-USA trade was 12.5% below 2017 and USA-to-China 17.1% below.
- **Most vulnerable industries (2024):** Automotive (7.87; 73% JIT dependency, 21 inventory days) and Semiconductors (7.61; highest supplier concentration, 0.41).
- **Cost pressure moved from energy to critical inputs:** gas, lithium and nickel fell sharply from 2022 to 2024, while gallium (+121%), germanium (+118%) and cocoa (+227%) kept rising.

---

## 7. Recommendations

1. **Budget for a higher freight baseline** rather than a return to 2019 rates.
2. **Prioritise Automotive and Semiconductors** for safety stock and dual-sourcing, since they are the most exposed.
3. **Plan for long-duration policy and tariff shocks** with contingency scenarios, not just short physical disruptions.
4. **Reduce dependence on single-country corridors**, particularly where tariffs have reshaped trade.
5. **Shift cost monitoring toward critical minerals and select inputs**, not energy alone.

---

## 8. Limitations

- Industry, port and trade tables share no common key, so only **year** filters work across every table. An industry slicer cannot filter trade or ports.
- Findings show **timing and size of changes, not causation**.
- The data has no supplier lead times, product-level tariffs (HS codes), demand volumes or landed cost, so company-level cost-benefit analysis is out of scope.
- "Total trade" sums the tracked bilateral corridors and is not a true global total.
- Power BI has no native flow map, radar or candlestick visual, so alternatives (Sankey, small multiples, area chart with moving averages) or AppSource visuals are used.

---

## 9. How to Use

1. Download `supply_chain_analytics.pbix` and open it in Power BI Desktop.
2. Use the year slicer to compare periods, such as 2019 vs 2021 vs 2024.
3. Use the navigation buttons to move between the 5 views.

