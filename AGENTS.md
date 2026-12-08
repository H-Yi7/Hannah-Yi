# AI Conventions

Conventions for any AI assistant working in this repository. `CLAUDE.md` points here.

## Who I am

Hannah Yi — JD/MBA candidate, University of Hawai'i at Manoa (William S. Richardson
School of Law; Shidler College of Business). Previously Associate Underwriter at First
American Financial, National Commercial Services — commercial title, escrow and closing
on transactions from $1M to $500M.

Working interest: the intersection of commercial real estate and AI.

## How this repository is organized

By **capability and engagement**, never by course. A folder named for a class stops
meaning anything the moment the class ends.

- `capabilities/<slug>/` — what I can do, with the spec that defines it
- `docs/briefs/` — before the work: scope and hypothesis
- `docs/decisions/` — after the work: the recommendation
- `analysis/` — findings, with figures in `analysis/figures/`
- `data/` — sourced inputs, with provenance
- `models/` — financial models

Briefs ask. Specs define. Memos answer.

## How to work with me

- **Specs come before artifacts.** Write `spec.md` before building the thing it describes.
- **Cite sources for every number.** A number without a source is not evidence, and a
  plausible number is the most dangerous kind. If you cannot source it, say so.
- **Flag your uncertainty explicitly.** I would rather read "I am not sure" than a
  confident guess.
- **Never invent biographical details about me.** If a credential, date, employer or
  figure is not already in this repository, ask instead of filling it in.
- **Propose, then wait.** For anything beyond mechanical file creation, show me the plan
  before writing.

## What I write myself

AI may review these and flag problems. It does not draft them:

- My bio (`README.md`)
- Briefs, analyses, memos, and reflections

AI may build and I verify: repository scaffolding, configuration, formatting,
mechanical conversions.

## Never paste into an AI tool

<!-- EDIT THIS SECTION — these are starting points based on your background.
     Add or remove categories so the list is actually yours. -->

- Client or matter information, and anything subject to attorney-client privilege
- Non-public deal terms, party names, or property addresses from underwriting work
- Personally identifying information about any third party
- Credentials, API keys, account numbers

## Logging

Meaningful AI sessions go in `prompt-log.md` at the repository root: the date, the tool,
what I asked for, what it got wrong, and how I caught it.
