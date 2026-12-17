---
name: make-tool
description: Use when building a new tool under tools/ (e.g. food-photo). Walks idea, user flow, mockup, then code with tests and CI, stopping for Kimi at each design gate.
---

# Make a tool

Each tool lives in `tools/<name>/` and earns HP for players and makers. Order is fixed: no step starts before the previous one is approved.

## Gate 1: Idea (agent writes, Kimi approves)
`tools/<name>/README.md`: who it's for, what the player does, which area and how HP is earned, what it must never do (e.g. no HP for eating less). Run `legal-check` and `biz-check` if it touches data, money or AI cost. Ask Kimi with `decision-options`.

## Gate 2: User flow
`tools/<name>/FLOW.md`: numbered steps from first tap to HP earned, plus the empty, error and offline states. Offer 2 to 3 flow options if there's a real choice.

## Gate 3: Mockup
Side-by-side HTML mockups of the key screens (see `decision-options`, design section). Follow `project/TASTE.md`. Kimi picks one.

## Gate 4: Build
- **Language:** pick for how reliably AI writes it. Default: TypeScript with `strict: true` for anything web; Python with strict type checking (mypy or pyright strict) only where the ML ecosystem needs it. Record the choice in `DECISIONS.md`.
- **Tests first** for the logic (HP rules, limits, parsing). One end-to-end test of the happy path.
- **Lint and type check** in CI (GitHub Actions) on every PR. Adding or changing CI config needs Kimi's approval.
- Small PRs on `claude/` branches. Run the `tester` agent once before asking for review.
- Dependencies: official or well-adopted only (see `biz-check` step 4).

## Gate 5: Ship
Before anything public: `tester` pre-launch pass on `project/LAUNCH-TEST.md`, no fails in "Must pass". Kimi approves the merge. Update `STATUS.md`, add a line to `DECISIONS.md`, mention it in the next `daily-brief`.

## Done means
Tests and lint pass in CI, the tester says pass, the README says how to run it, and Kimi merged it.
