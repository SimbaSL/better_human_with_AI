# Milestones

_Owner: `planner` agent. All dates are **proposals, OPEN until Kimi approves**. Anchored on the goal deadline proposed in `GOAL.md` (2027-01-31). Re-checked weekly._

| # | Milestone | Target (OPEN) | Feasibility |
|---|---|---|---|
| M0 | Foundations | 2026-12-23 | On track |
| M1 | Landing page live (= `GOAL.md`) | 2027-01-31 | At risk (holidays, video and palette pending) |
| M2 | Food-photo tool, private beta | 2027-03-15 | Unknown until M1 numbers |
| M3 | Accounts, saved HP, five-area dashboard | 2027-04-30 | At risk (needs a server, privacy review) |
| M4 | Paid plans and public launch | 2027-06-30 | Not feasible to judge yet (needs lawyer, accountant) |

## M0 Foundations (target 2026-12-23)
**Exit criteria**
- Scaffold PR merged by Kimi
- `GOAL.md` deadline and target set
- Area palette picked
- Business plan v0 outline in `project/plans/business.md` (plans, rough costs, maker promise options)
- Design plan v0 in `project/plans/design.md` (screens needed for M1 and M2)

**Feasibility:** agent work about 1 to 2 days. Needs 3 to 4 Kimi decisions. On track if Kimi answers this week.

## M1 Landing page live (target 2027-01-31)
**Exit criteria**
- Hero video approved; third line decided
- Landing mockup approved, then `index.html` built (hero, pick today's move, roles, dashboard preview, "Free to start")
- One tap gives +10 HP, saved in the browser, works on phone and desktop
- Privacy-friendly visit counting to measure the goal (tool choice is a decision for Kimi)
- `legal-check` done (images, analytics, cookie notice)
- `tester` pre-launch pass: no fails in "Must pass"
- Hosted on a public URL (hosting choice and domain are Kimi's decisions; may cost money)

**Feasibility:** the page itself is small (a few agent days). Risk is waiting time: about 6 to 8 Kimi decisions, plus holidays. Feasible if decisions land within 2 days each.

## M2 Food-photo tool, private beta (target 2027-03-15)
**Exit criteria**
- Gate 1 to 3 of `make-tool` approved (idea, flow, mockups)
- Vision model picked with cost per photo (`biz-check`)
- Health-data and photo storage decision (`legal-check`)
- Built with tests and lint in CI; 10 to 20 invited testers use it for a week
- Calories always labelled "estimate"

**Feasibility:** depends on model choice and whether photos are stored. Judge after M1.

## M3 Accounts, saved HP, dashboard (target 2027-04-30)
**Exit criteria**
- Sign-up, HP stored server-side, streak and "human day"
- Five-area dashboard from the approved mockup
- Data stored in the EU or with a documented legal basis; makers see totals only

**Feasibility:** first real backend. Architecture and hosting need Kimi's approval. At risk.

## M4 Paid plans and public launch (target 2027-06-30)
**Exit criteria**
- Plans and prices decided; payment provider set up (Kimi's approval)
- Terms, privacy policy, cookie notice reviewed by a lawyer
- Maker promise decided (HP only, or income share with accountant sign-off)
- Full `tester` pre-launch pass, no fails

**Feasibility:** blocked on outside people (lawyer, accountant). Can't be judged yet.

## Decisions for Kimi

```
DECISION: Approve this milestone plan and dates?
A (recommended): Approve as proposed: M0 to M4, dates above, re-checked weekly
B: Approve M0 and M1 only: plan later milestones after the landing page shows real numbers
C: Change the dates: tell the planner which ones; it re-checks feasibility
Why A: gives a full picture now, and dates can still move with your approval.
Reply with a letter.
```
