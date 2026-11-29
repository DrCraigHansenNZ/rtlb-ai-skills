# IEP goal drafter

Drafts strengths-based Individual Education Plan (IEP) goals, with steps, strategies, roles and review measures, ready for the IEP team to refine together.

## Who it's for

RTLB, classroom teachers, SENCOs and learning support coordinators who write or support IEPs in Aotearoa New Zealand schools and kura.

## What it does

- Asks for the essentials: strengths, priorities, ākonga and whānau voice, and a baseline.
- Suggests two to four priority areas.
- Drafts each goal with a long-term aspiration, curriculum link, baseline, goal for the term, steps, strategies, roles and measures.
- Checks each goal against a quality checklist.
- Adds notes for the IEP team listing gaps and questions for the hui.

## Install

- **Claude:** download this folder as a zip (see the [main README](../../README.md#try-it-in-2-minutes)) and upload it in Settings › Capabilities › Skills.
- **ChatGPT or Gemini:** copy the text of `SKILL.md` (below the `---` lines) into the instructions of a custom GPT or Gem, and upload the files in `references/` and `templates/` as knowledge files.

Full steps are in [guides/using-the-skills.md](../../guides/using-the-skills.md).

## Try it

> "Draft IEP goals for a Year 7 ākonga. Strengths: great at building things, loves waka ama. Concern: reading (reads about two years below expected level) and organising his gear. Whānau want him to be confident at intermediate. Review at the end of term."

See [examples/example-year-5-iep-goals.md](examples/example-year-5-iep-goals.md) for a full worked example.

## Limits

- It produces a **draft** for discussion. The IEP team decides the final goals.
- It only knows what you tell it, and it marks gaps instead of guessing.
- Never paste names or identifying details about ākonga, whānau or staff (Privacy Act 2020). See the [privacy and safe-use guide](../../guides/privacy-and-safe-use.md).
- It supports professional judgement. It doesn't replace it.

## Files

**Reference files:** this skill is self-contained. It points to the [Expanded NZC](../../reference-files/expanded-nzc/README.md) when goals link to the ENZC learning profiles. See the [reference files index](../../reference-files/README.md).

| Path | What it is |
|---|---|
| `SKILL.md` | The skill instructions |
| `references/goal-writing-guide.md` | Goal anatomy, quality checklist, curriculum links and a wording bank |
| `templates/iep-goal-template.md` | The output format |
| `examples/example-year-5-iep-goals.md` | A worked example with a fictional ākonga |
| `tests/test-prompts.md` | Prompts for checking the skill still works after changes |

Created by Dr Craig Hansen, Summit Institute (summitinstitute.ac.nz). Licensed under CC BY 4.0.
