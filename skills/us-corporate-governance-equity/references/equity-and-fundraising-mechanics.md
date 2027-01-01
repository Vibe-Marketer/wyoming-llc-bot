# Equity, Fundraising Math & Cap Table Mechanics

*Adapted from StartupAssist (CC0, verified Nov 2, 2026) and Open Cap Table Format (OCF) principles. Educational/reference only — not legal or tax advice.*

## 1. Worked YC Post-Money SAFE Dilution Math
Under the standard YC Post-Money Valuation Cap SAFE, each SAFE holder's ownership percentage is fixed **prior to the priced round's new money and new option pool expansion**:

`SAFE Ownership % = SAFE Investment Amount / Post-Money Valuation Cap`

**Example — Stacking Trap:**
- Founders hold 10,000,000 common shares (100% pre-SAFE).
- SAFE #1: $500,000 at $5,000,000 post-money cap -> **10.00%**
- SAFE #2: $1,000,000 at $10,000,000 post-money cap -> **10.00%**
- **Total SAFE ownership before Series A:** `10% + 10% = 20.00%` (Founders drop to **80.00%** *before* Series A even starts).
- Now Series A invests **$3,000,000 at a $12,000,000 pre-money ($15,000,000 post-money) valuation**, requiring a **10% post-money unallocated option pool** created pre-money:
  - Series A investors get: `$3M / $15M = 20.00%`
  - Unallocated option pool increase: `10.00%`
  - Under the YC Post-Money SAFE, Company Capitalization includes the *existing* option pool and *converting SAFEs*, and excludes the *Series A new money* AND the *Series A option pool increase*.
  - So post-Series A: Series A = `20.00%`, New Option Pool Increase = `10.00%`, SAFE #1 + #2 = `20% * (1 - 0.20 - 0.10) = 14.00%`, Founders = `80% * 0.70 = 56.00%`.
  - **Key takeaway:** Founders absorb 100% of the SAFE stacking dilution AND 100% of the pre-money option pool shuffle. Model every SAFE in a spreadsheet before signing!

## 2. Option Pool Shuffle Formula
If Series A invests `I` at pre-money valuation `Pre` (post-money `Post = Pre + I`) and demands a post-closing unallocated option pool of `p%` (e.g., 10%):
- Effective founder pre-money valuation = `Pre - (p * Post)`
- Example: $10M pre-money, $2.5M raise ($12.5M post), 10% post-closing pool = $1.25M of pool value comes out of founders' $10M pre-money -> **effective founder pre-money is $8.75M**, not $10M.
- **Negotiation lever:** Build a bottom-up 12–18 month hiring plan to justify a smaller pool (e.g., 7–8% instead of 15%).

## 3. Securities Compliance Quick-Reference
| Offering Type | Federal Exemption | Federal Filing | State Blue Sky | Key Rule |
|---|---|---|---|---|
| Friends/Angels/VCs (private) | Reg D Rule 506(b) | Form D on EDGAR within **15 days** of first sale | Notice filing + fee `(RV)` in each investor's state within 15 days | No general solicitation; stick to accredited investors. |
| Publicly advertised raise | Reg D Rule 506(c) | Form D within **15 days** | Notice filing + fee `(RV)` | 100% accredited + **independent verification** required. |
| Employee/Advisor Options/RSUs | Rule 701 | None (unless >$10M/12 mo disclosure) | Check state exemptions (CA § 25102(o) requires filing + fee `(RV)`!) | Must be under written compensatory plan. |

## 4. Open Cap Table Format (OCF) Ledger Minimum Fields
Keep a single source of truth tracking every equity event with these OCF-aligned fields:
- **Stakeholders:** Legal name, stakeholder type (individual/entity), relationship (founder/employee/investor/advisor), state of residence (for Blue Sky).
- **Stock Classes & Plans:** Class name, par value, authorized shares, liquidation preference, conversion ratio; EIP reserve & board/stockholder approval dates.
- **Transactions (immutable event log):** Event type (`TX_STOCK_ISSUANCE`, `TX_EQUITY_COMPENSATION_ISSUANCE`, `TX_CONVERTIBLE_ISSUANCE`, `TX_STOCK_CANCELLATION`, `TX_EXERCISE`), effective date, board approval date, share count, price/valuation cap, vesting schedule, 83(b) filed date & proof, security legend / § 151(f) notice date.
