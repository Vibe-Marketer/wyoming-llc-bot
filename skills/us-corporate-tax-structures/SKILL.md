---
name: "us-corporate-tax-structures"
description: "Use for corporate and multi-entity federal tax architecture: C-corp vs pass-through two-layer modeling, consolidated returns (§1504), Dividends-Received Deduction (§243), Personal Holding Company (§541) & Accumulated Earnings (§531) penalty taxes, controlled groups (§1563/§414/CAMT), S-corp eligibility/one-class/BIG (§1374)/passive (§1375) traps, QSBS (§1202 pre- and post-July 4, 2025 regimes), §199A QBI, §482 transfer pricing, §7872 AFR loans, and multi-state owner residency."
---
# US Corporate & Holding-Company Tax Structures

Senior tax-architect playbook for multi-entity founders, holding companies, C-corporations, S-corporations, and pass-through stacks. **Settle status before modeling savings:** the structures that look best on a spreadsheet routinely blow up on an S-election violation, a missed QSBS asset test, a Personal Holding Company penalty, or a controlled-group aggregation trap.

**Attribution & Sources.** Adapted from:
- **CaseMark / skills — `analyzing-corporate-tax-structures`** (https://github.com/CaseMark/skills/tree/main/skills/finance/analyzing-corporate-tax-structures), **Apache License 2.0** (federal rates and Pub. L. 119-21 rules checked Oct 30, 2026).
- Reconciled with the verified **Wyoming LLC library** (Nov 15, 2026) and primary Internal Revenue Code / Treasury Regulations.

## Non-Negotiable Safety Rules
1. **No unauthorized execution:** Never file a tax return, Form 2553, Form 8832, Form 1122, PTE election, or IRS correspondence, pay a tax, or send an external message without explicit owner approval in chat.
2. **No sensitive PII:** Never ask for, type, or store SSNs, ITINs, or full bank/card numbers. Use `[TIN]` placeholders.
3. **Not tax or legal advice:** Every tax model or structural memo is an analytical brief for a licensed **CPA or tax attorney** to review and sign off on before execution.
4. **Date every rate & verify live:** Re-check IRS Rev. Procs. and state revenue portals for any figure marked `(RV)` (including 2027+ inflation-adjusted brackets, post-2026 QSBS indexing, and current AFR tables).
5. **Precedence:** Where any rule conflicts with the verified Wyoming LLC library (Nov 15, 2026 — e.g., FinCEN BOI domestic exemption effective Aug 14, 2026; 1099-NEC threshold of $2,000 for 2026 payments and $2,100 for 2027 payments; TX franchise tax $2.65M threshold for 2026–27 with PIR/OIR required below threshold), the Wyoming library controls.

---

## 1. Two-Layer Entity Tax Modeling (Never Compare 21% vs. 37% Alone)

Comparing the 21% corporate rate (IRC § 11(b)) directly against the 37% top individual rate (IRC § 1(j)(2), permanent under Pub. L. 119-21) is an amateur mistake. Always compute **both layers** and state the **distribution policy** and **exit path**:

### Break-Even Payout Formula
Let `t_c = 0.21` (federal C-corp rate), `t_d = 0.238` (top 20% qualified dividend + 3.8% NIIT under IRC § 1411), and `t_p` = effective pass-through federal rate (e.g., `37% * 0.80 = 29.6%` with full § 199A QBI deduction, or `37%` without § 199A; add 3.8% NIIT if passive under § 1411(c)(2)).
- Effective combined C-corp rate at payout ratio `p` (fraction of after-tax earnings distributed):
  `t_combined = t_c + p * (1 - t_c) * t_d = 0.21 + 0.18802 * p`
  - At **0% payout** (100% retained for bona fide reinvestment): **21.0%** federal (watch AET/PHC below!).
  - At **100% payout**: **39.8%** federal (double taxation).
  - **Break-even payout `p`** against 29.6% pass-through (with 199A): `p = (0.296 - 0.21) / 0.18802 = 45.7%`. Against 37% (no 199A): `p = 85.1%`.
- **Exit layer:** A C-corp **stock sale** with **QSBS (§ 1202)** can reduce federal exit tax to **0%**; a C-corp **asset sale** triggers catastrophic double taxation (~39.8%+ federal). Pass-throughs allow single-layer capital gain on an asset sale (which buyers prefer for stepped-up basis).

### 2026 Federal Baseline Figures (Checked Oct 30, 2026)
- **C-Corp rate:** 21% flat (IRC § 11(b)).
- **Top individual ordinary rate (2026):** 37% above $768,700 MFJ / $640,600 Single (Rev. Proc. 2025-32).
- **Top LTCG / Qualified Dividend rate (2026):** 20% above $613,700 MFJ / $545,500 Single (+ 3.8% NIIT above $250k MFJ / $200k Single, unindexed).
- **§ 199A QBI Deduction (permanent under Pub. L. 119-21, sec. 70105):** 20% of QBI; 2026 thresholds **$403,500–$553,500 MFJ** / **$201,750–$276,750 Single** (widened $150k/$75k phase-in starting 2026); SSTB fields (consulting, law, health, accounting, financial services, brokerage, reputation/skill) phased out above top of range; W-2/UBIA limit (greater of 50% W-2 or 25% W-2 + 2.5% UBIA) applies above threshold; new $400 minimum deduction on >=$1,000 active QBI starting 2026.

### 2027 Federal Baseline Figures (Checked Jan 2, 2027)
Source: Rev. Proc. 2026-35, Internal Revenue Bulletin 2026-48 (https://www.irs.gov/irb/2026-48_irb; PDF https://www.irs.gov/pub/irs-irbs/irb26-48.pdf), and IRS news release IR-2026-133 (Nov. 5, 2026).
- **C-Corp rate:** still 21% flat (IRC § 11(b)).
- **Top individual ordinary rate (2027):** 37% above **$793,650** MFJ / **$661,375** Single / **$661,350** head of household / **$396,825** married filing separately.
- **Top LTCG / Qualified Dividend rate (2027):** 20% above the maximum 15% rate amount: **$633,600** MFJ / **$563,200** all other individuals / **$598,400** head of household / **$316,800** married filing separately. NIIT thresholds remain unindexed.
- **§ 199A (2027):** threshold **$416,600** and phase-in range top **$566,600** for joint returns; **$208,300** and **$283,300** for all other returns; **$208,325** and **$283,325** for married filing separately. Minimum deduction **$415** where aggregate active QBI is at least **$1,030**.

---

## 2. C-Corp Holding Companies, Affiliated Groups & Intercompany Dividends

### Consolidated Returns (IRC §§ 1501–1504; Treas. Reg. § 1.1502)
- **Affiliated Group Test (§ 1504(a)):** Chain of includible domestic C-corps with a common parent owning **>= 80% of total voting power AND >= 80% of total value** of at least one member directly, and members owning >= 80% vote/value of every other member **every day**.
  - *Trap:* Convertible or participating preferred stock counts in the **value** test! Only "plain vanilla" nonvoting, non-participating, non-convertible preferred (§ 1504(a)(4)) is excluded. Issuing 21% of a subsidiary's value to an investor or management breaks consolidation immediately.
  - *Not includible (§ 1504(b)):* S-corps, foreign corps, tax-exempts, REITs, RICs.
- **Election & Lock-In:** All members consent via **Form 1122** (first consolidated year). Once elected, the group **must keep filing consolidated** unless IRS grants permission to discontinue. A member that leaves cannot rejoin for **60 months** (§ 1504(a)(3)).
- **Key Benefits & Mechanics:**
  - Operating losses of OpCo A offset taxable income of OpCo B in the same year.
  - Intercompany dividends are **100% eliminated** (Treas. Reg. § 1.1502-13(f)).
  - Intercompany asset/IP sales defer gain/loss under the matching rule (**Treas. Reg. § 1.1502-13**) until the asset leaves the group.
  - **Tax-Sharing Agreement:** Mandatory whenever a subsidiary has minority shareholders or lenders — governs how parent reimburses subs for absorbed NOLs and allocates joint & several liability (Treas. Reg. § 1.1502-6 makes **every** member jointly and severally liable for the entire group's federal tax!).

### Dividends-Received Deduction (DRD — IRC § 243) (Non-Consolidated C-Corp Parents)
When a C-corp HoldCo owns stock in a C-corp OpCo and does **not** file a consolidated return:
| Ownership % (Vote & Value) | DRD % | Effective Federal Tax on Dividend (at 21%) |
|---|---|---|
| < 20% | **50%** | 10.50% |
| >= 20% and < 80% | **65%** | 7.35% |
| >= 80% (Affiliated, separate return election § 243(b)) | **100%** | 0.00% |

*Watch:* 45-day holding-period rule (§ 246(c)), debt-financed portfolio stock haircut (§ 246A), and taxable income limitation (§ 246(b)).

---

## 3. Anti-Deferral & Penalty Taxes on Closely Held C-Corps (The HoldCo Traps)

Using a C-corp as a "personal tax shelter" at 21% without active business deployment triggers two brutal **20% penalty taxes** on top of the 21% corporate tax:

### Personal Holding Company (PHC) Tax (IRC §§ 541–547)
- **Penalty:** **20%** on undistributed PHC income (effective combined corporate tax ~36.8% before you even distribute!).
- **Two-Prong Trigger (BOTH must be met):**
  1. **5/50 Ownership Test (§ 542(a)(2)):** At any time during the last half of the tax year, **> 50% in value** of stock is owned (directly or via broad § 544 attribution rules) by **5 or fewer individuals**. (Almost every founder-owned C-corp fails this automatically.)
  2. **60% Income Test (§ 542(a)(1)):** **>= 60%** of Adjusted Ordinary Gross Income is **PHC income**: dividends, interest, annuities, royalties (Watch IP HoldCos! Active computer software royalties have a narrow § 543(d) exception if strict tests are met), rents (unless >= 50% of AOGI and other PHC income <= 10%), and certain personal service contracts naming a >= 25% shareholder.
- **Cure / Defense:** Pay actual dividends (or consent dividends under § 565, or deficiency dividends under § 547 after audit), file a **consolidated return** with an active OpCo so gross income is tested on a consolidated basis (§ 542(b)), or hold passive/IP assets inside a **disregarded LLC / partnership** instead of a standalone C-corp.

### Accumulated Earnings Tax (AET — IRC §§ 531–537)
- **Penalty:** **20%** on accumulated taxable income retained beyond "reasonable needs of the business" with a tax-avoidance purpose.
- **Safe-Harbor Credits (§ 535(c)):**
  - **$250,000** cumulative E&P credit for general businesses (and mere holding/investment companies — flat $250k cap, no reasonable-needs expansion!).
  - **$150,000** cumulative E&P credit for principal service corps (health, law, engineering, architecture, accounting, actuarial science, performing arts, consulting).
- **Defense:** Adopt annual **Board Resolutions documenting specific, concrete, feasible business needs** for retained cash (planned acquisitions, R&D roadmap, working-capital Bardahl formula, equipment/expansion reserves, litigation/self-insurance reserves). Vague "rainy day" excuses fail on audit.

---

## 4. Controlled Groups & Aggregation Rules

Splitting one business into five C-corps or LLCs does **not** multiply single-entity thresholds or shield benefits:
- **IRC § 1563 Controlled Groups:**
  - *Parent-Subsidiary:* Common parent owns >= 80% vote or value.
  - *Brother-Sister:* 5 or fewer individuals/estates/trusts own >= 80% of each corp AND > 50% identical ownership across them.
  - *Effect (§ 1561):* Group shares **one** $250k/$150k AET credit (cannot stack $250k per subsidiary!).
- **Employee Benefits Aggregation (IRC § 414(b), (c), (m)):** All corporations, LLCs, and partnerships under common control (>= 80% parent-sub or brother-sister) — plus **Affiliated Service Groups (§ 414(m))** — are treated as **one employer** for 401(k) nondiscrimination testing, solo 401(k) eligibility, and ACA 50-FTE employer mandate! (You cannot give the founder a rich 401(k) in a HoldCo/MgmtCo while excluding OpCo staff.)
- **Corporate AMT (CAMT — IRC § 55 / § 59(k)):** 15% minimum tax on Adjusted Financial Statement Income for corporations averaging > $1B AFSI over 3 years, aggregated across **all IRC § 52(a)/(b) group members** (not just consolidated return members — includes partnerships/LLCs under common control).

---

## 5. S-Corporation Structural Rules & Fatal Traps

An S-corp is a **fragile federal tax election** (Form 2553), not an entity type. One careless transfer or side letter terminates it retroactively on the day of the violation, triggering C-corp double taxation and a **5-year re-election bar (§ 1362(g))**:

| Trap | Statutory Rule | How Founders Accidentally Blow It |
|---|---|---|
| **Ineligible Shareholder** | IRC § 1361(b)(1): Only US individuals, estates, certain trusts (grantor, QSST, ESBT — strict 2-mo-15-day election window!), or 100%-owned QSub parent. Max 100 shareholders (families = 1). | Issuing 1 share to a **C-corp**, **multi-member LLC / partnership**, **foreign/nonresident alien**, or an IRA/401(k). *Note:* A **100%-owned disregarded SMLLC** owned by a US individual is permitted because it is ignored for federal tax. |
| **Second Class of Stock** | IRC § 1361(c)(4); Treas. Reg. § 1.1361-1(l): All shares must have **identical distribution and liquidation rights** in governing provisions (voting vs. non-voting shares ARE allowed). | Using a standard **partnership-style LLC Operating Agreement** (with § 704(b) capital account / waterfall / preferred return language!) on an LLC that elects S-corp status. **Instant invalid election!** Always strip partnership tax boilerplate and mandate pro-rata distributions. |
| **Disproportionate Distributions** | Treas. Reg. § 1.1361-1(l)(2)(i); Rev. Proc. 2022-19 | Paying unequal distributions or paying state PTE tax for some shareholders without equalizing distributions. Cure promptly with catch-up distributions and document no binding agreement. |
| **Built-In Gains (BIG) Tax** | IRC § 1374 | Converting a C-corp to an S-corp triggers a **21% corporate-level tax** on pre-conversion unrealized gain recognized within **5 years** of the first S-corp tax year. Get a conversion-date appraisal! |
| **Excess Passive Income** | IRC § 1375; § 1362(d)(3) | If an S-corp has **accumulated C-corp E&P** AND passive investment income > 25% of gross receipts: 21% entity tax each year, and **automatic termination after 3 consecutive years**. |

*Relief:* Inadvertent termination relief requires an IRS PLR (§ 1362(f)) or narrow self-correction under **Rev. Proc. 2022-19** (only if no disproportionate distributions occurred and discovered before IRS audit).

---

## 6. QSBS (IRC § 1202) — The Founder Crown Jewel (Pre- vs. Post-July 4, 2025)

**Pub. L. 119-21, sec. 70431 (enacted July 4, 2025)** created a **two-regime** QSBS landscape based on acquisition/issue date. For taxable years beginning in 2027, Rev. Proc. 2026-35 sec. 3.42 adjusts the post-July 4, 2025 amounts (checked Jan 2, 2027):

| Feature | Stock Acquired/Issued <= July 4, 2025 | Stock Acquired/Issued > July 4, 2025 |
|---|---|---|
| **Holding Period & Exclusion** | > 5 years = **100%** exclusion (post-Sept 27, 2010 stock) | Tiered: **3 yrs = 50%**, **4 yrs = 75%**, **5+ yrs = 100%** (§ 1202(a)(5)) |
| **Per-Issuer Exclusion Cap** | Greater of **$10M** or **10x adjusted basis** | Greater of **$15M** ($15,480,000 for taxable years beginning in 2027) or **10x adjusted basis** (§ 1202(b)(4)(B)) |
| **Aggregate Gross Assets Test** | **<= $50M** at all times before & immediately after issuance | **<= $75M** ($77,390,000 for taxable years beginning in 2027) at all times before & immediately after issuance (§ 1202(d)(1)) |

### Mandatory Qualification Tests & Killers
1. **Domestic C-Corp at Original Issuance:** Stock issued while an S-election is active **never** becomes QSBS (even if you revoke S status later).
2. **80% Active Business Test (§ 1202(e)(1)):** >= 80% of assets by value used in a **qualified trade or business** during substantially all of the holding period.
   - **Disqualified Businesses (§ 1202(e)(3)) — CRITICAL FOR FOUNDERS:** Health, law, engineering, architecture, accounting, actuarial science, performing arts, **consulting**, athletics, **financial services**, brokerage, banking, insurance, leasing, investing, farming, mining/oil, hotels/restaurants, or **any business whose principal asset is the reputation or skill of 1+ employees**.
   - *SaaS / Software vs. Consulting:* Pure product/SaaS/software companies generally qualify; pure agencies/consulting firms do **not**. Watch mixed revenue (consulting + SaaS) closely!
3. **Working Capital & Real Estate Caps:** After 2 years of corporate existence, no more than **50%** of assets may count as active working capital (§ 1202(e)(6)). Holding non-business real estate > **10%** of total asset value fails the test (§ 1202(e)(7)).
4. **Redemption Traps (§ 1202(c)(3)):** Significant redemptions of stock from the taxpayer/related persons within **±2 years** of issuance (or > 5% of aggregate company stock from *anyone* within **±1 year**) can **disqualify** the entire QSBS issuance!
5. **LLC-to-C-Corp Conversion Basis & Clock (§ 1202(i)):** Holding period starts **on conversion date**; basis for the 10x cap is FMV at conversion (pre-conversion gain is NOT QSBS-excluded); and the $50M/$75M gross-assets test measures contributed property at **FMV** at conversion!
6. **§ 1045 Rollover & Stacking:** Roll over QSBS held > 6 months into new QSBS within **60 days** (§ 1045). Gifting QSBS to non-grantor trusts or family members before a binding exit ("QSBS stacking") can multiply the $10M/$15M cap per taxpayer — requires specialized estate/tax counsel well before an LOI.
7. **QSBS Substantiation File:** Keep dated balance sheets at issuance, stock ledger, capitalization records, active-business descriptions, and redemption logs from Day 1.

---

## 7. Intercompany Pricing, Loans & Multi-State Owner Residency

- **IRC § 482 Arm's-Length Standard:** Every intercompany fee between a HoldCo and OpCo (management fees, IP royalties, cost-sharing, subleases) must reflect what unrelated third parties would pay. Document comparability/benchmarking and **actually move cash** per the invoice schedule. Arbitrary "profit-stripping" fees to a zero-tax state HoldCo get disallowed and recharacterized as disguised dividends!
- **IRC § 7872 Intercompany Loans:** Loans > $10,000 between related entities or between founder and entity must be in writing with a fixed maturity date, actual repayment schedule, and interest **>= the IRS Applicable Federal Rate (AFR)** for that month/term (short <= 3 yrs, mid 3–9 yrs, long > 9 yrs — verify live at irs.gov/applicable-federal-rates `(RV)`). Otherwise IRS imputes phantom interest or recharacterizes the loan as equity/dividend.
- **Multi-State Owner Residency Reality Check (e.g., GA/NY Resident Owning a WY HoldCo):**
  - Forming a WY LLC or WY HoldCo does **NOT** eliminate personal state income tax in your state of domicile (e.g., Georgia or New York taxes 100% of a resident's worldwide pass-through income).
  - Operating an LLC from GA/NY generally creates **nexus** and "doing business" obligations in GA/NY regardless of WY formation (see `wyoming-llc-foreign-qualification`).
  - **State PTE (Pass-Through Entity) Elections:** Allow partnerships and S-corps to pay state income tax at the entity level to bypass the federal SALT cap (raised through 2029 by Pub. L. 119-21 — verify current state PTE rules and resident credit reciprocity before electing!). Never make a non-pro-rata PTE payment in an S-corp without equalizing distributions.

---

## 8. What to Bring to Your CPA / Tax Attorney
1. Complete entity org chart with ownership percentages, entity types, tax classifications (8832/2553 dates), and formation + operating states.
2. Prior 2 years of federal/state returns (1120, 1120-S, 1065, K-1s) and current-year P&L + Balance Sheet.
3. Stock ledger / cap table with exact issue dates, consideration, redemptions, and 409A/FMV appraisals.
4. Owner residence states, marginal brackets, and target distribution vs. reinvestment policy.
5. All intercompany agreements (IP license, management fee, loans) and 3–5 year exit horizon.

## Reference Files
- `references/entity-choice-and-group-rules.md` — CaseMark federal rates, two-layer comparison, § 199A, AET/PHC, consolidated returns, CAMT, and PTE election rules (Apache-2.0).
- `references/s-corp-qsbs-conversion-rules.md` — CaseMark S-corp eligibility, one-class, BIG/passive tax, pre-/post-July 4, 2025 QSBS regimes, and conversion status checklist (Apache-2.0).
- `references/primary-sources.md` — CaseMark primary statutory/IRS URL verification log (checked Oct 30, 2026).
- `references/LICENSE-casemark-apache-2.0.txt` — Apache License 2.0.
