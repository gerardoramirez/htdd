# Changelog

Dated practice summaries live in [REVISIONS/](REVISIONS/README.md).

Latest: [2026-12-08](REVISIONS/2026-12-08.md).

## Parallel workstreams (2026-12-08)

- `MILESTONES/CURRENT.md` names every governing workstream. One entry is a complete file. A second entry is how parallel work is named.
- Every workstream binds the product exclusions. A workstream may add exclusions and may not omit a product exclusion.
- A change that would affect another governing workstream is written under Dependency order on both milestones before it is built. The side that does not land first leaves that change out.
- Two governing lists that disagree, two owners of one area, or two edits that would disagree on a living root file stop for a person.

## Starter kit folders (2026-11-28)

- `METHOD/` is one reserved file. The four empty snapshot folders are no longer part of the kit. A snapshot creates them when a product asks for one.
- `HUMAN_TRUTHS/` and `DISCOVERIES/` at the repository root stay the method. The same names inside the kit stay the product's blank pages.

## Adoption on an existing product (2026-11-19)

- The internal bootstrap names direct users, internal users, and the person at the far end, and asks what each must never reach. An experience that was not lived is written as an inference.
- A milestone Deferred section records a decision to do something later. It is separate from exclusions, open questions, and deferred validation.
- A product that already exists labels prior work as baseline, evidence, or governing. Specs keep what and how. The kit keeps why and guardrails.
- `SOURCE.md` records where the copy's commit hash comes from, and the product README sentence the kit expects.

## Project init (2026-11-17)

- A new starter-kit copy begins at `INIT.md`. A person sets `builder`, `bootstrap`, and `experience_arc` in `PROJECT.yaml`. An agent may record the answers and may not choose them.
- `internal_b2b` opens a team bootstrap. It names the direct user and the person at the far end, and it asks for a person before a capability.
- `experience_arc: false` lets a milestone govern without the arc files. A missing `PROJECT.yaml` on an older copy is not that setting.
- The builder label is recorded for later guidance. It does not change the path.

## Public method beta (2026-11-16)

- Removed one product's exclusions from the portable kit and methodology. A project names the exclusions it binds.
- Generalized the 2026-11-01 practice note so it keeps the operating pattern without that product's implementation story.
- Published the recognition board as one product's illustration. It does not bind other projects.
- Added [BETA.md](BETA.md) for what a public-beta reader may rely on, and [NOTICE](NOTICE) for the copyright holder.
- Left the example milestone as a template. `CURRENT.md` names no governing milestone until a project writes one.

## Governing stops (2026-11-01)

- A stale agent file stops implementation. A milestone is not governing until it restates what still binds.
- A quality pass cannot add a surface, collection, access path, invitation channel, or discovery query.
- A contract change updates the milestone status record. A red contract test means the ticket is not implemented.
- Product repositories that already copied the kit follow the migration note in that revision.

## Repository Cleanup (2026-10-03)

- Updated starter-kit source links to the canonical `htdd` repository.
- Moved Project Structure into the methodology guides and added a draft discovery workbook.
- Edited the recognition storyboard into a worked Experience Board example, with validation limits stated.
- Trimmed internal product ticket references from methodology revision notes.
- Folded the relationship-centered vision into the introduction.
- Removed redundant empty root documents and labeled unfinished canonical pages.
- Documented ownership boundaries for the public method, commercial application, and private canon.
