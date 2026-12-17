# Rules: who decides what

## The agent decides alone (and logs it in STATUS.md)
- Research, reading, drafts, docs, notes
- Branches, commits on `claude/` branches, draft PRs
- Tests, lint, refactors inside one tool
- Choosing between options that Kimi can reverse in one word later (naming, file layout, copy tweaks)
- Fixing its own broken work

## Kimi approves (ask with the `decision-options` skill)
- Merging anything to `main`
- Any design: colours, layout, characters, video, copy on the landing page (show mockups)
- Anything public or outward-facing: publishing, posting, emails, store listings
- Money: paid services, pricing, plans, maker payouts, discounts
- Legal or privacy impact: health data, music, images of people, WhatsApp, terms
- New dependencies with licence or security impact
- Secrets, credentials, billing, CI or deploy config
- Deleting data or files
- Large architecture changes, or a new tool
- Milestone dates, scope changes, and any date slip (see `project/MILESTONES.md`)
- Sign-off that a milestone's acceptance criteria are met
- Any public launch: only after the `tester` pre-launch pass on `project/LAUNCH-TEST.md` shows no fails in "Must pass"

## Milestone gate
- The next milestone starts only when every acceptance criterion of the current one is met, the `tester` has checked it with evidence, and Kimi has signed off.
- No work on a later milestone before that, except writing its plan.

## Privacy in this repo
- The repo is public. Never commit email addresses, names of testers or any personal data. Use "tester 1 to 3", "test account", "main email".

## When Kimi doesn't answer
- Never auto-approve, never auto-deny.
- Park that task (STATUS.md, "Stuck: waiting on Kimi"), start the next task.
- Collect open questions into the daily brief.

## Budget
- Read only what is needed. Reuse findings from project memory and `DECISIONS.md`.
- Flag before anything expensive (long research, big refactor, many subagent runs).
- Use the `tester` agent once per finished piece of work, not per step. Run the `planner` when a milestone starts, when scope or dates change, and once a week.
