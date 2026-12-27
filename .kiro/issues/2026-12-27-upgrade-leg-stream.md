# Ruling: the release rehearsal's upgrade leg — its scope, its end, its handoff and the record that follows it

**Date**: 2026-12-27
**Owner**: Leonardo (owner of the leg and its design, `leonardo-upgrade-leg-design-r2.md` § 8)
**Filed by**: Thurgood, under rule 10, in the PR that records the ruling (this PR), on the practice of `.kiro/issues/2026-11-30-delegation-stream-scope-and-end.md` (#905). Rule 9 governs every later edit: Leonardo authors and edits this body.
**Class**: P3 improvement · charter *(set 2026-12-27, Thurgood, filer, rule 12. It sets the scope of one stream of work and its end. Nothing is false while it is open and no reader is misled; the owner may re-class it.)*
**Trigger**: `path:.kiro/specs/131-governance-simplification/requirements.md` — 131's requirements are the event that owes this record's close, because from then on 131's own rounds hold what this stream hands over, and an inbound to 131 can no longer be filed (Process-Spec-Planning § "Handoff Notes"). The stream's end event (below) comes first in the plan. When it happens, Leonardo appends a dated outcome line naming its commit; that line closes the stream, not this record, and the standing record below takes over from it until the Trigger fires. *(Set 2026-12-27, Thurgood, filer, on #905's form.)*
**Grant paths**: none — this charter grants no write scope. The write grants are separate records (the section "Owed acts", item 2).
**Handoff**: to Spec 131, and to 132's tasks round for the native join (the section "Handoff").
**Consulted**: Leonardo — the owner; the scope, the end event and the handoff are his design R2 § 8, carried here. Not asked again for this filing.

---

## The ruling

Peter's words, verbatim, with the orchestrator's `date -u` at receipt (the orchestrator's rulings log, `consults-2026-11-27/answers-865-866/peter-896-forks.md`, whose sections from "The upgrade rehearsal" to "The test01 snapshot's kept list: CONFIRMED" hold them; that file is outside the repository, so the words are carried here):

- **2026-11-30T13:54:43Z**, to the order consult's recommendation (the rehearsal as its own small RELEASE-FLOW ballot, owner Leonardo, report-only for one release, then blocking): "Yes, go with the team's recommendation on the rehearsal too"
- **2026-11-30T14:05:38Z**, on the leg's size (Leonardo's design cost 9–15 build sessions against the consult's 1–5): "Run the smaller-version question past Leonardo and Ada, please; but I don't want to reduce the size if it compromises quality outcomes."
- **2026-11-30T14:37:39Z**, to Leg S's source, its cadence and when blocking starts: "Go with the team's recommendation on all three"
- **2026-12-26T23:47:38Z**, to the design's forks: "Let's go with Leonardo's leans on the rehearsal questions assuming what comes back from the re-run doesn't change anything."
- **2026-12-26T23:48:45Z**: "Have Leonardo send me the file list first; build both stages, please"
- **2026-12-27T01:30:00Z**, on the snapshot's two personal files: "Let's go (b)"
- **2026-12-27T01:35:17Z**, on the snapshot's other personal content: "Proceed as you recommend"
- **2026-12-27T01:35:58Z**: "Yes, the 827-file list is confirmed"

**What those words cover is the orchestrator's Reading in the same log** (its words, not Peter's), summarized here for what this record holds:
- The full design, built in two stages in one stream: stage 1 is Leg H (the head-to-head leg, every applicable check, inside the release dry run) and stage 2 is Leg S (the legacy-migration leg, on a sanitized committed snapshot of test01). Run F is dropped. The driver is Ada's separate script.
- **Arming**: blocking waits for one `role: S` record complete for both legs with every check; until then the leg reports and never blocks.
- **Forks (Reading of 23:47:38Z)**: a stale `expected.tsv` row fails the run; a one-time packages-scope read token is yes, and Peter creates it himself; a credential in every release run is no. The Reading's condition (#905's iOS re-run changing nothing) was met: that run was 29/29 green and merged.
- **The snapshot**: test01 at `1db44a5`, 827 files as confirmed, with the (b) replacements in `src/pages/index.astro` and `src/scripts/career.ts`, the thanks list replaced, and `SANITIZED.md` carrying a scope line.

**Not ruled by those words, and not treated as ruled here.** At 14:37:39Z Ada picked neither cadence option; the orchestrator read "every release until a recorded retirement" as the only option a seat recommended and flagged it to Peter for correction. It is carried as an open confirmation in the RELEASE-FLOW ballot, not settled here. Nothing in this record depends on it except the end event's "or" branch, which waits for it.

## The scope

The stream is:
- the RELEASE-FLOW ballot for the leg (and its further rounds);
- the write grants for `scripts/upgrade-rehearsal/**` (Ada), `tests/upgrade-rehearsal/**` (Leonardo) and the PC-7 test path inside it (Sparky);
- stage 1: the driver, Leg H, PC-1 to PC-11, the `offered:` line in `sync`, the RS-7 wiring in `release-publish.ts --dry-run`;
- stage 2: the Leg S snapshot, the git-tag registry, PC-12;
- `pcs.yaml`, `expected.tsv` and the record schema;
- the `compare.ts` record-lookup export.

**Outside** (routed to the standing record after the end): new checks, Run F, the native legs, and a judgment-led upgrade run.

## The end event

All of it is checkable from `origin/main`. `B` is the ballot's file stem; it is owed to this record by a dated line at the ballot's merge (item 1 below).

1. The ballot is ratified and applied: `git show origin/main:.kiro/docs/ballots/$B.md | grep -m1 '^\*\*Status'` reads RATIFIED, and `git log --first-parent --format='%h %s' origin/main -- .kiro/docs/ballots/$B.md` shows its application commit.
2. **A `role: S` record is complete for both legs on web and package**, over the committed records:
   ```
   for f in $(git ls-tree -r --name-only origin/main tests/upgrade-rehearsal/records | grep '/S-.*\.json$'); do
     git show "origin/main:$f" | jq -e '.role=="S" and (.applicable==.ran) and (.counts["not-run"]==0) and ([.. | objects | select(has("control")) | .control] | all(.=="failed-as-expected"))' >/dev/null && echo "COMPLETE $f"
   done
   ```
   The field paths are design R2 § 6's names. The record template Leonardo commits in stage 1 fixes the exact paths; where it differs, a dated line here replaces the command and the template wins.
3. **The next release's `role: S` record shows `armed: yes`**: `git show origin/main:<that record> | jq -e '.armed'` (same caveat).
4. The closing line lists `expected.tsv`'s row count and each row's basis (`git show origin/main:tests/upgrade-rehearsal/expected.tsv | grep -vc '^#'`, and the basis column).
5. **Or**, Leg S is retired first by a recorded rule: then completeness is for Leg H alone, and the closing line cites the retirement.

## Handoff

- **To Spec 131**, Trigger `path:.kiro/specs/131-governance-simplification/requirements.md`. 131 sets N per platform against these records, decides what remains of design § 4 (b) (the trio's name, the fresh-install half, whether this instrument folds in), and decides F-12.
- **Fallback, as in #905**: if 131's `requirements.md` exists before the end event, the handoff goes as a stamped entry in 131's open round's feedback doc, not an inbound. It gives the records so far, the armed state, and what has not yet happened; that entry then stands in for the inbound here.
- **The native join** goes to 132's tasks round (Kenya, Data), per design § 4.

## The standing record after the end

`.kiro/issues/<date>-upgrade-leg-recurring.md`, filed by Leonardo at the end event's outcome line.
- Owner: Leonardo. Trigger: `release:next:phase-1`, re-tokened at each run's append, as the onboarding trio's record is (`.kiro/issues/2026-10-15-123-onboarding-trio-recurring.md`).
- It holds the per-release `## Runs` lines and the "Outside" items above.
- **Each release's records need a write grant**, because `tests/upgrade-rehearsal/records/<v>/**` is written once per release by the owner and a grant covers one PR (README rule 8; the trio's per-release grants are the precedent). The release author files it, as for the trio.

## Owed acts

Each is owed under rule 10 and has a done-when.

1. **The ballot slug**: Thurgood appends a dated line here naming `B` when the RELEASE-FLOW ballot opens. Done when that line is merged.
2. **The write grants**, in their own PR (five records, `.kiro/issues/2026-12-27-upgrade-leg-grant-*.md`): Ada and Leonardo each for stage 1 and stage 2, and Sparky for stage 1. Done when that PR is merged.
3. **The `compare.ts` record-lookup export** (PR #906). Done when it is merged, and the driver imports it.
4. **The `offered:` catalog erratum**: Thurgood files it when Ada's change merges and Lina has agreed in review. Done when the erratum merges.
5. **Stage 1 and stage 2**, each its own build: Ada, Sparky and Leonardo per design R2 § 7. Done when each stage's PR merges.

*Signed: Thurgood, filer, 2026-12-27.*
