---
name: wyoming-llc-foreign-qualification
description: >-
  Use when a Wyoming LLC operates, has an owner, or earns money in another
  state: what counts as doing business, a 15-state table of foreign registration
  fees, annual reports, taxes and publication, the double-cost tradeoff, when
  forming in the home state is smarter, moving the LLC, and withdrawing.
---
# Foreign qualification: registering a Wyoming LLC in other states

Checked Nov 15, 2026. Every row has its source. (RV) means I couldn't confirm it on an official page this time, or the official page blocked automated reading. Re-verify (RV) items live, and re-verify everything at least once a year (see `wyoming-llc-routines` skill). Load the `wyoming-llc-expert` skill for the safety rules.

**Safety:** this is general information. Whether an activity counts as "doing business" in a state is a legal question, so suggest a home-state attorney or CPA. Never file or pay for the owner.

## 1. What "doing business" / "transacting business" means
- Most states don't define it directly. Their LLC acts list activities that are **not** transacting business, and treat regular, ongoing, in-state activity as transacting business. Typical safe-harbor list (the Revised Uniform LLC Act pattern; Georgia O.C.G.A. 14-11-702; Texas BOC § 9.251):
  - suing, defending, or settling lawsuits
  - holding internal meetings
  - keeping bank accounts
  - selling through independent contractors
  - soliciting orders that are accepted outside the state
  - isolated transactions completed within about 30 days and not repeated
  - owning real or personal property without more activity (varies by state)
  - interstate commerce
- **Usually counts as doing business:**
  - an office, store, warehouse, or home office in the state where the owner runs the business
  - employees in the state
  - regular in-person services there
  - owning and renting real estate there (in many states)
  - a state license, or a state bank loan secured by local property, that requires it
- **The owner lives in state X and runs the LLC from home: that is almost always doing business in X.** This is the most common case for Wyoming LLCs.
- **Tax nexus is separate from registration.** A state can tax an LLC that isn't required to register, and the other way round. Examples:
  - California treats an LLC as doing business if its California sales, property, or payroll exceed the thresholds: for 2025, $757,070 in sales, or $75,707 in property or payroll, or 25% of the total. https://www.ftb.ca.gov/file/business/doing-business-in-california.html
  - Ohio applies its CAT to out-of-state businesses with "substantial nexus". https://tax.ohio.gov/business/commercial-activity-tax/
  - Economic nexus for sales tax applies in most states.
- **Penalties for not registering:** no access to that state's courts until registered, plus back fees, plus penalties. Examples:
  - **TX:** a late fee of $750 for each year or part-year of unregistered business beyond 90 days, and a civil penalty equal to all the fees and taxes owed. https://www.sos.texas.gov/corp/instructions/304.shtml
  - **GA:** a $500 civil penalty if the LLC doesn't register within 30 days of starting business. Ga. Comp. R. & Regs. 590-7-21-.07 (https://rules.sos.ga.gov)

## 2. What foreign registration involves
1. A **certificate of good standing (existence)** from Wyoming. It's free on WyoBiz (https://wyobiz.wyo.gov/Business/ViewCertificate.aspx). A certified copy is $20 from the SOS. Age limits: CA within 6 months; NY within 1 year; others vary.
2. A **registered agent in that state**. This is a second agent fee every year (see `wyoming-llc-registered-agents` skill for how to compare).
3. The state's **application**: certificate of authority, application for registration, or foreign registration statement.
4. Ongoing items: that state's **annual or biennial report**, its **taxes**, and sometimes **publication** (NY).
5. Keep the WY LLC in good standing, or the foreign registration can be revoked too (e.g., GA rule 590-7-21-.07(3)).

## 3. State table (15 states)
| State | Foreign registration | Annual / periodic report | Entity-level tax or minimum | Extra | Sources |
|---|---|---|---|---|---|
| **FL** | **$125** ($100 filing + $25 RA designation) | **$138.75**, Jan 1–**May 1**; **$538.75** if after May 1 | No personal income tax; FL corporate income tax only if the LLC is taxed as a corporation (RV) | — | https://dos.fl.gov/sunbiz/forms/fees/ |
| **GA** | **$225** online (+$10 paper) | Annual registration **$50**, **Jan 1–Apr 1**, first due the year after registering; **$25** late penalty. Can prepay 1–3 years | GA income tax follows federal classification (RV) | $500 penalty if not registered within 30 days of starting business | https://sos.ga.gov/page/business-division-faq ; O.C.G.A. 14-11-1101 ; https://rules.sos.ga.gov/gac/590-7-22 |
| **NY** | **$250** Application for Authority (good standing ≤1 yr old) | Biennial statement **$9** | DTF filing fee (IT-204-LL), due Mar 15 for calendar-year filers: **$25** for a disregarded single-member LLC with NY-source income; a multi-member LLC pays a fee based on prior-year NY gross income, $25 and up | **Publication:** within **120 days**, publish once a week for **6 weeks** in **2 newspapers** (one daily, one weekly) designated by the county clerk, then file a **Certificate of Publication, $50**. Publication costs vary by county (RV), often a large expense in NYC counties | https://dos.ny.gov/application-authority-foreign-limited-liability-companies ; https://dos.ny.gov/fee-schedules ; https://www.tax.ny.gov/pit/efile/annual_filing_fee.htm |
| **TX** | **$750** (Form 304) | Franchise tax report due **May 15** every year | **Franchise tax:** for 2026–27 reports, **no tax due at or under $2,650,000** total revenue. Rate **0.75%**, or **0.375%** for retail and wholesale; EZ computation 0.331% up to $20M revenue. **Even below the threshold, file the Public Information Report (PIR) or Ownership Information Report (OIR)**; the separate "No Tax Due Report" ended with the 2024 report year. Penalty $50 per late report, plus 5–10% of late tax. Not filing leads to forfeiture of the right to do business | $750 per year late registration fee | https://www.sos.texas.gov/corp/instructions/304.shtml ; https://comptroller.texas.gov/taxes/franchise/ |
| **CA** | **$70** (LLC-5) + good standing ≤6 months old | Statement of Information **$20**: within 90 days of registering, then **every 2 years** (missing it: $250 penalty) | **$800 annual LLC tax** (FTB 3522), due the 15th day of the 4th month. The first-year exemption applied only to 2021–2023. **LLC fee** at $250k+ CA income: $900 / $2,500 / $6,000 / $11,790. File Form 568 | Owes the tax as long as it's registered or doing business, even with no income | https://www.ftb.ca.gov/file/business/types/limited-liability-company/index.html ; Cal. Gov. Code 12190 ; https://www.sos.ca.gov/business-programs/cannabizfile/cannabis-forms-and-fees/limited-liability-companies-llc-california |
| **NJ** | **$100** Certificate of Registration (reduced from $125 effective July 2026, P.L. 2026, c.24) | **$75**, due the **last day of the anniversary month** | NJ partnership filing fee per owner for LLCs with 3+ owners (RV) | — | https://www.nj.gov/treasury/revenue/fees.shtml ; https://business.nj.gov/pages/filings-and-accounting |
| **IL** | **$150** Application for Admission (LLC-45.5); $400 if series | **$75**, due before the 1st day of the anniversary month; **$100** late penalty after 60 days; +$50 per series | IL Personal Property Replacement Income Tax (1.5%) for LLCs taxed as partnerships (RV) | — | https://www.ilsos.gov/publications/business_services/llc.html ; 805 ILCS 180/50-10 |
| **CO** | **$100** Statement of Foreign Entity Authority | Periodic report **$25** every year, due in the window around the anniversary month (RV: check the window on the CO record); **$50** late penalty | — | — | https://www.coloradosos.gov/pubs/info_center/fees/business.html |
| **AZ** | **$150** Foreign Registration Statement ($185 expedited) | **No annual report for LLCs** (RV: ACC FAQ) | AZ Transaction Privilege Tax license if selling taxable goods or services (RV) | Publication: none for foreign LLC registration (RV) | https://azcc.gov/docs/default-source/corps-files/fee-schedules/fee-schedule-llcs.pdf ; https://azcc.gov/faqs/BusinessServicesFAQs |
| **NV** | **$425** total: $75 registration + $150 initial list + $200 state business license (RV) | Annual list **$150** + business license **$200** = **$350**, by the last day of the anniversary month (RV) | Commerce Tax only above $4M NV gross revenue (RV) | — | https://www.nvsos.gov/sos/businesses/commercial-recordings/forms-fees (page didn't render for automated reading) ; NRS 86.561 |
| **WA** | **$180** Foreign Registration Statement | Annual report **$70** ($95 if delinquent); initial report $10; due by the end of the anniversary month (RV: due date) | WA B&O tax on gross receipts, plus a state business license (RV) | — | https://www.sos.wa.gov/corporations-charities/frequently-asked-questions-faqs/fee-schedules-priority-services |
| **NC** | **$250** Application for Certificate of Authority (certificate of existence ≤6 months old) | **$200**, due **April 15** every year (first due the year after registering) | NC franchise tax applies to corporations, not LLCs taxed as partnerships (RV) | — | https://www.sosnc.gov/fees/by_title/_Business_Registration_limited_liability_companies ; https://www.sosnc.gov/manual/register_a_foreign_business/maintaining_registration |
| **PA** | **$250** Foreign Registration Statement | Annual report **$7**, due **Sept 30** for LLCs (required since 2025). **For reports due in 2027 onward**, a foreign registration is **administratively terminated 6 months after a missed due date** and **can't be reinstated**: the LLC must re-register and pay $250 again | — | PA warns that third parties charge $100–$200 for this $7 filing | https://www.pa.gov/agencies/dos/programs/business/fees-and-payments ; https://www.pa.gov/agencies/dos/programs/business/types-of-filings-and-registrations/annual-reports |
| **MA** | **$500** Foreign LLC Registration | Annual report **$500**, due by the **anniversary date** | — | One of the most expensive states to keep a foreign registration in | https://www.sec.state.ma.us/divisions/corporations/general-information/corporations-filing-fees.htm |
| **OH** | **$99** (Form 617) (RV: the SOS site blocked automated reading) | **No annual report** | **CAT** only above **$6M** Ohio taxable gross receipts (0.26%), for 2025 onward; **no annual minimum tax since 2024** | Keep a statutory agent current | https://www.ohiosos.gov/businesses/filing-forms--fee-schedule/ ; https://tax.ohio.gov/business/commercial-activity-tax/ |

Notes:
- Fees here are state filing fees only. Add the second state's RA (often $50–$300 a year) and any processing or convenience fees.
- Wyoming's own side never changes: the $60 minimum annual license tax and a WY RA, every year.
- For a state not in this table, look up its secretary of state and revenue department pages live and cite them.

## 4. The double-cost tradeoff (worked comparison; illustrative, re-verify fees)
An owner who lives in and runs the business from California, comparing yearly ongoing state costs:

| | WY LLC registered in CA | CA LLC only |
|---|---|---|
| WY annual report | $60 | — |
| WY RA | ~$25–$200 | — |
| CA $800 tax | $800 | $800 |
| CA Statement of Information | $10 a year on average ($20 every 2 years) | same |
| CA RA (or self) | $0–$300 | $0 (can self-serve) |
| **Yearly total** | **~$895–$1,370** | **~$810** |

The CA tax applies either way, so the WY LLC adds roughly $85–$560 a year with no state-tax savings. The same logic applies in TX, NY, MA, and other states.

## 5. When forming in the home state is smarter
- The owner lives in and operates from one state, with one location and local customers. **Form at home.** WY adds cost and paperwork and saves no home-state tax.
- Banking, licensing, or lending is local and the bank wants a home-state entity.
- The home state is high-cost to register in as a foreign LLC (MA $500 + $500/yr; NY publication), the same costs apply to a domestic LLC there, and the WY layer is pure overhead.

**When WY still makes sense:** a WY resident; an online or remote business with no physical home-state presence (confirm with a CPA); holding companies; real estate in WY; non-US owners; or deliberately using a WY holding LLC that owns a home-state operating LLC, which needs attorney design.

## 6. Moving instead of doubling
- **Into WY** from another state: Articles of Domestication (W.S. 17-29-1012) or Continuance (17-29-1010), $100, by mail. The other state must allow the move out.
- **Out of WY** to the home state: Certificate of Transfer (W.S. 17-29-1011), $60, by mail. Keep a WY agent for 1 year. The receiving state must accept a domestication or conversion. See `wyoming-llc-problem-playbooks` skill.

## 7. Withdrawing a foreign registration
When the LLC stops doing business in a state, file that state's withdrawal or cancellation (for example, FL $25, NY $60 surrender, MA $100, WA no fee, GA no fee, AZ $10) **and** the final state tax return. Otherwise annual fees and penalties keep piling up.
