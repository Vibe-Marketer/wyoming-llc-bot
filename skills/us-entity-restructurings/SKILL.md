---
name: "us-entity-restructurings"
description: "Use for LLC-to-C-corp conversions (DGCL §265, Rev. Rul. 2004-59, §351/§357(c), QSBS clock), cross-state domestication/redomestication (W.S. 17-29-1010, DGCL §390), S-corp F-reorganizations & QSubs (§368(a)(1)(F), Rev. Rul. 2008-18, Form 8869), asset vs stock M&A (§338(h)(10)/§336(e), Form 8594, successor liability), and clean wind-down/dissolution (DGCL §§275–282, Form 966)."
---
# US Entity Restructurings, Conversions, M&A & Dissolution

Senior M&A and corporate restructuring playbook covering the five high-stakes lifecycle transitions: LLC-to-C-corp conversions, cross-state redomestication, S-corp F-reorganizations/QSubs, Asset vs. Stock M&A structures, and clean corporate/LLC wind-downs.

**Attribution & Sources.** Adapted from:
- **StartupAssist** (https://github.com/kvngnsn/startupassist), CC0 1.0 Public Domain (LLC-to-DE-Corp conversion guide and Delaware dissolution guide, verified Nov 2, 2026).
- **OpenAgreements** (https://github.com/open-agreements/open-agreements), CC BY 4.0 (Small-Business Asset Purchase Agreements practice guides — structure, transfers, successor liability, closing).
- Primary statutes & IRS authorities: IRC §§ 336(e), 338(h)(10), 351, 357(c), 368(a)(1)(F), 1060, 1202(i), 1361(b)(3), 6043(a); Rev. Rul. 2004-59; Rev. Rul. 2008-18; DGCL §§ 265, 271, 275–282, 390; W.S. 17-29-1010–1013.

## Non-Negotiable Safety Rules
1. **No unauthorized execution:** Never file a Certificate of Conversion, Domestication, Dissolution, Form 8832, Form 8869, Form 966, or pay a fee, sign a closing document, cancel a registered agent, or send an external message without explicit owner approval in chat.
2. **No sensitive PII:** Never ask for, type, or store SSNs, ITINs, or full bank/card numbers. Use `[TIN]` placeholders.
3. **Not legal or tax advice:** Label every template **"Template only — not legal advice; have a licensed attorney review."** Conversions, F-reorgs, M&A tax elections, and insolvent wind-downs ALWAYS require licensed M&A/tax counsel and a CPA.
4. **Registered Agent Rule:** Never cancel a registered agent until the state's official portal shows the entity as **dissolved / withdrawn / domesticated out**.
5. **Live verification & precedence:** Re-check all state fees, domestication availability, and tax clearance rules marked `(RV)` live. Where anything conflicts with the verified Wyoming LLC library (Nov 15, 2026 — FinCEN BOI domestic exemption effective Aug 14, 2026; 1099-NEC threshold of $2,000 for 2026 payments and $2,100 for 2027 payments; TX franchise tax $2.65M threshold), the Wyoming library controls.

---

## 1. LLC-to-C-Corporation Conversions (4 Paths & Tax Traps)

Founders typically convert an LLC to a Delaware C-corp ahead of VC fundraising, option plans, or **QSBS (§ 1202)** planning.

### Comparing the Four Conversion Paths
| Path | Legal Mechanics | Contracts / EIN Continuity | Tax Treatment | Best When |
|---|---|---|---|---|
| **1. Statutory Conversion (DGCL § 265)** | File DE **Certificate of Conversion** + **Certificate of Incorporation** together (plus home-state conversion filing if non-DE LLC). Pay DE LLC annual tax first (**$400**, verified Jan 2, 2027 at https://corp.delaware.gov/alt-entitytaxinstructions/). | **Best:** Entity is deemed the same legal person; contracts/IP usually continue automatically (check anti-assignment clauses!). Often keeps EIN (verify with IRS/bank). | Partnership-to-corp treated as **"assets-over"** contribution + liquidation (**Rev. Rul. 2004-59**). | Both home state and DE allow statutory conversion (cleanest path). |
| **2. Statutory Merger** | Form new DE C-Corp; merge LLC into DE C-Corp (reverse or forward). | Good (by operation of law, though check "change of control" / assignment clauses). New EIN if C-corp is survivor. | Assets-over under Rev. Rul. 2004-59 / § 351. | Home state does not allow outbound statutory conversion to DE. |
| **3. Asset / Interest Drop-Down** | LLC contributes assets to new DE C-Corp (or members contribute LLC interests) for stock, then liquidates LLC. | **Worst:** Requires manual assignment of every contract, lease, IP, bank account, and license. | § 351 exchange (control >= 80% immediately after). | Selective asset transfer (leaving unwanted liabilities or real estate behind in the LLC). |
| **4. Check-the-Box Election (Form 8832)** | File IRS Form 8832 electing to tax the existing LLC as a C-corp (state-law entity stays an LLC). | 100% continuity (same state entity, same EIN). | Deemed assets-over contribution (Treas. Reg. § 301.7701-3(g)(1)(i)). | You want C-corp tax / QSBS without changing state-law LLC (rare for VC, since VCs demand DE C-corp stock). |

### Three Fatal Conversion Tax Traps
1. **IRC § 357(c) — Liabilities in Excess of Tax Basis (THE #1 GOTCHA):** Under § 351, an incorporation is tax-free **EXCEPT** to the extent total liabilities assumed by the C-corp exceed the aggregate adjusted tax basis of the contributed assets! If your cash-basis LLC has debt, deferred revenue, or negative capital accounts from prior losses/distributions, **§ 357(c) triggers immediate taxable gain on conversion**. *Check balance sheet tax basis before filing!*
2. **IRC § 351 "Control Immediately After" (80% Rule):** Transferors must own >= 80% of voting power and >= 80% of each non-voting class immediately after the exchange. Never bind a pre-arranged stock sale to a third party that drops transferors below 80% in the same step.
3. **QSBS (§ 1202(i)) Clock & Gross-Assets Cap:**
   - The QSBS holding period (3/4/5-year tiers for stock issued after July 4, 2025; >5 yrs for prior stock) **starts on the conversion date** — prior LLC holding time does **not** count!
   - Pre-conversion appreciation is **NOT** eligible for QSBS exclusion (tax basis for § 1202 is deemed >= FMV at conversion, which actually *helps* the 10x basis cap).
   - The **$75M** (post-July 4, 2025; $50M prior) gross-assets test measures contributed LLC assets at **Fair Market Value** at conversion. Converting a business already worth >$75M blows QSBS instantly.

*Note on Profits Interests:* Unvested LLC profits interests converted to restricted C-corp stock require fresh **IRC § 83(b) elections within 30 calendar days** of conversion!

---

## 2. Cross-State Redomestication / Domestication

Moving an existing LLC or corporation from State A to State B (e.g., moving an entity into or out of Wyoming or Delaware):

| Method | Requirements | EIN / Contract Continuity | When to Use |
|---|---|---|---|
| **Statutory Domestication** | **BOTH** outbound state (State A) AND inbound state (State B) must have matching domestication statutes (e.g., WY **W.S. 17-29-1010–1013**; DE **DGCL § 390** / **6 Del. C. § 18-212**). | **Preserves** entity age, EIN, bank accounts, credit history, and contracts! | Always first choice when both states permit it (verify both states live `(RV)`). |
| **Statutory Merger** | Form new entity in State B; merge State A entity into State B entity. | Preserves contracts by operation of law; usually requires **new EIN** (check Rev. Rul. 73-526 / F-reorg rules). | When State A or State B lacks domestication (e.g., NY, CA, IL historically lacked outbound/inbound LLC domestication — verify live `(RV)`). |
| **Dissolve & Reform** | Form new entity in State B, assign all assets/contracts, dissolve State A entity. | **Breaks** EIN, bank accounts, Stripe/merchant accounts, and credit history; can trigger taxable liquidation if a corporation! | Simple early-stage LLC with zero contracts/history. **Never** do this casually for a corporation (IRC § 336 tax!). |
| **Foreign Qualification (Stay Put)** | Keep State A domestic charter; register as foreign entity in State B. | 100% continuity, but pays **2 states' annual reports + registered agents**. | When you still have operations/assets in State A anyway. |

---

## 3. S-Corp F-Reorganizations & QSubs (The M&A / HoldCo Ninja Move)

When a buyer wants to acquire an **S-Corporation** with **asset-purchase tax treatment** (stepped-up basis for buyer) **without** re-papering 500 customer contracts, licenses, and bank accounts — OR when a founder wants to insert a clean **HoldCo** above an S-corp — the gold-standard move is an **IRC § 368(a)(1)(F) Reorganization** under **Rev. Rul. 2008-18**:

### Exact 4-Step Execution Sequence
1. **Form NewCo (HoldCo Corp):** Existing S-corp shareholders form a new corporation (**NewCo**) with **identical** pro-rata ownership.
2. **Contribute OldCo Shares to NewCo:** Shareholders contribute 100% of **OldCo** (the existing S-corp) stock to NewCo in exchange for 100% of NewCo stock.
3. **File Form 8869 (QSub Election):** NewCo immediately files **IRS Form 8869** electing to treat OldCo as a **Qualified Subchapter S Subsidiary (QSub)** under **IRC § 1361(b)(3)**, effective on the exact date of Step 2. *(Result: Tax-free F-reorg! NewCo automatically inherits OldCo's S-corp status — no new Form 2553 needed, though confirm with tax counsel — and OldCo becomes a disregarded entity for federal tax).*
4. **Optional Conversion of OldCo to SMLLC:** At least 1 day later, convert OldCo from a corporation to a single-member LLC (still 100% owned by NewCo, still disregarded).

### Why This Move Is Pure Gold (and the EIN Trap!)
- **Clean M&A Rollover & Basis Step-Up:** Buyer buys 80–100% of OldCo LLC's membership interests from NewCo. For federal tax, it is treated as an **asset purchase** (full basis step-up under § 1060, seller keeps S-corp status in NewCo for rollover equity without blowing S-corp eligibility!), while legally OldCo LLC keeps its **contracts, permits, and licenses intact**.
- **CRITICAL EIN RULE (Rev. Rul. 2008-18):** **NewCo** must obtain a **new EIN**; **OldCo** keeps its **original EIN** (for employment taxes, banks, and contracts)! Getting the EINs backwards creates an IRS payroll-tax nightmare.
- **No S-Election Validity Risk for Buyer:** Even if OldCo had a hidden historical S-election defect, buying OldCo LLC's membership interests after the F-reorg insulates the buyer from inheriting OldCo's corporate-level tax history (unlike a § 338(h)(10) election, which **fails** if the target's S-election was invalid!).

---

## 4. M&A Structure Basics: Asset Sale vs. Stock Sale

| Dimension | Asset Sale | Stock / Equity Sale | § 338(h)(10) / § 336(e) Election |
|---|---|---|---|
| **Buyer Tax** | **Wins:** Stepped-up FMV basis in acquired assets (amortizes goodwill over 15 yrs under IRC § 197). | **Loses:** Carryover basis in target's assets (no step-up). | **Wins:** Legal stock sale **taxed as an asset sale** (full step-up!). |
| **Seller Tax** | Pass-through: single-layer (capital gain on goodwill, ordinary income on depreciation recapture/inventory). **C-Corp: brutal double tax!** | **Wins:** Single-layer capital gain (and **0% if QSBS § 1202** qualifies!). | Single-layer for S-corp or consolidated sub (requires joint election on Form 8023 for § 338(h)(10)). |
| **Liability Shield** | Buyer picks exact assets & assumed liabilities; leaves unknown liabilities with Seller (watch successor-liability exceptions!). | Buyer inherits **all** historical & unknown liabilities inside the target entity (mitigated via reps, indemnities, escrow, R&W insurance). | Legal stock sale — buyer still inherits entity liabilities! |
| **Third-Party Consents** | **Heavy:** Must assign every customer contract, lease, license, and domain individually. | **Light:** Target entity stays intact (only check "change of control" clauses). | Light (legal stock sale). |

### Non-Negotiable M&A Traps (Adapted from OpenAgreements Practice Guides)
- **Purchase Price Allocation (IRC § 1060 / Form 8594):** Both buyer and seller MUST agree in the APA on how price is allocated across Asset Classes I–VII (ordinary-income hot assets vs. Class VII capital-gain goodwill) and file matching **Form 8594**s.
- **Successor Liability & State Bulk-Sales / Tax Clearance:** Even in an asset sale, buyer can inherit seller's unpaid sales/payroll taxes unless statutory **tax clearance / bulk-sale notices** are filed before closing (critical in **CA, NY, TX, NJ, PA, IL** — verify state timelines live `(RV)`; NY requires 10-day advance Form AU-196.10 notice; TX requires Comptroller certificate or withholding!). Also watch the four common-law exceptions (express assumption, de facto merger, mere continuation, fraudulent transfer).
- **IP & Code Chain of Title:** Verify every founder and contractor signed a present-tense IP assignment before closing; audit open-source licenses and customer data privacy consents.

*Full asset-purchase closing & transfer checklist in `references/asset-vs-stock-and-dissolution-checklist.md`.*

---

## 5. Clean Wind-Down & Dissolution (Zero Zombie Entities)

Abandoning an entity without formally dissolving it lets franchise taxes, penalties, and personal director/manager liability compound indefinitely.

### Exact Wind-Down Sequence (Solvent Entity)
*(If insolvent — liabilities > assets — STOP and engage insolvency counsel for an Assignment for the Benefit of Creditors (ABC) or bankruptcy; director duties shift and preferring insiders creates personal liability!)*

1. **Pre-Approval Audit:** Review charter liquidation waterfall, SAFEs/notes, leases, employee final pay / **WARN Act** (60-day notice if >=100 FTEs; check state mini-WARN like Cal-WARN `(RV)`), and solvency.
2. **Formal Approvals:**
   - *DE Corp (DGCL § 275):* Board Resolution approving dissolution + Plan of Distribution, followed by **Stockholder Approval** (majority of outstanding voting stock, or unanimous written consent under § 275(c); send § 228(e) notice if non-unanimous).
   - *LLC:* Member/Manager Written Consent per Operating Agreement.
3. **IRS Form 966 (CORPORATIONS ONLY — HARD 30-DAY DEADLINE):** File **Form 966** within **30 calendar days** after adopting the resolution/plan to dissolve (IRC § 6043(a)).
4. **Pay Final Franchise Taxes & File Dissolution:**
   - *Delaware Corp:* Pay final DE annual report & franchise tax through the month of dissolution (DGCL § 277) BEFORE filing the Certificate of Dissolution (long form $224 / short form $50 `(RV — verify live)`). **2026 DGCL Update (§ 275(h)–(i)):** Registered agent authority ends upon dissolution; DE Secretary of State becomes agent for service of process, and the Certificate must include a **forwarding address** monitored for at least 3 years!
   - *Wyoming LLC:* File Articles of Dissolution with WY Secretary of State (verify current fee `(RV)`).
5. **Creditor Notice & 3-Year Wind-Up (DGCL §§ 278, 280–282):** Corporations continue for 3 years for winding up. Either follow the formal § 280 notice-to-claimants safe harbor or adopt a § 281(b) Plan of Distribution reserving for known/contingent claims before distributing leftover cash to stockholders (distributing prematurely creates personal director/stockholder clawback liability!).
6. **Final Returns, Foreign Withdrawals & Account Closures:**
   - File **final** federal and state income tax returns (check the **"Final Return"** box!), final payroll returns (941/940/W-2/1099-NEC — $2,000 threshold for 2026 payments; $2,100 for 2027 payments), and **Form 1099-DIV** for corporate liquidating distributions.
   - Obtain **state tax clearance certificates** where required, file **Certificate of Withdrawal** in every foreign-qualified state, and close state sales/payroll tax accounts.
7. **Cancel Registered Agent LAST:** Cancel registered agent **ONLY after** every formation and foreign state's official portal shows status = **Dissolved / Withdrawn**. Keep run-off D&O insurance and corporate records for at least 3–7 years.

---

## 6. What to Bring to M&A / Tax Counsel
1. Current cap table, formation documents, and all prior tax elections (Form 2553, Form 8832, Form 8869).
2. Most recent Balance Sheet (both book and **tax basis** — essential for § 357(c) and § 1202 checks) and FMV estimate.
3. Complete list of states where the entity is formed, foreign-qualified, or has employees/nexus.
4. Summary of material contracts (check anti-assignment & change-of-control clauses), IP chain of title, and any liens/UCC-1s.

## Reference Files
- `references/conversion-and-f-reorg-mechanics.md` — Step-by-step LLC-to-DE-Corp conversion timeline, § 357(c) basis worksheet, and S-Corp F-Reorg / QSub (Rev. Rul. 2008-18) execution blueprint.
- `references/asset-vs-stock-and-dissolution-checklist.md` — OpenAgreements-informed APA closing/successor-liability checklist and StartupAssist 15-step dissolution wind-down checklist.
- `references/LICENSE-startupassist-cc0.txt`, `references/LICENSE-openagreements-cc-by-4.0.txt`.
