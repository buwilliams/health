# Biomarkers

One row per measurement. Newest at the bottom.

- **datetime:** `YYYY-MM-DD HH:MM`, local time.
- **type:** a short, fixed name, so the same marker is always spelled the same way (list below).
- **result:** the number with its unit.
- **notes:** conditions and source: fasted or not, device or lab, anything unusual (poor sleep, illness, hard training the day before).

A test with many markers (blood work, DEXA) gets one row per marker, all with the same datetime.

| datetime | type | result | notes |
|----------|------|--------|-------|
| 2026-01-01 07:00 | weight | 00.0 kg | example row: home scale, after waking, before eating |

## Type names

Add new ones here before first use.

| Group | Types |
|---|---|
| Activity | `activity` (what and how long in the result; effort and anything notable in the notes) |
| Daily / weekly | `weight`, `food-weight` (grams of food and weighed drinks for the day), `waist`, `resting-hr`, `blood-pressure`, `sleep-hours` |
| Targets (DEXA, VO2 max test) | `body-fat-pct`, `lean-mass`, `vo2max` |
| DEXA extras | `fat-mass`, `visceral-fat`, `bone-density` |
| Metabolism | `rmr` |
| Strength | `strength-<lift>` e.g. `strength-squat` |
| Blood: sugar | `glucose`, `hba1c`, `insulin` |
| Blood: cholesterol | `total-cholesterol`, `ldl`, `hdl`, `triglycerides`, `apob`, `lpa` |
| Blood: other | `hs-crp`, `alt`, `ast`, `creatinine`, `tsh`, `testosterone`, `vitamin-d`, `b12`, `ferritin` |
| Mood | `phq9`, `gad7` |
