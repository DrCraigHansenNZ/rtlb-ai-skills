# Data to SMART goal

Turns de-identified classroom data into a clear baseline summary, a SMART goal, and a simple monitoring plan.

## Who it's for

RTLB, teachers, SENCOs and learning support coordinators who have collected data (tallies, running records, observations, ABC notes) and need a measurable goal.

## What it does

- Summarises the data honestly, showing the working for any calculation.
- Points out patterns to check with the team, and what's going well.
- Says when the data is too thin and suggests how to strengthen it.
- Drafts SMART goals that use the same measure as the baseline, and explains the target.
- Suggests a realistic monitoring plan, with a decision rule and a printable tally sheet.

## Install

- **Claude:** download this folder as a zip and upload it as a skill. See [guides/using-the-skills.md](../../guides/using-the-skills.md).
- **ChatGPT or Gemini:** paste the text of `SKILL.md` (below the `---` lines) into a custom GPT or Gem, and upload `references/` and `templates/` as knowledge files.

## Try it

> "Year 4. Teacher recorded minutes on task in independent writing over 6 sessions: 4, 6, 3, 5, 7, 4 (out of 20 minutes). He writes more when the topic is about his whānau. Review in 8 weeks."

Worked examples: [frequency data](examples/example-frequency-data-to-goal.md) · [reading data](examples/example-reading-data-to-goal.md)

## Limits

- It works only with the data you give it, and it says so when the data is thin.
- Patterns are hypotheses for the team to check, not conclusions. It doesn't diagnose.
- Use de-identified data only (Privacy Act 2020). See the [privacy and safe-use guide](../../guides/privacy-and-safe-use.md).
- It supports professional judgement. It doesn't replace it.

## Files

**Reference files:** this skill is self-contained and doesn't use any files from [`reference-files/`](../../reference-files/README.md).

| Path | What it is |
|---|---|
| `SKILL.md` | The skill instructions |
| `references/data-and-measurement-guide.md` | Data types, quality checks, target setting, the SMART checklist and simple calculations |
| `templates/smart-goal-template.md` | The output format and a blank tally sheet |
| `examples/` | Two worked examples with fictional ākonga |
| `tests/test-prompts.md` | Prompts for checking the skill still works after changes |

Created by Dr Craig Hansen, Summit Institute (summitinstitute.ac.nz). Licensed under CC BY 4.0.
