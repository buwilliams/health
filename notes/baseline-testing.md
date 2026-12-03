---
title: Baseline testing
created: 2026-12-03
updated: 2026-12-03
tags: [baseline, measurement, bloodwork]
status: in-progress
---

# Baseline testing

## Question

What will the baseline tests tell me, and how do I get clean, repeatable numbers from them?

## Summary

Planned order through Fitnescity: DEXA scan, RMR test, VO2 max test, and blood work
(Elite Health Profile panel plus a Comprehensive Metabolic Panel). Results go in `records/`.

This covers all three target metrics from [the SCM analysis](scm-body-composition.md) and most of the floor checks.

- Confidence that this is a sound baseline for physical health: ~85%.
- Gaps: Lp(a), blood pressure, waist measurement, and anything for mental health.

Not medical advice. Out-of-range results go to a doctor.

## What each test gives

| Test | Gives | Role |
|---|---|---|
| DEXA scan | Body fat %, lean mass (kg), visceral fat estimate, bone density | Target metrics 1 and 2 |
| VO2 max test | Aerobic capacity, heart-rate thresholds, heart-rate recovery | Target metric 3; the thresholds set training zones |
| RMR test | Calories burned at rest per day | Input for planning food intake |
| Blood work | Micro-scale markers: blood sugar, cholesterol, inflammation, liver, kidney, hormones, vitamins | Floor checks; the micro-scale baseline |

## RMR test

**What it is.** Resting metabolic rate is the energy the body uses at complete rest: breathing, circulation, keeping cells alive.
It is usually the largest share of daily energy use, roughly 60–70% for a sedentary person (~80%, unchecked).

**How it works.** I lie still for 15–20 minutes breathing through a mask. The machine measures oxygen in and carbon dioxide out
(indirect calorimetry), which shows how much fuel is being burned. Source: [Fitnescity RMR page](https://www.fitnescity.com/resting-metabolic-rate-info).

**Two results:**
- **REE (resting energy expenditure):** calories per day at rest. This is the number that matters.
- **RQ (respiratory quotient):** the ratio of carbon dioxide out to oxygen in. About 0.7 means mostly fat is being burned, about 1.0 mostly carbohydrate.
  At rest it is noisy and shifted by recent meals, so I shouldn't read much into one reading (~70%).

**What it's for.** Total daily energy use is roughly RMR multiplied by an activity factor (about 1.2 for desk-bound up to 1.5 for moderately active).
That gives a starting point for an energy deficit that isn't a guess. Standard equations based on age, height, and weight
are usually within about 10% (~70%), so the measured value mainly helps if I'm an outlier.

**Limits.**
- The activity factor is still an estimate, so the total remains approximate. The real check is whether weight and waist move as predicted.
- RMR tracks lean mass closely, so the DEXA result already predicts much of it.
- Of the four tests, this adds the least. Useful once; little reason to repeat often, except to see how much RMR drops after significant weight loss.

## Blood work

Fitnescity's blood panels are run by Quest Diagnostics ([Fitnescity blood panels](https://www.fitnescity.com/blood-panels-by-quest-diagnostics)).
The contents below are from [Quest's Elite Health Profile page](https://www.questhealth.com/product/elite-health-profile/18386.html), read 2026-12-03.
**To confirm:** that the Fitnescity "Elite Health Profile Panel" is the same product with the same contents.

| Group | Markers | What it shows | Link to my frames |
|---|---|---|---|
| Blood sugar | Glucose, HbA1c, insulin | Glucose is today's level; HbA1c is the roughly three-month average; fasting insulin shows how hard the body is working to hold glucose steady | Insulin often rises years before glucose does. The earliest warning of what abdominal fat does at the micro scale |
| Cholesterol | Total, LDL, HDL, triglycerides, ApoB | Heart and artery risk. ApoB counts the particles that carry cholesterol into artery walls and is probably a better risk marker than LDL alone (~80%) | High triglycerides with low HDL is a typical pattern with abdominal fat |
| Inflammation | hs-CRP | Background inflammation. Meaningless during or just after illness, injury, or hard exercise | Expected to fall as abdominal fat falls |
| Comprehensive Metabolic Panel (14 markers) | Glucose, calcium, sodium, potassium, chloride, bicarbonate, kidney markers (BUN, creatinine), liver markers (ALT, AST, ALP, bilirubin), albumin, total protein | Kidney and liver function, salt and fluid balance | Raised liver enzymes (ALT) can signal fat in the liver, common with abdominal fat |
| Complete blood count | Red cells, haemoglobin, white cells, platelets | Anaemia, infection, blood disorders | General screen |
| Thyroid | TSH, free T4, free T3 | Thyroid function, which sets metabolic pace | Rules out a thyroid cause for weight or energy problems |
| Hormones | Total testosterone | Affects muscle, energy, mood | Tends to be lowered by excess body fat; relevant to building lean mass |
| Vitamins and iron | Vitamin D, B12, folate, ferritin | Common deficiencies; ferritin reflects iron stores | Energy and cognition |
| Urinalysis | Urine screen | Kidney and urinary health | General screen |

### The separate Comprehensive Metabolic Panel looks redundant

Quest's Elite Health Profile already lists a CMP. If the Fitnescity panel is the same product, the standalone CMP ($49 on Fitnescity's page) duplicates it.

### Not included

- **Lp(a):** an inherited cholesterol particle that raises heart risk and barely changes with lifestyle. Generally recommended once in a lifetime (~80%). Quest lists it under an "Advanced Heart Health" add-on.
- **Blood pressure:** not a blood test. A home cuff, measured over a week, covers it.
- **Waist measurement:** tape measure, for the weekly proxy.
- **Mental health:** PHQ-9 and GAD-7 questionnaires, free, self-administered.

## Getting clean numbers

Preparation, from the provider pages:

| Test | Preparation |
|---|---|
| Blood work | Fast 8–12 hours, water only |
| RMR | Fast 12 hours; no caffeine or alcohol for 12 hours; no moderate or hard exercise for 24 hours |
| DEXA | Fast about 4 hours; arrive hydrated; no calcium supplements for 24 hours; no metal on clothing |
| VO2 max | No exercise for 24 hours; hydrated; no heavy meal for 2–3 hours before |

Order matters:
1. **Blood draw before the VO2 max test**, ideally on a different day. An all-out effort temporarily raises inflammation and muscle and liver markers, which would distort the baseline (~80%).
2. **RMR before VO2 max** if done in one visit (the provider requires this).
3. A single fasted morning can cover blood, DEXA, and RMR. VO2 max can follow after a light snack, or on another day.
4. Take the tests when well: no recent illness, and a normal week of sleep and eating.

Repeatability:
- Use locations I can return to. Same DEXA machine and same VO2 max protocol (treadmill or bike) each time.
- Record the conditions with each result: time of day, fasting hours, sleep the night before.

VO2 max is a test to exhaustion. I train regularly, so the effort itself is familiar; a doctor's clearance is still worth having if there are any heart symptoms, known conditions, or family history.

## Forecast before the results arrive

Before opening any result, write predictions for the main numbers (body fat %, lean mass, VO2 max, HbA1c, ApoB, RMR) with ranges.
Scoring them shows how well I know my own body, and where my model is off. Keep these in `records/`, written before the results are opened.

## Retest rhythm (starting guess)

| Test | Interval |
|---|---|
| DEXA | About every 12 weeks |
| VO2 max | Every 3–6 months |
| Blood work | Every 6–12 months, sooner for anything out of range |
| RMR | Rarely; after major weight change |

## Open questions

- [ ] Confirm the Fitnescity Elite panel's contents and whether it includes a CMP.
- [ ] Add Lp(a)?
- [ ] Which locations, and can I return to the same ones?
- [ ] Source the unchecked claims here (RMR share of energy use, equation accuracy, effect of hard exercise on blood markers, ApoB vs LDL, Lp(a) guidance).

## Update log

- 2026-12-03: created from the planned Fitnescity order.
