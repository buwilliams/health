---
title: Framework — from frames to habits
created: 2026-12-03
updated: 2026-12-03
tags: [meta, framework]
status: draft
---

# Framework: from frames to habits

How this project turns understanding into action, and how it corrects itself.

```
Frames  →  Goals  →  Outcomes  →  Interventions  →  Habits / Tasks
  ↑                                                       │
  └──────────────  feedback loop (reviews)  ──────────────┘
```

Frames decide which questions are worth asking ([Frames and questions](frames-and-questions.md)).
Everything below them is a chain of bets, and the feedback loop checks each bet against what actually happens.

## The levels

| Level | What it is | Good when | Example (illustrative) |
|---|---|---|---|
| **Goal** | A direction I care about. Groups related outcomes. | It states why it matters and which frames it comes from. Few in number. | Move through daily life freely |
| **Outcome** | A measurable result that shows the goal is being met. | It has a measure, a baseline, a target, and a date. | Waist-to-height ratio from __ to under __ by ____; tie shoes comfortably |
| **Intervention** | A change I make, expecting it to move an outcome. A hypothesis. | It has a source, a predicted effect with a probability, a trial length, and stop criteria. | Moderate energy deficit plus daily walking, 12-week trial |
| **Habit** | A recurring action that carries out an intervention. | It is small, specific, and tied to a cue in my environment. | Walk 30 minutes after lunch |
| **Task** | A one-off action that sets something up. | It has a clear "done". | Measure waist; book bloodwork |

Rules of thumb:
- **Every item points up.** A habit with no intervention, or an intervention with no outcome, gets cut or re-homed.
- **Outcomes, not activity.** "Exercise three times a week" is a habit. The outcome is what it's supposed to change.
- **Leading and lagging measures.** Lagging outcomes (waist, bloodwork) move slowly. Pair each with a leading indicator (habit adherence, weekly averages) so the loop has something to read early.
- **Interventions are forecasts.** Each one gets an entry in the [predictions log](predictions.md) before it starts.
- **Use the frames.** For each goal, check both scales (micro and macro) and the context (space and time). Often the best intervention is a change to the environment, not to willpower.

## The feedback loop

Each level makes an assumption about the level above it. Reviews test those assumptions, starting from the bottom.

| Question | If the answer is no | Level revised |
|---|---|---|
| Did I do the habit? | The habit is too big, or the environment works against it. Shrink it or change the cue. | Habit |
| I did it. Did the outcome move as predicted? | The intervention doesn't work for me, or needs more time. Adjust, extend, or replace. Score the prediction. | Intervention |
| The outcome moved. Am I closer to the goal? | It was the wrong measure. Pick a better one. | Outcome |
| The goal is being met. Is my life better for it? | It was the wrong goal. | Goal |
| Do the goals still follow from how I see health? | The frame was missing something. | Frames |

The first two rows correct *how* I'm pursuing things. The last three correct *what* I'm pursuing, and they're the ones that make the framework evolve.

### Cadence

| Review | Looks at | Can change |
|---|---|---|
| Weekly (10 min) | Habit adherence, leading indicators | Habits, tasks |
| Monthly | Outcome measures, running interventions | Interventions; resolve and score predictions |
| Quarterly | Goals, outcomes, calibration (Brier scores) | Goals, outcomes |
| Twice a year, or on a surprise | The frames and this framework itself | Frames, levels, cadence |

A surprise is a trigger at any time: a prediction that fails badly, a new diagnosis, a strong new piece of evidence, or a change in my environment or life stage.

### What gets recorded

- Each review goes in `reviews/` (template: `templates/review.md`).
- Changes to a goal file go in that file's update log, with the reason.
- Changes to the frames or this framework go in their update logs. The history of *why* things changed is part of the knowledge base.

## Where things live

- `goals/`: one file per goal, holding its outcomes, interventions, habits, and tasks (template: `templates/goal.md`).
- `reviews/`: dated review notes, e.g. `2026-12-10-weekly.md`.
- `notes/predictions.md`: forecasts tied to interventions.

## Open questions

- How many goals at once? Starting guess: no more than three, and no more than one or two new habits at a time.
- What is the smallest tracking system I will actually keep up?
- Should research questions (things to learn) run through the same chain, with "understanding" as an outcome?

## Update log

- 2026-12-03: first draft. Goals > Outcomes > Interventions > Habits/Tasks, with a layered feedback loop.
