# Current milestones

This file names every governing workstream. A product doing one thing has one entry. Read the entry for the work in hand, then only that folder. Also read the still-in-force list and the Dependency order lines of every other entry. Do not read the rest of those folders.

A workstream is a named line of work with one governing milestone. The Next workstream section on a milestone summary is the next step inside that milestone.

Do not sort `MILESTONES/` to choose a folder. A later folder may be a review and may not own the implementation artifacts.

Do not add an entry until that folder has `MILESTONE_SUMMARY.md` and a short still-in-force list. That list names the exclusions this product binds. The first governing milestone names those product exclusions. A later or parallel milestone restates them, or names the predecessor file in `AREAS.md`. A sentence that only names the predecessor is not that list. A workstream may add exclusions. An added exclusion binds that workstream until a person restates it on the other governing lists. A workstream may not omit a product exclusion. An agent does not copy a list across to finish one. Do not copy another product's exclusions into the list.

A folder that is not listed is not governing. A draft may be renamed until this file points at it. Building a draft does not make it governing. Before any build, including a draft or a prototype, check the still-in-force list of every entry here. If the build conflicts with any of those lists, stop. Artifacts for a draft stay in the draft folder.

If the work does not name a workstream and this file has more than one entry, stop. Do not pick the first entry. With one entry, that entry is the work.

If `AGENTS.md` names a milestone folder, or tells an agent to sort `MILESTONES/`, and this file is missing or does not name that folder, stop. The agent file is stale. Do not guess the newest folder.

Stop, and a person revises the lists or `AREAS.md`, when two governing still-in-force lists disagree about the same move, when two governing milestones would both be the last file for the same area, or when two governing milestones would leave the same living root file in disagreement. A living root file is a truth, a principle, a board, or a lesson. The later folder does not win.

When this file names more than one workstream, a change that would touch something another governing workstream also uses is written under Dependency order on both milestone summaries before the build. The line names both workstreams, the thing affected, and which workstream lands first. The thing affected is an area, a living root file, a still-in-force exclusion, a contract that milestone names, or a ticket. The same line is on both summaries. If the two copies disagree, stop. An affecting change with no line does not proceed. When the line says the other workstream lands first, this work does not include that change. A person may rewrite which side lands first. An agent does not. With one entry, Dependency order stays the sequence inside that milestone.

Governing workstreams:

None yet.

`001_EXAMPLE_MILESTONE` is a template. Copy it when the first real milestone exists. A draft folder may be renamed until this file points at it. After it governs, the name stays. Write that milestone's still-in-force list, and replace "None yet." with one line: a short name, a colon, and the folder. One line is a complete file. A second line is how parallel work is named. Until then, do not implement from the example.

When `PROJECT.yaml` sets `experience_arc` to `false`, a governing milestone does not require arc files. When `PROJECT.yaml` is missing, arc files bind when they exist.
