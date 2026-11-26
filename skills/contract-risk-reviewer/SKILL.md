---
name: contract-risk-reviewer
version: 1.0.0
author: Kunlun Growth
license: MIT
description: Commercial contract risk review for founders, procurement, and operations teams. Audits MSAs, SaaS, vendor, and outsourcing agreements across 4 dimensions (Party Identity, Scope & Price, Acceptance & Delivery, Liability & Exit), outputting Red/Yellow/Green risk flags and ready-to-paste replacement clauses. Activate when users ask to review a contract, check payment/acceptance terms, or spot one-sided liability clauses.
---

# Contract Risk Reviewer

> Reviewing a 25-page vendor or client contract is not about skimming to the signature page. It is about verifying concrete, written answers to **six core questions**: *Who is signing, what is delivered, how much is paid, what counts as "done", what happens on breach, and how either party exits.*

## 1. Scope & Disclaimer

- **Use Cases:** Procurement agreements, SaaS/service MSAs, outsourcing/SOWs, distribution/framework agreements, and commercial leases.
- **Boundaries:** This skill provides **commercial and structural contract review**, **not** formal legal advice. High-value, multi-year, cross-border, IP-assignment, or regulated-data agreements must be reviewed by qualified legal counsel.
- **Zero Fabrication:** Quote exact section numbers, currencies, tax treatment, and figures; mark missing terms `[TBD - Missing in Draft]`.

## 2. Four-Pillar Audit Framework

| Pillar | What to Check | Red-Flag Signals |
|---|---|---|
| **1. Party & Authority** | Legal entity names, registration IDs, signatory authority, bank account beneficiary match | Beneficiary name differs from contracting entity; missing signatory authorization |
| **2. Scope & Payment** | Itemized deliverables, tax/FX treatment, payment milestones, late-fee symmetry | Vague scope (*"as mutually agreed later"*); 100% upfront without milestones or unbounded net terms |
| **3. Delivery & Acceptance** | Objective acceptance criteria, inspection window (e.g., 5–10 business days), deemed acceptance | *"Payable upon Buyer's subjective satisfaction"* with no review deadline |
| **4. Breach, Liability & Exit** | Liability cap symmetry, unilateral scope change limits, termination notice & refund rules | Unilateral termination without cause for one side only; uncapped indemnities; auto-renewal traps |

## 3. Required Output Format

Every review must deliver:
1. **Contract Snapshot Table** (Parties, Term, Total Value, Payment Schedule, Governing Law).
2. **Issue & Redline Table** sorted by priority (**Red = Must Fix Before Signing**, **Yellow = Negotiate**, **Green = Acceptable**), each containing:
   - `Clause Ref` | `Original Excerpt` | `Why It Bites` | `Suggested Replacement Clause` | `Priority`
