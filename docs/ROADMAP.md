# Roadmap and coverage audit

_Last reviewed: January 1, 2027. Library version: 1.0.0._

This document compares the 17 skills in this repository with what a best-in-class US business formation and compliance resource should cover. It lists what is already covered, the gaps, and a prioritized top 10 with candidate sources. **No new skills have been added yet.** Every candidate source must have its license checked again before any content is adapted, and only MIT, Apache-2.0, CC0, CC BY 4.0, or US government public-domain material should be included.

## What the library already covers well

- **Wyoming LLCs, end to end:** formation interview, registered agents, annual report and license tax, reinstatement, amendments, dissolution, trade names, templates, and reminder routines.
- **All-state formation basics:** 50-state + DC table of formation offices, fees, annual report pages, registered agent pages, DBA filing locations, and state business licenses (`us-state-formation-reference`).
- **Foreign qualification:** what counts as doing business, with a 15-state table.
- **State gross-receipts and franchise-style taxes** in WA, OH, TX, NV, OR, DE, and TN.
- **Federal tax classification:** default treatment, Form 8832, S corp election and late relief, reasonable salary, foreign-owned single-member LLC Form 5472, 1099 basics.
- **Advanced structuring:** holding companies, corporate and group tax, governance and equity, conversions, F-reorganizations, M&A basics, and dissolution.
- **BOI status** under FinCEN's final rule effective August 14, 2026.
- **Banking basics** for Wyoming LLCs, including the bank's beneficial-ownership check under the CDD rule.

## Partial coverage (present, but thin)

| Topic | Where it appears now | What's missing |
|---|---|---|
| Annual report deadlines | Fees and report pages for all states; due dates only for some states | A consistent due-date and deadline calendar for every state |
| Sales tax nexus | One general line ("$100k or 200 transactions in most states", RV) plus WA/OH/TN nexus for gross-receipts taxes | A 50-state economic nexus threshold table for sales tax, with marketplace rules |
| Payroll | Short notes on withholding, SUI, and workers' comp | Employer registration steps by state, deposit schedules, S corp owner payroll |
| 1099 / W-9 | W-9 collection and the 2026 1099-NEC $2,000 threshold | Full process: which form, deadlines, e-filing, state filing, corrections |
| DBA / business licenses | DBA table and general license notes | Fees, renewal periods, and publication rules by state |
| Foreign owners | Form 5472 + pro forma 1120 and EIN without SSN/ITIN | ITIN applications, treaty and withholding basics, state issues |
| Dissolution | Wyoming and Delaware dissolution steps | Dissolution filings, fees, and tax clearance by state |
| Bookkeeping | One line recommending a tool and monthly reconciliation | Chart of accounts basics, record retention, accountable plans |

## Top 10 gaps, prioritized

Priority weighs how often owners hit the topic, the cost of getting it wrong, and how easily it can be kept current from official or openly licensed sources.

| # | Gap | Why it matters | Recommended sources | License / reuse notes |
|---|---|---|---|---|
| 1 | **50-state annual report and franchise tax deadline calendar** (due dates, frequency, fees, late penalties, for LLCs and corporations) | Missed reports cause late fees, loss of good standing, and administrative dissolution. High search demand for "annual report" questions. | Each Secretary of State or corporations office annual report page (already linked in `us-state-formation-reference`); state statutes | Government works: facts are free to compile; cite each state page and date checked. No openly licensed 50-state dataset was found, so build it from official pages. |
| 2 | **Sales tax nexus and economic nexus thresholds table** (sales and transaction thresholds, measurement period, marketplace facilitator rules, SaaS taxability flags) | Online sellers trigger registration duties state by state; thresholds differ and change. | [TaxLocus open dataset](https://github.com/Ringzero787/taxlocus-data) (`nexus_thresholds`, `marketplace_facilitator_rules`, `state_rates`, `taxability`); [opentaxrate](https://github.com/equated-org/opentaxrate); state revenue department pages | TaxLocus: CC BY 4.0 (attribution required). opentaxrate: MIT. Verify thresholds against state sources. |
| 3 | **Payroll and employer registration by state** (state withholding account, SUI account, new-hire reporting, workers' comp, deposit schedules) | Hiring, or paying an S corp owner a salary, triggers registrations in the state where the employee works. | TaxLocus payroll files (`payroll_federal_rates`, `payroll_state_suta`, `payroll_state_pit`, `payroll_reciprocity`); IRS Publications 15 and 15-A; state workforce and revenue agency employer registration pages | TaxLocus: CC BY 4.0. IRS publications: US government work, public domain. |
| 4 | **S corp payroll and owner compensation** (reasonable salary factors, running payroll, officer health insurance on W-2, distributions vs. wages, retirement plan effects) | The most common S corp compliance failure; IRS scrutiny of low salaries. | IRS S corporation compensation guidance (irs.gov); IRS Publication 15-B; existing `wyoming-llc-tax-guide` reasonable salary section | IRS material: public domain. Extend the existing tax guide rather than duplicating it. |
| 5 | **1099 and W-9 process** (collecting W-9s, 1099-NEC vs. 1099-MISC vs. 1099-K, deadlines, e-filing thresholds, state combined filing, corrections, backup withholding) | Payers face penalties for missed or incorrect information returns; thresholds changed for 2026 payments. | IRS instructions for Forms W-9, 1099-NEC, 1099-MISC, and 1096; IRS IRIS e-filing pages | IRS material: public domain. |
| 6 | **State income tax for pass-throughs and PTET elections** (which states tax pass-through income, elective pass-through entity taxes, election deadlines, owner credits) | PTET elections can change owners' state and federal tax outcomes; rules differ by state and year. | Each state revenue department PTET page and statute; Tax Foundation state tax summaries (as a cross-check only); TaxLocus `payroll_state_pit` for headline rates | State government sources preferred. Tax Foundation material is copyrighted: cite and link, don't copy. No openly licensed PTET dataset was found. |
| 7 | **Foreign owners of US LLCs** (EIN without SSN/ITIN, ITIN applications with Form W-7, Form 5472 and pro forma 1120, withholding on FDAP income and Forms W-8, effectively connected income, state issues) | Non-US owners are a large share of Wyoming LLC formations and face steep penalties for missed Form 5472 filings. | IRS pages for EIN for international applicants, Form W-7, Form 5472 instructions, Publication 515 | IRS material: public domain. Builds on the existing Form 5472 coverage. |
| 8 | **Banking and KYC checklist** (documents banks ask for, beneficial ownership certification under the CDD rule, non-resident account opening, multi-entity account separation, business credit basics) | Account opening stalls without the right documents; commingling weakens liability protection. | FinCEN CDD rule, 31 CFR 1010.230; FinCEN exceptive relief FIN-2026-R001; existing `wyoming-llc-expert` banking section | Government sources: public domain. Generalize the Wyoming section to all states. |
| 9 | **Dissolution and withdrawal by state** (dissolution or cancellation filing name and fee, tax clearance requirements, final returns, foreign registration withdrawal) | Closing badly leaves annual fees, franchise taxes, and penalties accruing. | Each Secretary of State dissolution forms page; state revenue department tax clearance pages; existing Wyoming and Delaware dissolution material | Government sources: public domain facts. Commercial state-by-state guides exist but are copyrighted; use only as pointers. |
| 10 | **Bookkeeping, record retention, and accountable plans** (separate books per entity, retention periods, reimbursing owner expenses tax-free under an accountable plan, sample plan) | Clean books support liability protection, annual report asset figures, and deductions. | 26 CFR 1.62-2 (accountable plan rules); IRS Publication 463; IRS Publication 583 (Starting a Business and Keeping Records) | eCFR and IRS material: public domain. |

## Next tier (after the top 10)

- **Business licenses and DBAs by state:** fees, renewal terms, and publication requirements, extending the existing DBA table.
- **Trademark basics:** clearance search, federal registration steps, and ownership by an IP HoldCo. Source: [USPTO trademark basics](https://www.uspto.gov/trademarks-getting-started/trademark-basics) (public domain).
- **State beneficial ownership laws:** for example, the New York LLC Transparency Act, which took effect January 1, 2026 and, after amendment, applies to certain non-US LLCs registered in New York (verify current scope on the NY Department of State site).
- **Nonprofits and 501(c)(3):** forming a nonprofit corporation, Form 1023 / 1023-EZ, and state charitable registration. Sources: IRS Publication 557 and Form 1023 instructions (public domain).

## Keeping the library current

Proposed upkeep loop (for review before adoption):

1. **Monthly source check:** re-read the official pages cited by each skill (Wyoming fee schedule, WyoBiz, IRS, FinCEN, state revenue departments) and the open datasets above, and compare fees, thresholds, and deadlines with the values in the skills.
2. **Open-source scan:** look for new openly licensed (MIT, Apache-2.0, CC0, CC BY 4.0) formation, tax, and compliance material that fills gaps in this roadmap, and record license and attribution.
3. **Propose, don't auto-publish:** write proposed changes with sources and dates for review; publish only after approval.
4. **Release:** update `manifest.json` hashes and version, and add an entry to `CHANGELOG.md`, so installed copies pick up changes through the monthly update routine.
