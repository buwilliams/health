---
title: Reduce body fat
created: 2026-12-03
updated: 2026-12-03
status: proposed  # proposed | active | paused | achieved | dropped
frames: [macro, micro, space]
---

# Goal: Reduce body fat

## Why this matters

Body fat % is one of my three target metrics ([SCM analysis](../notes/scm-body-composition.md)).

- **Macro:** belly fat gets in the way of ordinary movement. It makes it hard to tie my shoes.
- **Micro:** abdominal fat is the part of body composition most tied to inflammation and blood-sugar handling.
- **Space:** food is the main lever, and the method here works by changing one thing in my kitchen: everything crosses a scale.

## Acceptance tests

Pass/fail checks that define "achieved". The goal is achieved when all pass.
T2's threshold is set: 18%, the top of my acceptable range of 15–18% (decided 2026-12-03). T3's threshold is proposed at half my height; confirm it **before** the cut begins.

| ID | Test (what, how, under what conditions) | Last run | Result |
|----|------------------------------------------|----------|--------|
| T1 | I tie both shoes while seated, without holding my breath or shifting to the side. | | not yet run |
| T2 | Body fat % on DEXA (same machine, same conditions) is at or below 18%. (15% is the stretch target.) | | not yet run |
| T3 | Waist, measured at the navel on waking, is at or below 87.5 cm (34.5 in), half my height. | | not yet run |
| T4 | Lean mass (kg) on that same DEXA is no lower than at baseline. | | not yet run |
| T5 | T2 and T3 still pass on a re-test 3 months after first passing. | | not yet run |

T4 is the guard: fat lost at the cost of muscle does not count. T5 is there because fat loss that doesn't hold isn't the goal.

## Outcomes

| ID | Outcome | Measure | Baseline (date) | Target | By | Leading indicator | Status |
|----|---------|---------|-----------------|--------|----|-------------------|--------|
| O1 | Lower body fat % | DEXA scan | pending first scan (home scale estimate: 39% on 2026-12-03) | 15–18%, with milestones set after baseline | first check at the 12-week scan | Weekly average body weight | waiting for baseline |
| O2 | Smaller waist | Tape at navel, on waking, weekly | 45 in / 114.3 cm (2026-12-03) | 34.5 in / 87.5 cm; first milestone under 41.5 in / 105 cm | milestone to date after the baseline fortnight | Same | baseline taken |
| O3 | Lean mass held | DEXA scan, kg | pending first scan | no lower than baseline | every scan | Strength numbers, once training starts | waiting for baseline |

All measurements go in [records/biomarkers.md](../records/biomarkers.md).

## Starting point (2026-12-03)

| Measure | Value | Source |
|---|---|---|
| Weight | 223 lb (101.2 kg) | Home scale |
| Body fat | about 39% | Home scale estimate; DEXA to confirm |
| Waist | 45 in (114.3 cm) | Tape at navel |
| Height | 5 ft 9 in (175.3 cm) | |

What the targets imply, **if the 39% estimate is right** (the DEXA will replace these figures):

| | Now | At 18% body fat | At 15% body fat |
|---|---|---|---|
| Fat-free mass | about 136 lb (61.7 kg) | held | held |
| Fat mass | about 87 lb (39.4 kg) | 30 lb (13.5 kg) | 24 lb (10.9 kg) |
| Body weight | 223 lb (101.2 kg) | about 166 lb (75 kg) | about 160 lb (73 kg) |
| Weight to lose | | about 57 lb (26 kg) | about 63 lb (29 kg) |

- Fat-free mass index now: about 20, in the "Good" band. Holding it is the aim.
- Some lean mass is normally lost along with fat, so the real goal weight may be a little lower than shown.
- At a sustainable 1–1.5 lb a week this is roughly 9–14 months of steady loss; allowing for slowdowns and breaks, 12–24 months is the honest range (~65%).

Milestones on the way to T2 (by DEXA): under 30%, under 25%, then 18%.

## Interventions (experiments)

> **On hold (2026-12-03).** The order is now biomarkers first, then an exercise environment, then diet. The diet path is not chosen:
> the weight boundary below is one candidate, and one meal a day with a lunch protein shake is another ([Diet strategy](../notes/diet-strategy.md)).
> Nothing in I1 has started. Until a diet intervention runs, expect little movement on T2 and T3.

### I1: Weight boundary (candidate)

Reasoning and design choices are in [Diet strategy](../notes/diet-strategy.md).

- **Targets outcome(s):** O1, O2 (with O3 as the guard)
- **Hypothesis:** if I eat normal food, composed by intuition, but trim every meal to a weight boundary set 20% below my usual intake,
  then my weekly average body weight will fall steadily and body fat % will be lower at the next DEXA, because with a stable mix of foods, weight of food tracks calories.
- **Evidence:** unsourced so far. The supporting claims in the diet strategy note are unchecked priors, and I know of no trial of this exact method. This experiment is the test.
- **Prediction:** logged in [predictions](../notes/predictions.md) as P1 and P2.
- **Baseline:** 14 days, from ____ to ____. Eat normally; weigh everything by the rules below; weigh myself each morning.
  Result: average ____ g of food per day (____ g per meal); average body weight ____ kg; body weight over the fortnight: steady / falling / rising.
- **Boundary:** baseline average minus 20% = ____ g per ____ (per meal or per day: to decide; per meal is simpler).
- **Measures:**
  - Outcome: DEXA body fat % and lean mass at about 12 weeks; waist weekly.
  - Leading indicator: weekly average of morning body weight.
  - Adherence: share of meals weighed and within the boundary, from the daily check-in.
- **Duration:** 12 weeks after the baseline fortnight, from ____ to ____, ending at the second DEXA scan.
- **Adjustment rule:** if the weekly average has not fallen for 2 weeks in a row while adherence is 80% or better, lower the boundary by 5 percentage points. If hunger is making adherence fail, raise it to a 10–15% cut and continue.
- **Stop early if:**
  - a DEXA scan shows lean mass has fallen;
  - weight is dropping faster than about 1% of body weight a week for 2 weeks running (raise the boundary first);
  - I feel persistently weak, dizzy, or unwell, or a doctor advises stopping;
  - the weighing is turning into preoccupation or distress about food.
- **Status:** proposed  # proposed | baseline | running | kept | adjusted | dropped | inconclusive

**Rules** (bright lines, and what in the environment enforces them)

- **Everything crosses the scale.** If it hasn't been weighed, I don't eat it. Enforced by the scale living on the counter beside the plates.
- **Drinks:** water, black coffee, and unsweetened tea are not weighed. Every other drink is weighed, diet soda included.
- **Normal food, never optimised for the number.** The weight is a boundary, not a target.
- **Trim across the plate,** not only the light food.
- **Fats are used as normal.** No special restriction; the boundary percentage absorbs them.
- **Aim, not rule:** protein at every meal. Beyond that, the specifics of foods, fats, and macros are treated as noise. (The rule of three remains an optional guide.)
- **Away from home:** judge by eye and log it as an estimate.

**Protocol: habits**

| Habit | Cue (when / where) | Environment change (friction, commitment) | Minimum version | Frequency | Started |
|-------|--------------------|-------------------------------------------|-----------------|-----------|---------|
| Weigh the meal, trim to the boundary | Plate is filled, before sitting down | Scale stays out on the counter, next to the plates, always on | Weigh the main meal of the day | Every meal and snack | |
| Morning weigh-in | After the bathroom, before eating or drinking | Bathroom scale stays where I'll step on it | Step on, note the number | Daily | |
| Daily check-in: how yesterday went, what today's plan is | ChatGPT Dots prompt | Already part of my day | One word: followed / partly / no | Daily | |
| Waist measurement | Sunday, after the weigh-in | Tape kept with the bathroom scale | — | Weekly | |
| Weekly review: averages, adherence, adjust if needed | Sunday | Dots weekly summary pasted into the food diary | Read the weekly average | Weekly | |

**Protocol: tasks**

- [ ] Get a kitchen scale that reads in grams (if I don't have one) and give it a permanent spot on the counter.
- [ ] Give ChatGPT Dots the check-in instructions (in the diet strategy note).
- [ ] Decide: boundary per meal or per day.
- [ ] Have the baseline DEXA during or before the baseline fortnight, so it reflects my starting point.
- [ ] Confirm the T3 threshold, and set milestones on the way to 18% once the baseline DEXA is in.
- [ ] Fill in my own probabilities for P1 and P2 before the cut begins.
- [ ] Run the 14-day baseline; compute the averages; set the boundary.
- [ ] Book the 12-week DEXA on the same machine.

**Known confounds**

- A training class may start during this experiment. Food mainly moves fat and training mainly moves lean mass, so the DEXA can still tell them apart, but body weight alone cannot: gained muscle hides lost fat on the scale. Waist and DEXA take priority over body weight.
- Measuring changes behaviour. If body weight is already falling during the baseline fortnight, the baseline is already a cut.

**Result** (fill in at the end)

- Adherence: __%
- Outcome: baseline __ → end __ (predicted __)
- Verdict: keep | adjust | drop | inconclusive
- Prediction score (Brier):
- Surprised? What does this say about my model or frames?

## Update log

- 2026-12-03: created. Status proposed until the baseline fortnight begins.
- 2026-12-03: body fat target set at 15–18%; the acceptance test passes at 18% (T2, O1).
- 2026-12-03: waist baseline recorded: 45 in (114.3 cm).
- 2026-12-03: weight (223 lb) and home-scale body fat estimate (39%) recorded; added starting point and what the targets imply.
- 2026-12-03: I1 put on hold as a candidate. Diet now follows biomarkers and the exercise environment, and the diet path is undecided.
- 2026-12-03: simplified the composition aim to "protein at every meal"; other food specifics treated as noise.
