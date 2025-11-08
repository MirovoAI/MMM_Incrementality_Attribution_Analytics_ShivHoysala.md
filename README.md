# Marketing Mix Modeling (MMM) & Incrementality Analytics  
### Author: Shiv Hoysala  
**Category:** Growth Science / Marketing Analytics / Causal Modeling  
**Tags:** Incrementality, Synthetic Control, MMM, Attribution, B2B SaaS, AI in Marketing  
**Date:** 2025  

---

## 🧭 PROJECT OVERVIEW

This case study documents how I implemented a **Marketing Mix Modeling (MMM)** and **Synthetic Control Incrementality Framework** for a B2B SaaS company operating across **India and the US**, to quantify true marketing impact beyond vanity metrics.

Leadership wanted to know:  
> “What’s actually driving pipeline growth — and what’s just noise?”

Randomized holdouts weren’t feasible due to overlapping ICPs and long B2B cycles, so we used **Synthetic Control Modeling** to isolate causal lift and tie it back into the MMM layer for long-term spend optimization.

---

## 🎯 STRATEGY

### Objectives
- Prove **incremental lift** from paid and organic campaigns.
- Attribute contribution by **channel, geography, and intent cohort.**
- Build a **privacy-first MMM + MTA hybrid** for budget planning.

### Framework
| Layer | Model | Purpose | Time Horizon |
|-------|--------|----------|--------------|
| Execution | **MTA** | Channel-level credit | Short-term |
| Validation | **Incrementality (Synthetic Control)** | Causal proof | Mid-term |
| Planning | **MMM** | Budget allocation | Long-term |

### Why Synthetic Control
- Randomization impossible in enterprise B2B.
- Regional disparities (spend & awareness) allowed statistical matching.
- Enabled credible “what-if” baselines for India and US markets.

---

## ⚙️ EXECUTION

### Data Integration
- 24 months of media spend, CRM pipeline, and macroeconomic signals.  
- Aggregated weekly at channel + region level (India / US).  
- Controlled for seasonality, search volume, and sales velocity.

### Model Implementation
- Synthetic Control built using **CausalImpact (R)** and **EconML (Python)**.  
- MMM regression using **OLS + adstock + saturation curves.**  
- Validation: Pre-period fit > 0.9, placebo tests < 0.1 lift.

### AI Layer
Automated weighting and stability checks using a Python AI agent to speed up modeling and reporting.

---

## 🔍 HOW IT WORKED

For each exposed region, a **synthetic “twin”** was built from non-exposed areas statistically similar in sales patterns.  
- **Blue Line:** Real, exposed pipeline (post-campaign).  
- **Gray Line:** Synthetic baseline (expected without campaign).  
- **Shaded Gap:** Verified incremental lift.  

### Example Metrics
| Region | Incremental Lift | Confidence Interval | CAC Δ | Pipeline Impact |
|--------|-----------------|--------------------|-------|-----------------|
| **India** | +11.4% | ±3.5% | −15% | ₹3.4 Cr |
| **US** | +12.2% | ±3.2% | −16% | $2.8M |

---

## 🧠 CAMPAIGN ARCHITECTURE (for visualization)
**Flow:**  
Data Ingestion → Synthetic Control Modeling → MMM Validation → Dashboard → Decision Loop  
Icons: database → AI → chart → dashboard → dollar sign  

Use a blue line (actual), gray line (synthetic), shaded gap (lift zone).  
Label: *“Incremental Lift: +11.4% (CI ±3.5%)”*

---

## 📈 RESULTS

| KPI | Before | After | Change |
|-----|---------|--------|--------|
| Verified ROI (India + US) | 4.1× | 5.4× | +31% |
| CAC | ₹21K / $270 | ₹17.5K / $230 | −17% |
| Non-incremental spend | — | −22% | ↓ |
| LTV:CAC | 2.4× | 3.0× | ↑ |
| Reallocation Efficiency | — | +19% | ↑ |

**Outcome:**  
Budget shifted by **22%** from low-causal to high-causal plays (LinkedIn retargeting, webinars).  
Adopted quarterly lift modeling as part of marketing planning cycle.

---

## 🧩 LESSONS LEARNED

- **Correlation ≠ Causation:** MTA is tactical, not proof.  
- **CFO-friendly reporting wins trust:** lift + CI > impressions.  
- **Causal models need sales buy-in:** alignment early avoids data wars.  
- **AI accelerates, but doesn’t replace, interpretation.**

---

## © COPYRIGHT

© **2025 Shiv Hoysala. All rights reserved.**  
This case study is an original work created for educational and demonstrative purposes under the author’s professional portfolio.  
All data and figures are illustrative of industry benchmarks and do not represent proprietary company information.  

