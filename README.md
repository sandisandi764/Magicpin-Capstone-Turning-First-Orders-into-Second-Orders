# Magicpin Capstone: Turning First Orders into Second Orders

**Author:** Santhosh Sankaran (SDE - Batch Team Lead @ Success Numbers)  
**Program:** Airtribe AI-First Product Management Capstone · Dec 2026  
**Live Interactive Prototype:** [https://prompt-to-thing.lovable.app](https://prompt-to-thing.lovable.app)

---

## North Star & Constraints
- **Target Metric:** Lift 30-day second delivered food order rate on the Magicpin app from **38% to 50%** within 6 months (**+12 pp**).
- **Hard Rule — Zero Deeper Discounts:** Second-order discount cost must not exceed Magicpin's platform-wide average (`₹0` extra discount spend).
- **Guardrails:** Recover disappointing first orders (*fix it, don't just apologize*), zero CCPA dark patterns, works on low-end phones and Tier 2/3 regional languages, and treats merchants fairly.

## Repository Contents
| File | Description |
| :--- | :--- |
| `Magicpin_Capstone_Hub.html` | Single-page Capstone Hub (rename to `index.html` for GitHub Pages) |
| `Magicpin_Interactive_Presentation.html` | 15-slide interactive HTML presentation with on-screen talking points & Loom timer |
| `Santhosh_Sankaran_Product_Capstone.pptx` | 18-slide PowerPoint presentation matching the Magicpin prototype theme |
| `Santhosh_Sankaran_Product_Capstone.pdf` | 1:1 PDF export of the presentation deck |
| `Supporting_Artifacts_Santhosh_Sankaran.pdf` | 9-page evidence pack (30-voice research log `U1–U30`, competitor matrix, RICE table, live Chromepet teardown) |

## Key Findings & Prioritized Solutions
- **Live Chennai Teardown (12 Dec 2026, Chromepet):** Magicpin (`₹189.7`) is already **46–56% cheaper** than Swiggy (`₹351`) and Zomato (`₹434.54`). Users churn on hidden checkout fees (`₹36.7` below the fold), conflicting coupon popups, and zero post-order food recovery—not price.
- **30 Real Voices (`U1–U30`):** 5 primary WhatsApp interviews (`2` customers, `3` merchants) + 25 verified public reviews (Reddit `r/bangalore`, `r/delhi`, MouthShut, `orderhere.io`).
- **Top 2 RICE Picks:**
  1. **Proactive 15-Min Delay Alert + AI Order-Help (`RICE 10.8`):** Warns buyers early, auto-refunds exact fees lost on verified delays, and routes health/safety/repeat claims to a human agent in `<5 min`.
  2. **All-In Checkout Clarity + Quiet 1-Tap Reorder (`RICE 9.5`):** Full fee breakdown before payment, honest cross-app pick, and a calm Home reorder card (*"same price, same fees"*) with an Account opt-out switch.

## OKR Targets (6-Month Rollout)
- **KR1 (North Star):** 30-day 2nd delivered food order rate: `38% → 50%`
- **KR2 (Depth):** 90-day delivered food orders per buyer: `1.5 → 2.1+`
- **KR3 (Checkout):** Cart-to-pay completion rate: `~58% → 72%`
- **KR4 (Recovery):** Food issue resolution time: `24–72h → <5 min`
- **KR5 (Quality):** 1st-order on-time delivery rate: `~76% → 88%+`
