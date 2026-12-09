# Milestone ___

Date:

Replace this example folder when the first real milestone exists.

## Status record

One record for this milestone. Update it in place. Evidence notes cite this record for test counts. Do not carry an earlier count forward as if it were final.

A change to a sentence, a route purpose, or an access rule in a governing contract is written in this record in the same change. Code that disagrees with the contract is not done. A ticket is not implemented while a test that locks its contract is red.

Dependency order:

With one governing workstream, this is the sequence inside this milestone. When `MILESTONES/CURRENT.md` names more than one workstream, a line here names both workstreams, the thing one of them would affect, and which workstream lands first. Shape: `Depends on <other workstream> (<folder>): <thing affected>. <which workstream> lands first.` Write the same line on the other milestone. Leave this blank until a person writes it. An agent must not add a line to finish a build.

Merged pull requests:

Open findings:

Each skipped reproducer names its blocker, owning ticket, removal condition, and status.

Deferred validation:

Authoritative test counts:

Freeze candidate:

Accepted freeze:

---

## Governing Truth Sources

This milestone is governed by:

- `HUMAN_TRUTHS/`
- `PRODUCT_PRINCIPLES.md`
- `ETHICAL_AI_PRINCIPLES.md`
- `LESSONS_LEARNED.md`

---

## Source artifacts used

## Reviewed conclusions

## Implementation implications

## Governance notes

Read `PROJECT.yaml` at the kit root. When `experience_arc` is `false`, write here that this milestone is not an experience arc. Arc files are not required. When it is `true`, the arc chain applies. When `PROJECT.yaml` is missing, the arc chain applies when those files exist.

## Open questions

Mark a line that is not yet answered with `[open]`. An agent must not close an `[open]` by writing an answer.

## Deferred

A decision to do something later. This is not an exclusion, and it is not an `[open]` line. It is not the Deferred validation line in the status record.

Leave this blank until a person writes the decision. An agent must not fill it, must not build it inside this milestone, and must not move it into the still-in-force list or close it as answered. A person makes it current by writing it into a later milestone.

- What is postponed
- Why it waits
- What would make it current

## Next workstream

The next step inside this milestone. A second governing workstream is another line in `MILESTONES/CURRENT.md`.

Leave this blank until a person writes the next step.

## Release

Write an entry here when this milestone is completed, and again when it is materially updated. Copy the same entry to `MILESTONES/RELEASE_LOG.md`. Newest first.

This folder is a template. It is not governing. Copy it, then write the still-in-force list below before pointing `CURRENT.md` at the copy. A draft folder may be renamed until `CURRENT.md` points at it. After it governs, the name stays.

That list names the exclusions this product binds. The first governing milestone names those product exclusions. A later or parallel milestone restates them, or names the predecessor file in `MILESTONES/AREAS.md`. A sentence that only names the predecessor is not that list. A parallel milestone may add exclusions. An added exclusion binds this milestone until a person restates it on the other governing lists. This milestone may not omit a product exclusion. Do not copy another product's exclusions into the list.

A human writes the first list. These questions are a way in:

- What must this product refuse, even when the refusal would be useful?
- What ordinary move would betray the person at the far end, or the person whose life this product is for?

A decision to do something later belongs under Deferred, above. It is not an exclusion.

Illustration only. Do not copy these sentences into a product. They are not another product's list, and they are not a case study.

A portal used by people at partner companies, with a person at the far end who never signs in, might refuse to treat the signed-in person's convenience as the only human outcome, to send or commit on that partner's behalf without a person there keeping the last word, and to spend the first milestone on a second audience.

Leave the list blank in this template.

### YYYY-MM-DD

Kind: completed | updated

Work:

Areas:

Still in force:

Absorbed into:

Supersedes:
