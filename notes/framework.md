---
title: Framework — from frames to habits
created: 2026-12-03
updated: 2026-12-03
tags: [meta, framework]
status: draft
---

# Framework: from frames to habits

How this project turns understanding into action, and how it corrects itself.

![Framework workflow](../assets/framework.svg)

```
Frames  →  Goals  →  Outcomes  →  Interventions  →  Habits / Tasks
  ↑                                    ↑                  │
  │                                    └─ experiment loop ┤
  └───────────────────  framing loop  ────────────────────┘
```

Two feedback loops start from what actually happens at the habit and task level:
- **Experiment loop** (fast): results feed back to the intervention. Did the experiment work? Keep, adjust, or drop it.
- **Framing loop** (slow): results feed all the way back to the frames. What does this say about how I see health?

Frames decide which questions are worth asking ([Frames and questions](frames-and-questions.md)).
Everything below them is a chain of bets, and the feedback loop checks each bet against what actually happens.

## The levels

| Level | What it is | Good when | Example (illustrative) |
|---|---|---|---|
| **Goal** | A direction I care about. Groups related outcomes. | It states why it matters, which frames it comes from, and has acceptance tests that define "achieved". Few in number. | Move through daily life freely |
| **Outcome** | A measurable result that shows the goal is being met. | It has a measure, a baseline, a target, and a date. | Waist-to-height ratio from __ to under __ by ____; tie shoes comfortably |
| **Intervention** | An experiment: a change I make to test whether it moves an outcome. | It has a hypothesis, a prediction with a probability, a baseline, a protocol, a trial length, and stop criteria. | Moderate energy deficit plus daily walking, 12-week trial |
| **Habit** | A recurring action that carries out an intervention. | It is small, specific, and tied to a cue in my environment. | Walk 30 minutes after lunch |
| **Task** | A one-off action that sets something up. | It has a clear "done". | Measure waist; book bloodwork |

## Interventions are experiments

An intervention is not a commitment. It is an experiment on myself with a defined end, and its
habits and tasks are the protocol. The data they produce decides what happens to the intervention.

Each experiment has:
1. **Hypothesis:** if I do X, outcome Y will change by about Z, because of mechanism M.
2. **Prediction:** a probability, logged in the [predictions log](predictions.md) before starting.
3. **Baseline:** the outcome measured *before* the change, long enough to see its normal variation.
4. **Protocol:** the habits and tasks, specific enough that "did I follow it?" has a clear answer.
5. **Measures:** the outcome, a leading indicator, and adherence.
6. **Duration:** fixed in advance, long enough for the effect to plausibly show.
7. **Stop criteria:** harm, side effects, or clear futility.
8. **Result:** a verdict (keep, adjust, drop, or inconclusive), the scored prediction, and what was learned.

Limits of experimenting on one person, and how to respect them:
- **One change at a time** per outcome where possible, or the result can't be attributed.
- **Adherence first.** If I didn't follow the protocol, the experiment tested the habit design, not the hypothesis. Verdict: inconclusive; fix the protocol and rerun.
- **Noise and regression to the mean.** Weight, mood, and sleep bounce around. Compare averages over weeks, not single readings, and be wary of starting an experiment on an unusually bad day.
- **Expectation effects.** I can't blind myself, so subjective outcomes are easy to fool. Prefer objective measures and pre-written criteria.
- **A negative result is a result.** A dropped intervention with a scored prediction still improves my model.

A kept intervention stops being an experiment and becomes routine. It is still spot-checked at
the quarterly review, since what worked once may stop working.

## Acceptance tests

Every goal has specific acceptance tests: pass/fail checks that define when the goal is achieved.
Without them a goal is only a direction, and there is no way to say it's done or that it has failed.

A good acceptance test is:
- **Binary.** It passes or it fails; no partial credit.
- **Observable.** I, or anyone watching, could check it. A lab result or a timed task counts; "feel fitter" does not.
- **Specific about conditions.** What, how, and under what circumstances.
- **Written before starting**, so the bar can't drift to match the result.
- **Close to real life.** Where possible, it tests the thing I actually care about, not a proxy.

Example (illustrative) for "Move through daily life freely":
- [ ] Tie both shoes while seated, without holding my breath or shifting to the side.
- [ ] Climb three flights of stairs and hold a conversation at the top.
- [ ] Get up from the floor without using my hands.

How tests relate to outcomes:
- **Acceptance tests** say *whether* the goal is met. **Outcomes** measure *how far along* I am and give the loop numbers to track.
- If the outcomes hit their targets but the tests still fail, the outcomes were the wrong measures.
- If the tests pass but life isn't better, the tests, or the goal, were wrong.

A goal is **achieved** when all its tests pass. Health regresses, so achieved goals get re-tested
at the quarterly review; a failed re-test reopens the goal.

Changing a test after the start is allowed, but only in a review, with the reason recorded in the goal's update log.

Rules of thumb:
- **Every item points up.** A habit with no intervention, or an intervention with no outcome, gets cut or re-homed.
- **Outcomes, not activity.** "Exercise three times a week" is a habit. The outcome is what it's supposed to change.
- **Leading and lagging measures.** Lagging outcomes (waist, bloodwork) move slowly. Pair each with a leading indicator (habit adherence, weekly averages) so the loop has something to read early.
- **Interventions are forecasts.** Each one gets an entry in the [predictions log](predictions.md) before it starts.
- **Design the environment.** Habits, rules, and tasks are carried by surroundings, not willpower. See [Behaviour system](behaviour-system.md).
- **Use the frames.** For each goal, check both scales (micro and macro) and the context (space and time). Often the best intervention is a change to the environment, not to willpower.

## The feedback loop

Each level makes an assumption about the level above it. Reviews test those assumptions, starting from the bottom.
Rows 1–2 are the **experiment loop**; rows 3–5 are the **framing loop**.

| Question | If the answer is no | Level revised |
|---|---|---|
| Did I do the habit? | The habit is too big, or the environment works against it. Shrink it or change the cue. | Habit |
| I did it. Did the outcome move as predicted? | The experiment's verdict: keep, adjust, drop, or inconclusive. Score the prediction and record what was learned. | Intervention |
| The outcome moved. Are the goal's acceptance tests closer to passing? | It was the wrong measure. Pick a better one. | Outcome |
| The acceptance tests pass. Is my life better for it? | The tests, or the goal, were wrong. | Goal |
| Do the goals still follow from how I see health? | The frame was missing something. | Frames |

The experiment loop corrects *how* I'm pursuing things. The framing loop corrects *what* I'm pursuing, and it's what makes the framework evolve.

The loops connect: each finished experiment also asks one framing question, "did this result surprise me?"
A surprising result, positive or negative, means my model was off, and that goes to the frames review.
A run of failed experiments under one goal is a signal about the goal or the frame, not only the interventions.

### Cadence

| Review | Looks at | Can change |
|---|---|---|
| Weekly (10 min) | Habit adherence, leading indicators | Habits, tasks |
| Monthly, and at the end of each experiment | Outcome measures, running experiments | Interventions (verdicts); resolve and score predictions |
| Quarterly | Goals, acceptance tests (run them, and re-test achieved goals), outcomes, calibration (Brier scores) | Goals, acceptance tests, outcomes |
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
- 2026-12-03: added the behaviour system: each habit records its cue, environment change, and minimum version.
- 2026-12-03: interventions are now experiments with a baseline, protocol, and verdict; the feedback loop is split into an experiment loop (habits/tasks → interventions) and a framing loop (→ frames).
- 2026-12-03: goals now require specific pass/fail acceptance tests; achieved goals are re-tested quarterly.
