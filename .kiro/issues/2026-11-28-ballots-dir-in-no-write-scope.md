# Issue: `.kiro/docs/ballots/**` is in no seat's write scope, though every seat that drafts a ballot writes there

**Date**: 2026-11-28
**Owner**: Thurgood (filer; the ballot conventions' steward, `.kiro/docs/ballots/README.md`, and the drafter of most ballots in the directory). **Decision**: Peter, by ballot.
**Trigger**: `release:next:phase-1` — the event that owes the close is a ruling that names who may write ballot files, or that keeps the directory ballot-and-merge-only on purpose; the next release's walk reads this record if neither has happened.
**Class**: P2 obligation (record) · charter *(set 2026-11-28, Thurgood, filer, rule 12: every drafting seat's generated write-scope sentence says to treat the directory as read-only, and practice contradicts it; no consumer is misled.)*
**Source**: ballot `2026-11-28-governance-write-scope-by-file` (#895) § 8, which names this gap as the same class as `governance/**`, outside that ballot's brief. Verified 2026-11-28 at `e91332d94`: no `canonical/agents/*.md` `writeScope` lists a `.kiro/docs/` path. Six-roots put the directory out of scope on purpose ("All stay Peter-merged or ballot-only", ballot `2026-10-17-standing-write-scope-six-roots` § 5), and the merge carve-out keeps it Peter-merged (Task-Completion-Protocol § "The Merge Rule"). Filed under `.kiro/issues/README.md` rule 10, in a records PR separate from #895, at the orchestrator's direction.

---

## The gap

- Thurgood, Lina, Ada and other seats draft ballots in `.kiro/docs/ballots/`, and reviewers' entries are spliced into them. Under each charter's "Treat paths outside this set as read-only", each of those writes is outside scope.
- Kiro's `allowedPaths` would refuse them; Claude Code does not enforce scope.
- What authorizes the writes today is the ballot process itself (Lifecycle step 1, "an agent … authors the measure") and Peter's merge, not a write scope.

## What closes it

A ruling that either lists the directory (or a narrower form, such as new ballot files only) in the drafting seats' `writeScope`, or records it as process-authorized and out of write scope on purpose, with the charter sentence made true. Either needs a ballot. This record proposes neither.
