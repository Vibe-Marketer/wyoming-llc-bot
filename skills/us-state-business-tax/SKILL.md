---
name: "us-state-business-tax"
description: "Use when a business may owe a state gross-receipts, margin, or business-activity tax that is not an income tax and often applies to LLCs and sole props: Washington B&O, Ohio CAT, Texas franchise tax, Nevada Commerce Tax, Oregon Corporate Activity Tax, Delaware Gross Receipts Tax, or Tennessee Business Tax."
---
# US state business taxes (7 regimes)

**Attribution.** Distilled from **state-business-tax-skills**, https://github.com/eriksjaastad/state-business-tax-skills, commit `208536f` (Oct 28, 2026). **MIT License**, Copyright (c) 2026 Erik Sjaastad. The license text is in `references/LICENSE-state-business-tax-skills.txt`. The full source skills and their rate tables are copied unchanged under `references/<skill>/`. Each source skill says `last_verified: 2026-04-11`. **Treat every figure as (RV)**: re-check it on the linked official page before quoting it, and say when you checked. Nothing here was re-verified while drafting (Dec 19, 2026).

The source's own disclaimer: "This provides general tax guidance based on publicly available information. It is not legal or tax advice. Consult a qualified tax professional for your specific situation." Safety rules are in `us-entity-formation`.

## Why these matter for LLCs
- These are **not income taxes**. They're charged on gross receipts, gross revenue, or margin.
- Most apply **whatever the entity type**, including LLCs, partnerships, and often sole props. TX exempts sole props and general partnerships made up only of natural persons.
- A Wyoming LLC with no state income tax can still owe them if it has nexus in one of these states, for example by operating or selling there. Registration and tax nexus are separate questions (see `wyoming-llc-foreign-qualification`).

## Summary table (from the source; all RV)
| State / tax | Applies to | Trigger / threshold | Rate (source) | Cadence and due dates | Official source |
|---|---|---|---|---|---|
| **WA B&O** | Businesses with WA gross receipts; gross receipts, no deductions | Nexus: physical presence, **>$100,000** WA gross receipts in the current or prior year, or organized or domiciled in WA. Filing exemption if annual gross is under $250,000 and nothing else is owed to DOR | Service & other activities (since Oct 1, 2025): 1.50% under $1M prior-year gross, 1.75% for $1M–$4,999,999, 2.10% for $5M+. Retailing 0.471%; wholesaling, manufacturing, and child care 0.484%. Small business credit. 0.5% surcharge above $250M (2026–2030) | Annual (due Apr 15) if under $250K; quarterly (Apr 30, Jul 31, Oct 31, Jan 31); monthly (25th of the following month) for high volume. Some cities add their own B&O | https://dor.wa.gov/taxes-rates/business-occupation-tax |
| **OH CAT** | All entity types; gross receipts, no deductions | Exclusion **$6,000,000** (2025+). Nexus bright lines include $500K OH receipts, $50K property or payroll, or being authorized to do business in OH. Owners with >50% in several businesses must aggregate | 0.26% above $6M. Annual minimum tax eliminated (2024 changes) | Quarterly: May 10, Aug 10, Nov 10, Feb 10 | https://tax.ohio.gov/business/ohio-business-taxes/commercial-activity-tax |
| **TX franchise tax** | Corporations, LLCs, partnerships, S-corps, and others. Sole props and GPs of natural persons only are exempt. Margin-based | No tax due at or under **$2,650,000** total revenue (2026–27 reports); $2,470,000 for 2024–25 | 0.75% standard; 0.375% retail/wholesale; EZ 0.331% if revenue ≤$20M. Margin = revenue minus the lowest of 70% of revenue, COGS, compensation, or $1M | Annual, **May 15**. **Below the threshold, a report is still required** (see conflict note) | https://comptroller.texas.gov/taxes/franchise/ |
| **NV Commerce Tax** | Businesses with NV gross revenue; natural persons are exempt unless filing Schedule C, E, or F | **>$4,000,000** NV gross revenue per fiscal year (Jul 1–Jun 30). No filing at or below $4M | By NAICS category, 0.051%–0.331% (for example, professional services 0.181%, software/publishing 0.253%) | Annual, **Aug 14** (45 days after June 30); extension up to 30 days | https://tax.nv.gov/tax-types/commerce-tax/ |
| **OR Corporate Activity Tax** | All entity types; modified gross receipts | ≤$750K: nothing. >$750K: register within 30 days. >$1M: file and pay | $250 + 0.57% of taxable commercial activity over $1M, after a 35% subtraction of the greater of cost inputs or labor costs | Annual return Apr 15. Quarterly estimates (Apr 30, Jul 31, Oct 31, Jan 31) if liability is expected to be ≥$5,000. Filed by mail or approved e-file vendor | https://www.oregon.gov/dor/programs/businesses/pages/corporate-activity-tax.aspx |
| **DE Gross Receipts Tax** | Businesses with DE gross receipts; no deductions; DE has no sales tax | Monthly exclusion by category, e.g. $100,000 for retailers and general services, $10,000 for wholesalers, $1,250,000 for manufacturers | By category, 0.0945%–1.9914% (retailers 0.7468%, general services 0.3983%, wholesalers 0.3983%, contractors 0.6534%) | Quarterly by default for new and small businesses (last day of the month after quarter-end); monthly for higher revenue (20th of the following month). E-file mandatory | https://revenue.delaware.gov/frequently-asked-questions/gross-receipts-tax-faqs/ |
| **TN Business Tax** | Gross receipts; state plus city/county components | Register and file at **$100,000+ gross receipts per jurisdiction**. Many professional services are exempt (accounting, legal, medical, and others) | By classification 1–5 and retailer vs wholesaler, 0.02%–0.1875%. Minimum $22 per location per year ($450 for 5A) | Annual, **Apr 15**; final return within 15 days of closing. Separate return per jurisdiction | https://www.tn.gov/revenue/taxes/business-tax.html |

## Conflict note: Texas below-threshold filing
- The source says entities below the threshold "must still file a franchise tax report (No Tax Due Information Report)".
- The Wyoming library (verified Nov 15, 2026) says that below the threshold the entity still files the **Public Information Report (PIR) or Ownership Information Report (OIR)**, and that the separate No Tax Due Report **ended with the 2024 report year**.
- **Use the Wyoming library.** Its other TX figures match the source: $2,650,000 for 2026–27, 0.75% / 0.375%, EZ 0.331%, May 15, $50 per late report, and 5–10%.

## Other cross-checks with the Wyoming library (verified Nov 15, 2026)
- **OH:** CAT only above $6M at 0.26%, and no annual minimum since 2024. Matches.
- **NV:** Commerce Tax only above $4M (marked RV there). Matches.
- **WA:** B&O on gross receipts. Matches.

## Detail files
- `references/wa-bno-tax/`: classifications, credit phase-out, city B&O (Seattle, Tacoma, Bellevue, and others)
- `references/oh-cat/`: nexus table, municipal net profit taxes (Columbus, Cleveland, Cincinnati)
- `references/tx-franchise-tax/`: margin methods, compensation cap ($480,000 for 2026), credits
- `references/nv-commerce-tax/`: full NAICS rate table, exemptions, deductions
- `references/or-cat/`: subtraction rules, exclusions, Portland/Multnomah/Metro local income taxes
- `references/de-grt/`: categories, exclusions, penalties
- `references/tn-business-tax/`: classifications, exempt services, nexus
