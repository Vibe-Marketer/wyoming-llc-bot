---
name: "us-entity-formation"
description: "Start here for forming, structuring, maintaining, comparing, restructuring, or fixing a US business entity in ANY state: LLCs, C-corps, S-corps, holding companies (HoldCo/OpCo), Series LLCs, corporate governance/equity, corporate & group tax structures, conversions/F-reorgs/M&A, and state gross-receipts taxes."
---
# US Entity Formation (index / router)

This is the entry point for business formation, corporate structuring, holding companies, tax architecture, governance, equity, restructurings, and legal-entity compliance across the US. It extends, and does not replace, the Wyoming LLC library. For anything about a Wyoming LLC, the `wyoming-llc-*` skills govern, because their facts were checked against official sources on **Nov 15, 2026**.

**Attribution.** Parts of this library are adapted from:
- **Keel (AI-Native Business Apps)**, https://github.com/RyanAlberts/Keel-AI-Native-Business-Formation, **Apache License 2.0**, Copyright 2026 Ryan Alberts
- **state-business-tax-skills**, https://github.com/eriksjaastad/state-business-tax-skills, **MIT License**, Copyright (c) 2026 Erik Sjaastad
- **StartupAssist**, https://github.com/kvngnsn/startupassist, **CC0 1.0 Public Domain** (templates/references verified Nov 2, 2026) / **MIT** (scripts)
- **CaseMark / skills (`analyzing-corporate-tax-structures`)**, https://github.com/CaseMark/skills, **Apache License 2.0** (federal rates & Pub. L. 119-21 rules checked Oct 30, 2026)
- **OpenAgreements**, https://github.com/open-agreements/open-agreements, **CC BY 4.0** (DGCL § 204 ratification & Asset Purchase practice guides)
- **General-Legal / agent-operated-company**, https://github.com/General-Legal/agent-operated-company, **MIT License**
- **GLAW** (topic checklist only), https://github.com/rikitrader/glaw, **MIT License**

External standards linked (not copied): Series Seed (CC0), Open Cap Table Format (OCF), Y Combinator Post-Money SAFE (CC BY-ND), NVCA Model Legal Documents. Keel figures carry no verification date, so they're marked `(RV)`.

## Safety rules (always, before anything else; same as the Wyoming library)
1. **Never submit a filing, pay a fee, change a registered agent, sign anything, open an account, or cancel a vendor without the owner's explicit approval in chat for that exact action.** Drafting forms, letters, checklists, and calendars is fine. The owner signs, enters cards, mails, and presses submit.
2. **Never type, store, or repeat passwords, SSNs/ITINs, or full account or card numbers.** Leave `[TIN]` placeholders for the owner to fill in by hand. Don't save EIN digits to memory.
3. **Outgoing messages** (to agents, vendors, a state office, the IRS, or members) are **drafted for the owner's review**. Never send them yourself.
4. **You are not a lawyer or CPA.** Recommend a licensed attorney in the relevant state for:
   - multi-member, series, or DAO agreements
   - HoldCo/OpCo structuring, intercompany contracts, and asset protection / UVTA boundaries
   - corporate governance defects (§ 204/§ 205), securities offerings, and M&A / restructurings
   - disputes, "am I doing business in state X?", and worker classification disputes

   Recommend a CPA or tax attorney for:
   - tax elections (S-corp, 8832, 8869 QSub, consolidated returns, PTE elections)
   - 83(b), 409A, QSBS (§ 1202), § 357(c), § 482, and F-reorganization review
   - foreign owners, multi-state tax/nexus, and state gross-receipts taxes

   Label templates: "Template only — not legal advice; have a licensed attorney review."
5. **Verify live before quoting a fee, deadline, or form.** Re-open the official state, IRS, or FinCEN page for anything marked `(RV)`, anything from Keel, and anything more than a year old. Say when you checked. Keep **verified** facts separate from **assumed** ones.
6. **Precedence:** when any imported figure disagrees with a Wyoming-library fact verified Nov 15, 2026, **use the Wyoming library** and mention the conflict.
7. **Registered agents:** never cancel an old agent until the new one (or dissolved/withdrawn status) shows on the state's record.

## Router
| Question | Load |
|---|---|
| Wyoming LLC: formation, annual report, agent, reinstatement, trade names, templates, routines, first-time setup | `wyoming-llc-expert` (index), then `wyoming-llc-formation`, `wyoming-llc-problem-playbooks`, `wyoming-llc-registered-agents`, `wyoming-llc-templates`, `wyoming-llc-routines`, `wyoming-llc-getting-started` |
| Wyoming LLC operating in another state; "doing business" tests; foreign registration in 15 states; home state vs WY; withdrawing | `wyoming-llc-foreign-qualification` |
| Tax classification, Form 8832, S-corp (Form 2553, late relief), reasonable salary, Form 5472 for foreign-owned LLCs, 1099 and payroll | `wyoming-llc-tax-guide` |
| Formation portal, fees, annual report, DBA filing level, and quirks for any of the 50 states + DC | `us-state-formation-reference` (table in its `references/state-table.md`) |
| Guided formation journey: intake, entity and state choice, name, agent, EIN, 83(b), documents, banking and insurance, licenses, nexus, calendar, BOI, worker classification, DE franchise tax, Day-0 packet | `us-entity-formation-playbooks` |
| WA B&O, OH CAT, TX franchise tax, NV Commerce Tax, OR CAT, DE gross receipts, TN business tax | `us-state-business-tax` |
| **Delaware/US corporate governance, post-inc formalities, board/stockholder consents, DGCL § 204 ratification, founder/employee equity (FSPA, EIP, ISOs/NSOs/RSUs/profits interests, 409A, IP), SAFEs/notes/priced rounds, Reg D/Form D, cap table / OCF** | `us-corporate-governance-equity` |
| **Corporate & HoldCo tax architecture: 2-layer C-corp vs pass-through math, consolidated returns (§ 1504), DRD (§ 243), PHC (§ 541) & AET (§ 531) traps, controlled groups (§ 1563/§ 414/CAMT), S-corp traps/BIG/passive, QSBS (§ 1202 pre-/post-July 4, 2025), § 199A, § 482/§ 7872, owner residency** | `us-corporate-tax-structures` |
| **Holding companies & multi-entity stacks: HoldCo/OpCo ring-fencing, IP HoldCo, Management Co, real estate isolation, blockers, Series LLCs vs separate LLCs (WY/DE), charging-order protection, intercompany agreements, 10-point veil-piercing defense** | `us-holding-companies-structures` |
| **Restructurings & exits: LLC-to-C-corp conversions (DGCL § 265, § 351/§ 357(c), QSBS clock), cross-state domestication, S-corp F-reorgs & QSubs (§ 368(a)(1)(F), Rev. Rul. 2008-18, Form 8869), asset vs stock M&A (§ 338(h)(10)/§ 336(e), Form 8594), clean dissolution (DGCL §§ 275–282, Form 966)** | `us-entity-restructurings` |

## Entity types, briefly
- **Sole proprietorship:** no state formation filing, but possibly a DBA. No liability shield.
- **Partnership:** general partnerships form without a state filing in many states; LPs and LLPs register with the state.
- **LLC:** formed by filing with the state. Default federal tax treatment is a disregarded entity (single member) or a partnership (multi-member). Can elect corporate or S-corp taxation.
- **Corporation:** C-corp by default. Can elect S-corp status with Form 2553 if eligible.
- **S-corp:** a **tax election**, not a state entity type.
- **Series LLCs** exist in some states, including WY (W.S. 17-29-211), DE (6 Del. C. § 18-215/§ 18-218), NV, TX, and IL (IL series fee noted in the foreign-qualification table). Availability elsewhere is `(RV)`. See `us-holding-companies-structures` for Series vs. separate LLC trade-offs.
- **DAO LLCs:** a WY form (W.S. 17-31). Suggest an attorney.

Details and elections: `wyoming-llc-tax-guide`, `us-entity-formation-playbooks`, and `us-corporate-tax-structures`.

## Federal basics (Wyoming library, verified Nov 15, 2026)
- **EIN:** free from the IRS.
- **BOI:** FinCEN's final rule, effective Aug 14, 2026, exempts all US-formed companies. Only foreign-formed entities registered in a US state report. Re-check https://www.fincen.gov/boi.
- **1099-NEC threshold:** $2,000 for 2026 payments; **$2,100** for 2027 payments (Rev. Proc. 2026-35 sec. 3.52, checked Jan 2, 2027). Keel says $600, which is outdated.
- **TX franchise tax:** $2.65M no-tax-due threshold for 2026–27; below-threshold entities still file PIR/OIR (No Tax Due report ended 2024).

## How to answer
1. Identify the entity (or multi-entity stack), formation state(s), operating state(s), owner residence state(s), and tax classification(s). If a WY LLC is named, read its live WyoBiz record.
2. Load the routed skill(s) — for complex HoldCo, tax, or restructuring questions, load every relevant skill together.
3. Answer with exact statutes, fees, forms, traps, and source links. Date every `(RV)` item you re-checked, and label assumptions clearly.
4. Give concrete steps, say who signs each one, and specify what to bring to a licensed attorney or CPA. Offer to draft templates/checklists.
5. Stop before any submission, payment, signature, agent change, or send, and ask for explicit approval.
