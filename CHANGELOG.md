# Changelog

All notable changes to Wyoming LLC Bot are documented here. The library version is also recorded in `manifest.json`.

## [1.0.2] - 2027-01-02

### Changed
- Added 2027 federal inflation-adjusted figures from IRS Rev. Proc. 2026-35 (Internal Revenue Bulletin 2026-48, checked Jan 2, 2027): top ordinary-rate thresholds, long-term capital gain 15% maximums, and section 199A thresholds, phase-in amounts, and minimum deduction. Source: https://www.irs.gov/irb/2026-48_irb and https://www.irs.gov/newsroom/irs-releases-tax-inflation-adjustments-for-tax-year-2027-taxpayers-continue-to-benefit-from-the-working-families-tax-cuts.
- Recorded the 2027 QSBS indexed amounts from Rev. Proc. 2026-35 sec. 3.42: $15,480,000 per-issuer limit and $77,390,000 gross-assets amount for taxable years beginning in 2027 (checked Jan 2, 2027).
- Recorded the 1099-NEC / section 6041 reporting threshold of $2,100 for payments made in calendar year 2027, from Rev. Proc. 2026-35 sec. 3.52. Section 6041A uses the section 6041(a) amount. The 2026 threshold remains $2,000 (checked Jan 2, 2027).
- Recorded the 2027 Social Security wage base of $192,300 from the SSA 2027 COLA fact sheet (checked Jan 2, 2027): https://www.ssa.gov/news/en/cola/factsheets/2027.html.
- Corrected the Delaware LLC, LP, and GP annual tax from $300 to $400, verified Jan 2, 2027 on https://corp.delaware.gov/alt-entitytaxinstructions/.
- Corrected the Texas row in the state formation table from the 2024-25 no-tax-due threshold of $2.47M to the 2026-27 threshold of $2.65M, verified Jan 2, 2027 on https://comptroller.texas.gov/taxes/franchise/.
- FinCEN BOI page checked Jan 2, 2027: US-formed companies remain exempt under the final rule effective Aug 14, 2026. https://www.fincen.gov/boi
- Wyoming business fee schedule: sos.wyo.gov and wyobiz.wyo.gov returned HTTP 503 on Jan 2, 2027. The Internet Archive copy captured Dec 6, 2026 still says "Revised: June 2026" and "Schedule Effective July 1st, 2026", with LLC articles $100 and the annual license tax minimum $60. No Wyoming fee change was recorded.

## [1.0.1] - 2027-01-01

### Changed
- The free-call booking link now points to https://aisimple.co/book.
- The bot link now points to https://aisimple.co/wyoming-bot.
- README adds a "Get the Wyoming LLC Bot" section with the Grok Bot install link (https://aisimple.co/wyoming-grokbot).

## [1.0.0] - 2027-01-01

### Added
- Initial public release: 17 full skills for Wyoming LLC formation and compliance, US entity formation in all 50 states and DC, state business taxes, holding companies, corporate tax structures, governance and equity, and restructurings.
- `manifest.json` with sha256 hashes and byte sizes for every installable file.
- `install/INSTALL-PROMPT.md` for first-run installation of all skills as local copies.
- `routines/monthly-update.md` for monthly updates of changed skills.
- SEO-focused README with quick start, FAQ, and skill index.
- `docs/ROADMAP.md` with a coverage audit and prioritized roadmap.

### License
- Original material released under the MIT License. Third-party material keeps its own license (Apache-2.0, MIT, CC0, or CC BY 4.0).
