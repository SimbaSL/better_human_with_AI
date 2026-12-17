# Milestones

_Owner: `planner` agent. Set by Kimi on 2026-12-17. Detailed task plans are in `project/plans/`._

**Gate rule:** a milestone starts only when every acceptance criterion of the previous one is met, checked by the `tester`, and Kimi has approved the result. No overlap, no partial starts.

| # | Milestone | Deadline | Users | Feasibility |
|---|---|---|---|---|
| M1 | Proof of concept: food and dance tools with testers | 2027-01-15 | 3 testers + 1 test account | At risk (4 weeks incl. holidays, 2 tools) |
| M2 | Makers: knowledge collection + others create and share AI tools | 2027-03-31 | about 10 | At risk (tool-sharing platform is the hardest part) |
| M3 | Money: subscriptions, family plan, friends bundle, maker profit share | 2027-06-30 | about 20 (100 if it works, see open question) | Blocked on legal and payment decisions |

People are named only by role: "tester 1 to 3", "test account", "main email". Real addresses never go in this repo (it is public).

## M1 Proof of concept (deadline 2027-01-15)
Kimi and three tester accounts use two real tools for at least a week.

**Acceptance criteria**
1. One test account and three tester accounts exist and can sign in.
2. **Food tool:** a tester logs what they ate today; the tool shows estimated calories so far and recommends the rest of the day's meals using seasonal food and the tester's budget. Calories labelled "estimate". No HP for eating less.
3. **Dance tool:** a tester does a dance exercise and gets feedback and HP (scope set in M1 plan, Gate 1).
4. HP is earned and saved per account in both areas (eat, exercise).
5. Each tester uses both tools on at least 5 of 7 days in one test week.
6. Each tester answers a short feedback form; results summarised with the top 3 changes for M2.
7. `tester` agent pre-launch pass (`LAUNCH-TEST.md`, private-test scope): no fails in "Must pass".
8. Acceptance-criteria reminder emails sent to Kimi's main email (see plan task M1-11).

Plan: `project/plans/M1-plan.md`.

## M2 Makers (deadline 2027-03-31)
Others join, and makers can build and share AI tools.

**Acceptance criteria**
1. About 10 users invited and signed in (includes the M1 testers unless Kimi says otherwise).
2. Knowledge collection works: users can add and find knowledge that tools use (connects to Kimi's "knowledge collections" project; scope decided in M2 Gate 1).
3. At least 2 people other than Kimi create an AI tool and share it.
4. At least 3 other users use a shared tool on at least 3 days.
5. Makers earn HP from returning users; makers see totals only, never one person's data.
6. Landing page live so invited people have a front door (moved here from the old goal; Kimi to confirm).
7. `legal-check` done for user-created tools and shared data.
8. `tester` pre-launch pass: no fails in "Must pass".

Plan: `project/plans/M2-plan.md` (high level now, detailed when M1 passes).

## M3 Money (deadline 2027-06-30)
Test that people pay and that makers can earn.

**Acceptance criteria**
1. Subscription, family plan and friends bundle live with real or test payments (Kimi decides which).
2. Friends bundle: people who set the same goal get a lower price; at least one bundle used.
3. Maker profit share calculated for one full month and checked by an accountant before any payout.
4. About 20 users, of whom a share pay (target share: **OPEN**).
5. Terms, privacy policy and payments reviewed by a lawyer.
6. `tester` full pre-launch pass: no fails.
7. Decision on scaling to about 100 users, based on the numbers.

Plan: `project/plans/M3-plan.md` (high level now).

## Open questions for Kimi

```
DECISION: Is 100 users part of M3, or the step after it?
A (recommended): After M3: M3 passes at about 20 users; 100 users becomes M4 if the numbers are good
B: Inside M3: M3 passes only when 100 users are reached by 2027-06-30
Why A: 20 to 100 users by June is a big jump while payments are still being tested.
Reply with a letter.
```

```
DECISION: Where does the landing page go?
A (recommended): M2: build it when outside people are invited
B: M1: build it alongside the two tools
C: M3: wait until plans and prices exist
Why A: M1 testers are you; a front door matters once others join.
Reply with a letter.
```
