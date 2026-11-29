# Reference files

Source documents that sit behind the skills. Some are **used by a skill** (a copy travels inside the skill folder, or the skill tells the AI to read it). Others are **background reference** for people, and no skill depends on them.

You don't need anything in this folder to use the skills. Each skill folder already contains everything it needs.

Every file is marked with who created it:

- **Dr Craig Hansen, Summit Institute:** original work. Credit Dr Craig Hansen, Summit Institute (CC BY 4.0).
- **Ministry of Education:** official documents, kept unchanged in `original/`, with Markdown versions so AI tools can read them easily. Credit the Ministry of Education (CC BY-NC 4.0).

## Used by the skills

| File | Created by | Used by | How |
|---|---|---|---|
| [Expanded NZC: full resource (Markdown)](expanded-nzc/expanded-nzc-supporting-resource.md) | Ministry of Education | `expanded-curriculum-accommodations`, `iep-goal-drafter` | A copy is in the accommodations skill's `references/` folder, and the skill quotes its learning profiles, practices and teaching considerations. The IEP skill points to it when linking goals to the learning profiles. |
| [Expanded NZC: original PDF](expanded-nzc/original/ENZC-Resource-For-Students-with-Complex-Learning-Needs.pdf) | Ministry of Education | As above | The official source, unchanged. If the Markdown and the PDF differ, the PDF is correct. |
| [Expanded NZC: web page FAQ (Markdown)](expanded-nzc/expanded-nzc-web-faq.md) | Ministry of Education | `expanded-curriculum-accommodations`, `iep-goal-drafter` | The source of FAQ statements the skills quote, for example that IEP reporting should reflect progress toward personalised goals |

## Background reference (not used by any skill yet)

| File | Created by | What it is |
|---|---|---|
| [Lesson planning framework](lesson-planning-framework/lesson-planning-framework.md) | **Dr Craig Hansen, Summit Institute** | A lesson plan structure from Dr Hansen's analysis of about 30 Ministry of Education example lesson plans, combined with gradual release (I do, We do, You do) and OCTA assessment (observations, conversations, tasks, assessment tools) |
| [Expanded NZC: information sheet (Markdown)](expanded-nzc/expanded-nzc-info-sheet.md) and [original PDF](expanded-nzc/original/ENZC-Info-sheet.pdf) | Ministry of Education | A 3-page overview of the ENZC, with FAQs. Useful for explaining the ENZC to colleagues and whānau. |

## Licences in this folder

- **Ministry of Education files** (`expanded-nzc/`) are © Crown copyright and licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): free for non-commercial use, with credit to the Ministry of Education. The licence doesn't cover the Ministry's logos. These files are an exception to this repository's CC BY 4.0 licence. See [expanded-nzc/README.md](expanded-nzc/README.md).
- **Summit Institute files** are licensed under CC BY 4.0, like the rest of the repository.

## Adding a reference file

1. Check the licence first. Only add documents that the licence allows to be shared. Otherwise, link to them.
2. Put the file in its own subfolder, with the original (for example a PDF) and a Markdown version.
3. Add a source and licence note at the top of the Markdown file.
4. Add a row to the right table above, saying which skills use it.
