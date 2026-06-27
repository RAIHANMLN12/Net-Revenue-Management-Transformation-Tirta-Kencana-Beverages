# Net Revenue Management Transformation — Tirta Kencana Beverages

**A consulting-style analytics engagement diagnosing margin erosion and designing a data-driven recovery roadmap for a simulated Southeast Asian FMCG beverage company.**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success.svg)]()

---

## Executive Summary

Tirta Kencana Beverages, a simulated USD 2.4B regional beverage producer, saw operating margin shrink from 14% to 9% over three years despite 3.5% annual gross revenue growth — a classic gross-to-net leakage problem. This project replicates a Big4/MBB-style Net Revenue Management (NRM) engagement: diagnosing **where** margin is leaking, **why** it's leaking, and **what** to do about it, end-to-end in a single reproducible Jupyter Notebook.

**Headline findings:**

| Metric | Finding |
|---|---|
| Total leakage diagnosed | Rp16.1B in transaction revenue analyzed across 4 integrated datasets |
| Highest-leakage single case | Rp8.9M (Kencana Cola 1.5L × one Bali-Nusra retailer), driven primarily by cost-to-serve |
| Promotion failure rate | **76.74%** of 460 campaigns failed to break even — confirming the 72% hypothesis from the original business brief |
| Root cause of weakest channel margin | Modern Trade's 31.74% margin (lowest of 3 channels) is driven by **suppressed gross list price**, not excessive trade spend — a counter-intuitive finding that reverses the initial hypothesis |
| Quantified improvement roadmap | **Rp257M–347M/year** (1.6%–2.2% of net revenue) across 12 prioritized recommendations |

---

## Business Context

**Client (simulated):** Tirta Kencana Beverages — a regional FMCG producer of carbonated drinks, RTD tea, and energy drinks, distributed across Modern Trade, Traditional Retail, and Small Format channels in 5 Indonesian regions.

**Problem statement:** Operating margin compressed from 14% → 9% over 3 years. Trade promotion spend and retail discounts grew without corresponding volume growth — 72% of promotional campaigns were hypothesized to be unprofitable. Pricing was inconsistent across channels, and the company lacked visibility into true SKU/retailer-level profitability after distribution costs.

**Engagement objective:** Build an integrated NRM framework to recover ~300 bps of operating margin by diagnosing gross-to-net leakage, evaluating trade promotion ROI, redesigning pack-price architecture, and quantifying financial scenarios for executive decision-making.

---

## Methodology & Analytical Approach

The analysis follows a 5-phase structure, mirroring how a real NRM engagement is typically scoped:

```
1. Data Exploration & Business Understanding
        ↓
2. Gross-to-Net Waterfall Diagnostics
        ↓
3. Trade Promotion Effectiveness
        ↓
4. Price & Pack Architecture Analysis
        ↓
5. Financial Impact Modeling & Strategic Recommendations
```

**Datasets (4, fully synthetic, internally consistent):**

| Dataset | Granularity | Rows | Purpose |
|---|---|---|---|
| Transaction Sales | SKU × Retailer × Month | 3,200 | Gross-to-net waterfall, margin analysis |
| Trade Promotion Log | Per campaign | 460 | ROI evaluation, breakeven validation |
| Retail POS Scanner Data | Weekly × Region × SKU | 1,600 | Competitive price benchmarking |
| Cost-to-Serve Ledger | Per delivery | 1,250 | True profitability after logistics cost |

**Core techniques applied:** Gross-to-net waterfall decomposition, price elasticity-based scenario simulation, ROI segmentation (mechanism × channel × region × SKU), price-per-liter normalization for pack architecture analysis, and competitive price-gap benchmarking against 5 simulated competitor brands.

---

## Key Findings by Phase

### Phase 1 — Data Exploration & Business Understanding
- Rp16.1B total net revenue across 3 categories; Carbonated dominates at 56.65% of revenue.
- Small Format is the largest channel by revenue (39.04%), but channel profitability tells a different story (see Phase 2).
- Minor data quality gaps identified and documented (e.g., ~2% null rates in `net_margin_pct`, `trade_spend_investment`, `household_penetration_pct`) — handled transparently rather than silently imputed.

### Phase 2 — Gross-to-Net Waterfall Diagnostics
- Built a SKU × Retailer leakage ratio ranking; the worst single case lost **Rp8.9M**, with **cost-to-serve** (not discounting) as the single largest contributing component.
- **Key counter-intuitive finding:** Modern Trade has the *lowest* net margin (31.74% vs. 36.60% for Traditional Retail) despite having the *lowest* trade spend and discount percentages of all three channels. The actual driver is a suppressed gross list price (Rp9,826 avg. vs. Rp10,588 for Traditional Retail) — most likely a result of retailer bargaining power, not promotional inefficiency. This reframes the recommended intervention from "cut promotions" to "renegotiate pricing terms."

### Phase 3 — Trade Promotion Effectiveness
- Evaluated ROI across 6 promotion mechanisms: **In-Store Display** is the only mechanism with positive average ROI (**+0.83**); Bundling Multipack performs worst (**-0.41**).
- **76.74%** of all 460 campaigns failed to break even — validated against (and slightly exceeding) the 72% figure hypothesized in the original business brief.
- Failure is not evenly distributed: **Modern Trade** (78.95%) and **Kalimantan** (86.84%) show the highest concentration of negative-ROI campaigns, while SKU-013 (93.33%) is the single worst-performing product.

### Phase 4 — Price & Pack Architecture Analysis
- Price-per-liter is inconsistent across channels for identical SKUs (e.g., Kencana Cola 1.5L: Rp11,878 Modern Trade vs. Rp12,917 Traditional Retail) — confirming the pricing-inconsistency hypothesis from the original brief.
- **Cannibalization risk identified:** Energy Boost (1.21x) and Original Tea (1.25x) pack-size price ratios are far narrower than the healthy ~2.1x benchmark set by the Cola line, meaning consumers have little price incentive to choose larger packs.
- Versus 5 competitor brands, Tirta Kencana runs a **2.23%–3.17% price premium** depending on category (Energy Drink highest gap, RTD Tea lowest) — informing category-specific positioning choices.

### Phase 5 — Financial Impact Modeling
- **Eliminating the 184 worst-performing campaigns** (bottom 40% by ROI) frees up **Rp118.3M** in wasted trade spend, with a further **Rp98.7M** in estimated incremental profit if reallocated to In-Store Display.
- **5% price increase scenario in Modern Trade:** modeled using category-specific elasticity assumptions (Carbonated -1.4, RTD Tea -0.9, Energy Drink -1.8), this produces a **+Rp86.9M (+6.55%) net margin uplift** — driven by the fact that COGS per unit stays fixed while price rises, so margin gains outpace elasticity-driven volume loss even in moderately elastic categories.

---

## Strategic Recommendations

Recommendations are prioritized using an Impact × Feasibility lens and sequenced across a 3-horizon roadmap — not a flat list, to reflect how execution complexity differs across initiatives.

### Short-Term (0–6 months) — Quick Wins & Damage Control

| # | Recommendation | Estimated Impact |
|---|---|---|
| 1 | Eliminate the 184 worst-ROI campaigns; reallocate budget to In-Store Display | Rp118.3M saved; Rp98.7M reallocation upside |
| 2 | Discontinue Bundling Multipack & Price-Off Discount in Modern Trade and Kalimantan | Reduces promotional burn rate |
| 3 | Audit and renegotiate Modern Trade gross list pricing (root cause is price compression, not discounting) | Est. 2–3% margin improvement |
| 4 | Optimize delivery routing to Bali-Nusra and Small Format (highest cost-to-serve concentration) | Est. 5–10% logistics cost efficiency |

### Medium-Term (6–18 months) — Structural & Pricing

| # | Recommendation | Estimated Impact |
|---|---|---|
| 5 | Widen pack-price-per-liter gap for Energy Boost & Original Tea to match Cola's ~2.1x benchmark | Reduces internal cannibalization |
| 6 | Selective 5% price increase for RTD Tea in Modern Trade (low elasticity category) | ~Rp28M margin uplift (+8.8%) |
| 7 | Regional promotion segmentation — concentrate In-Store Display in Jawa & Bali-Nusra, cut spend in Kalimantan | Improves regional ROI efficiency |
| 8 | Build a real-time NRM dashboard tracking leakage ratio, promo ROI, and channel margin with >25% leakage alerts | Faster, data-driven decision cycles |

### Long-Term (18–36 months) — Fundamental Capability Building

| # | Recommendation | Estimated Impact |
|---|---|---|
| 9 | Restructure channel-based price corridors (differentiated terms for Modern Trade, Traditional Retail, Small Format) | Est. 4–5% margin improvement across portfolio |
| 10 | Build formal Trade Promotion Management (TPM) capability — Plan → Execute → Evaluate → Optimize cycle | Target: 23% → 50%+ campaign breakeven rate within 2 years |
| 11 | Implement Total Cost-to-Serve (CTS) modeling at SKU/retailer granularity | Moves profitability analysis from estimate to 100% measured |
| 12 | Develop category-specific pricing & pack architecture strategy leveraging the 2–3% competitive price gap | Optimized premium vs. value positioning per category/region |

### Total Quantified Impact

| Initiative | Annual Impact |
|---|---|
| Promotion elimination + reallocation | +Rp98.7M |
| Logistics efficiency (Small Format & Bali-Nusra) | +Rp50–100M |
| RTD Tea selective price increase | +Rp28M |
| Modern Trade gross-price renegotiation | +Rp80–120M |
| **Total estimated bottom-line improvement** | **Rp257M–347M/year (1.6%–2.2% of net revenue)** |

---

## Tech Stack

100% open-source, fully reproducible in a single Jupyter Notebook — no external servers, paid licenses, or proprietary BI tools required.

| Layer | Tools |
|---|---|
| Data manipulation | Pandas, NumPy |
| Statistical modeling | statsmodels, scikit-learn, SciPy |
| Visualization | Matplotlib, Plotly |
| Environment | Jupyter Notebook |

---

## Repository Structure

```
.
├── notebook.ipynb                 # Full end-to-end analysis (5 phases, 65+ cells)
├── 01_transaksi_penjualan.csv     # Transaction sales data
├── 02_log_promosi_perdagangan.csv # Trade promotion campaign log
├── 03_data_pemindai_ritel_pos.csv # Retail POS / competitive scanner data
├── 04_cost_to_serve_ledger.csv    # Logistics cost-to-serve ledger
└── README.md                      # This file
```

---

## Limitations & Honest Caveats

This project is built on **fully synthetic data** designed to mirror realistic FMCG commercial dynamics — it is a portfolio/case-study exercise, not a real client engagement. A few limitations are worth stating explicitly, in the same spirit of analytical transparency expected in a real consulting deliverable:

- **Price elasticity values** (-1.4 Carbonated, -0.9 RTD Tea, -1.8 Energy Drink) are working assumptions based on general category logic, not statistically estimated from the transaction data — the synthetic dataset does not embed a true price-volume causal relationship, so a log-log elasticity regression on this data would not currently produce a reliable estimate.
- **Trade spend and campaign data were generated independently** rather than being explicitly linked at the SKU-retailer-month level — meaning the dataset does not yet distinguish baseline structural trade terms from campaign-specific incremental spend.
- A small subset (~2–3%) of transaction rows contain intentionally injected outliers/missing values to simulate realistic data quality issues — these are flagged in Phase 1 rather than silently cleaned.

These caveats are included deliberately: knowing the difference between a *computed result* and a *working assumption* — and stating it plainly — is itself part of the analytical rigor this project is meant to demonstrate.

---

## Author

**Raihan Maulana**
This project is part of a broader portfolio of consulting-style analytics case studies (Net Revenue Management, Zero-Based Budgeting, Customer Segmentation, Geopolitical Risk, Retail Media Networks, SaaS Net Revenue Retention, Dynamic Pricing) built to demonstrate end-to-end analytical capability for strategy consulting roles.