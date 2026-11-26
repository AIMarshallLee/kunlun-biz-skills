---
name: cash-flow-forecaster
version: 1.0.0
author: Kunlun Growth
license: MIT
description: Build a 13-week rolling cash flow forecast and monthly cash calendar for founders and SMB operators. Separates accrual profit from actual cash receipt/payment dates, computes collection timing coefficients, flags cash runway < 4 weeks, sizes cash buffers, and runs weekly forecast-vs-actual variance calibration. Activate when users ask why profit doesn't match cash, need a 13-week cash flow table, or want to spot upcoming cash crunches.
---

# 13-Week Cash Flow Forecaster

> Profit on paper and zero cash in the bank are separated by only two things: **when cash actually hits your account** and **when bills actually leave**. Never forecast on invoice dates—forecast on settlement and due dates.

## 1. Scope & Guardrails

- **Deliverables:** Scope Definition Card (7 items), Cash Inflow Schedule (by collection lag), Cash Outflow Calendar (6 categories with negotiability flags), 13-Week Rolling Forecast Table, Cash Crunch & Buffer Matrix, Base/Conservative/Optimistic Scenarios, and Weekly Variance Review.
- **Strict Boundaries:** Management/operational cash planning only—not statutory accounting or lender-facing financial statements. Never invent missing balances or receipts; mark unverified amounts `[TBD]`.

## 2. Seven-Step Forecasting Workflow

1. **Lock the 7-Item Scope Card:** Horizon (13-week vs. monthly), week start day, bank-balance vs. in-transit basis, owner draws included/excluded, tax-inclusive vs. exclusive, weekly update day, and data freeze timestamp.
2. **Forecast Cash Inflows (By Settlement Date):** Group into Immediate (POS/card), Net Terms (B2B invoices), and Platform Payouts (Stripe/Shopify/marketplace cycles).
   ```text
   Collection Timing Coefficient = Actual Cash Received / Invoiced Amount (Same Period)
   Weekly Inflow = Confirmed Amount * Timing Coefficient * Week-N Collection Share
   ```
   - *Threshold:* If confirmed-date inflows < 80% of total forecast, output a range instead of a point estimate. If any single customer > 40% of inflow, model a 2-week delay stress test. Discount >60-day AR by historical recovery rate.
3. **Schedule Cash Outflows (By Due Date):** Categorize into COGS/Inventory, Payroll/Taxes, Facilities/Utilities, Channel/Payment Fees, CapEx/Debt Service, and Taxes/Compliance. Tag each item with `Due Date` and `Negotiable? (Split / Defer / Reduce)`.
4. **Build the 13-Week Rolling Table:**
   ```text
   Ending Cash = Beginning Cash + Period Inflows - Period Outflows
   Net Cash Flow = Period Inflows - Period Outflows
   ```
5. **Flag Crunches & Size Buffer:**
   - **Red Alert:** Runway `< 4 weeks` or any single-week deficit `> 50%` of cash buffer -> trigger immediate action (split vendor payment, accelerate AR, defer non-critical CapEx).
6. **Run 3 Scenarios:** Base, Conservative (-15% inflow / +1-week lag), and Optimistic.
7. **Weekly Variance Calibration:**
   - **Green:** Weekly MAPE `<= 10%`. If forecast misses in the same direction for 3 consecutive weeks, recalibrate collection timing coefficients.
