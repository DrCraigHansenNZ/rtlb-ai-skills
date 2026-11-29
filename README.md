# RTLB AI Skills

Free AI skills and guides that help Resource Teachers: Learning and Behaviour (RTLB) in Aotearoa New Zealand with the paperwork side of their mahi, so there's more time for the relational work that matters.

These skills support professional judgement. They never replace it. Never paste identifiable information about ākonga, whānau or staff into an AI tool (Privacy Act 2020).

## Who it's for

- **RTLB** and RTLB cluster leaders
- **Teachers, SENCOs and learning support coordinators** working alongside RTLB
- **Specialist and satellite-class teachers** supporting ākonga with complex learning needs

## Try it in 2 minutes

The quickest way to try a skill, in any AI tool:

1. Open a skill folder below, for example [`skills/iep-goal-drafter`](skills/iep-goal-drafter).
2. Open `SKILL.md`, and copy everything below the second `---` line.
3. Paste it into a new chat, then add your request with **no identifying details**. For example: "Draft IEP goals for a Year 4 ākonga who loves drawing and finds writing hard. Whānau want her to enjoy school."

To install a skill properly:

- **Claude:** zip the skill folder and upload it in Settings › Capabilities (Skills). Claude then uses it automatically when your request matches.
- **ChatGPT:** create a custom GPT, paste the `SKILL.md` text into Instructions, and upload the `references` and `templates` files as Knowledge.
- **Gemini:** create a Gem, paste the `SKILL.md` text into Instructions, and add the `references` and `templates` files.

Step-by-step instructions: [guides/using-the-skills.md](guides/using-the-skills.md)

## What's inside

### Skills: Goals and plans (first release)

| Skill | What it does |
|---|---|
| [iep-goal-drafter](skills/iep-goal-drafter) | Drafts strengths-based IEP goals with steps, strategies, roles and measures, ready for the IEP team to refine |
| [data-to-smart-goal](skills/data-to-smart-goal) | Turns de-identified data into a baseline summary, SMART goals and a monitoring plan |
| [expanded-curriculum-accommodations](skills/expanded-curriculum-accommodations) | Plans learning, adaptations and accommodations using the Expanded New Zealand Curriculum (ENZC) |
| [transition-and-closure](skills/transition-and-closure) | Drafts transition plans, one-page ākonga profiles and RTLB closure summaries |

More skills are planned, including hui notes, observations, funding applications, resources and communication. Tell us what you'd find most useful by [requesting a skill](https://github.com/DrCraigHansenNZ/rtlb-ai-skills/issues/new/choose).

### Folders

| Folder | What's in it |
|---|---|
| [`skills/`](skills) | One folder per skill: `SKILL.md`, references, templates, examples, test prompts and a README |
| [`guides/`](guides) | [Privacy and safe use](guides/privacy-and-safe-use.md), [te ao Māori and cultural guide](guides/te-ao-maori-and-cultural-guide.md), [using the skills](guides/using-the-skills.md) |
| [`reference-files/`](reference-files) | Source documents behind the skills, such as the Ministry of Education's [Expanded New Zealand Curriculum](reference-files/expanded-nzc) (original PDFs plus easy-to-read Markdown) and a lesson planning framework. The [index](reference-files/README.md) shows which files each skill uses and which are background reference only. |

## Example output

Here's part of what `iep-goal-drafter` produced for a fictional Year 5 ākonga ([full example](skills/iep-goal-drafter/examples/example-year-5-iep-goals.md)):

> **Goal for this term:** After telling his story aloud and drawing a plan, [Ākonga] will write at least three connected sentences using a personal word bank, in 3 out of 4 writing sessions, by Week 9 of Term 3.
>
> **Teaching strategies and supports:** Use rugby league and whānau events as writing topics. Personal word bank, including te reo Māori words he uses. Talk first, then draw, then write…
>
> **Notes for the IEP team:** Gaps to fill: the ākonga's own words for both goals; a current writing sample to confirm the baseline.

Every skill has worked examples in its `examples/` folder. All examples use made-up ākonga.

## Requested by RTLB in these clusters

These skills were requested by RTLB in the following clusters, through a survey run by Summit Institute in 2026:

- RTLB Cluster 6
- RTLB Cluster 9
- RTLB Cluster 32
- Aoraki RTLB Cluster 37

They are based on the tasks RTLB said they would most like help with. This doesn't mean the clusters have tested or endorsed the skills. Please check every output yourself (see the [Disclaimer](DISCLAIMER.md)).

## Licence and credit

Created by Dr Craig Hansen, Summit Institute ([summitinstitute.ac.nz](https://summitinstitute.ac.nz)).

© 2026 Dr Craig Hansen, Summit Institute. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt these resources, including for your own cluster, as long as you credit **Dr Craig Hansen, Summit Institute**. Suggested credit line:

> Based on RTLB AI Skills by Dr Craig Hansen, Summit Institute (summitinstitute.ac.nz), licensed under CC BY 4.0. https://github.com/DrCraigHansenNZ/rtlb-ai-skills

See [LICENSE](LICENSE) for the full terms.

**Exception:** the Expanded New Zealand Curriculum files (in [`reference-files/expanded-nzc/`](reference-files/expanded-nzc) and copied into the `expanded-curriculum-accommodations` skill) are © Crown copyright, Ministry of Education, and licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). They may be reused for non-commercial purposes only, with credit to the Ministry of Education.

To cite this repository, use the **Cite this repository** button on GitHub (from [CITATION.cff](CITATION.cff)).

Please also read the [Disclaimer](DISCLAIMER.md). This is not official Ministry of Education guidance.

## Feedback

Suggestions, corrections and skill requests are very welcome.

- [Report a problem](https://github.com/DrCraigHansenNZ/rtlb-ai-skills/issues/new/choose) if a skill gives a poor or unsafe result, or something is wrong.
- [Request a skill](https://github.com/DrCraigHansenNZ/rtlb-ai-skills/issues/new/choose) for a task you'd like help with.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for how to suggest improvements.

Please never include real ākonga, whānau or staff information in issues.
