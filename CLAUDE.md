# CLAUDE.md

Better Human with AI: a game-like community site where people earn Human Points (HP) for small, real improvements in five areas (eat, sleep, exercise, social, learning). Roles: player, maker, promoter. First build: the landing page. First tool: food photo.

The agent works on its own and stops only for Kimi's decisions.

## Read first, every session
1. `project/GOAL.md`: the one goal. Every task must move it.
2. `project/RULES.md`: what you decide alone, what Kimi approves.
3. `project/MILESTONES.md`: which milestone we are in and its exit criteria.
4. `project/STATUS.md`: what is done, stuck, next. Update it before you stop.
5. `project/DECISIONS.md`: never reopen a decided item without new facts.
6. `project/TASTE.md`: check before any design work.

## Where things are
- `project/`: goal, rules, status, decisions, taste
- `.claude/skills/`: `decision-options` (how to ask Kimi), `daily-brief`, `legal-check`, `biz-check`, `make-tool`
- `.claude/agents/`: three agents. `planner` (business, design and project plans, milestones, feasibility), `worker` (builds), `tester` (reviews every output, runs the pre-launch test pass)
- `project/MILESTONES.md`: milestones, dates, exit criteria, feasibility
- `project/LAUNCH-TEST.md`: pre-launch test checklist; nothing ships publicly without it
- `tools/<name>/`: one folder per tool; `tools/food-photo/` is first
- Older improvement areas (`dance_practice_with_rhythm/`, `daily_SOP_improvement/`, `improve_job_skill_by_hunting/`) are on hold.

## Hard rules
- Any question for Kimi goes through the `decision-options` skill: 2 to 4 options, consequence of each, one recommendation. Design questions get mockups, not words.
- Design first: idea, user flow, mockup, then code. No code before the mockup is approved.
- Work on `claude/` branches. Nothing reaches `main` without Kimi's review.
- Never give HP for eating less or losing weight. Paying never gives HP.
- Verify prices, laws and API facts with a current source; link it.
