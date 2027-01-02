---
name: "us-entity-formation-playbooks"
description: "Use when walking a founder through forming or setting up a US business in any state: intake, entity and state choice, name search, registered agent, EIN, the 83(b) 30-day election, operating agreement and bylaws, banking and insurance, licenses and DBAs, sales-tax nexus, worker classification, Delaware franchise tax, the compliance calendar, BOI status, and the Day-0 formation packet."
---
# US entity formation playbooks

**Attribution.** Adapted from **Keel (AI-Native Business Apps)**, https://github.com/RyanAlberts/Keel-AI-Native-Business-Formation: `playbooks/00`–`06`, the specialist `prompts.py` briefs, and the deterministic `tools.py` data. Licensed under the **Apache License 2.0**, Copyright 2026 Ryan Alberts. Where this skill says "Keel", the statement comes from that repo and wasn't re-verified unless marked. The safety rules are in `us-entity-formation`.

Keel's hard rules match ours:
- Prepare, never submit. The founder signs, mails, files, pays, and opens accounts.
- Never ask for or store an SSN, ITIN, or full account number. Use a `[TIN]` placeholder.
- Facts come from the data files, never memory.
- Deadlines are arithmetic: get today's date from the system and show the calculation.
- Recommend decisively, but record a decision only after the founder says yes.
- Say the disclaimer at the start and at handoff.

## Phase 0: Intake interview (Keel playbook 00)
Ask one question at a time, in plain English, and skip anything already answered. If an answer is vague, offer a concrete guess and let them correct it.
1. What the business does, in one sentence. Note any liability worries.
2. The company name; a working name is fine. Record a DBA if it's different.
3. Industry.
4. **Home state**: where the founders live and work.
5. State of formation, only if they already have a preference.
6. Entity preference, only if they already have one.
7. Founders: name, role, rough equity split.
8. **Funding plans**: bootstrap, SAFE or friends and family, priced seed in 9–18 months, or Series A+. This answer does the most work in the entity recommendation.
9. Hiring plans for the next 12 months.
10. Formation date, or stock issuance date if different. The 83(b) clock runs from **issuance**.
11. Anything else: existing EIN, pending trademark, known licenses.

Never ask for an SSN, ITIN, or bank details. Read back a five-line summary and get "yes, that's right."

## Phase 1: Entity and state (Keel playbook 01 and incorporation brief)
**Entity choices Keel offers:** LLC · S-corp election (by an LLC or corporation) · C-corp · sole proprietor · partnership.
- Default to the **simplest viable structure**. Suggest a C-corp only for a real reason, such as a priced VC round within about 18 months or equity for many employees.
- Never state a tax election as fact. Say "discuss with your CPA whether to elect…". S-corp election timing is in `wyoming-llc-tax-guide` (Form 2553 within 2 months and 15 days of the start of the tax year).

**State choice (Keel):**
- **Default to the founder's home state** unless there's a clear reason not to.
- Keel's classic exceptions: **Delaware** for venture-track C-corps, and **Wyoming or Nevada** for asset-protection-focused single-member LLCs.
- Keel's DE note: DE is the venture default because of its case law and the Court of Chancery. For non-VC, bootstrapped LLCs it "usually adds cost without benefit".
- Keel's NV note: NV is marketed for asset protection and privacy, but costs are high (about $425 to form and $350 a year, RV).
- Cite fees from `us-state-formation-reference`, then verify them live.
- **Foreign qualification:** if the entity is formed outside the state where it operates, that state usually requires foreign registration. Keel's WY and DE notes both say this.
- **Wyoming library position (verified Nov 15, 2026), which governs:**
  - An owner who lives in and runs the business from one state is almost always "doing business" there.
  - Forming at home is usually smarter for a single-location local business.
  - WY still makes sense for WY residents, remote businesses with no physical home-state presence (confirm with a CPA), holding companies, WY real estate, and non-US owners.
  - See the double-cost math in `wyoming-llc-foreign-qualification`.
- If the founder insists on a combination the analysis argues against, state the trade-off once, then follow their call and record that it was their call.

**Filing checklist pattern (Keel):**
1. Check name availability on the state's official search. Search the exact name, then root words, then confusingly similar variants. Only the state search is authoritative. If there's a conflict, pick a distinguishable variant or mark the name TENTATIVE, but nothing gets filed until the name clears.
2. File the Articles of Organization, or the Certificate of Formation in TX and similar states, with the state.
3. Designate a registered agent.
4. Get an EIN from the IRS. It's free.
5. Confirm BOI status (see BOI below).
6. Operating agreement, business license, and sales-tax registration if applicable.

If the company already exists, don't recommend a new entity. Verify and complete what's missing instead: EIN, registered agent, and checklist items.

**Registered agent (Keel categories):**
- **Self:** free, but the home address becomes public, and someone must be available during business hours to accept service. States require a physical address, not a PO box.
- **Commercial services:** Keel lists vendor names and approximate prices (Northwest, Registered Agents Inc., Harbor Compliance, LegalZoom, Doola, Stripe Atlas, Bizee, ZenBusiness). These are undated, so treat them as (RV). For WY, use the dated comparison in `wyoming-llc-registered-agents`.

**Federal EIN (Wyoming library, verified Nov 15, 2026):**
- Free from the IRS; never pay a site for one.
- The online tool needs the responsible party's SSN or ITIN.
- Without an SSN or ITIN, use Form SS-4 by fax or mail. See `wyoming-llc-expert` §9.

## Phase 2: 83(b) election (Keel playbook 02 and 83(b) brief)
- **Who it applies to:** holders of **restricted stock subject to vesting** (a substantial risk of forfeiture).
  - Keel says that for an LLC taxed as a partnership, or a sole proprietorship, you should say plainly whether an 83(b) applies rather than force a letter.
  - It's common for founder stock in C-corps.
  - Whether it applies to LLC profits interests is a CPA or tax attorney question.
- **Deadline:** postmark within **30 calendar days of the transfer (grant or issuance) date**. This is a statutory bright line. Never suggest a late filing is harmless.
  - Urgency bands: past = EXPIRED; ≤3 days = URGENT; ≤10 days = NEAR; otherwise OK.
  - If EXPIRED, don't draft a routine letter. Recommend a tax attorney about §9100 relief, which is discretionary and rarely granted.
- **One election per person.** Each holder signs and mails their own letter.
- **Letter:** use the Rev. Proc. 2012-29 model text (https://www.irs.gov/pub/irs-drop/rp-12-29.pdf). It covers:
  - name, address, and TIN ([TIN] placeholder)
  - spouse, if filing jointly
  - description of the property
  - transfer date and tax year
  - restrictions
  - FMV and amount paid
  - statement that a copy went to the issuer
- **Mailing:**
  1. Print two copies and sign the original.
  2. Mail it by **USPS Certified Mail with Return Receipt** to the IRS service center for the holder's state of residence, the same center used for Form 1040 without payment.
  3. Verify the address at https://www.irs.gov/filing/where-to-file-your-taxes-for-form-1040 (RV: addresses change).
  4. Send a copy to the company, and keep one for your records.
  5. Since 2016 (TD 9779), the election is no longer attached to the 1040.
  6. Since 2024 there's an e-file option, **IRS Form 15620** (https://www.irs.gov/forms-pubs/about-form-15620), with the same 30-day deadline.
- **Keel's service-center snapshot (RV):** Kansas City, MO 64999-0002 for most states; Ogden, UT 84201-0002 for AK, AZ, CA, CO, HI, ID, MT, NV, NM, OR, TX, UT, WA, and WY.
- **Flags:**
  - Non-US founders or ITIN cases need specialized advice.
  - An FMV above $1/share at founding without a 409A valuation is unusual.
- The election is irrevocable. Have a CPA or tax attorney review it before signing.

## Phase 3: Founding documents (Keel playbook 03 and legal-doc brief)
- **Document set by entity and founder count:**
  - LLC: operating agreement, single-member or multi-member.
  - Corporation: bylaws.
  - Plus, as needed: founder IP assignment, a mutual or one-way NDA, and a cofounder agreement for multi-founder companies.
  - Keel also supports independent contractor agreements, Terms of Service, privacy policies, and service agreements or SOWs.
- Propose the set in plain English and get a yes.
- **Cofounder vesting default (Keel):** 4 years, 1-year cliff, double-trigger acceleration. Surface the default. Nothing vests before the cliff. Check the math: the cumulative amount at the cliff equals the cliff amount, and the final cumulative equals the total.
- If any document involves restricted shares, state the 83(b) consequence.
- If the equity split isn't settled, draft with `[TO BE AGREED]` and flag it as the top open item.
- Decline court filings, immigration forms, and similar documents, and refer them to an attorney.
- Every draft is a template, not legal advice, and needs attorney review before signing. WY templates are in `wyoming-llc-templates`. Optional: the MIT-licensed formation templates at https://github.com/General-Legal/agent-operated-company (Delaware LLC and C-corp charters, bylaws, operating agreement). Not copied here.

## Phase 4: Banking and insurance (Keel playbook 04 and bank brief)
- **Sequence:** the EIN comes before the bank account. The founder opens the account and buys the policies.
- **Documents banks typically ask for:**
  - EIN confirmation letter (CP 575)
  - Articles
  - operating agreement (most banks require it for LLCs)
  - government ID for each beneficial owner
  - initial deposit
  - a DBA filing, if a sole prop
- **Beneficial ownership:** the **bank's** beneficial-ownership form, under FinCEN's CDD rule, is a banking step. It is **not** the FinCEN BOI report.
- **Pitfalls:**
  - commingling funds
  - using Zelle for business
  - thin FDIC coverage at some fintechs
  - an incomplete bank beneficial-ownership disclosure
- **Regulated industries** (cannabis, firearms, crypto, money services): many banks refuse them, so confirm the bank's policy first.
- **Insurance menu (Keel):**
  - general liability
  - professional liability (E&O)
  - cyber
  - workers' compensation (required once you have employees; varies by state)
  - commercial property
  - BOP
  - commercial auto
  - EPLI
  - D&O (if raising VC)

  Rank the policies for this business. Give cost ranges only as "approximate", and don't invent fee numbers.
- The Wyoming library's banking section (§10 of `wyoming-llc-expert`) has the verified CDD details.

## Phase 5: Licenses and DBA (Keel business-license brief)
- **DBA trigger:** needed only if the business operates under a name different from its registered name. The filing level (state, county, city, both, or not required) and the portal for each state are in `us-state-formation-reference` → references.
- **State general business license:** only AK, DE, HI, NV, and WA, per Keel (RV).
- **Then check:**
  - state industry licenses (health, contractors, cosmetology, alcohol, professional boards, cannabis, childcare)
  - county and city licenses, plus home-occupation permits
  - special permits (sign, fire or occupancy, resale certificate)
  - federal licenses, only for regulated industries (ATF, FAA, FCC, SEC/FINRA, FDA/DEA, DOT/FMCSA, and so on)
- **Keel's sequence:**
  1. entity
  2. EIN
  3. DBA
  4. state general license
  5. industry licenses
  6. sales tax permit
  7. employer registrations
  8. county
  9. city and zoning
  10. special permits
  11. federal
- **DBA publication:** Keel notes that CA, MN, and NY require local newspaper publication for some DBAs (RV).
- Look up city and county requirements live. If nothing is found, say so and suggest calling the clerk.
- Free local help: SBDC, https://americassbdc.org/.

## Phase 6: Compliance and tax calendar (Keel playbook 05 and compliance brief)
- Confirm the list of operating states with the founder: the formation state plus every state of operation.
- **Sales-tax nexus:**
  - *Physical nexus:* employees, offices, or inventory.
  - *Economic nexus:* Keel gives "$100k or 200 transactions in most states", with the exact threshold varying by state (RV).
  - *Marketplace facilitators* (Amazon, Etsy, eBay) usually collect the tax.
  - Whether SaaS is taxable varies by state; that's a CPA question.
  - For many states, explain the trigger once rather than producing a 50-state list.
- **Registrations to check:**
  - foreign registration in operating states other than the formation state
  - sales tax permit
  - state withholding and SUI, if hiring
  - workers' comp
  - local license
  - industry licenses
- **Federal filings:**
  - returns: 1065, 1120-S, 1120, or Schedule C
  - 1099-NEC and W-2/W-3 by Jan 31
  - 940/941
  - estimated quarterly taxes (1040-ES)
  - **1099 threshold:** Keel says "$600+". The Wyoming library says the **1099-NEC threshold is $2,000 for 2026 payments** and **$2,100 for 2027 payments** (Rev. Proc. 2026-35, checked Jan 2, 2027). Use the Wyoming library.
- **State filings:** annual report or franchise tax, state income tax, sales tax returns, and payroll returns. For DE, NV, OH, OR, TN, TX, and WA gross-receipts or franchise taxes, see `us-state-business-tax`.
- **Calendar:** include only deadlines you can state from facts. Put anything guessed in the narrative marked "verify". Use the first upcoming occurrence of each deadline, with a reminder 7 days out.
- **Bookkeeping:** one primary tool, a separate business card, and monthly reconciliation.

## BOI / FinCEN (current status)
- **Keel** cites FinCEN's **interim** final rule (effective March 26, 2025): US-formed entities are exempt, and only foreign companies registered in the US file.
- **Wyoming library (verified Nov 15, 2026 on https://www.fincen.gov/boi):** FinCEN's **final** rule, effective **Aug 14, 2026**, permanently exempts all US-formed companies. Foreign-formed entities registered in a US state report, but don't report US persons.
- Both agree on the outcome for US companies. Cite the final rule, re-check fincen.gov before advising, and warn about scam letters. FinCEN never charges.

## Worker classification (Keel worker-classification brief)
- Tests:
  - the IRS three-category common-law test: behavioral control, financial control, relationship
  - the DOL six-factor economic-reality test, which Keel says DOL isn't enforcing while it reconsiders it (FAB 2025-1)
  - state tests
- **ABC-test states** (CA under AB5, MA, NJ; IL for construction): failing any prong means W-2.
- NY adds Freelance Isn't Free Act contract rules.
- The contract label and the worker's preference don't decide classification. Recommend an employment attorney or PEO review.
- Keel's 1099-NEC "$600+" is outdated; see the $2,000 (2026) and $2,100 (2027) thresholds above.

## Delaware franchise tax (Keel DE brief)
- **C-corps:**
  - DE bills under the **Authorized Shares** method by default, which can be very high with many authorized shares.
  - Most startups can instead use the **Assumed Par Value Capital** method on the same filing.
  - Keel's constants: Authorized Shares is $175 for up to 5,000 shares and $250 for 5,001–10,000, plus $85 per additional 10,000. APVC is $400 per $1M, with a $400 floor and a $200,000 cap. The annual report fee is $50.
  - Due **March 1**. Late means $200 plus 1.5% a month.
  - Sources: https://corp.delaware.gov/frtaxcalc/ and https://corp.delaware.gov/paytaxes/ (RV).
- **LLCs, LPs, and GPs:** flat **$400 a year**, due **June 1**, with no annual report. Verified Jan 2, 2027 on https://corp.delaware.gov/alt-entitytaxinstructions/: "All Domestic and Foreign Limited Liability Companies, Limited Partnerships, and General Partnerships formed or registered in Delaware are required to pay an annual tax of $400.00." Keel's $300 figure is outdated.

## Phase 7: Day-0 formation packet (Keel playbook 06)
Combine the phases into one packet, in real-world order: entity before EIN, EIN before bank, and the 83(b) clock starting at stock issuance. Sections:
1. disclaimer
2. executive summary
3. master checklist
4. key deadlines table
5. links and portals
6. documents prepared
7. what's next (days 30–90)

Mark any skipped phase as a gap, and fix contradictions between phases rather than footnoting them. Walk the founder through what to sign, mail, file, and keep, say the 83(b) postmark date aloud if there is one, and remind them to get professional review before filing. Nothing is submitted without the owner's explicit approval.
