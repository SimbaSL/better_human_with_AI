# Food photo (first tool)

**Status: Gate 1, idea. Part of M1 (see `project/plans/M1-plan.md`, tasks M1-4, M1-6, M1-7). M1 scope: calories so far (estimate) and rest-of-day meals from seasonal food within a budget; photo input only if M1-4 picks it. No code yet (design first).**

## What it does
A player takes a photo of their food and gets estimated calories and nutrition. The tool suggests dinner from ingredients they have at home; with none given, it suggests easy food for the weather and season. A dashboard tracks eating habits over time.

## HP (area: eat)
- Player: +10 HP per logged meal, daily limit per area (limit: **open**)
- Bonus ideas (proposed): variety (new ingredient this week), cooking at home
- Never: HP for eating less, skipping meals or losing weight

## Must never
- Present estimates as exact; the UI says "estimate"
- Give medical or diet advice
- Show one person's data to makers (totals only)

## Open decisions (to ask with option cards)
1. Keep photos or analyse and drop them?
2. Which vision model, and its cost per photo? (run `biz-check`)
3. Free or paid feature? The brief puts photo analysis in paid plans.
4. Daily HP limit for eating.
5. Where weather and season data comes from.

## Next
After approval: `legal-check` (health data, photos), `biz-check` (model cost), then `FLOW.md`.
