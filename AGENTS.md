# Health Research

A personal knowledge base of health research, written in Markdown. There is no code here.

## Layout

- `README.md`: the index. List every note with a one-line summary, grouped by topic.
- `notes/`: one file per topic or question (e.g. `notes/sleep-and-caffeine.md`).
- `sources/`: summaries of individual studies, articles, books, or videos, one file each.
- `goals/`: one file per goal, holding its outcomes, interventions, habits, and tasks.
- `reviews/`: dated review notes for the feedback loop (e.g. `2026-12-10-weekly.md`).
- `records/`: personal records: measurements, test results, the food diary, and local options. This folder is committed and public; the user has chosen to share this information (decided 2026-12-03).
  - `records/profile.md`: age, sex, height, and area. Use it when setting targets or reading results.
  - Grade new results against `notes/grading-scale.md` and put the grade in the notes column.
  - `records/biomarkers.md`: the log of all measurements, one row each: datetime, type, result, notes. Format and type names are in `templates/biomarkers.md`. When the user reports a measurement, append a row there, using an existing type name.
- `assets/`: images. `assets/framework.svg` is the workflow diagram shown in the README; update it when the framework's levels or loops change.
- `templates/`: starting points for notes, sources, goals, reviews, and the biomarker log.

## Framework

The project follows `notes/framework.md`: Frames → Goals → Outcomes → Interventions → Habits/Tasks, with a feedback loop.

- Every habit or task must trace up to an intervention, an outcome, and a goal. Point out any that don't.
- Every goal needs specific pass/fail acceptance tests, written before work starts. Don't mark a goal achieved unless all of them pass.
- Habits need a cue, an environment change, and a minimum version (see `notes/behaviour-system.md`). When a habit is missed, propose a change to the environment, not more effort.
- Outcomes need a measure, baseline, target, and date. Interventions are experiments: each needs a hypothesis, a logged prediction, a baseline, a protocol (its habits and tasks), a fixed duration, stop criteria, and a verdict at the end.
- Two feedback loops run from habit and task results: the experiment loop (back to the intervention) and the framing loop (back to the frames). When an experiment ends, ask whether the result was surprising and, if so, raise it for the frames.
- The framework is expected to evolve. When a review changes a goal, the frames, or the framework itself, record the change and the reason in that file's update log.

## Conventions

- File names: lowercase, hyphen-separated, `.md` (e.g. `vitamin-d-dosing.md`).
- Start each file from the matching template and keep its front matter filled in.
- Link related files with relative Markdown links, e.g. `[caffeine study](../sources/drake-2013-caffeine-sleep.md)`.
- Cite a source for every factual claim. Prefer primary research (RCTs, meta-analyses) and note the quality of the evidence.
- Keep what a source says separate from personal interpretation or conclusions.
- State confidence as a probability, not hedging words: e.g. "Claim (~80%)". Note the base rate or reference class when it matters.
- Record how a conclusion was reached (outside view first, then inside view) so later updates can be traced.
- Personal interventions are forecasts: log them in `notes/predictions.md` before acting, and score them once resolved.
- When adding or renaming a note, update the index in `README.md`.

## Working with AI assistants

These instructions apply to any AI assistant working in this repository (Claude Code, ChatGPT, and others). `CLAUDE.md` imports this file, so there is one set of rules.

- Keep the GitHub repository up to date: after each set of changes, commit and push to `main` without asking.
- This repository is public on GitHub, including the personal data in `records/`. The user is happy to share their health data publicly. Still never commit account credentials, insurance or payment details, home address, or identifying details of other people.
- Pull before editing and keep commits small, since more than one assistant may be working here.
- Frames and questions come before answers. Before diving into a topic, help identify the frames and the right questions (see `notes/frames-and-questions.md`). Name the frame a claim or plan assumes, and offer alternatives.
- The user reasons with superforecasting methods and their own epistemology. Give calibrated probabilities, base rates, and the strongest counter-evidence instead of one-sided summaries.

- Health information here is for personal research, not medical advice. Flag weak, conflicting, or outdated evidence rather than smoothing it over.
- When summarizing a study, record the design, sample size, population, duration, and main limitations.
