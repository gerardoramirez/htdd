# Project Structure

Every HTDD project begins with the same architecture.

Not because folders matter.

Because consistency allows the methodology to scale.

The destination is a convention, not a requirement. Recommended: `docs/htdd/`. Also valid: `docs/`, `htdd/`, `design/htdd/`, or any path the team already uses for product writing. After the copy, one sentence in the product README should name the path.

```text
<destination>/
  README.md
  SOURCE.md
  INIT.md
  PROJECT.yaml
  AGENTS.md
  PROJECT_BOOTSTRAP.md
  PROJECT_BOOTSTRAP_INTERNAL.md
  HUMAN_TRUTH_DISCOVERY.md
  HUMAN_TRUTHS/
  PRODUCT_PRINCIPLES.md
  ETHICAL_AI_PRINCIPLES.md
  EXPERIENCE_BOARDS/
  DISCOVERIES/
  MILESTONES/
    README.md
    CURRENT.md
    RELEASE_LOG.md
    AREAS.md
    001_EXAMPLE_MILESTONE/
      MILESTONE_SUMMARY.md
      BOARD_SNAPSHOT.md
      implementation_artifacts/
    archive/
      README.md
      RELEASE_LOG.md
  CHECKLISTS/
  LESSONS_LEARNED.md
  METHOD/
    README.md
```

Files at the destination root are the project's living files. They come from a one-time copy of `STARTER_KIT/`.

A new copy starts at `INIT.md`. A person answers three questions there. The answers are recorded in `PROJECT.yaml`. `bootstrap: founder` opens `PROJECT_BOOTSTRAP.md`. `bootstrap: internal_b2b` opens `PROJECT_BOOTSTRAP_INTERNAL.md`. The other bootstrap stays blank. `experience_arc` decides whether the arc files bind once a milestone governs. `builder` records whether the person meeting the work is a skilled builder or is learning the ropes. That label is kept for later guidance. It does not choose the bootstrap or the artifact chain. Agents do not infer any of these values. A copy made before `PROJECT.yaml` existed keeps its current path. A missing file is not `experience_arc: false`.

`CURRENT.md` names every governing workstream. One entry is a complete file. A second entry is how parallel work is named. Point `CURRENT.md` at a milestone only after that folder has `MILESTONE_SUMMARY.md` and a short still-in-force list. The list names the exclusions this product binds. The first governing milestone names those product exclusions. A later or parallel milestone restates them, or names the predecessor file in `AREAS.md`. A sentence that only names the predecessor is not that list. A workstream may add exclusions. An added exclusion binds that workstream until a person restates it on the other governing lists. A workstream may not omit a product exclusion. Do not copy another product's exclusions into the list. `001_EXAMPLE_MILESTONE` is a template until a project copies it and writes that list. A decision to do something later is written under Deferred on the milestone summary. It is not an exclusion. When more than one workstream is listed, a change that would affect another governing workstream is written under Dependency order on both milestone summaries before the build. The line names both workstreams, the thing affected, and which workstream lands first.

A product that already exists before the copy is not a blank start. The running product is baseline. Lived experience is evidence. Only what a milestone names is governing. The product's own specs keep what it does and how it is built. See [When the product already exists](../STARTER_KIT/README.md#when-the-product-already-exists).

`METHOD/` is one reserved folder. No product writing. The essays stay in the HTDD repository. A product that wants a local snapshot copies `FOUNDATIONS/`, `METHODOLOGY/`, the canonical `HUMAN_TRUTHS/` registry, and the methodology `DISCOVERIES/` log into `METHOD/`. That copy creates those child folders. Do not copy them into the destination root, and do not create the empty folders in advance.

How to copy and update: [STARTER_KIT/README.md](../STARTER_KIT/README.md).
