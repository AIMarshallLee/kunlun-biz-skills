---
name: unit-cost-accounting
version: 1.1.0
author: Kunlun Growth
license: MIT
description: Unit-economics cost accounting and break-even analysis for SMBs, e-commerce, agencies, and food/retail operators. Separates fixed, variable, and mixed costs, builds per-SKU/per-order cost cards (catching hidden fees like packaging, payment fees, commissions, and shrinkage), allocates rent/labor fairly, and runs monthly variance reviews. Activate when users ask if a product is actually profitable, how to allocate overhead, or how to calculate break-even volume.
---

# Unit Cost & Margin Accounting

> Selling price minus raw material cost is **not** profit. Until platform commissions, packaging, payment fees, shrinkage/returns, labor hours, and rent allocation land on the unit cost card, high sales volume can quietly lose money.

## 1. Scope & Guardrails

- **Deliverables:** Cost Chart of Accounts (9 groups), Fixed vs. Variable Split Table, Unit Cost Card & Margin Ranking, Break-Even & Overhead Allocation Table, and Monthly Variance Action Plan.
- **Boundaries:** Internal managerial costing only—not statutory GAAP/tax filing. Never hide unverified figures; mark missing invoices `[TBD]`.

## 2. Seven-Step Costing Workflow

1. **Lock the 6-Item Costing Basis:** Period (calendar vs. operating month), net sales (after refunds/discounts), tax-inclusive vs. exclusive, unit basis (SKU/order/hour), standard vs. actual wastage, and owner labor imputed at replacement wage.
2. **Map 9 Cost Groups (By Cause, Not Bank Account):** Direct Materials/COGS, Direct Labor, Variable Fulfillment, Fixed Payroll, Facilities/Rent, Equipment/Depreciation, Platform/Payment Fees, Shrinkage/Returns, and General Overhead.
   - *Data Hygiene Gates:* Unclassified spend `<= 2%` of total; receipt/record coverage `>= 95%`; zero double-counting of inventory purchases + usage.
3. **Split Fixed, Variable & Mixed Costs:** Ask *"Does this cost scale linearly with +1 order?"* Separate mixed costs (utilities, tiered shipping, base+commission) via bill structure or high-low method.
4. **Build Unit Cost Cards & Contribution Margin:**
   ```text
   Unit Contribution Margin = Net Selling Price - Unit Variable Cost
   Contribution Margin (%) = Unit Contribution Margin / Net Selling Price
   ```
   - *Red Flags:* Any SKU with negative contribution margin (`< 0`); or gross margin dropping `>= 3 percentage points` for 2 consecutive months.
5. **Compute Break-Even & Safety Margin:**
   ```text
   Break-Even Units = Period Fixed Costs / Unit Contribution Margin
   Margin of Safety (%) = (Actual Sales - Break-Even Sales) / Actual Sales
   ```
   - *Red Alert:* Margin of Safety `< 10%` or Labor % of revenue `> 5 pts` over budget.
6. **Allocate Shared Overhead:** Allocate rent by usable floor area/revenue weight and shared labor by tracked time/order complexity—never distort a hero SKU's unit decision by burying it in arbitrary overhead.
7. **Monthly Variance Review:** Explain `>= 80%` of total unfavorable variance using the top 3 cost drivers and assign an owner + deadline to each fix.
