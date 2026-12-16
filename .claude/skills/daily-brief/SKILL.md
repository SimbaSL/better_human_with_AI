---
name: daily-brief
description: Use at the end of a work session or when the owner asks "what happened". Writes the short daily summary Kimi reads in the morning.
---

# Daily brief

Kimi reads this first thing, on a phone. It must take under two minutes.

## Shape (exactly this, skip empty sections)

```
## Brief: <date>

**Needs you (N):**
1. <decision question>: A (recommended) / B / C. <link to card or mockup>

**Done:**
- <outcome, not activity>. <link to PR, file or artifact>

**Stuck:**
- <what>, waiting on <whom or what>

**Next (no input needed):**
- <what the agent does next>

**Budget:** <tokens or runs used vs cap, if known>
```

## Rules
- Lead with "Needs you". Each item follows the `decision-options` skill; never a bare question.
- Max 5 items per section. More than 5 done items: group them.
- Outcomes, not effort ("Landing hero renders on mobile", not "worked on CSS").
- Every claim links to evidence: a PR, a file, a test run.
- Say failures plainly with the error line.
- Update `project/STATUS.md` to match the brief.
- Post where the owner reads: the project thread if one exists, else `project/briefs/<date>.md` and a GitHub issue comment.
