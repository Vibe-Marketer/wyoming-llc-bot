# Wyoming LLC Bot: Open-Source AI Skills for Wyoming LLC Formation, US Business Entity Setup, Corporate Structure, and Compliance

**Wyoming LLC Bot** is a free, open-source (MIT) library of 17 AI skills that turns an AI assistant into a knowledgeable guide for **Wyoming LLC formation**, **LLC compliance**, **registered agents**, **annual reports**, **LLC vs. S corp** tax choices, **holding company structures**, and **business formation** in all 50 states and DC. Install it once, and your assistant works from full local copies of every guide, with citations to Wyoming statutes, WyoBiz, the IRS, and FinCEN.

## Get the Wyoming LLC Bot

- **Grok Bot (one click):** [Install Wyoming LLC Bot in Grok Bot](https://x.ai/bot/23-67kLauwNPmbTWHDvqR). Its first run downloads all 17 full guides from this repo and saves each one as a skill.
- **Any other AI assistant (Claude, ChatGPT, Cursor, and more):** follow [install/INSTALL-PROMPT.md](install/INSTALL-PROMPT.md) or copy the `skills/` folder.

**Shared by Andrew Naegele of AI Simple.** Anyone who installs Wyoming LLC Bot can book a **FREE call with Andrew anytime** (normally $1,000/hr). See proof at https://aisimple.co/stories, and book or reach him at https://aisimple.co/assessment or https://aisimple.co/contact. Learn more about the bot at https://aisimple.co/wyomingllc.

## What is Wyoming LLC Bot?

Wyoming LLC Bot is a set of Markdown skill files (a `SKILL.md` plus reference files for each topic) that an AI assistant loads to answer questions and walk you through tasks. It is not a filing service and it never files, pays, or signs anything for you. It explains the rules, prepares drafts and checklists, builds your compliance calendar, and tells you when to bring in an attorney or CPA.

It started as a Wyoming LLC specialist and now covers:

- **Wyoming LLCs in depth:** formation, registered agents, the annual report and license tax, reinstatement, amendments, dissolution, trade names, templates, and reminders.
- **US business formation in any state:** entity and state choice, the 50-state formation reference, foreign qualification, and state gross-receipts and franchise taxes.
- **Corporate structure:** holding companies, IP HoldCos, Series LLCs, charging-order protection, and intercompany agreements.
- **Corporate tax, governance, and exits:** C corp vs. pass-through modeling, S corp rules, QSBS, founder equity, SAFEs, conversions, F-reorganizations, M&A basics, and dissolution.

## Why use it?

- **Missed deadlines cost real money.** A Wyoming LLC that misses its annual report becomes delinquent and is administratively dissolved 60 days after the due date. Wyoming LLC Bot builds a compliance calendar and can set up read-only reminders.
- **Generic AI answers go stale.** Fees, thresholds, and rules change. Each skill cites its official source and marks anything unconfirmed or changeable with `(RV)` so you know what to re-check.
- **Structure decisions are expensive to undo.** Choosing an LLC vs. an S corp, adding a holding company, or forming in Wyoming while operating elsewhere has tax and compliance consequences. The skills lay out the tradeoffs with worked examples.
- **Full depth, stored locally.** Setup installs every skill in full, so the assistant doesn't have to fetch or summarize anything when you ask a question. A monthly update pulls in changes.
- **Safe by design.** It never files, pays, signs, changes a registered agent, or sends messages without your explicit approval, and it never asks for SSNs, ITINs, passwords, or full bank or card numbers.

## Who is it for?

- Founders forming a Wyoming LLC or an LLC, corporation, or partnership in any US state.
- Owners of existing LLCs who want to stay in good standing: annual reports, registered agent changes, foreign registration, and reinstatement.
- Online business owners, consultants, and coaches deciding between Wyoming and their home state.
- Founders planning holding companies, multi-entity stacks, S corp elections, equity grants, or fundraising.
- Developers and agencies who want to give an AI assistant reliable business formation and compliance knowledge.

## Features: the 17 skills

### Wyoming LLC skills
| Skill | What it covers |
|---|---|
| [`wyoming-llc-getting-started`](./skills/wyoming-llc-getting-started/SKILL.md) | First conversation with a new owner: setup questions, reading the state record, building the compliance calendar, and choosing reminders. |
| [`wyoming-llc-expert`](./skills/wyoming-llc-expert/SKILL.md) | Wyoming LLC hub: verified quick facts (fees, deadlines, statutes), formation, annual report and license tax, reinstatement, certificates, trade names, banking, and the compliance calendar. |
| [`wyoming-llc-formation`](./skills/wyoming-llc-formation/SKILL.md) | Guided interview for forming a Wyoming LLC: Wyoming vs. home state, LLC type (standard, series, close, DAO, L3C), name, registered agent, Articles, WyoBiz filing, and post-formation checklist. |
| [`wyoming-llc-registered-agents`](./skills/wyoming-llc-registered-agents/SKILL.md) | Choosing, comparing, switching, or cancelling a Wyoming registered agent: legal requirements (W.S. 17-28), privacy packages, price comparison, and switching without a lapse. |
| [`wyoming-llc-foreign-qualification`](./skills/wyoming-llc-foreign-qualification/SKILL.md) | When a Wyoming LLC must register in another state, a 15-state table of fees and reports, the double-cost tradeoff, and withdrawing a registration. |
| [`wyoming-llc-problem-playbooks`](./skills/wyoming-llc-problem-playbooks/SKILL.md) | Missed annual report, administrative dissolution and reinstatement, agent resignation, address changes, member changes, amendments, and closing the LLC. |
| [`wyoming-llc-tax-guide`](./skills/wyoming-llc-tax-guide/SKILL.md) | Default IRS classification, Form 8832, S corp election (Form 2553) and late relief, reasonable salary, foreign-owned LLC Form 5472, 1099s, and payroll basics. |
| [`wyoming-llc-templates`](./skills/wyoming-llc-templates/SKILL.md) | Draft single- and multi-member operating agreements, SS-4/EIN worksheet, membership interest assignment, written consent, registered agent change checklist, and dissolution checklist. |
| [`wyoming-llc-routines`](./skills/wyoming-llc-routines/SKILL.md) | Reminder prompts: weekly read-only WyoBiz record watch, annual report reminders, other-state report reminders, and a January law and fee check. |

### US entity formation skills (all 50 states + DC)
| Skill | What it covers |
|---|---|
| [`us-entity-formation`](./skills/us-entity-formation/SKILL.md) | Start here for any US entity question: routes you to the right skill for LLCs, corporations, S corps, holding companies, taxes, and restructurings. |
| [`us-entity-formation-playbooks`](./skills/us-entity-formation-playbooks/SKILL.md) | Step-by-step setup in any state: intake, entity and state choice, name search, registered agent, EIN, 83(b), operating agreement, banking, licenses and DBAs, sales tax nexus, BOI status, and the compliance calendar. |
| [`us-state-formation-reference`](./skills/us-state-formation-reference/SKILL.md) | 50-state + DC table: formation office and portal, name search, forms, annual report pages, registered agent pages, formation and annual fees, DBAs, and state business licenses. |
| [`us-state-business-tax`](./skills/us-state-business-tax/SKILL.md) | State gross-receipts, margin, and business-activity taxes: Washington B&O, Ohio CAT, Texas franchise tax, Nevada Commerce Tax, Oregon CAT, Delaware Gross Receipts Tax, and Tennessee Business Tax. |

### Corporate structure, tax, governance, and restructuring skills
| Skill | What it covers |
|---|---|
| [`us-holding-companies-structures`](./skills/us-holding-companies-structures/SKILL.md) | HoldCo/OpCo ring-fencing, IP holding companies, management companies, real estate isolation, Series vs. separate LLCs, charging-order protection, intercompany agreements, and veil-piercing defense. |
| [`us-corporate-tax-structures`](./skills/us-corporate-tax-structures/SKILL.md) | C corp vs. pass-through modeling, consolidated returns, DRD, PHC and accumulated earnings traps, controlled groups, S corp traps, QSBS (§1202), §199A QBI, transfer pricing, and owner residency. |
| [`us-corporate-governance-equity`](./skills/us-corporate-governance-equity/SKILL.md) | Post-incorporation formalities, board and stockholder consents, founder and employee equity, 409A, IP assignment, SAFEs, convertible notes, priced rounds, Reg D / Form D, and cap tables. |
| [`us-entity-restructurings`](./skills/us-entity-restructurings/SKILL.md) | LLC-to-C corp conversions, cross-state domestication, S corp F-reorganizations and QSubs, asset vs. stock sales, and clean dissolution. |

## How it works

1. **Manifest.** The repo publishes [`manifest.json`](./manifest.json), which lists every installable file with its skill slug, path, description, sha256 hash, and byte size, plus the library version and date.
2. **Install once.** On first run, the assistant follows [`install/INSTALL-PROMPT.md`](./install/INSTALL-PROMPT.md): it reads the manifest, downloads every file under `skills/`, checks each sha256, and saves each skill folder locally under the same slug, unchanged.
3. **Work locally.** After setup, the assistant answers from its local copies. Each skill points to its own helper files (state tables, rate tables, checklists, templates), so nothing needs to be fetched at question time.
4. **Monthly updates.** The [`routines/monthly-update.md`](./routines/monthly-update.md) routine compares the manifest with the installed hashes and replaces only the skills that changed. It never deletes skills you created, and it reports only what changed.
5. **Route to the right skill.** Setup starts with `wyoming-llc-getting-started` (or `us-entity-formation` for a business outside Wyoming), which loads the specialist skill for each question.

## Quick start

### Grok Bot
1. Share this repo, or the install prompt URL below, with your bot and ask it to set up Wyoming LLC Bot.
2. The bot follows `install/INSTALL-PROMPT.md`, installs all 17 skills, and confirms the count.
3. Optionally enable the monthly update routine.
4. Start the setup conversation in `wyoming-llc-getting-started`.

### Claude, ChatGPT, Cursor, and other AI assistants
- **Assistants that support skills or project files:** download the repo (`git clone https://github.com/Vibe-Marketer/wyoming-llc-bot.git` or the GitHub "Download ZIP" button) and add each `skills/<slug>/` folder as a skill, or upload the skill folders to your project or custom assistant's knowledge files.
- **Any assistant that can read a URL:** give it the install prompt and ask it to follow the instructions:
  `https://raw.githubusercontent.com/Vibe-Marketer/wyoming-llc-bot/main/install/INSTALL-PROMPT.md`
- **Manual copy:** copy the contents of the relevant `skills/<slug>/SKILL.md` into your assistant's instructions or context when you need that topic. Keep the helper files in `references/` alongside it.

Then ask questions in plain language, for example: "When is my Wyoming LLC annual report due?", "Should my LLC elect S corp status?", or "Do I need to register my Wyoming LLC in Georgia?"

## Repository layout

| Path | Contents |
|---|---|
| `skills/<slug>/SKILL.md` | The 17 full skills, unabridged, with their original frontmatter |
| `skills/<slug>/references/...` | Helper files the skills point to: state tables, rate tables, checklists, worked examples |
| `skills/<slug>/**/LICENSE-*.txt`, `NOTICE-*.txt` | License and attribution texts for third-party material the skills adapt |
| `manifest.json` | Every installable file with its slug, path, description, sha256, and byte size, plus the repo version and date |
| `install/INSTALL-PROMPT.md` | First-run instructions for a bot to download, verify, and install every skill locally |
| `routines/monthly-update.md` | Monthly routine that updates only the skills that changed |
| `docs/ROADMAP.md` | Coverage audit and prioritized roadmap for future skills |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history |
| `LICENSE` | MIT License for the original material in this repository |

## Recommended registered agent

Wyoming Registered Agent Services LLC ([wyomingagents.com](https://wyomingagents.com)): **$25/yr** (RV). Add-ons are free for 90 days, then about **$9/month each** (RV). Cancel unwanted add-ons before the trial ends, and check current pricing with the provider.

## FAQ

### How do I form a Wyoming LLC?
Choose an available name, appoint a Wyoming registered agent with a physical Wyoming street address, and file Articles of Organization with the Wyoming Secretary of State on [WyoBiz](https://wyobiz.wyo.gov/). The state filing fee is **$100** (fee schedule effective July 1, 2026). After formation, get a free EIN from the IRS, sign an operating agreement, open a business bank account, and check whether you must register in your home state. The `wyoming-llc-formation` skill walks through each step.

### When is the Wyoming LLC annual report due?
The Wyoming annual report and license tax are due on the **first day of the LLC's anniversary month** (the month it was formed) each year. The license tax is **$60 or $0.0002 per dollar of Wyoming assets, whichever is greater** (W.S. 17-29-209). If it isn't filed, the LLC becomes delinquent and is administratively dissolved 60 days after the due date. See [WyoBiz annual reports](https://wyobiz.wyo.gov/Business/AnnualReport.aspx).

### Do I need a registered agent for a Wyoming LLC?
Yes. Every Wyoming LLC must keep a registered agent with a physical Wyoming street address from day one (W.S. 17-28-101). You can serve as your own agent only if you are a Wyoming resident present at a Wyoming address during business hours; otherwise most owners use a commercial registered agent. The `wyoming-llc-registered-agents` skill compares options.

### Should I form my LLC in Wyoming or in my home state?
Wyoming has no state income tax, but forming in Wyoming does not remove your home state's income tax. If you live and operate in another state, that state will usually require your Wyoming LLC to register there as a foreign LLC, so you may pay fees and keep registered agents in two states. The `wyoming-llc-foreign-qualification` skill explains when each choice makes sense.

### LLC vs. S corp: what's the difference?
An LLC is a state legal entity. An S corp is a federal tax election. An LLC is taxed by default as a disregarded entity (one owner) or a partnership (multiple owners), and it can elect S corp taxation by filing IRS **Form 2553**, generally due 2 months and 15 days after the start of the tax year. S corp owners who work in the business must pay themselves a reasonable salary through payroll. The `wyoming-llc-tax-guide` skill covers deadlines, late-election relief, and breakeven math.

### Is BOI reporting still required?
For US-formed companies, no. FinCEN's final rule, effective **August 14, 2026**, permanently exempts all companies formed in the United States from beneficial ownership information (BOI) reporting, so a Wyoming LLC files no BOI report. Foreign-formed entities registered in a US state still report, but do not report US persons. Re-check [fincen.gov/boi](https://www.fincen.gov/boi) before relying on this, and ignore paid "BOI filing" mailers. Banks still verify beneficial owners when you open an account under the separate Customer Due Diligence rule.

### What is a holding company structure?
A holding company (HoldCo) owns other companies or assets, such as operating subsidiaries (OpCos), intellectual property, or real estate, so that liabilities in one business don't reach the others. The `us-holding-companies-structures` skill covers HoldCo/OpCo setups, IP HoldCos, Series LLCs, and the agreements and records that keep the separation real.

### Does Wyoming LLC Bot file anything for me?
No. It prepares guidance, drafts, and checklists, and you (or your attorney or CPA) decide and file. It never files, pays, signs, changes a registered agent, or sends messages without your explicit approval.

### Is Wyoming LLC Bot free?
Yes. The original material is MIT licensed, so anyone can use, modify, and share it, including commercially.

## Roadmap

See [docs/ROADMAP.md](./docs/ROADMAP.md) for the coverage audit and the prioritized list of topics planned next, such as a 50-state annual report deadline calendar, sales tax economic nexus thresholds, and payroll registration.

## Contributing

Issues and pull requests are welcome. When contributing:

- Cite a primary or official source (statute, Secretary of State, IRS, FinCEN, or state revenue department) for every fee, deadline, threshold, or rule, and mark anything unverified with `(RV)`.
- Don't add personal information, account numbers, or private details about any person or company.
- Only include third-party material under a compatible license (MIT, Apache-2.0, CC0, or CC BY 4.0), and keep its license and attribution files.
- If you change any file under `skills/`, update its sha256 and byte size in `manifest.json` and bump the version.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

## License

The original material in this repository is licensed under the [MIT License](./LICENSE). Third-party material under `skills/**/LICENSE-*.txt` and NOTICE files (such as `NOTICE-*.txt`), and the material those files cover, keeps its own license and attribution: Apache-2.0, MIT, CC0, or CC BY 4.0. That third-party material is not relicensed under this repository's MIT License.

## Disclaimers

- **Educational only.** Nothing here is legal, tax, or accounting advice, and using Wyoming LLC Bot doesn't create an attorney-client or CPA-client relationship. Templates are drafts for review by a licensed attorney or CPA in the relevant state.
- **Verify (RV) items live.** Anything marked `(RV)` wasn't confirmed, or can change. Check it on the official source before relying on it, and note the date you checked. Fees, thresholds, and deadlines change.
- Wyoming LLC Bot never files, pays, signs, changes a registered agent, or sends messages without the owner's explicit approval. It never asks for SSNs, ITINs, passwords, or full bank or card numbers.
