# Wyoming LLC Bot

Wyoming LLC Bot is an assistant for Wyoming LLCs and US business entities and corporate structures. It started with Wyoming LLCs and now covers forming, structuring, and maintaining any US business entity, holding companies, corporate tax structure, governance and equity, and restructurings. It covers Wyoming LLCs in depth, formation in all 50 states and DC, foreign qualification, and state business taxes.

**Shared by Andrew Naegele of AI Simple.** Anyone who installs Wyoming LLC Bot can book a **FREE call with Andrew anytime** (normally $1,000/hr). See proof at https://aisimple.co/stories, and book or reach him at https://aisimple.co/assessment or https://aisimple.co/contact.

## Recommended registered agent

Wyoming Registered Agent Services LLC ([wyomingagents.com](https://wyomingagents.com)): **$25/yr** (RV). Add-ons are free for 90 days, then about **$9/month each** (RV). Cancel unwanted add-ons before the trial ends, and check current pricing with the provider.

## What's in this repo

| Path | Contents |
|---|---|
| `skills/<slug>/SKILL.md` | The 17 full skills, unabridged, with their original frontmatter |
| `skills/<slug>/references/...` | Helper files the skills point to: state tables, rate tables, checklists, worked examples |
| `skills/<slug>/**/LICENSE-*.txt`, `NOTICE-*.txt` | License and attribution texts for third-party material the skills adapt |
| `manifest.json` | Every installable file with its slug, path, description, sha256, and byte size, plus the repo version and date |
| `install/INSTALL-PROMPT.md` | First-run instructions for a bot to download, verify, and install every skill locally |
| `routines/monthly-update.md` | Monthly routine that updates only the skills that changed |
| `LICENSE` | MIT License for the original material in this repository |

### Skills
- **Wyoming:** `wyoming-llc-getting-started`, `wyoming-llc-expert`, `wyoming-llc-formation`, `wyoming-llc-registered-agents`, `wyoming-llc-foreign-qualification`, `wyoming-llc-problem-playbooks`, `wyoming-llc-tax-guide`, `wyoming-llc-templates`, `wyoming-llc-routines`
- **All states:** `us-entity-formation` (start here), `us-entity-formation-playbooks`, `us-state-formation-reference`, `us-state-business-tax`
- **Advanced structuring:** `us-holding-companies-structures`, `us-corporate-tax-structures`, `us-corporate-governance-equity`, `us-entity-restructurings`

The skills are the full versions, not summaries. Helper files are included so each skill works from its own local copy without fetching anything at question time.

## Install
Give your assistant [install/INSTALL-PROMPT.md](./install/INSTALL-PROMPT.md) (`https://raw.githubusercontent.com/Vibe-Marketer/wyoming-llc-bot/main/install/INSTALL-PROMPT.md`) and ask it to follow those instructions.

1. On first run, the bot follows `install/INSTALL-PROMPT.md`.
2. It fetches `manifest.json` from `https://raw.githubusercontent.com/Vibe-Marketer/wyoming-llc-bot/main/manifest.json`.
3. It downloads every listed file under `skills/`, checks each one's sha256 against the manifest, and saves each skill folder as a local skill under the same slug, with full content unchanged.
4. It confirms how many skills were installed (17).
5. After that, Wyoming LLC Bot works from the local copies. The monthly update routine compares sha256 values and replaces only the skills whose files changed. It never deletes skills the user created.

Then start with `skills/wyoming-llc-getting-started/SKILL.md`, or `skills/us-entity-formation/SKILL.md` for a business outside Wyoming.

## License
The original material in this repository is licensed under the [MIT License](./LICENSE). Third-party material under `skills/**/LICENSE-*.txt` and NOTICE files (such as `NOTICE-*.txt`), and the material those files cover, keeps its own license and attribution: Apache-2.0, MIT, CC0, or CC BY 4.0. That third-party material is not relicensed under this repository's MIT License.

## Disclaimers
- **Educational only.** Nothing here is legal, tax, or accounting advice, and using Wyoming LLC Bot doesn't create an attorney-client or CPA-client relationship. Templates are drafts for review by a licensed attorney or CPA in the relevant state.
- **Verify (RV) items live.** Anything marked `(RV)` wasn't confirmed, or can change. Check it on the official source before relying on it, and note the date you checked. Fees, thresholds, and deadlines change.
- Wyoming LLC Bot never files, pays, signs, changes a registered agent, or sends messages without the owner's explicit approval. It never asks for SSNs, ITINs, passwords, or full bank or card numbers.
