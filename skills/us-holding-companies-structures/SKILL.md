---
name: "us-holding-companies-structures"
description: "Use for HoldCo/OpCo ring-fencing, IP holding companies, management companies, real estate/hard-asset isolation, blocker entities, Series LLCs vs separate LLCs (WY W.S. 17-29-211 & DE §18-215/§18-218), charging-order asset protection (WY W.S. 17-29-503), intercompany agreements (IP license, management fee, AFR loans, leases), and multi-entity veil-piercing defense."
---
# US Holding Companies & Multi-Entity Structures

Senior corporate and asset-protection structuring playbook for founders running multiple businesses, valuable IP, real estate, or high-liability operations. Built on primary state statutes (Wyoming LLC Act W.S. 17-29-*, Delaware LLC Act 6 Del. C. § 18-*, DGCL) and federal tax law.

**Attribution & Sources.** Written from primary statutes and case-law doctrines; topic checklist informed by **GLAW** (https://github.com/rikitrader/glaw, MIT License) and reconciled with the verified **Wyoming LLC library** (Nov 15, 2026).

## Non-Negotiable Safety Rules
1. **No unauthorized execution:** Never form an entity, file articles/foreign qualifications, pay a fee, change a registered agent, sign an intercompany agreement, open a bank account, or send an external message without explicit owner approval in chat.
2. **No sensitive PII:** Never ask for, type, or store SSNs, ITINs, or full bank/card numbers. Use `[TIN]` placeholders.
3. **Not legal or tax advice:** Label every template **"Template only — not legal advice; have a licensed attorney review."** Multi-entity stacks, charging-order planning, and fraudulent-transfer boundaries MUST be reviewed by a licensed asset-protection / corporate attorney and CPA before execution.
4. **Fraudulent Transfer / UVTA Hard Line:** Never restructure or transfer assets *after* a claim, demand letter, lawsuit, or insolvency has arisen — doing so violates the Uniform Voidable Transactions Act (UVTA) and exposes both the transferor and transferee to clawback and sanctions. Structure **before** clouds form.
5. **Live verification & precedence:** Re-check state fees/statutes marked `(RV)` live. Where anything conflicts with the verified Wyoming LLC library (Nov 15, 2026 — e.g., FinCEN BOI domestic exemption effective Aug 14, 2026; 1099-NEC threshold of $2,000 for 2026 payments and $2,100 for 2027 payments; WyoBiz annual report rules), the Wyoming library governs.

---

## 1. When Multi-Entity Architecture Makes Sense (vs. Staying Single-Entity)

Every extra entity adds annual reports, registered agents, separate bank accounts, separate books, intercompany contracts, and potentially separate tax returns. **Do NOT over-architect early.**

- **Stay Single-Entity when:** One line of business, < $250k–$500k net profit, minimal distinct IP/real estate, low litigation profile, and commercial insurance (GL/E&O/cyber/umbrella) covers the risk cleanly.
- **Split into a HoldCo / OpCo Stack when:**
  1. You run **2+ distinct operating businesses** (e.g., SaaS + agency + coaching) where a lawsuit in one should not wipe out the others.
  2. You have **high-value crown-jewel assets** (codebase, trademarks, domains, brokerage cash, real estate) that must be insulated from customer/employee/vendor claims.
  3. You plan to **sell one business line** independently (cleanly sell OpCo A's membership interests or assets without untangling OpCo B).
  4. You are bringing **different partners, investors, or key-employee profits interests** into specific operating units without diluting the parent.

---

## 2. The Five Core Multi-Entity Architectures

### Pattern 1: Classic HoldCo / OpCo Stack
- **Structure:** Founder owns 100% of **HoldCo** (typically a **Wyoming LLC** for single-member charging-order protection + privacy + $60 min annual report, or **Delaware LLC/C-Corp** for VC/institutional governance). HoldCo owns 100% of **OpCo 1 LLC**, **OpCo 2 LLC**, etc. (each formed in its operating state, or formed in WY/DE and foreign-qualified where it operates).
- **Tax Treatment:** If HoldCo is a disregarded SMLLC (or partnership) and OpCos are 100%-owned SMLLCs, every OpCo is **disregarded for federal income tax** — all P&L rolls up onto one federal return (Schedule C or Form 1065) with zero extra federal returns, while maintaining separate state-law liability shields! *(Exception: separate EINs still required for OpCos with employees, excise taxes, or banks; check state entity taxes like CA $800 / TX franchise tax PIR/OIR / NY publication).*
- **Cash Sweep Discipline:** Regularly sweep excess cash above OpCo's reasonable working capital up to HoldCo as **formal documented member distributions** (never arbitrary "whenever I feel like it" transfers; never distribute when OpCo is insolvent).

### Pattern 2: IP HoldCo + OpCo Licensing Structure
- **Structure:** HoldCo (or dedicated IP Sub LLC) owns the **trademarks, copyrights, source code, patents, domains, and core brand IP**. OpCo faces customers, signs MSAs, hires staff, and licenses the IP from HoldCo under a **written IP License Agreement**.
- **Critical Mechanics (or It Fails in Court & IRS Audit):**
  - **Chain of title:** Founder/contractor IP assignments must assign directly to **IP HoldCo** (and USPTO trademark registrations must be filed in IP HoldCo's name, with proper **quality control** clauses so the trademark is not invalidated as a "naked license"!).
  - **Arm's-length royalty (IRC § 482):** Royalty rate must be commercially defensible (e.g., 3–10% of net revenue depending on industry comparables), invoiced regularly, and **actually paid** via bank transfer.
  - **Termination / Insolvency Clause:** License automatically converts to non-exclusive or terminates upon OpCo insolvency, judgment lien, or change of control *(note: ipso facto termination clauses are restricted in federal bankruptcy under 11 U.S.C. § 365(e), so pair with performance/payment covenants and short renewable terms)*.
  - **Tax Warning:** If IP HoldCo is a **C-corp**, royalty income triggers the **20% Personal Holding Company (PHC) tax** (§ 541) unless it qualifies for the narrow active computer software royalty exception (§ 543(d)) or files a consolidated return with an active OpCo. Usually keep IP HoldCo as a **disregarded LLC or partnership**, NOT a standalone C-corp.

### Pattern 3: Management Company (MgmtCo) + OpCos
- **Structure:** Separate **Management LLC** employs central executive/admin staff, holds master software subscriptions/leases, and bills each OpCo a documented **Management Fee** (cost-plus 5–10% or arm's-length fixed fee) under a written **Management Services Agreement (MSA)**.
- **When it wins:** Centralizes payroll/benefits (one W-2 payroll account instead of five; note IRC § 414(b)/(c) still aggregates all commonly controlled entities for 401(k)/ACA testing!), simplifies shared-vendor contracting, and creates a clean S-corp election vehicle if OpCos are partnerships/LLCs with different investors.
- **When it fails:** Pure paper "management fees" with no real employees, no written MSA, no invoices, or fees sized solely to zero out OpCo profit at year-end. IRS disallows the deduction under IRC § 162 / § 482 and recharacterizes as disguised dividends.

### Pattern 4: Real Estate & Hard-Asset Ring-Fencing
- **Rule:** **Never** hold real estate inside an operating business (or inside a C-corp or S-corp — distributing real estate out of a corp triggers taxable gain under IRC §§ 311(b)/336!).
- **Structure:** Hold each high-equity property (or small grouped pool of properties) in its own **PropCo LLC** (formed in the property's state, or owned by a WY HoldCo LLC). OpCo leases the property from PropCo under a market-rate **triple-net commercial lease** (arm's-length rent actually paid monthly).
- **Cash & Treasury Isolation:** Keep retained cash/brokerage reserves in HoldCo (or a dedicated Treasury LLC), never sitting in the customer-facing OpCo's operating account.

### Pattern 5: Blocker Entities (Investor / Tax-Exempt / Foreign Isolation)
- **Structure:** A C-corp "blocker" placed between a pass-through OpCo (partnership/LLC) and **tax-exempt investors** (IRAs, pensions, endowments — blocks **UBTI** under IRC §§ 512–514) or **foreign investors** (blocks **ECI** and US personal tax-return filing obligations under IRC § 864/§ 871). Not needed for domestic individual founders.

---

## 3. Series LLCs vs. Separate LLCs (The Real-World Reality Check)

Wyoming (**W.S. 17-29-211**), Delaware (**6 Del. C. § 18-215** protected series & **§ 18-218** registered series), Nevada, Texas, and Illinois permit Series LLCs — one master "umbrella" LLC with internal statutory "cells" (series) that have separate liability shields.

| Dimension | Series LLC (WY W.S. 17-29-211 / DE § 18-215 & § 18-218) | Separate Standalone LLCs under HoldCo |
|---|---|---|
| **Formation / Annual Cost** | Lower (1 state filing for master; DE Registered Series § 18-218 requires $75/series annual tax `(RV)`; WY requires statutory notice in Articles) | Higher ($100+ formation + $60+/yr annual report + registered agent per LLC `(RV)`) |
| **Strict Record-Keeping** | **FATAL TRAP:** Statutory internal shield holds **ONLY** if each series maintains completely separate books, bank accounts, contracts, and asset records. One commingled account collapses the entire shield! | Separate legal persons with distinct EINs, bank accounts, and state registrations. |
| **Banking, Title & UCC** | **High friction:** Many commercial banks, title insurers, and lenders refuse to open accounts or issue clean title/UCC-1 filings for non-registered series (DE created § 18-218 Registered Series specifically to fix UCC-9 "registered organization" gaps). | **Zero friction:** Universally understood by every bank, title company, insurer, and acquirer. |
| **Out-of-State & Bankruptcy Risk** | **Unsettled law:** Non-series states (e.g., CA, NY, FL, GA) may refuse to respect internal shields for local torts/real estate; federal bankruptcy courts have minimal precedent on whether a single series can file Chapter 11 without dragging in the master LLC. | **Battle-tested:** Every US state and bankruptcy court respects separate LLCs. |

**Partner Verdict:** Use **separate LLCs** owned by a WY/DE HoldCo for any operating business, commercial real estate with >$250k equity, or asset you plan to finance/sell. Consider a Series LLC only for high-volume, low-equity, in-state passive assets (e.g., 15 small rental properties in TX/WY/DE with a Series-friendly bank and title company).

---

## 4. Asset Protection & Charging-Order Reality (No Myths)

Asset protection operates in **two opposite directions** — know which one each tool actually solves:
1. **Inside-Out Liability** (customer, employee, or slip-and-fall creditor sues **OpCo**):
   - Solved by **separate OpCo LLCs** + **veil hygiene** + **commercial insurance** (GL, E&O/professional liability, Cyber, D&O, Commercial Umbrella).
   - *Reality check:* Forming OpCo in Wyoming does **not** override tort law in Georgia or New York if the injury/contract breach happens there. And **no LLC shields you from your own personal torts** (e.g., personally committing fraud, driving negligently, or signing a **personal guarantee** on a lease/loan!).
2. **Outside-In Liability** (personal creditor — car crash, personal lawsuit — sues **Founder personally** and tries to seize Founder's LLC ownership):
   - Solved by **Charging-Order Exclusivity** in top-tier HoldCo jurisdictions:
     - **Wyoming (W.S. 17-29-503):** Charging order is the **exclusive remedy** for **both multi-member AND single-member LLCs** (creditor cannot foreclose on the membership interest or force a liquidation; they only get a lien on distributions *if and when* made).
     - **Nevada (NRS 86.401):** Exclusive remedy for both multi-member and single-member LLCs.
     - **Delaware (6 Del. C. § 18-703):** Exclusive remedy (though single-member federal bankruptcy cases like *In re Albright* still create risk for SMLLCs in bankruptcy — adding a bona fide second member or irrevocable trust strengthens outside-in defense).
     - **Weak states (e.g., FL for SMLLCs per *Olmstead*, CA, GA):** Courts can order **foreclosure** on a single-member LLC interest!
3. **Insurance First Rule:** A $2M–$5M **E&O + GL + Cyber + Umbrella policy** pays defense costs from dollar one and settles claims before any plaintiff ever attacks your corporate structure. Entity ring-fencing is the **second** wall after insurance, not a replacement for it.

---

## 5. Intercompany Agreements That Make the Structure Real

An undocumented money transfer between HoldCo and OpCo is **Exhibit A for piercing the corporate veil**. Put these written agreements in place and **actually follow them**:

| Agreement | Purpose | Non-Negotiable Clauses & Tax Anchor |
|---|---|---|
| **Intercompany IP License** | HoldCo licenses code, trademarks, domains to OpCo | Exact IP schedule; arm's-length royalty (IRC § 482); trademark quality-control clause (prevents naked license); regular invoicing & bank payment; default/termination triggers. |
| **Management Services Agreement** | MgmtCo provides admin/exec/shared services to OpCos | Specific scope of services; cost-plus or fixed arm's-length fee (§ 482); monthly invoicing; independent contractor status (no agency/joint-employer language). |
| **Intercompany Promissory Note** | HoldCo lends working capital to OpCo (or vice versa) | Fixed principal, **maturity date**, actual repayment schedule, interest **>= IRS AFR (IRC § 7872)**, optional UCC-1 security interest (makes HoldCo a secured creditor ahead of unsecured claimants — must be bona fide, not fraudulent!). |
| **Commercial / Equipment Lease** | PropCo/HoldCo leases real estate or gear to OpCo | Market-rate rent; triple-net allocation; separate property insurance naming lessor as additional insured; monthly rent checks actually paid. |
| **Tax-Sharing Agreement** | Consolidated C-corp group or multi-member OpCo | Allocates joint-and-several federal tax liability (Treas. Reg. § 1.1502-6) and reimburses loss subsidiaries for absorbed NOLs. |

*Full clause-by-clause drafting checklist in `references/intercompany-agreements-checklist.md`.*

---

## 6. Group Veil-Piercing Defense (The 10-Point Hygiene Audit)

Courts pierce the corporate veil (or collapse brother-sister entities under **alter-ego**, **single-business-enterprise**, or **enterprise-liability** doctrines) when two prongs align: (1) **unity of interest/ownership** (entities aren't treated as separate), AND (2) **injustice/fraud** (using the shell to evade obligations). Run this 10-point audit quarterly:

1. **Separate EINs & Bank Accounts:** Every operating LLC has its own bank account; **zero** personal expenses paid from business accounts; **zero** OpCo A bills paid from OpCo B's account.
2. **Separate Accounting Ledgers:** Distinct QuickBooks/Xero books (or strictly segregated entity-level trial balances) for every entity.
3. **Proper Contract Signature Blocks:** Every contract, invoice, website Terms of Service, and Privacy Policy names the **exact** legal entity (`OpCo LLC, a [State] limited liability company`) and is signed by `Name, Manager` — NEVER your personal name alone.
4. **Adequate Capitalization:** Keep reasonable working capital and commercial insurance in each OpCo relative to its foreseeable operational risks (starving an OpCo of all cash + zero insurance invites veil piercing).
5. **Written Intercompany Agreements — Honored:** Invoices sent, bank transfers executed on schedule, AFR interest paid on loans.
6. **Formal Distributions Only:** Cash moves from OpCo -> HoldCo -> Founder via documented **Member Distribution Resolutions**, never random ATM/Venmo/Zelle draws.
7. **Active Good Standing:** Annual reports, franchise taxes, and registered agents current in every formation and foreign-qualified state.
8. **Annual Minutes / Written Consents:** Annual member/manager consent ratifying major contracts, intercompany agreements, and insurance reviews.
9. **No Confusing Public Branding / Co-Mingled Assets:** If OpCo A and OpCo B share a website or office, clearly disclose which entity contracts with the customer and sign a written sublease/cost-sharing agreement.
10. **Zero Fraudulent Transfers:** Never strip OpCo assets to HoldCo after a dispute or demand arises.

*Complete litigation-ready audit scorecard in `references/veil-piercing-defense-audit.md`.*

---

## 7. What to Bring to Corporate / Asset-Protection Counsel
1. Proposed or existing entity org chart (every entity, state of formation, operating states, owners, tax elections).
2. Inventory of crown-jewel assets (IP, trademarks, real estate equity, brokerage cash) vs. high-liability activities (employees, client services, physical premises, regulated industries).
3. Current insurance policies (GL, E&O, Cyber, D&O, Umbrella — limits and named insureds).
4. Any pending disputes, guarantees, lender covenants, or investor side letters.

## Reference Files
- `references/intercompany-agreements-checklist.md` — Clause-by-clause drafting checklist for IP Licenses, Management Services Agreements, AFR Promissory Notes, Leases, and Tax-Sharing Agreements.
- `references/veil-piercing-defense-audit.md` — Quarterly 10-point multi-entity veil-hygiene audit scorecard and red-flag remediation guide.
- `references/LICENSE-glaw-mit.txt` — MIT License (GLAW topic-checklist attribution).
