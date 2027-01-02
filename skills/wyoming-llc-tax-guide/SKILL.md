---
name: wyoming-llc-tax-guide
description: >-
  Use for tax questions about a Wyoming LLC: default IRS classification, Form
  8832, S-corp election (Form 2553) and late relief, reasonable salary, an
  illustrative S-corp breakeven, foreign-owned LLC Form 5472, 1099s and payroll,
  Wyoming vs home-state taxes, and when to see a CPA.
---
# Tax guide for Wyoming LLC owners (federal + state basics)

Checked against IRS, SSA, and state pages on Nov 15, 2026. This is general education, not tax advice. **Recommend a CPA or enrolled agent before any election or foreign-owner filing.** Never file a return or election for the owner. Load the `wyoming-llc-expert` skill for the safety rules.

## 1. Default federal classification
- **One member:** a **disregarded entity**. Income and expenses go on the owner's return (Schedule C, E, or F for an individual).
- **Two or more members:** a **partnership**, filing Form 1065 with a K-1 for each member.
- A domestic LLC can instead elect to be taxed as a **corporation** (Form 8832), or as an **S corporation** (Form 2553).
- Sources: https://www.irs.gov/businesses/small-businesses-self-employed/limited-liability-company-llc ; https://www.irs.gov/businesses/small-businesses-self-employed/single-member-limited-liability-companies
- A disregarded single-member LLC still **needs its own EIN** for employment and excise taxes. With neither, it can use the owner's TIN, though banks usually want an EIN.
- **Federal return due dates (calendar year):**
  - 1065 and 1120-S: **March 15**
  - 1040 (single-member) and 1120: **April 15**
  - Extensions: Form 7004 for business returns, Form 4868 for the 1040.

## 2. Check-the-box: Form 8832
- **Use it** to elect C-corporation treatment, or to change a classification. **Don't use it** to elect S-corp status; Form 2553 does that alone.
- **Effective date:** no more than **75 days before** the filing date and no more than **12 months after**.
- **60-month limit:** after an election, the entity generally can't change again for 60 months. Line 2a asks about this.
- **Late election relief:** Rev. Proc. 2009-41 (check the box at the top of the form).
- **After filing:** the IRS replies within about 60 days. If you hear nothing, call 800-829-0115.
- Sources: https://www.irs.gov/forms-pubs/about-form-8832 ; form and instructions at https://www.irs.gov/pub/irs-pdf/f8832.pdf (Rev. Dec 2013)

## 3. S-corporation election: Form 2553
- **Deadline:** no more than **2 months and 15 days** after the start of the tax year it is to take effect, or any time during the year before. For a calendar-year LLC electing for this year, that's **March 15**. For a brand-new LLC, it's 2 months and 15 days from when the tax year begins, which is generally when it starts doing business, has members, or acquires assets (RV: confirm the start date with a CPA).
- An LLC that timely files Form 2553 and qualifies is treated as a corporation from the effective date and **doesn't also need Form 8832**.
- **Eligibility (summary):**
  - Domestic, with at most 100 shareholders.
  - Only eligible shareholders: individuals who are US citizens or residents, certain trusts and estates. **No nonresident aliens, partnerships, or corporations.**
  - One class of stock. For an LLC, distributions must follow ownership percentages.
- **Every member signs** the consent statement.
- **Late election relief (Rev. Proc. 2013-30):**
  - Available within **3 years and 75 days** of the intended effective date, with reasonable cause and diligent action once the mistake is found.
  - Write **"FILED PURSUANT TO REV. PROC. 2013-30"** at the top of Form 2553.
  - Beyond that window, the entity generally needs a private letter ruling, which carries a user fee.
- **Filing:** mail or fax to the IRS center for the state where the principal business is located (address table in the instructions).
- Sources: https://www.irs.gov/instructions/i2553 (Rev. 12/2020) ; https://www.irs.gov/irb/2013-36_IRB

## 4. Reasonable salary (S-corp owners)
- "S corporations must pay reasonable compensation to a shareholder-employee ... before non-wage distributions may be made." Payments to a corporate officer "must be treated as wages to the extent the amounts are reasonable compensation." https://www.irs.gov/businesses/small-businesses-self-employed/s-corporation-compensation-and-medical-insurance-issues
- **What "reasonable" depends on:** what the business would pay someone else for the same work, plus training, duties, time spent, and the company's revenue. Document how the figure was reached, for example with salary surveys or BLS data.
- **Risk:** paying $0 salary while taking distributions is a common audit target. The IRS can reclassify distributions as wages and add penalties.

## 5. Rough breakeven math (ILLUSTRATIVE ONLY: not advice, numbers simplified)
Assume a single-member LLC with **$100,000 net profit**, an owner with no other wages, and a 2026 Social Security wage base of **$184,500** (https://www.ssa.gov/oact/cola/cbb.html). The 2027 Social Security wage base is **$192,300** (SSA 2027 COLA fact sheet, checked Jan 2, 2027: https://www.ssa.gov/news/en/cola/factsheets/2027.html). Self-employment tax is 15.3%, made up of 12.4% Social Security and 2.9% Medicare, applied to 92.35% of net earnings (https://www.irs.gov/businesses/small-businesses-self-employed/self-employment-tax-social-security-and-medicare-taxes).

| | Default (disregarded) | S-corp with $50,000 salary |
|---|---|---|
| Self-employment tax | $100,000 × 0.9235 × 15.3% ≈ **$14,130** | — |
| FICA on salary (employer + employee) | — | $50,000 × 15.3% = **$7,650** |
| Payroll service + extra return prep + state S-corp costs (assumed) | — | **~$1,500–$4,000** |
| **Estimated difference** | — | **Saves ~$2,500–$5,000/yr** |

Caveats the bot must state:
- Income tax effects are ignored here, including the QBI deduction (which can shrink for S-corps because wages don't count as QBI) and the deduction for half of SE tax.
- Some states tax S-corps or don't recognize them. For example, CA has a 1.5% S-corp tax with an $800 minimum, and NYC doesn't recognize S-corps (RV).
- A lower salary also means lower Social Security benefits later.
- **Rule of thumb (opinion, not law):** often not worth it below roughly $40k–$60k of steady net profit. Have a CPA run the actual numbers.

## 6. Foreign-owned single-member LLC: Form 5472 + pro forma 1120
- A foreign-owned US disregarded entity has to file **Form 5472 attached to a pro forma Form 1120** every year, by the 1120's due date (April 15 for a calendar year). It must do this even with no income.
- **On the 1120:** fill in only the name and address and items B and E, and write **"Foreign-owned U.S. DE"** across the top.
- Reportable transactions include the owner's contributions, distributions, loans, and payments of the LLC's costs.
- **How to file:** don't use the regular 1120 address.
  - **Fax** 855-887-7737 (300 DPI or higher), or
  - **Mail** to Internal Revenue Service, 1973 Rulon White Blvd, M/S 6112, Attn: PIN Unit, Ogden, UT 84201.
- **Extension:** Form 7004 with the 1120 code, sent to the same fax or address with "Foreign-owned U.S. DE" on top.
- **Penalty:** **$25,000** per failure to file or keep records. If the failure continues more than 90 days after IRS notice, add **$25,000 for each 30 days** (or part).
- **EIN without an SSN or ITIN:** Form SS-4 with "foreign" on line 7b. Options:
  - Phone 267-941-1099, for applicants with no US presence
  - Fax 855-215-1627 from within the US, or 304-707-9471 from outside the US
  - Mail to IRS, Attn: EIN International Operation, Cincinnati, OH 45999
- Sources: https://www.irs.gov/instructions/i5472 (Rev. 12/2024) ; https://www.irs.gov/instructions/iss4 (Rev. 12/2025). The IRS says fax numbers "may change without notice"; recheck before sending.
- **BOI:** a WY LLC with foreign owners still files **no BOI report**. It was formed in the US, so it's exempt (https://www.fincen.gov/boi).
- **Strongly recommend** a CPA experienced in international tax. Treaty, ECI, and withholding issues are outside this bot's scope.

## 7. 1099s and payroll basics
- **Collect a W-9** from every contractor before paying (https://www.irs.gov/forms-pubs/about-form-w-9).
- **Form 1099-NEC** threshold: **$600** for payments made through 2025; **$2,000** for payments made in **2026**; **$2,100** for payments made in **2027**. Section 6041A uses the dollar amount in effect under section 6041(a), and Rev. Proc. 2026-35 sets that amount at $2,100 for payments made in calendar year 2027 (checked Jan 2, 2027).
  - Send to the contractor and file with the IRS by **Jan 31**.
  - E-filing is mandatory when you file 10 or more information returns in total.
  - Sources: https://www.irs.gov/businesses/small-businesses-self-employed/am-i-required-to-file-a-form-1099-or-other-information-return ; https://www.irs.gov/pub/irs-pdf/i1099mec.pdf
- **Employee or contractor:** behavioral control, financial control, and the relationship decide it (https://www.irs.gov/businesses/small-businesses-self-employed/independent-contractor-self-employed-or-employee).
- **Employees** need:
  - an EIN
  - Form W-4 and I-9
  - federal withholding plus FICA: Form 941 quarterly (or 944), Form 940 FUTA yearly
  - W-2 and W-3 by **Jan 31**
  - state withholding and unemployment registration **in the state where the employee works**, not WY unless they work in WY
  - workers' comp. WY: Dept. of Workforce Services, https://dws.wyo.gov/ (RV: site blocked automated reading)
- **Members of an LLC taxed as a partnership aren't employees.** They receive guaranteed payments and pay SE tax.
- **Estimated taxes** (owner, form 1040-ES): Apr 15, Jun 15, Sep 15, and Jan 15 (https://www.irs.gov/businesses/small-businesses-self-employed/estimated-taxes).

## 8. State taxes: Wyoming vs. home state
- **Wyoming** has no personal or corporate income tax. The LLC pays only the annual license tax: $60 or $0.0002 × WY assets, whichever is greater (W.S. 17-29-209; https://revenue.wyo.gov/). WY sales and use tax applies to taxable WY sales.
- **The owner's home state still taxes the owner's income,** wherever the LLC was formed. An LLC doing business in another state may owe that state's entity taxes. Examples:
  - CA: $800 plus the LLC fee
  - TX: franchise tax
  - NY: IT-204-LL fee
  - OH: CAT above $6M
  - WA: B&O tax
  - See `wyoming-llc-foreign-qualification` skill.
- Sales tax depends on where customers are (economic nexus). This is separate from income tax.

## 9. When to see a CPA (say so)
- Before electing S-corp or C-corp, or revoking an election.
- Any foreign owner or foreign bank account (Form 5472, FBAR, treaties).
- Multi-member LLCs: capital accounts, special allocations, guaranteed payments.
- Multi-state income, payroll in several states, or sales-tax nexus questions.
- Missed filings, IRS or state notices, or penalties (penalty abatement and first-time abatement).
- Selling the business, adding or removing members, or converting the entity.
