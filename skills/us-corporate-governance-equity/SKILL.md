---
name: "us-corporate-governance-equity"
description: "Use for Delaware and US corporate governance, post-incorporation formalities, board/stockholder consents, DGCL §204 ratification, founder and employee equity (FSPA, EIP, ISOs/NSOs/RSUs/profits interests, 409A, IP assignment), fundraising instruments (YC post-money SAFEs, convertible notes, Series Seed/NVCA priced rounds, Reg D / Form D), and cap table / OCF hygiene."
---
# US Corporate Governance & Equity

Attorney-grade operational playbook for Delaware C-corporations (and general US corporate governance): post-incorporation hygiene, board and stockholder formalities, curing defective acts under DGCL § 204, founder and employee equity architecture, fundraising instruments, securities compliance, and cap-table discipline.

**Attribution & Sources.** Adapted from:
- **StartupAssist** (https://github.com/kvngnsn/startupassist), CC0 1.0 Public Domain (templates/references verified Nov 2, 2026) / MIT (scripts).
- **OpenAgreements** (https://github.com/open-agreements/open-agreements), CC BY 4.0 (DGCL § 204 ratification checklists).
- **General-Legal / agent-operated-company** (https://github.com/General-Legal/agent-operated-company), MIT License (C-corp organizational structure references).
- External open standards linked (not copied): **Series Seed** (CC0, https://github.com/seriesseed/equity), **Open Cap Table Format (OCF)** (https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF), **Y Combinator Post-Money SAFE** (CC BY-ND — link only: https://www.ycombinator.com/documents), **NVCA Model Legal Documents** (non-redistributable — link only: https://nvca.org/model-legal-documents/).

## Non-Negotiable Safety Rules
1. **No unauthorized execution:** Never file a charter, amendment, Form D, or blue-sky notice, pay a fee, issue stock/options, sign a consent, or send an external message without explicit owner approval in chat.
2. **No sensitive PII:** Never ask for, type, or store SSNs, ITINs, or full bank/card numbers. Use `[TIN]` placeholders.
3. **Not legal or tax advice:** Label every draft **"Template only — not legal advice; have a licensed attorney review."** Escalate multi-founder disputes, § 409A failures, securities violations, and § 204 ratifications to corporate counsel.
4. **Live verification:** Re-check official state fee schedules (e.g., Delaware Division of Corporations, SEC EDGAR, state blue-sky fees) for any figure marked `(RV)` before quoting or paying.
5. **Precedence:** Where any figure conflicts with the verified Wyoming LLC library (Nov 15, 2026 — e.g., FinCEN BOI domestic exemption effective Aug 14, 2026; 1099-NEC threshold of $2,000 for 2026 payments and $2,100 for 2027 payments), the Wyoming library controls.

---

## 1. Post-Incorporation Hygiene (Day-0 to Day-30 Sequence)

Filing the Certificate of Incorporation creates the legal shell, **not** an operational corporation. Until the sequence below is signed in exact order, no shares exist, no officers have authority, and founder IP is still personally owned.

| Order | Document / Action | Statutory Anchor | Why Skipping Breaks Diligence |
|---|---|---|---|
| 1 | **Certificate of Incorporation** filed with DE Secretary of State | DGCL §§ 101–103 | Authorizes share count (typical: 10,000,000 common, $0.00001 par value; keeps DE Assumed Par Value franchise tax low) and exculpates directors/officers (§ 102(b)(7)). |
| 2 | **Action of Sole Incorporator** | DGCL § 108 | Adopts Bylaws, elects initial Board of Directors, and resigns as incorporator. Without this, the Board has no authority. |
| 3 | **Bylaws** | DGCL § 109 | Sets officer roles, board/stockholder voting, notice periods, **transfer restrictions / ROFR** on common stock, and indemnification mechanics. |
| 4 | **Initial Board Consent** (Unanimous Written Consent) | DGCL § 141(f) | Ratifies charter/bylaws, appoints officers (President/CEO, Treasurer/CFO, Secretary), approves banking resolution, fiscal year, **founder stock issuances** at FMV (par value before value creation), **uncertificated shares** (§ 158), Technology Assignment, and Indemnification Agreements. |
| 5 | **Founder Stock Purchase Agreements (FSPA)** + **Technology/IP Assignment** + **CIIAA/PIIA** | DGCL §§ 152, 153; IRC § 83 | Transfers founder IP in exchange for stock or cash + assignment; sets vesting (standard: 4-yr, 1-yr cliff, monthly thereafter; double-trigger acceleration). |
| 6 | **IRC § 83(b) Election** (if stock is subject to vesting) | IRC § 83(b); Treas. Reg. § 1.83-2 | **Hard 30-calendar-day deadline** from grant/purchase date. Zero IRS extensions. Mail certified return-receipt (or file electronically if IRS Form 15620 portal is active — verify live `(RV)`). See `us-entity-formation-playbooks`. |
| 7 | **Stock Ledger & § 151(f) Notices** | DGCL §§ 151(f), 158, 219 | Record every issuance, date, consideration, and certificate/book-entry status. For uncertificated shares, send statutory § 151(f) notice of restrictions/legends within a reasonable time. |
| 8 | **Indemnification Agreements** (Directors & Officers) | DGCL § 145 | Contractual right to advancement of legal fees that survives board/control changes (stronger than bylaw indemnification alone). |

**Critical Trap — Backdating:** Never backdate a board consent, stock issuance, or 83(b) election. Backdating stock grants or option strike prices creates IRC § 409A penalties (immediate income + 20% federal penalty + interest + state penalties) and securities fraud exposure. Use DGCL § 204 ratification to cure genuine historical defects instead.

---

## 2. Ongoing Corporate Formalities & Consents

Courts and acquirers test whether the corporation actually operated as a corporation. Missing board approvals are the #1 cause of delayed financings and *KT4 Partners v. Palantir*-style books-and-records intrusions into founder emails.

### Board Actions (DGCL § 141)
- **Unanimous Written Consent (DGCL § 141(f)):** Valid **only** if *every* sitting director signs (electronic signatures/PDFs permitted unless charter/bylaws forbid). Effective when the last director signs (or stated future date). If even one director refuses or is unreachable, you **must** hold a noticed board meeting (§ 141(b) quorum + majority of directors present).
- **Actions that ALWAYS require Board approval:**
  1. Issuing any stock, SAFE, convertible note, warrant, or option (DGCL §§ 152, 157 — officers cannot unilaterally issue equity unless explicitly delegated within strict § 157(c) limits).
  2. Adopting or amending an Equity Incentive Plan or increasing the option pool.
  3. Approving 409A fair market value determinations before option grants.
  4. Amending the Charter (requires Board **and** Stockholder approval under § 242).
  5. Approving officer compensation, executive employment agreements, related-party transactions (§ 144), credit facilities, M&A/asset sales (§ 271), or dissolution (§ 275).
  6. Appointing/removing officers or filling board vacancies.

### Stockholder Actions (DGCL §§ 211, 228)
- **Annual Meeting / Election of Directors (§ 211):** Hold annually or act by unanimous written consent in lieu of annual meeting (§ 211(b) — if non-unanimous consent is used to elect directors, all seats must be vacant or removed first).
- **Written Consent in Lieu of Meeting (§ 228):** Unless prohibited by the Charter, holders of the minimum votes required at a meeting may act by written consent.
  - **Mandatory § 228(e) Prompt Notice:** Whenever a stockholder action is taken by **less than unanimous** written consent, the corporation **must** send prompt written notice to all non-consenting stockholders who would have been entitled to notice of a meeting. Forgetting § 228(e) notice is a classic diligence finding.
- **Actions requiring Stockholder approval:** Charter amendments (§ 242), Equity Incentive Plan adoption/pool increases (required within 12 months for **ISO** qualification under IRC § 422(b)(1)), mergers (§ 251), sale of substantially all assets (§ 271), conversions (§ 266), dissolution (§ 275).

### Curing Defective Corporate Acts — DGCL § 204 & § 205
When diligence uncovers a **defective corporate act** (e.g., shares issued without board approval, option grants exceeding authorized shares, unfiled charter amendment, missing stockholder vote):
1. **Board Ratifying Resolution (§ 204(b)(1)):** Must state all five statutory items: (A) the defective corporate act to be ratified, (B) the date of the defective act, (C) if putative stock is involved, the number and type of putative shares and issue date(s), (D) the **nature of the failure of authorization**, and (E) that the Board approves ratification.
2. **Stockholder Ratification (§ 204(c)–(d)):** Required if a stockholder vote would have been required either at the time of the defective act OR at the time of ratification. **Putative stock is excluded** from the quorum and vote count.
3. **Certificate of Validation (§ 204(e)):** Must be filed with the DE Secretary of State if the defective act would have required a filing under the DGCL (e.g., charter amendment, over-issued shares). Fee `(RV)` — verify DE fee schedule live.
4. **Prompt Notice (§ 204(g)):** Send statutory notice to all valid and putative stockholders (as of both the defective act date and the ratification date) within 60 days, triggering a 120-day challenge window.
5. **DGCL § 205 Fallback:** If the corporation has *no valid directors or valid stock at all* (making a valid § 204 board/stockholder vote impossible), petition the Delaware Court of Chancery under § 205.

*Detailed clause-by-clause checklist in `references/governance-and-consent-checklist.md`.*

---

## 3. Founder & Employee Equity Architecture

### Choosing the Right Equity Instrument
| Instrument | Entity Type | Tax at Grant | Tax at Vest / Exercise | Tax at Sale | Best Use Case |
|---|---|---|---|---|---|
| **Restricted Common Stock (FSPA)** | C-Corp / S-Corp | Ordinary income on (FMV - price) **unless** § 83(b) filed | None if § 83(b) filed; ordinary income on spread at each vest if no § 83(b) | LTCG (if held >1 yr) + potential **QSBS (§ 1202)** if C-corp | **Founders & Day-1 hires** when FMV is near $0.00001/share. |
| **ISOs** (IRC § 422) | Corp (W-2 employees only) | None | No regular tax; **AMT preference** on (FMV - strike) | LTCG if held >2 yrs from grant AND >1 yr from exercise (disqualifying disposition = ordinary income on spread) | Early W-2 employees; $100k/yr exercisability cap (by grant-date FMV); expires 90 days post-termination unless extended (converting to NSO). |
| **NSOs** (IRC § 83) | Corp (employees, advisors, contractors) | None (if strike >= 409A FMV) | **Ordinary income** (+ payroll tax for W-2) on (FMV - strike) at exercise | LTCG on post-exercise gain | Advisors, contractors, directors, or employees above the $100k ISO cap. |
| **RSUs** | Corp | None | **Ordinary income** (+ payroll tax) on full FMV upon vest/settlement (double-trigger: time + liquidity event avoids dry tax) | LTCG on post-settlement gain | Late-stage / high-FMV companies where option strike prices are too high. |
| **Profits Interests** (Rev. Proc. 93-27 / 2001-43) | **LLC / Partnership only** | **$0** (if liquidation value = $0 at grant and hurdle set at current FMV) | None on vesting if Rev. Proc. 2001-43 safe harbor met (protective § 83(b) still recommended) | LTCG (watch IRC § 1061 3-yr rule if investment partnership) | LLC operating companies / HoldCos granting upside equity without tax hit. **Warning:** Holder becomes a partner (K-1, no W-2!). |

### IRC § 409A Valuation Rules (Options & Deferred Comp)
- **Rule:** Every stock option (ISO or NSO) must have an exercise price **>= Fair Market Value** of common stock on the **date of board approval** (not the offer letter date).
- **Safe Harbors (Treas. Reg. § 1.409A-1(b)(5)(iv)(B)):**
  1. **Independent third-party 409A appraisal** (gold standard; shifts burden of proof to IRS).
  2. Valid for up to **12 months**, **UNLESS** a **material event** occurs (e.g., signing a priced-round term sheet, closing a significant SAFE/note that implies a valuation step-up, M&A LOI, major revenue inflection).
- **Penalty for violation:** Immediate ordinary income upon vesting (even if unexercised), **20% federal § 409A penalty tax**, premium interest, plus state penalties (California adds another 20%).
- **Rule of thumb:** Never promise a fixed option strike price in an offer letter. State: *"subject to Board approval, with an exercise price equal to the fair market value on the grant date as determined by the Board."*

### IP & Invention Assignment Hygiene
- **Founders:** Technology Assignment Agreement transferring all pre-incorporation code, domains, trademarks, and inventions *before or concurrent with* FSPA.
- **Employees:** Confidential Information and Invention Assignment Agreement (CIIAA / PIIA) signed on Day 1. Check state statutory carve-outs (e.g., CA Lab. Code § 2870, DE, WA, IL, NY, MN — inventions made entirely on own time without company resources and unrelated to business).
- **Contractors / Agencies:** Written Independent Contractor Agreement with **present assignment** (*"hereby assigns"*, NOT *"agrees to assign"* — *Stanford v. Roche* trap) plus "work made for hire" backup language. Without a signed writing, **the contractor owns the copyright** under 17 U.S.C. § 204(a), even if you paid them!

---

## 4. Fundraising Instruments & Securities Compliance

### Instrument Decision Matrix
| Instrument | Core Mechanics | Key Founder Traps |
|---|---|---|
| **YC Post-Money SAFE** (link: ycombinator.com/documents) | Not debt (no interest, no maturity). Valuation Cap fixes investor's ownership % **post-all-SAFEs, pre-priced-round** (before new Series A money and new option pool expansion). | **Stacking dilution trap:** Every additional post-money SAFE dilutes *founders* (not earlier SAFE holders). Track cumulative % sold (`SAFE $ / Post-Money Cap`). Watch **MFN** clauses and **Pro-Rata Side Letters** (can clutter cap table). |
| **Convertible Note** | Debt instrument: principal, interest (typically 5–8%), maturity date (18–24 mo), valuation cap and/or discount (15–20%), qualified financing threshold. | Maturity default leverage; interest accrues into conversion shares; potential debt-vs-equity / OID tax issues; may trigger state lender licensing if poorly structured. |
| **Priced Round (Series Seed / NVCA)** | Amended & Restated Charter creates Preferred Stock (typically 1x non-participating liquidation preference, broad-based weighted-average anti-dilution, protective provisions, board seat). | **Option pool shuffle:** Investors usually require the post-financing unallocated option pool (10–15%) to be created **pre-money**, diluting founders exclusively. |

*Worked post-money SAFE dilution math and option-pool shuffle examples in `references/equity-and-fundraising-mechanics.md`.*

### Federal & State Securities Law (Non-Negotiable)
Every share, option, SAFE, and convertible note is a **security**. Issuing one without an exemption violates Section 5 of the Securities Act of 1933 (giving investors a rescission right — a free put option to demand their money back + interest).

1. **Reg D Rule 506(b)** (most common for friends/family/angels/VCs):
   - Unlimited raise, unlimited **accredited investors** (verify status via investor questionnaire; $200k/$300k income or $1M net worth ex-primary residence, or Series 7/65/82, or entity >$5M assets).
   - Up to 35 sophisticated non-accredited investors (triggers heavy disclosure requirements — **strongly avoid** non-accredited investors in practice).
   - **Zero general solicitation** (no public tweets, demo-day pitches open to public, or public websites advertising the raise).
   - **Federal preemption** of state merit review, **but** must file **SEC Form D** on EDGAR within **15 calendar days** of first sale + **state Blue Sky notice filings** (and fees `(RV)`) in each investor's state of residence (typically within 15 days; NY requires specific notice rules — verify live).
2. **Reg D Rule 506(c):** General solicitation permitted, **but** 100% of purchasers must be accredited AND issuer must take **reasonable steps to verify** accreditation (CPA/attorney letter, tax returns, brokerage statements).
3. **Rule 701:** Federal exemption for **compensatory equity** (options, RSUs, restricted stock) to employees, directors, and qualifying consultants/advisors under a written Equity Incentive Plan. Watch the 12-month cap (greater of $1M, 15% of total assets, or 15% of outstanding class) and enhanced disclosure above $10M. Check state blue-sky counterparts (e.g., CA Corp. Code § 25102(o) notice filing!).
4. **Section 4(a)(2):** Private offering statutory fallback (founders, small number of sophisticated insiders).

---

## 5. Cap Table & OCF Hygiene

Maintain the cap table as a **transaction ledger** (never just a flat percentage spreadsheet), aligned with the **Open Cap Table Format (OCF)** schema (stakeholders, stock classes, stock plans, transactions: issuance, transfer, cancellation, vesting, exercise, conversion):
- **Authorized vs. Issued vs. Outstanding vs. Fully Diluted:**
  - *Authorized:* Max shares in Charter.
  - *Issued & Outstanding:* Actual shares held by stockholders (excludes unexercised options and unconverted SAFEs).
  - *Fully Diluted:* Issued & Outstanding + Issued Options + Unallocated Option Pool + Warrants + (modeled) SAFE/Note conversion shares.
- **Golden rule:** Every row on the cap table must trace to (1) a signed Board Consent, (2) a signed Purchase/Grant Agreement, (3) proof of payment/consideration, and (4) an 83(b) receipt (if restricted stock).

---

## 6. Director Fiduciary Duties, Related-Party Cleansing & Exculpation

| Duty / Doctrine | Rule (Delaware Law) | Founder / Board Protection |
|---|---|---|
| **Duty of Care** | Informed decision-making; gross negligence standard. | Read materials in advance, keep minutes showing deliberation, rely on qualified advisors (§ 141(e)). Charter § 102(b)(7) exculpates **directors AND senior officers** (since 2022 DGCL amendment; officers exculpated for direct claims, not derivative claims) from monetary liability for duty-of-care breaches. |
| **Duty of Loyalty** | Put the corporation's interests ahead of personal interests; no undisclosed self-dealing or usurping corporate opportunities. | **Cannot be exculpated** under § 102(b)(7). Disclose conflicts early; recuse interested directors; use **DGCL § 144** cleansing (approval by informed disinterested directors OR informed disinterested stockholders, or prove entire fairness). |
| **Zone of Insolvency** | Directors of an insolvent corporation still owe duties to the corporation as a whole (which creditors may enforce derivatively — *Gheewalla*). | Never prefer insiders or pay distributions when insolvent (DGCL §§ 170, 173, 174 create personal director liability for unlawful dividends). |
| **Books & Records (§ 220)** | Stockholders with a "proper purpose" can inspect books/records. If formal board minutes are missing, Delaware courts compel production of **founder emails and texts** (*KT4 Partners v. Palantir*). | Maintain clean formal minutes and consents for every major action so informal communications stay insulated. |

---

## 7. Founder Vesting, Repurchase, Acceleration & Spousal Consent

- **Standard Vesting:** 48 months total, 12-month cliff (25% vests at month 12), 1/48th monthly thereafter. For **restricted stock**, vesting is legally a **company right to repurchase unvested shares at the original purchase price** upon termination of service.
- **Acceleration Traps:**
  - *Single-trigger* (vests on acquisition alone): Acquirers hate it and often re-vest founders anyway or cut purchase price.
  - *Double-trigger* (acquisition + termination without Cause or resignation for Good Reason within 12 months): Market standard for founders and key executives.
- **Repurchase Execution:** When a founder or early employee departs with unvested restricted stock, the company must **timely exercise** its repurchase right (typically within 90 days of termination under the FSPA) via a formal **Notice of Repurchase** and payment/check, then update the stock ledger. Missing the repurchase window lets the departed founder keep the unvested shares forever.
- **Spousal Consent (Community Property States):** In AZ, CA, ID, LA, NV, NM, TX, WA, and WI, obtain a signed **Spousal Consent** with every FSPA and stock restriction agreement so a divorce cannot transfer voting shares or strip vesting/ROFR restrictions.

---

## 8. Priced-Round (Series Seed / NVCA) Term Sheet Red Flags

When transitioning from SAFEs/notes to a priced equity round, focus founder review on these seven economic and control levers:
1. **Liquidation Preference:** Market standard is **1x non-participating** preferred. Push back hard on *participating* preferred ("double-dip") or >1x multiples.
2. **Anti-Dilution:** Market standard is **broad-based weighted average**. Reject *full-ratchet* anti-dilution (catastrophic in a down round).
3. **Protective Provisions (Veto Rights):** Preferred holders routinely get vetoes over selling the company, issuing senior/pari passu stock, charter amendments, dividends, and debt above a threshold. Watch for vetoes over **day-to-day operational budgets or hiring**.
4. **Board Composition:** Seed stage is typically 2 Founders + 1 Lead Investor (3-person board) or 2 Founders + 1 Investor + 1 Mutual Independent. Never lose board majority at Seed unless unavoidable.
5. **Drag-Along & Voting Agreement:** Ensures minority holders cannot block an acquisition approved by the Board + requisite Common + Preferred thresholds.
6. **ROFR & Co-Sale:** Gives the company (first) and investors (second) a right of first refusal on founder secondary sales, plus investor co-sale rights.
7. **Delaware Franchise Tax Optimization:** Always calculate DE franchise tax under **both** methods before paying on March 1:
   - *Authorized Shares Method:* Punitive for 10,000,000+ authorized shares ($80,000+ bill!).
   - *Assumed Par Value Capital Method:* Based on issued shares and total gross assets (Form 1120 Schedule L). Typically reduces a startup's bill to **$400–$450** `(RV — verify live at corp.delaware.gov)`.

---

## 9. What to Bring to Corporate Counsel
When escalating a governance, equity, or financing move:
1. Current Certificate of Incorporation (with all amendments) and Bylaws.
2. Complete stock ledger / OCF export + all signed SAFEs, notes, warrants, and side letters.
3. All signed board/stockholder consents and most recent 409A valuation report (date + FMV).
4. Complete contributor roster (founders, W-2 employees, 1099 contractors) + status of signed IP/PIIA assignments and spousal consents.
5. States of residence for every investor and equity recipient (for SEC Form D, state Blue Sky, and Rule 701 compliance).

## Reference Files
- `references/governance-and-consent-checklist.md` — Post-incorporation checklist, Board/Stockholder approval matrix, DGCL § 204 ratification clause-by-clause checklist, and annual compliance calendar.
- `references/equity-and-fundraising-mechanics.md` — Worked post-money SAFE dilution math, option pool shuffle formula, securities compliance quick-reference, and OCF ledger structure.
- `references/LICENSE-startupassist-cc0.txt`, `references/LICENSE-openagreements-cc-by-4.0.txt`, `references/LICENSE-general-legal-mit.txt`.
