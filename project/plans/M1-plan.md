# M1 plan: proof of concept

_Deadline 2027-01-15. Owner: `planner`. Builder: `worker`. Reviewer: `tester`._
_Kimi decisions are marked **[K]**. Each follows the `decision-options` skill._

## Timeline (proposed)
| Week | Dates | Focus |
|---|---|---|
| 1 | 17 to 23 Dec | Decisions, flows, mockups for both tools |
| 2 | 24 to 30 Dec | Build accounts + food tool (holidays: slower Kimi replies expected) |
| 3 | 31 Dec to 6 Jan | Build dance tool, HP, tests, CI |
| 4 | 7 to 13 Jan | Test week with 3 testers |
| - | 14 to 15 Jan | Feedback summary, tester pass, Kimi sign-off |

**Feasibility: at risk.** The test week alone needs 7 days, so both tools must be usable by 7 Jan. That leaves about 3 weeks for 2 tools plus accounts over the holidays. To make it, decisions M1-1 to M1-5 are needed by 21 Dec. Fallback options if late: shorten the test week to 5 days, or cut the dance tool to a simpler first version. The planner raises this as a decision as soon as a deadline slips.

## Tasks

### Decisions first
- **M1-1 [K] App form:** web app (works on phone browser) vs native app. Recommend web app.
- **M1-2 [K] Stack and hosting:** recommend TypeScript (strict) web app on a managed host with a free tier; planner brings 2 to 3 vetted options with costs via `biz-check`.
- **M1-3 [K] Sign-in:** how testers sign in (e.g. email magic link from an official provider). Test account and testers referred to as test account, tester 1 to 3.
- **M1-4 [K] Food data:** source of calorie and nutrition estimates and seasonal food lists (country: Finland assumed; confirm). Cost and licence via `biz-check`.
- **M1-5 [K] Dance tool scope:** e.g. (A) beat-tapping rhythm exercise in the browser, (B) record yourself and get AI timing feedback, (C) guided routine with self-check. Shown as mockups. Music licence via `legal-check`.

### Food tool
- **M1-6 Food flow and mockups:** log a meal (text or photo, per M1-4), see calories so far (estimate), set budget, get rest-of-day suggestions from seasonal food. 2 to 3 mockup options **[K]**.
- **M1-7 Build food tool:** calorie estimate, budget filter, seasonal suggestions, HP for logging (10 HP, daily limit). Tests for HP rules and budget filter.

### Dance tool
- **M1-8 Dance flow and mockups** for the chosen scope **[K]**.
- **M1-9 Build dance tool:** exercise, feedback, HP for completing. Tests.

### Shared
- **M1-10 Accounts and HP store:** 1 test account, 3 tester accounts, HP per area per day, daily limits. Tests. CI with tests, lint and type check (CI config needs **[K]**).
- **M1-11 Acceptance-criteria reminders:** email Kimi's main email the M1 criteria and progress at the start of the test week and two days before the deadline. **Planned only: no sending until [K] confirms which address is main and how emails are sent.** The address is kept out of the repo (secret or config outside git).
- **M1-12 Test week kit:** short tester guide, daily nudge text, feedback form (5 questions max) **[K]** for the form.
- **M1-13 Legal check:** health data (food logs), photos if used, dance music, private test consent.
- **M1-14 Tester pass:** `tester` runs `LAUNCH-TEST.md` (private-test scope).
- **M1-15 Test week:** 7 to 13 Jan; agent tracks daily use per tester against criterion 5.
- **M1-16 Results:** feedback summary, criteria checklist with evidence, top 3 changes for M2. Kimi signs off **[K]**; only then does M2 start.
