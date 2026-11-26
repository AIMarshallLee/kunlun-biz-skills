---
name: pricing-strategy-architect
version: 1.0.0
author: Kunlun Growth
license: MIT
description: Unit-economics pricing strategy for SaaS, agencies, retail, and SMB founders. Computes variable vs. fixed cost floors and break-even volume, designs 3–5 tier Good-Better-Best price ladders, calculates price-increase churn tolerance, and enforces discount/promotion margin gates. Activate when pricing a new product, planning a price increase, or responding to competitor price cuts.
---

# Pricing Strategy Architect

> Pricing is the fastest, lowest-cost profit lever in any business. Moving price from \$12 to \$15 often impacts net cashflow more than hiring another rep—provided you know your **floor price**, **anchor**, and **churn tolerance**.

## 1. Eight-Step Pricing Workflow

1. **Separate Variable vs. Fixed Costs:** Include the 5 commonly forgotten variable costs: packaging/infra usage, platform/marketplace commissions, shipping/delivery subsidies, returns/refunds, and payment processing fees. *(Red flag: if variable cost > 70% of price, discounting will destroy margin.)*
2. **Calculate Floor Price & Break-Even Volume:**
   ```text
   Floor Price = Variable Cost / Unit + (Monthly Fixed Costs / Expected Monthly Units)
   Break-Even Units = Monthly Fixed Costs / (Selling Price - Variable Cost / Unit)
   ```
3. **Competitor Price Anchoring:** Customers compare against the 3 alternatives right in front of them, not the whole market. Position intentionally (Value Leader / Parity / Premium) and articulate *why* in one measurable sentence.
4. **Design a 3–5 Tier Price Ladder:** Entry (Traffic) -> Core (Anchor) -> Pro (Margin Driver) -> Flagship (Price Frame).
5. **Price-Increase Churn Tolerance Check:** Before raising prices, compute how much customer churn you can absorb without losing gross profit:
   ```text
   Max Tolerable Churn (%) = Price Increase (%) / (Gross Margin (%) + Price Increase (%))
   ```
6. **Competitor Price-Cut Response Gate:** Never match a competitor's cut blindly—check if their cut is sustainable, if it affects your core ICP, and whether bundling value beats cutting price.
7. **Discount Gate:** Require explicit gross-margin floor approval before any promo; cap promo frequency so buyers don't wait for sales.
8. **2-Week Real-Order Calibration:** Replace initial assumptions with actual conversion, refund, and CAC data after 14 days.
