# Better Human with AI

> AI is getting better than us at more things every day.
> The question worth asking isn't "can we beat AI?" but **"can I be better than I was yesterday?"**

This repo is a public, running experiment in using AI as a personal coach to improve one real human skill or habit at a time: dancing, daily routines, job skills, and whatever comes next. Each improvement area is a small, self-contained project with a clear goal, a way to measure progress, and the tools, prompts and code that helped.

## Principles

1. **Yesterday's me is the only benchmark.** Progress is measured against my own baseline, not against AI or other people.
2. **Small, daily, measurable.** Every project defines a metric and a tiny daily practice.
3. **AI coaches, the human does the work.** AI plans, gives feedback and spots patterns. The practice itself stays human.
4. **Clarify before building.** Each project starts with a short spec (`SPEC.md`) so the effort goes into the right thing.
5. **Learn in public.** What worked, what didn't, and what the numbers say all go in `NOTES.md`.

## Improvement areas

| Project | Goal | Status |
|---|---|---|
| [`dance_practice_with_rhythm/`](dance_practice_with_rhythm/) | Dance more on the beat, using AI feedback on timing and rhythm | Planning |
| [`daily_SOP_improvement/`](daily_SOP_improvement/) | Build and refine a better daily routine (habits, focus, energy) | Planning |
| [`improve_job_skill_by_hunting/`](improve_job_skill_by_hunting/) | Grow job skills by learning from real job postings and the job hunt | Planning |

Have an idea for another area? Open an issue.

## How each project is organised

```
<project_name>/
├── README.md   # what this is and how to run it
├── SPEC.md     # goal, scope, metric, done-criteria (agreed before building)
├── NOTES.md    # progress log, learnings, what to try next
└── ...         # code, prompts, data (Python by default)
```

## The daily loop

1. **Measure:** record today's baseline (a score, a recording, a checklist).
2. **Practise:** do the small daily exercise.
3. **Get feedback:** ask AI to compare today with yesterday and suggest one change.
4. **Log:** write one line in `NOTES.md`.
5. **Repeat tomorrow.**

## Getting started

```bash
git clone https://github.com/SimbaSL/better_human_with_AI.git
cd better_human_with_AI
```

Then pick a project folder and follow its `README.md`. Code is in Python unless a project says otherwise.

## Contributing

Ideas, experiments and feedback are welcome. Open an issue to suggest a new improvement area or share what worked for you.

## License

[Apache 2.0](LICENSE)
