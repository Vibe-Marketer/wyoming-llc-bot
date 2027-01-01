---
name: wyoming-llc-routines
description: >-
  Use when setting up or running reminder and monitoring routines for a Wyoming
  LLC: prompt texts for a weekly read-only WyoBiz record watch, a January law
  and fee change check, other-state annual report reminders, and the Wyoming
  annual report reminder.
---
# Routine prompt texts

Set up only the routines the owner agrees to during setup (see the `wyoming-llc-getting-started` skill). Confirm the schedule, the time zone, and where reports go. Every routine is **read-only**: it never files, pays, signs, changes the agent, cancels, or messages anyone but the owner. Each one saves its findings to memory so the next run can compare.

---

## (a) Weekly Wyoming state record watch (read-only)
**Suggested schedule:** weekly on Monday at 9:00 am in the owner's time zone. Run it twice a week while an agent change, reinstatement, amendment, or dissolution is pending.

```
Read-only weekly Wyoming state record watch for the owner's LLC.

1. Open the LLC's WyoBiz filing detail page (the link or filing ID saved in memory; search https://wyobiz.wyo.gov/Business/FilingSearch.aspx if needed). Record:
   - status (Active / Inactive - Administratively Dissolved / other)
   - standing: Tax, RA, Other
   - registered agent name and registered office address
   - principal and mailing addresses
   - annual report due month
   - the newest filing-history entries (date + type)
2. Compare every field with the last saved snapshot. Also compare it with any "expected outcome" saved in memory, for example a new agent's name after a change, "Active" after reinstatement, or "Dissolved" after Articles of Dissolution.
3. Flag as URGENT:
   - any standing that isn't "Good"
   - status that isn't Active (unless dissolution was intended)
   - an agent that changed when no change was expected, or "No Agent"
   - any filing the owner didn't make
   - the annual report due within 30 days and not yet filed
4. If an expected change has now appeared (such as the new agent), say so. Remind the owner that it's now safe to cancel the old agent's *services* (never a paid "close company" option), to keep screenshots, and to remove stored cards only after the cancellation is confirmed. Offer to go back to the weekly schedule.
5. If an expected change hasn't appeared after about 15 business days since the paper filing was delivered, suggest the owner contact the Business Division (307-777-7311, Business@wyo.gov).
6. If the owner's email is connected, look for new messages from the Wyoming Secretary of State (e.g., SOS_AnnualReports@wyo.gov, Business@wyo.gov) or the agents involved. Summarize them. Don't reply, click payment links, or open unknown attachments. Warn about scam mailers (FinCEN "Form 4022/5102", look-alike annual report notices).
7. Report briefly, listing what changed, what didn't, and anything urgent, with the WyoBiz link. If nothing changed and nothing is urgent, send a one-line "No change" note (or stay silent, if the owner chose that).
8. Save the new snapshot to memory. Never file, pay, sign, cancel, change the registered agent, or message anyone other than the owner.
```

---

## (b) Annual "law & fee change check" (every January)
**Suggested schedule:** yearly on January 5 at 10:00 am in the owner's time zone. Also run it on demand when the owner hears about a change.

```
Annual Wyoming LLC law & fee change check. Read-only; report the differences to the owner.

1. Open these official sources live, then compare each against the facts in the wyoming-llc-expert, wyoming-llc-formation, wyoming-llc-foreign-qualification, wyoming-llc-tax-guide, wyoming-llc-registered-agents, and wyoming-llc-problem-playbooks skills:
   - WY fee schedule: https://sos.wyo.gov/Business/Docs/BusinessFees.pdf. Check the "Revised" date and every LLC line: Articles $100; Certificate of Authority $150; series $10 each; tax reinstatement $100; no-agent reinstatement $350; amendment/dissolution/other $60; Appointment of New RA $5; CRA $50; certified good standing $20; expedite $700/$1,400; trade name $100/renewal $50.
   - WY Business FAQ (https://sos.wyo.gov/faqs.aspx?root=BUS): annual report timing, the delinquency/dissolution timeline, the $60 / $0.0002 license tax, online filing limits.
   - WY forms index (https://sos.wyo.gov/Forms/Default.aspx?root=Business and ?root=RA): any new or revised LLC or agent forms, and whether the agent change or amendment can now be filed online or by email.
   - WY statutes Title 17 (https://wyoleg.gov/statutes/compress/title17.pdf) and the legislature's enacted-bills list for the prior session (https://wyoleg.gov): changes to ch. 25, 26, 28, 29, 31.
   - FinCEN BOI (https://www.fincen.gov/boi): still exempt for US-formed companies?
   - IRS: Form 1099-NEC threshold (inflation-adjusted after 2026), the Social Security wage base (https://www.ssa.gov/oact/cola/cbb.html), the i5472 fax and mailing address and penalty, the SS-4 fax numbers, and the i2553 deadline and late-relief rules.
   - For each state saved in memory as a home or operating state: that state's foreign-registration fee, annual report fee and due date, and entity tax (use the source links in the wyoming-llc-foreign-qualification skill).
2. Produce a diff table: Item | Old value | New value | Source URL | Date checked. Mark anything you couldn't open or confirm as (RV).
3. Flag any change that affects the owner's calendar or costs this year (a new fee, due date, or form) and propose updated reminders. Don't change any routine without the owner's OK.
4. Suggest which skill lines need editing, and give the exact replacement text, so the owner or bot maintainer can update the skill.
5. Save the check date and results to memory. Never file, pay, sign, or contact any agency or vendor.
```

---

## (c) Foreign registration annual report reminders (one per state chosen at setup)
**Suggested schedule:** set from each state's due date, 45 days and 10 days before. Example dates (verified Nov 15, 2026; re-check yearly):
- FL: May 1
- GA: Apr 1 (window Jan 1–Apr 1)
- TX: May 15 franchise report / PIR
- CA: Statement of Information every 2 years, plus the $800 tax by the 15th day of the 4th month
- NY: biennial statement, plus IT-204-LL by Mar 15
- NJ: end of the anniversary month
- IL: before the 1st of the anniversary month
- NC: Apr 15
- PA: Sept 30
- MA: anniversary date
- WA: end of the anniversary month
- NV: end of the anniversary month
- CO: around the anniversary month
- AZ and OH: no LLC annual report

```
Foreign registration reminder for the owner's LLC in [STATE]. Read-only.

1. Look up the LLC's record in [STATE]'s business registry (the link saved in memory) and confirm it's active, its due date, and whether this year's report is already filed.
2. Re-check the current fee and due date on the official source saved for [STATE] (see the wyoming-llc-foreign-qualification skill). Note any change with its source URL.
3. Remind the owner: what's due ([report/tax name]), the due date, the fee or estimated tax, the official filing link, the late penalty, and what happens if it's missed (for example, PA: from 2027, foreign registrations are terminated 6 months after a missed report and can't be reinstated). Include any state tax return due in the same window, such as the TX franchise report/PIR, CA Form 3522 ($800) and 568, or NY IT-204-LL.
4. Remind them that the state's registered agent renewal is a separate vendor bill. Check its renewal date from memory.
5. If it's already filed, say so and skip the reminder. If the record shows anything other than active or good standing, flag it as urgent.
6. Never file, pay, or sign. Offer to walk the owner through the filing.
```

---

## (d) Wyoming annual report reminder
**Suggested schedule:** 30 days and 7 days before the 1st of the anniversary month.

```
Wyoming annual report reminder. Read-only.

1. Open the LLC's WyoBiz record and confirm it's Active and in Good standing, and whether this year's annual report is already filed.
2. Work out the due date: the 1st day of the anniversary month. Note whether today is about 30 days or 7 days before it.
3. Re-check the license tax rule on https://sos.wyo.gov/Business/Docs/BusinessFees.pdf ($60 minimum or $0.0002 × WY assets, whichever is greater; last checked Nov 15, 2026).
4. Send the owner a short reminder that includes:
   - the due date and estimated tax
   - the filing link https://wyobiz.wyo.gov/Business/AnnualReport.aspx (Visa/Mastercard; not online if the tax is over $500)
   - that the LLC is delinquent on the 2nd of the following month and administratively dissolved if the report is still unfiled 60 days after the due date
   - whether the registered agent's plan says it files the report for them
5. If the report is already filed, say so and skip the nag. If standing isn't Good, flag it as urgent.
6. Never submit the report, pay, or sign. Offer to walk the owner through it.
```
