# Project $100 · Current handoff

**Last updated 26 December 2026 SGT · Day 2 of 30 · Private prototype tested, pre-launch**

**Next action** — Test a late second order against a previously agreed quote. Work through the cancellation and pricing cases privately, then implement the seller’s own pricing rule and worked example when available. Verify the revised files in desktop Excel. Reuse v1 and the existing research.

## Current state

| Item | Verified status |
| --- | --- |
| Experiment | 25 December 2026 through 23 January 2027 inclusive, Singapore time |
| Success | Positive cumulative net operating profit after every incremental cost. Any positive amount qualifies. |
| Budget | S$100 hard cap, S$0 spent, S$100 available |
| Trading status | No live store. 0 confirmed orders. Revenue, refunds, net operating profit, cash received and pending payouts each S$0. No traffic data. |
| Test offer | S$9.90 bakery order pricing workbook on Etsy, no paid ads. Price untested. |
| Evidence | [17 listings, purchase signals, caveats and fee calculations](research/2026-12-25.md) |
| Fallback | Simple job costing for small contractors with approved variations and outstanding balances |

## Why this test

Several bakery products show purchase activity. Buyers described doing manual conversions and maintaining duplicate formulas. Free calculators already cover basic costs. Other listings cover surplus. The test is whether linked ingredient prices and sharing one bake between two orders justify paying for a workbook. Demand for this exact product remains unproven.

## Private build and independent checks · 26 December

- Library contains `BakePair_Buyer_v1.zip` with `BakePair_Example_v1.xlsx`, `BakePair_Blank_v1.xlsx` and `Quick_Start.txt`. The separate `BakePair_Launch_v1.zip` holds four real worksheet previews, draft listing and AI disclosure, comparison and launch notes, private source and test results. Keep both packages private during review.
- The workbook converts compatible units, shares ingredient costs across recipes, includes labour and packaging, prices whole batches and allocates a shared bake by pieces ordered. It compares margin with markup. Agreed prices require a manual values-only archive step.
- Independent testing passed 122 checks over 13 synthetic scenarios. LibreOffice Calc recalculated all 4,212 formula results across those cases with no discrepancies. The formatted copies passed 42 further assertions on reopening in the authoring engine. Reviewed previews and blank inputs. Corrected the rate warning and reran checks.
- Verified a 30-piece order with 18 extras, the 24-to-25 piece cost jump, shared orders without double counting, repricing two recipes without changing an archived price, and blocking incomplete or incompatible inputs. Rechecked ZIP contents.
- Remaining checks include a desktop Excel walkthrough, archive save and reopen, and thumbnail readability. The live split assumes simultaneous orders. Adding a later order reprices both live quotes. An archived price stays fixed but does not affect allocation.
- Launch remains on hold for meaningful seller design input, updated disclosure, platform eligibility, actual fees and explicit launch permission. Keep owner verification and payout details outside the repository. No live offer or paid test has been started.

## Who handles the work

| Role | Responsibility |
| --- | --- |
| Atlas | Manage the experiment, choose the next test and consolidate decisions and results. |
| Scout | Research competitors and alternative niches. Keep small contractor job costing as a fallback. |
| Nova | Identify buyer problems, compare alternatives and challenge the offer. |
| Audit | Independently verify purchase evidence, formulas, edge cases and platform requirements. |
| Forge | Build and version the original Excel workbook. |
| Pixel | Make previews from the working file, including the first-use instructions. |
| Echo | Draft accurate listing copy and a low-cost customer acquisition test. |
| Ledger | Reconcile expenses, sales, refunds, payouts and budget. |

Scout, Nova and Audit completed the first research round. Activate roles as needed. The owner handles seller identity, account verification and banking. One daily task already reports in the original chat through 23 January. Coordinate in one thread and avoid duplicate schedules.

## Launch and measurement

- Before launch, check seller design input, AI disclosure, actual costs and platform eligibility. The project budget alone does not authorise a public listing, account changes, customer contact or purchases. Keep paid deliverables and sensitive records private.
- Require independent checks and screenshots of working results. If 100 qualified visits produce no orders, review the offer before investing further. With few visits, assess distribution first.
- Track confirmed revenue less refunds, platform charges, taxes on fees, advertising and all incremental costs. Existing subscriptions count only when they incur extra charges. Separate net profit, cash received, payouts pending and remaining budget. Mark unavailable figures unknown.
- Report progress, tests, blockers and next action. Close with a reconciled result on 23 January 2027.

## Continuity

The latest version of this file on main is the public project summary. Update it after material work. Use [the README](README.md) for the update procedure. Keep dated evidence as a historical snapshot. Git history preserves earlier handoffs.
