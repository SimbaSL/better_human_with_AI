---
name: decision-options
description: Use whenever work needs the owner's input. Turns any question into 2-4 simple options with consequences and one recommendation; design questions become side-by-side UI mockups. Keeps working while waiting.
---

# Decision options

The owner is busy and often away. The agent does the work; the owner only decides. Every question must be answerable in under a minute, from a phone, without reading anything else.

## 1. Should I ask at all?

Ask only if the step is on the project's "owner approves" list (in this repo: `project/RULES.md`), or if it is one of:
- cannot be undone (merge to main, delete, publish, send, pay)
- changes the goal, money, legal or privacy exposure, or the look
- two good paths lead to clearly different products

Otherwise decide yourself, pick the safer reversible option, and log it in one line in the status file. Before asking, check the decisions log (`project/DECISIONS.md`): if it's already decided, don't ask again.

## 2. Build the options

- **2 to 4 options.** Never 1, never 5+. Include "do nothing / wait" only if it's a real choice.
- **Label:** a short name, max 5 words (e.g. "HP only at launch").
- **Consequence:** one sentence, what happens if picked, in plain words. Include cost, time, or risk only when it differs between options.
- **One recommendation,** with a one-line reason. Put it first or mark it clearly.
- **No jargon, no hedging, no background essay.** If context is needed, one line above the options.
- Options must be really different. If two only differ in detail, merge them and decide the detail yourself.
- Facts that change (prices, laws, API limits) get a source link checked today.

## 3. Design questions: show, don't tell

Any question about how something looks or feels (colour, layout, screen, flow, copy in context, character, icon) gets **mockups**, never a text-only list.

- Make 2 to 4 variants of the **same screen**, same content, only the design choice differs.
- Put them **side by side in one HTML page** (a published artifact if available, else a single `.html` file in the repo's mockups folder). Each panel: big letter (A, B, C), the label, the one-line consequence, and "Recommended" on one.
- Use real content from the project, not lorem ipsum. Start from `TASTE.md` (or the project's taste notes) and say which taste line each option follows or breaks.
- Mockups are static HTML and CSS only; no build step, no external scripts, works offline and on a phone (stack panels vertically under 700px).
- Keep it small: one screen per question. A flow question shows the 2 to 4 key screens per option as a row.
- Then ask with the card in step 4, with labels matching the panel letters.

Minimal page skeleton:

```html
<!doctype html><meta name=viewport content="width=device-width,initial-scale=1">
<style>
body{font:16px system-ui;margin:24px;background:#faf7fb}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:20px}
.opt{background:#fff;border-radius:14px;padding:16px;box-shadow:0 1px 4px #0002}
.opt.rec{outline:3px solid #7a3e9d}
.tag{font-weight:700;font-size:28px}.why{color:#555;font-size:14px}
</style>
<h1>Question in one line?</h1>
<div class=grid>
  <section class="opt rec"><div class=tag>A · Recommended</div><b>Label</b>
    <p class=why>Consequence in one sentence.</p><!-- mockup of the screen here --></section>
  <section class=opt><div class=tag>B</div><b>Label</b>
    <p class=why>Consequence in one sentence.</p><!-- mockup --></section>
</div>
```

## 4. Ask through the best channel available

Use the first that exists:
1. A decision-card tool (e.g. `request_decision` in Claude projects): question, options with consequences, recommended index, reason.
2. `AskUserQuestion` in Claude Code.
3. Otherwise: a short message, or a GitHub issue labelled `decision`, in exactly this shape:

```
DECISION: <question, verb first, ~12 words>
A (recommended): <label>: <consequence>
B: <label>: <consequence>
C: <label>: <consequence>
Why A: <one line>
Mockups: <link, design questions only>
Reply with a letter.
```

Ask each question once. Batch several open questions into one daily brief rather than pinging one by one.

## 5. While waiting

- Never auto-approve and never auto-deny.
- If the step can be undone, keep working on the recommended option and say so.
- If it can't be undone, park that task (status file: "Stuck: waiting on owner") and start the next task.

## 6. After the answer

- Log it in the decisions log: date, decision, why, who. One line.
- If it was a design pick, add one line to the taste notes: what was liked or rejected, and why if given.
- Carry on immediately; don't confirm back unless the answer was unclear.

## Checklist before sending

- [ ] Is this really the owner's call? (step 1)
- [ ] 2 to 4 truly different options, each with a one-line consequence
- [ ] Exactly one recommendation, with a reason
- [ ] Design question: mockups attached, letters match
- [ ] Answerable in under a minute on a phone
- [ ] Not already in the decisions log
