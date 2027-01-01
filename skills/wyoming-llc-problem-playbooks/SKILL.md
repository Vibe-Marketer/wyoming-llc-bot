---
name: wyoming-llc-problem-playbooks
description: >-
  Use when a Wyoming LLC has a problem or change to handle: missed annual
  report, administrative dissolution and reinstatement, registered agent
  resigned, address change, adding or removing members, member death or
  transfer, name change, moving in or out of Wyoming, dissolution, or a good
  standing certificate.
---
# Problem playbooks

Load the `wyoming-llc-expert` skill for the safety rules. Wyoming fees are from the fee schedule effective July 1, 2026 (https://sos.wyo.gov/Business/Docs/BusinessFees.pdf). Forms and statutes were verified Nov 15, 2026. **Every playbook ends at the same stop: draft and explain, then wait for the owner's explicit approval in chat before anything is filed, paid, signed, or sent.** Start every playbook by reading the live WyoBiz record (https://wyobiz.wyo.gov/Business/FilingSearch.aspx).

Most WY paper forms say "Please mail with payment ... This form cannot be accepted via email" and take up to 15 business days. Paid expedite ($700 next day / $1,400 same day) is possible for paper-only filings, by email with a prepaid PAD account or in person (https://sos.wyo.gov/Business/Docs/HowToRequestAnExpeditedFiling.pdf).

---

## 1. Missed annual report / delinquent
- **Timeline:**
  - The report is due the 1st of the anniversary month (W.S. 17-29-209).
  - The LLC is **delinquent on the 2nd day of the following month**.
  - It's **administratively dissolved if the report isn't filed within 60 days** of the due date (FAQ: https://sos.wyo.gov/faqs.aspx?root=BUS; W.S. 17-29-705(b)).
- **While still active (delinquent):**
  1. File the report now through the Annual Report Wizard (https://wyobiz.wyo.gov/Business/AnnualReport.aspx). Visa or Mastercard; the processor adds a convenience fee. Not available online if the tax is over $500.
  2. License tax: $60, or $0.0002 × WY assets, whichever is greater. Worksheet: https://sos.wyo.gov/Forms/Business/General/ARWorksheet.pdf
  3. Check that standing shows Good again.
- **Prevention:** set up the annual report reminder (`wyoming-llc-routines` skill). The SOS also emails reminders 60, 30, and 10 days before the due date.

## 2. Administratively dissolved → reinstatement
- **Window:** within **2 years** of the dissolution. The name is held during that window. After 2 years, form a new LLC (W.S. 17-29-705(a)-(b)).
- **Dissolved for not filing the annual report or paying the tax:**
  - Pay every delinquent report and its tax plus a **$100** reinstatement fee.
  - If there are no other problems, file **online**: https://wyobiz.wyo.gov/Business/Reinstatement.aspx
  - Otherwise use the paper form: https://sos.wyo.gov/Forms/Business/LLC/LLC-CertificateReinstatement.pdf
  - Reinstatement **relates back** to the dissolution date, as if it never happened (17-29-705(b)).
- **Dissolved for having no registered agent:**
  - **Paper only.** Total **$350**: the $100 fee plus the **$250 statutory penalty** (17-29-705(a)).
  - Also file the Appointment of New RA and the Consent ($5).
- **After reinstating:**
  - Download a new good standing certificate.
  - Tell the bank and any home-state registration, since some states revoke a foreign registration when the home-state entity dissolves.
  - Run the record watch until it shows Active.
- **More than 2 years:** form a new LLC (with a new name if the old one has been taken), transfer assets and contracts, and talk to an attorney and CPA about the gap period.

## 3. Registered agent resigned
- **Rules:**
  - The agent must notify the LLC **at least 30 days before** filing its resignation (W.S. 17-28-103(a)).
  - Once it's filed with no successor, the LLC has **30 days** to file a statement of change (17-28-103(b)). Service of process goes to the SOS in the meantime (17-28-103(e)).
  - The SOS marks the LLC delinquent (17-28-103(f)). If it isn't fixed **within 60 days** of the SOS notice, the LLC is forfeited and dissolved (17-29-705(a)).
- **Steps:**
  1. Choose a new agent (see `wyoming-llc-registered-agents` skill) and get its signed consent (https://sos.wyo.gov/Forms/RA/RAConsent.pdf).
  2. File the Appointment of New Registered Agent and Office ($5, by mail; https://sos.wyo.gov/Forms/RA/AppointmentofNewRA.pdf). If the record already shows the agent gone, list "No Agent/No Office" as the former agent (form item 2).
  3. Consider paying to expedite if the 60-day deadline is close.
  4. If the LLC was already dissolved, follow playbook 2 (the $350 path).

## 4. Address or email change
- **Principal or mailing address, phone, or email:** use the SOS **Update Form** (https://sos.wyo.gov/Forms/Business/General/UpdateForm.pdf). Submit it by **email to SOSRequest@wyo.gov** or by mail. No fee is listed on the form.
  - The LLC must keep its email current (W.S. 17-28-102(d), 17-28-101(e)).
  - You can also update the principal address on the next annual report.
- **Registered office or agent:** use the Appointment of New RA form instead (playbook 3; `wyoming-llc-registered-agents` skill section 4).
- **Also update:** the IRS (**Form 8822-B**, within 60 days of a change in responsible party or address; https://www.irs.gov/forms-pubs/about-form-8822-b), the bank, home-state registrations, and licenses.

## 5. Adding or removing members
- The **operating agreement controls.** Without one, a new member needs **the consent of all members** (W.S. 17-29-401(d)).
- WY filings don't list members, so **no SOS filing is usually needed**. The internal paperwork is what matters.
- **Adding a member:**
  1. A written consent of the members ("Written consent of members" template in the `wyoming-llc-templates` skill).
  2. A membership interest assignment ("Membership interest assignment" template in the `wyoming-llc-templates` skill), or a new issuance with its contribution.
  3. An amended operating agreement and member schedule.
- **Removing a member:** withdrawal, buyout, or expulsion as the operating agreement allows.
  - A person can dissociate at any time; it's **wrongful** only if it breaches the agreement (17-29-601).
  - Settle the buyout price and payment terms, and get a release.
- **Tax effects (see a CPA):**
  - Going from 1 member to 2 turns a disregarded entity into a partnership: a new 1065 filing, and possibly a new EIN (RV, ask a CPA; https://www.irs.gov/businesses/small-businesses-self-employed/when-to-get-a-new-ein).
  - Going from 2 members to 1 ends the partnership: file a final 1065.
  - With an S-corp election, every new owner must be eligible.
- **Banks:** update the beneficial owners and signers on file.

## 6. Member death or transfer of interest
- **Transfer:** transferring a "transferable interest" is allowed. **By itself it gives only economic rights** (distributions), not management or information rights, unless the members admit the transferee as a member (W.S. 17-29-502). Use the "Membership interest assignment" template in the `wyoming-llc-templates` skill.
- **Death of a member:**
  - The personal representative can use the transferee's rights, and a member's information rights for settling the estate (17-29-504).
  - Death **dissociates** the member (17-29-602).
  - **Single-member LLC:** if it has **no members for 90 consecutive days**, it dissolves (17-29-701(a)(iii)). Within those 90 days, the last member's legal representative can designate a new member who consents (17-29-401(d)).
  - **Act quickly.** Get the death certificate and letters testamentary, and a member consent or the representative's designation. Then update the bank, IRS responsible party (Form 8822-B), and the agent's communications contact.
- **Prevention:** add successor-member, transfer-on-death, and buy-sell clauses in the operating agreement. Estate attorney advised.

## 7. Name change / amendment
1. Check that the new name is available on WyoBiz and meets W.S. 17-29-108.
2. File **Articles of Amendment, $60**, paper, by mail (https://sos.wyo.gov/Forms/Business/LLC/LLC-Amendment.pdf). Give the **article number** being amended. That's the number in the original articles, *not* the filing ID; if you're adding an article, use the next number in sequence.
3. **Fixing an error** in a filed document instead: use a Statement of Correction, $60 (https://sos.wyo.gov/Forms/Business/LLC/LLC-StatementCorrection.pdf).
4. **After the change is approved:**
   - Tell the IRS of the name change. A single-member LLC writes a signed letter to the IRS address where it files; a partnership or corporation checks the name-change box on its current-year return, or sends a letter if that's already filed. A name change usually doesn't need a new EIN (https://www.irs.gov/businesses/business-name-change).
   - Update the bank, licenses, contracts, and home-state foreign registrations (each state has its own amendment, e.g., NY $60, PA $250).
5. **Converting to a close LLC or DAO LLC** is also done by amendment (W.S. 17-25; 17-31-104(b)).

## 8. Converting or domesticating, in or out
- **Into WY:**
  - From another US state: **Articles of Domestication**, $100, by mail (W.S. 17-29-1012; https://sos.wyo.gov/Forms/Business/FLLC/FLLC-ArticlesDomestication.pdf).
  - From another country: **Articles of Continuance**, $100 (17-29-1010; https://sos.wyo.gov/Forms/Business/FLLC/FLLC-ArticlesContinuance.pdf).
  - The old jurisdiction must allow the move out. Withdraw or cancel there.
- **Out of WY:** **Application for Certificate of Transfer**, **$60**, mail only (W.S. 17-29-1011; https://sos.wyo.gov/Forms/Business/LLC/LLC-CertificateTransfer.pdf).
  - Attach the member resolution approving the transfer.
  - Give the receiving state and its officer.
  - **Keep a WY agent for at least 1 year** after the transfer.
  - The LLC surrenders its WY certificate when the transfer takes effect.
- **Changing entity type** (for example, LLC to corporation): a conversion, with a fee equal to the new entity's formation fee (W.S. 17-26-101(h)) (RV: confirm the procedure with the SOS).
- **Tax:** a domestication usually keeps the same EIN and tax status, but confirm with a CPA. File final and initial state returns as needed.

## 9. Dissolution and winding up (closing properly)
1. **Decide:** by consent of all members, or whatever the operating agreement provides (W.S. 17-29-701). Record it in a written consent (see the `wyoming-llc-templates` skill).
2. **Wind up** (17-29-702):
   - Finish or assign contracts, collect receivables, and sell assets.
   - **Pay or provide for creditors.** For known claims, the LLC may send notice giving at least **120 days** to submit a claim (17-29-703). Then distribute the remainder to members.
3. **The WY LLC must be active and in good standing to dissolve.** Catch up any annual reports first; reinstate if needed.
4. File **Articles of Dissolution, $60**, mail only (https://sos.wyo.gov/Forms/Business/LLC/LLC-ArticlesDissolution.pdf). The form certifies that winding up is complete.
5. **Final federal and state taxes:**
   - Final 1065, 1120-S, or 1120 (check "final return"), or the final Schedule C.
   - Final payroll returns (941/940 marked final) and W-2s.
   - Final 1099s.
   - Close the IRS business account (letter to the IRS; RV: https://www.irs.gov/businesses/small-businesses-self-employed/closing-a-business).
6. **Close foreign registrations** in every other state (`wyoming-llc-foreign-qualification` skill section 7), plus final state returns:
   - CA: final Form 568, then cancel with the SOS
   - TX: final franchise report within 60 days of leaving Texas (https://comptroller.texas.gov/taxes/franchise/)
7. **Close the rest:** sales tax permits, licenses, and bank accounts. Cancel the agent and address services **after** the Articles of Dissolution are filed. Keep records for at least 7 years (RV: a CPA practice norm).
8. Checklist: the "Dissolution checklist" template in the `wyoming-llc-templates` skill.
- **Don't just let it lapse.** Administrative dissolution leaves fees, penalties, and open state tax accounts behind (for example, CA's $800 a year keeps accruing while the LLC is registered there).

## 10. Certificate of good standing
- **Free, instant:** https://wyobiz.wyo.gov/Business/ViewCertificate.aspx. Search the LLC and download the PDF; most banks and states accept it.
- **Certified Certificate of Existence/Good Standing:** **$20**; certified copies $10 for up to 10 pages. Request it with https://sos.wyo.gov/Forms/Business/General/CertifiedCopy-CertificateRequest.pdf by email to SOSRequest@wyo.gov (prepaid account) or by mail.
- **Apostille / authentication** for use abroad: the SOS Apostille/Authentication form (https://sos.wyo.gov/Services/Authentication.aspx) (RV: fee).
- **If standing isn't "Good":** fix the cause first (annual report: playbook 1; agent: playbook 3).
