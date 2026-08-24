# rfc-template.md — RFC and design doc templates for Claude Code, Claude Cowork, and human engineers

> Two Markdown RFC (Request for Comments) templates - a one-page **startup** edition and a full **enterprise** edition - built to be filled in by Claude Cowork's `/system-design` skill or by hand. Use this repo as a GitHub template and every design doc your team writes arrives in the same shape.

[![Use this template](https://img.shields.io/badge/GitHub-Use%20this%20template-2ea44f?logo=github)](https://github.com/Guidogl/rfc-template/generate)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Academy](https://img.shields.io/badge/Claude%20Academy-Write%20the%20design%20doc-d97757)](https://academy.claude.com/use-cases/design-doc)

## Why this exists

Design docs tend to fail in one of two ways: nobody writes them because the template is intimidating, or everybody writes them differently and review time goes to formatting instead of the decision. This repo gives you a template that matches the size of the change, and a workflow where an AI assistant does the structure and prior-art lookup so you spend your time on the judgement call.

It is the companion to the Claude Academy use case [**Write the design doc or RFC**](https://academy.claude.com/use-cases/design-doc), which shows how to point Claude Cowork at a folder containing `rfc-template.md`, your notes, and past RFCs, and get a structured draft with approaches and trade-offs filled in.

## Pick a template

| | `rfc-template.md` (startup) | `templates/rfc-template-enterprise.md` |
| :-- | :-- | :-- |
| **Length** | One page | Four to eight pages |
| **Sections** | Summary, Problem, Goals, Proposal, Alternatives, Trade-offs, Rollout, Open questions | Adds Background, Abandoned ideas, Implementation, UX, Security & compliance, Performance, Reliability, Cost, Testing, Approval matrix, Revision history |
| **Approval** | Reviewers on the PR | Named approvers per function, sign-off table |
| **Best for** | Teams under ~30 engineers, weekly shipping, reversible changes | Regulated industries, platform changes, multi-team migrations, anything that needs a paper trail |

Both share the same core: a problem statement a newcomer can understand, two or three real alternatives in a table, an explicit recommendation, and open questions the author cannot answer alone.

## Quick start

**Option A — use as a GitHub template repo**

1. Click **Use this template** → **Create a new repository**.
2. Delete the template you don't need.
3. Write your first RFC in `rfcs/0001-<kebab-title>/README.md`.

**Option B — copy one file**

```bash
curl -O https://raw.githubusercontent.com/Guidogl/rfc-template/main/rfc-template.md
```

**Option C — draft with Claude Cowork** (the [Academy](https://academy.claude.com/use-cases/design-doc) workflow)

1. Put `rfc-template.md`, your notes or one-pager, and any prior RFCs in one folder.
2. Point Cowork at the folder and paste:

   > Write a design doc for `<change>`. Look up prior art and architecture constraints, then draft the proposal in our RFC template: problem, goals and non-goals, two or three approaches with trade-offs, the recommendation, and open questions. Flag anything you're not confident about. I'll fill in the parts only I know.

3. Optional: install the [Engineering plugin](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=engineering) and run `/system-design` instead of writing the prompt.

A `CLAUDE.md` is included so Claude Code and Cowork follow the template, cite prior RFCs, and mark unverified claims automatically.

## Repository layout

```
rfc-template.md                          # startup edition (default)
templates/rfc-template-enterprise.md     # enterprise edition
rfcs/                                    # your numbered RFCs live here
  NNNN-kebab-title/README.md
CLAUDE.md                                # instructions for AI-assisted drafting
.github/ISSUE_TEMPLATE/rfc-proposal.md   # lightweight intake before a full RFC
```

## RFC lifecycle

```
Draft → In review → Accepted | Rejected → Implemented | Superseded | Obsolete
```

- **Number** RFCs sequentially; the number never changes even if the title does.
- **Never delete** rejected alternatives or abandoned ideas — move them to the relevant section with the reason. Future readers walk the same path.
- **Supersede, don't edit** an accepted RFC. Open a new one that lists the old number in `Supersedes`.

## Writing guidance

- **Problem before solution.** If the Background section can't be handed to a random engineer and give them nearly full context, it isn't done.
- **Force two or three approaches.** A single option is a sales pitch, not a design doc. Include "do nothing".
- **Goals must be measurable; non-goals must be explicit.** Most review noise comes from unstated scope.
- **Say what is irreversible.** Reviewers calibrate their attention on this.
- **Bold the lead phrase** in lists (`**Format** should be …`) so the point scans.

## Prior art and sources

This template synthesises conventions from several well-known RFC processes:

- [HashiCorp RFC template](https://works.hashicorp.com/articles/rfc-template) - Overview / Background / Proposal structure, the "newcomer test" for Background, the Abandoned Ideas section
- [TensorFlow community RFC template](https://github.com/tensorflow/community/blob/master/rfcs/yyyymmdd-rfc-template.md) - the review checklist (performance, dependencies, compatibility, platforms)
- [Rust-style RFC template](https://github.com/time-machine-project/requests-for-comments/blob/master/files/template/RFC-template.md) - Summary / Motivation / Detailed design / Drawbacks / Alternatives / Unresolved questions
- [IETF RFC 5322](https://www.rfc-editor.org/info/rfc5322/) - the origin of the header-field convention (`Field: value`) used in the metadata block
- [Claude Academy — Write the design doc or RFC](https://academy.claude.com/use-cases/design-doc) — the AI-assisted drafting workflow this repo is built for

## Contributing

Open a PR against either template. Keep the startup edition on one page; anything that grows it belongs in the enterprise edition.

## License

MIT. Templates are free to copy into private repositories without attribution.
