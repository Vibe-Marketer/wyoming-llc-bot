---
name: wyoming-llc-formation
description: >-
  Use when someone wants to form a new Wyoming LLC or is deciding whether to:
  guided interview covering Wyoming vs home state, LLC type (standard, series,
  close, DAO, L3C), members, management, name, registered agent, organizer,
  Articles fields, WyoBiz filing steps, and the post-formation checklist.
---
# Forming a Wyoming LLC: guided interview

Facts checked against official sources on Nov 15, 2026; each source is inline. Items marked (RV) could not be confirmed on an official page; re-verify them live before relying on them. Load the `wyoming-llc-expert` skill for the safety rules and core facts.

**Ground rules:** draft and explain freely. Never submit the filing, enter payment, or sign for the owner. The owner files on WyoBiz themselves, or approves each step in chat. Never type passwords. Recommend attorney review for anything beyond a simple single-member LLC.

---

## Step 1: Should this be a Wyoming LLC at all?
Ask first: **"Where do you live, and where will the business actually operate?"**
- If the owner lives and works in one other state, that state will usually require a foreign registration anyway, so they pay both states' fees and keep two registered agents. See **`wyoming-llc-foreign-qualification` skill**, "When forming in your home state is smarter."
- A WY LLC fits best when the owner lives in WY, operates mostly online with no physical presence anywhere else, holds assets such as real estate or IP in WY, is a non-US owner, or values WY's privacy and charging-order protections enough to pay for two states.
- Say plainly: WY has no state income tax (https://revenue.wyo.gov/), but forming in WY **does not** remove the owner's home-state income tax.

## Step 2: Which type?
Ask: "Will there be different asset pools, a closely held family business, or on-chain governance?"

| Type | Use when | Key rules | Filing / fee |
|---|---|---|---|
| **Standard LLC** | Most businesses | Member-managed by default (W.S. 17-29-407(a)) | Articles of Organization, $100, online or paper: https://sos.wyo.gov/Forms/Business/LLC/LLC-ArticlesOrganization.pdf |
| **Series LLC** | Separate liability pools inside one LLC, e.g. several rental properties | Each series is shielded only if records and assets are kept separate and the articles give notice (W.S. 17-29-211). Banks, lenders and other states may not respect series. Attorney strongly advised. | Series articles, $100 + **$10 per series**: https://sos.wyo.gov/Forms/Business/LLC/SeriesLLC-ArticlesofOrganization.pdf |
| **Close LLC** | Family or closely held business that wants transfer and withdrawal limits | The articles elect close status (Articles item 2). Restrictions on withdrawal and transfer apply, and a conspicuous notice must appear (W.S. 17-25-101 to -108). Member-managed unless the articles provide for managers. | Same Articles form, check item 2, $100 |
| **DAO LLC** | Organization governed by smart contracts | Name must include "DAO", "LAO" or "DAO LLC" (W.S. 17-31-104(d)). The articles must state how it's managed, including how much is algorithmic (17-31-104(e)), and give a **publicly available identifier of each smart contract**. If that's missing at filing, it must be supplied within **30 days or the SOS dissolves it** (17-31-105(e), 17-31-106(b)). It **dissolves automatically if it approves no proposals and takes no action for 1 year** (17-31-114(a)(iv)). Attorney required in practice. | DAO articles, $100: https://sos.wyo.gov/Forms/Business/LLC/DAOLLC-ArticlesOrganization.pdf |
| **Low-profit LLC (L3C)** | Charitable-purpose business | Name uses "L3C" (W.S. 17-29-108) | Standard articles |

Statutes: https://wyoleg.gov/statutes/compress/title17.pdf (ch. 25 close LLC, ch. 29 LLC Act, ch. 31 DAO).

## Step 3: Single-member or multi-member?
- **Single-member:** by default the IRS ignores the LLC (a "disregarded entity") and income goes on the owner's return. See `wyoming-llc-tax-guide` skill. Use the "Single-member operating agreement" template in the `wyoming-llc-templates` skill.
- **Multi-member:** by default it's taxed as a partnership (Form 1065 and K-1s). You need a real operating agreement covering capital, percentages, votes, buyouts, and death or divorce. Use the "Multi-member operating agreement" template in the `wyoming-llc-templates` skill, and have an **attorney review it**.
- **Married couples:** a couple in a community-property state may be able to treat the LLC as single-member; WY isn't one. Ask a CPA.
- **Succession:** if a single-member LLC's owner dies and no one is designated as a member within 90 days, the LLC dissolves (W.S. 17-29-701(a)(iii), 17-29-401(d)). Put a successor clause in the operating agreement.

## Step 4: Member-managed or manager-managed?
- **Member-managed** is the default. Every member can act for the LLC. Good for one owner or a few active owners.
- **Manager-managed** must be stated in the articles or operating agreement using the words "manager-managed", "managed by managers", or "vested in managers" (W.S. 17-29-407(a)). Good for passive investors, outside managers, or more privacy in contracts.
- The WY Articles form doesn't ask for members or managers, so neither choice puts names on the public filing.

## Step 5: Name
1. Search WyoBiz: https://wyobiz.wyo.gov/Business/FilingSearch.aspx. Use "Contains", and leave out "LLC" and punctuation.
2. Rules (W.S. 17-29-108): the name must end with "Limited Liability Company", "LLC", "L.L.C.", "Limited Company", "LC", "L.C.", "Ltd. Liability Company", "Ltd. Liability Co.", or "Limited Liability Co.". It must be distinguishable on SOS records, can't imply it's a corporation, and can't imply a purpose outside its articles. Restricted words such as "bank" or "trust company" need agency approval.
3. Also check the USPTO trademark search (https://www.uspto.gov) and the home-state business registry. A WY filing gives no trademark rights.
4. Optional reservation: 120 days (W.S. 17-29-109), **$60**, paper and mail only: https://sos.wyo.gov/Forms/Business/General/LLC/LLC-NameReservation.pdf

## Step 6: Registered agent (RA)
- It's required from day one: a physical WY street address where someone is present in business hours, plus an email address (W.S. 17-28-101(a), (e)). No drop boxes.
- Choices: the owner (only if a WY resident who is present at a WY address in business hours), a friend (who must also be a WY resident), or a commercial RA. Compare in the **`wyoming-llc-registered-agents` skill**.
- The RA must sign the **Consent to Appointment** (page 3 of the Articles PDF). Online, WyoBiz handles consent when you pick a commercial agent from its list (RV: exact screen).

## Step 7: Organizer
- The organizer signs and files the articles (W.S. 17-29-201(a)) and doesn't have to be a member (17-29-401(a)). The organizer's name is public.
- For privacy, a formation service can serve as organizer and then assign its rights to the members. Get a signed organizer's resignation and assignment for the company records (adapt the "Written consent of members" template in the `wyoming-llc-templates` skill).

## Step 8: Articles of Organization fields (official form)
From https://sos.wyo.gov/Forms/Business/LLC/LLC-ArticlesOrganization.pdf (form rev. June 2021):
1. LLC name
2. Close LLC election (yes/no)
3. RA name and physical WY address (a PO Box is allowed only in addition)
4. Mailing address
5. Principal office address. This is public; use a real business or virtual address, not a home, if privacy matters.
6. Certification: consent to electronic service of process at the required email (W.S. 17-28-104(e))
- Organizer signature, printed name, contact person, phone, **required email**
- Attached: the RA's Consent to Appointment
- Fee **$100** (fee schedule eff. July 1, 2026: https://sos.wyo.gov/Business/Docs/BusinessFees.pdf). Visa or Mastercard online only; check or money order on paper.

## Step 9: Filing on WyoBiz (owner does it)
1. Go to https://wyobiz.wyo.gov/Business/Default.aspx and choose the option to form a new business, then Limited Liability Company. The SOS calls this "File Your Wyoming LLC, Profit or Nonprofit Online" (https://sos.wyo.gov/Business/OnlineBusinessServices.aspx).
2. Accept the terms, enter the name, and fix any conflict it flags.
3. Enter the RA, either picked from the commercial agent list or typed in, then the mailing and principal addresses, the organizer, and the email.
4. Review every field against your Step 8 draft. Typos cost a **$60 amendment**.
5. Pay by Visa or Mastercard; the payment processor adds a convenience fee. **Stop here unless the owner has approved this exact filing in chat; the owner enters the card.**
6. Filed online, the LLC is **active immediately** (FAQ, https://sos.wyo.gov/faqs.aspx?root=BUS). Download the filed articles and the free good standing certificate (https://wyobiz.wyo.gov/Business/ViewCertificate.aspx).
(RV: exact WyoBiz screen order and labels; walk through it live with the owner.)
- Paper alternative: mail the form with a check, up to 15 business days. Formation **can't be expedited**, because it's available online (https://sos.wyo.gov/Business/Docs/HowToRequestAnExpeditedFiling.pdf).

## Step 10: Post-formation checklist
| # | Task | Notes / source |
|---|---|---|
| 1 | **EIN** | Free from the IRS; never pay a website for one. Online if the responsible party has an SSN or ITIN; otherwise Form SS-4 by fax or mail (see the "SS-4 / EIN prep worksheet" template in the `wyoming-llc-templates` skill). https://www.irs.gov/businesses/small-businesses-self-employed/get-an-employer-identification-number. A single-member LLC with no employees or excise tax technically doesn't need one, but banks usually want one (https://www.irs.gov/businesses/small-businesses-self-employed/single-member-limited-liability-companies). |
| 2 | **Operating agreement** | Signed, written, kept with the company records. It can be oral or implied (W.S. 17-29-102), but banks want a written one. Templates in the `wyoming-llc-templates` skill. |
| 3 | **Organizer hand-off** | If a service organized the LLC, get its resignation and assignment to the members. |
| 4 | **Bank account** | Articles, EIN notice (CP 575 or Letter 147C), operating agreement, IDs. The bank verifies 25%+ owners under the FinCEN CDD rule (31 CFR 1010.230). Never commingle funds (W.S. 17-29-304(c)). |
| 5 | **Tax setup** | Decide default treatment versus an S-corp election (Form 2553 is due 2 months and 15 days into the year). See `wyoming-llc-tax-guide` skill. Foreign owners: Form 5472 + pro forma 1120 every year. |
| 6 | **Home-state registration** | If the LLC is "doing business" in another state, register there. See `wyoming-llc-foreign-qualification` skill. |
| 7 | **BOI** | **Not required** for US-formed LLCs (FinCEN final rule, effective Aug 14, 2026: https://www.fincen.gov/boi). Ignore paid "BOI filing" mailers. |
| 8 | **Licenses and sales tax** | WY Dept. of Revenue for sales/use tax (https://revenue.wyo.gov/), plus local and home-state licenses (RV, depends on the business). |
| 9 | **Calendar** | WY annual report due the 1st of the formation month every year (W.S. 17-29-209). The RA renewal date. Home-state reports. Federal returns. Use the calendar template in `wyoming-llc-expert` skill section 13 and the routines in `wyoming-llc-routines` skill. |
| 10 | **Records** | Keep the articles, operating agreement, EIN letter, minutes and consents, and annual reports. Keep 3 years of books supporting the asset figure on the annual report (W.S. 17-29-209(e)). |
| 11 | **Trade name (optional)** | WY DBA $100, 10-year term (fee schedule; TN form). |

## When to hire a Wyoming attorney (say so plainly)
- Multi-member LLCs: capital, vesting, buy-sell terms, deadlock, death or divorce.
- Series or DAO LLCs, or asset-protection planning.
- Foreign (non-US) owners: banking, tax treaties, ITIN, Form 5472.
- Regulated businesses: securities, crypto, lending, cannabis, professional services.
- Converting or merging an existing company into WY, or any lawsuit, creditor, or dispute.
- Anything where the owner says "I want to hide assets" or "avoid taxes". Explain the law's limits (fraud overrides the shield; W.S. 17-29-304(c)) and refer them out.
