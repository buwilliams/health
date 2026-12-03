---
title: Diet strategy — thinking creatively about the highest lever
created: 2026-12-03
updated: 2026-12-03
tags: [diet, behaviour, environment, body-fat]
status: draft
---

# Diet strategy

## Question

A class can get me training a few days a week, but diet is the higher lever. What would make eating well
close to automatic, given that I'm human and willpower is unreliable?

## Summary

Agreed for body fat: food moves it far more than exercise does (~85%). Training still owns the other two targets,
lean mass and VO2 max, and helps keep fat off once lost.

The creative move is to stop treating diet as a daily test of discipline. Eating is around 200 small decisions a day
in an environment built to sell food. The aim is to make most of those decisions once, in advance, somewhere I'm not hungry.

All claims are unchecked priors until sourced.

- Confidence that which named diet I pick matters less than whether I can keep to it: ~85%.
- Confidence that changing my food environment will do more than any amount of nutrition knowledge: ~80%.

## Ideas, ordered by the behaviour tools

Following the ranking in [Behaviour system](behaviour-system.md).

### 1. Decide once

- **Win at the grocery order, not at the pantry.** What's in the house gets eaten. Shopping is one decision a week; resisting is dozens a day.
  Ordering groceries online from a saved list removes the aisle temptations.
- **Default meals.** The same breakfast and lunch most days. Less variety means less overeating (~70%) and no deciding. Variety can live at dinner.
- **Outsource it.** A prepared-meal service with known calories and protein, or a weekly batch cook. Portion-controlled meals have decent trial support for weight loss (~70%).
- **Restaurant defaults.** Pick my order for each regular place once, ahead of time.
- **Medication is an option of this era.** GLP-1 drugs work by reducing appetite, which is the same lever by a different route.
  Trials show large average weight loss (~90%), with costs: price, side effects, muscle loss without training and protein, and regain after stopping.
  Worth an informed conversation with a doctor once the blood work is back; not a decision for this note.

### 2. Commitments with people

- The dietitian, with scheduled check-ins.
- **Photo log to a person.** Sending a photo of each meal to the dietitian or a friend. Less effort than calorie counting, and being seen changes choices.
- Whoever I eat with. If the household eats differently from me, the plan fails. Their buy-in is part of the design.

### 3. Rules instead of moderation

Bright lines need no judgment in the moment. Candidates, to pick one or two from:
- No calories from drinks.
- Protein at every meal.
- Nothing eaten straight from the package.
- Kitchen closed after dinner.
- Trigger foods are eaten out, never kept at home.

A fixed eating window is one more rule of this kind. It works mainly by cutting how much is eaten, not through anything special about timing (~75%).

### 4. Let physiology do the work

Foods that fill me up for fewer calories, so appetite does the restricting:
- **Protein first.** The most filling nutrient, and it protects lean mass during fat loss (~80%). The dietitian sets the number from the DEXA result.
- **Mostly unprocessed food.** In a controlled trial, people ate about 500 calories a day more on an ultra-processed diet with no difference in how full they felt (~85% that I'm recalling the result correctly).
  If that holds for me, one rule about processing replaces most calorie counting.
- **High-volume foods:** vegetables, fruit, soups, potatoes, legumes. More food on the plate for the same calories.
- **Sleep.** Short sleep raises appetite and intake the next day (~75%). Part of the diet plan, not separate from it.

### 5. Friction and cues

- Remove food-delivery apps from the phone.
- Nothing visible on counters except fruit.
- Buy single portions of treats, never multipacks.
- Opposing cues matter most here: the snack I can see is the snack I eat.

### 6. Feedback

- Daily weigh-in, read as a weekly average (single days are noise).
- Weekly waist measurement.
- Protein grams per day as the one number to count, if I count anything.

## Daily check-in and plan diary

Two linked ideas (2026-12-03): someone texts or calls me each day about yesterday's eating, and I keep a
diary where each day I decide what I'll eat and note how the previous day went. A sentence or two each.

Why this should work (unchecked priors):
- **Planning today's food in advance** moves the decision to a calm moment. It is "decide once" at a daily scale.
- **Reviewing yesterday** is self-monitoring, one of the most consistently supported techniques for weight loss (~80%).
- **A person on the other end** is what keeps the diary going past the first few weeks. Digital tools with human support hold people better than tools alone (~75%).
- **Short is the point.** A two-line entry I'll do for a year beats a detailed log I'll drop in a month.

### Diary format

Kept in `records/food-diary.md`. One entry a day, written at the same time and place each day:

```
2026-12-04
Yesterday: followed the plan / partly / no. One sentence on what happened and why.
Today: breakfast ..., lunch ..., dinner ..., snack ... (and anything tricky coming up, with a plan for it)
```

Rule for bad days: write the entry anyway. An honest "no, and here's why" is the data the experiment loop needs.

### Who checks in

Such services exist. Options, cheapest first, with what I found on 2026-12-03 (prices need confirming):

| Option | What it is | Cost |
|---|---|---|
| A friend or family member | I send the two lines daily; they reply | Free; depends on them keeping it up |
| Insurance-covered telehealth dietitian | Regular video visits plus messaging and meal logging in an app between visits. [Nourish](https://nourish.com/paid) and Fay are examples. Daily messaging is not confirmed for either | Often little or nothing with insurance (provider's claim) |
| Online nutrition coach with text check-ins | An individual coach who texts daily or several times a week | Roughly $100–$250/month by one [price guide](https://ntro.it.com/how-much-does-a-diet-coach-cost-2025-price-guide); one listing: $150/month for daily texts |
| Daily accountability coaching services | Services built around a coach reviewing my day every day (e.g. MyBodyTutor, GoalsWon, Coach.me; named from memory, not verified today) | Not confirmed |
| Claude | A scheduled daily prompt that asks for the two lines, logs them, and summarises the week for review | Already available |

Thoughts on choosing:
- A human who expects to hear from me is probably stronger accountability than an automated prompt (~70%).
- The dietitian route does double duty: professional advice and the check-in, possibly covered by insurance. Ask specifically how often they respond between visits.
- These combine well: the diary is the habit, a daily automated prompt makes sure it gets written, and a human reads it weekly or daily.

### Decision: ChatGPT Dots drives the daily check-in

Decided 2026-12-03: I already use ChatGPT Dots, so it will prompt the daily check-in. Using a tool that is already
part of my day is better than adding a new one.

Instructions to give it:

> Each day at [time], ask me two questions about my eating, one at a time.
> 1. "How did yesterday go against your plan?" I'll answer followed / partly / no, with one sentence on what happened and why.
> 2. "What will you eat today?" I'll list breakfast, lunch, dinner, and snacks, plus anything tricky coming up and my plan for it.
> Keep it to those two questions. Don't lecture or give nutrition advice unless I ask. If I miss a day, ask again the next day without comment
> and note the gap. Every Sunday, give me a short summary of the week: days followed, partly, and not; days missed; and any pattern in what went wrong.

Two things to settle:
- **Getting the record back here.** The weekly review needs the entries. Simplest: paste the Sunday summary into `records/food-diary.md`, or to Claude at the weekly review.
- **A human reader.** An automated prompt makes sure the entry gets written; a person reading it adds the accountability. The dietitian could be sent the weekly summary.

## Is there an SCM for diet?

Calorie counting is the brute-force approach: measure everything. The SCM question is whether one number I can grip would drag the rest along.
Candidates to run through the seven steps:

| Candidate | What it might absorb |
|---|---|
| Share of meals made from unprocessed food | Calories, fibre, satiety, food environment, cooking habit |
| Protein grams per day | Satiety, lean-mass protection, meal structure |
| Number of trigger foods kept in the house | Food environment, impulse eating |
| Meals eaten at home per week | Portions, processing, planning |

My first guess is that the first two together cover most of it (~55%).

## Before changing anything: find the pattern

The best intervention depends on *where* the excess comes from. Typical patterns each call for a different fix:
evening snacking, drinks, restaurant and takeaway meals, portions at dinner, eating at the desk, stress or boredom, weekends.

- [ ] **One-week photo log with no changes.** Every meal, snack, and drink, with time and place. This is the baseline for diet, the same way the DEXA is for body composition.
- [ ] From the log, name the top one or two sources of excess.
- [ ] Choose one or two interventions aimed at those, and log a prediction.

## Open questions

- Who else eats in my household, and who shops and cooks?
- Which pattern is mine?
- Run the diet SCM candidates through the seven steps.
- Source the claims above, starting with the ultra-processed food trial, protein and satiety, and diet-type comparisons.

## Update log

- 2026-12-03: first draft.
- 2026-12-03: added the daily check-in and plan diary.
- 2026-12-03: decided to use ChatGPT Dots as the daily check-in driver.
