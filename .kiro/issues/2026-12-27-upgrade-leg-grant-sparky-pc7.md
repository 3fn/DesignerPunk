# Grant: write scope for the upgrade leg — the PC-7 test (stage 1)

**Date**: 2026-12-27
**Owner**: Sparky (the grantee). **Filed by**: Thurgood, under README rule 10, on the path list design R2 § 8 names (`leonardo-upgrade-leg-design-r2.md`) and Peter's routing of the write grant as "a grant record, Peter's merge" (the 2026-11-30T14:37:39Z Reading, carried in `.kiro/issues/2026-12-27-upgrade-leg-stream.md`). Rule 9 governs every later edit.
**Trigger**: `manual` — the event that owes the close is the merge of Sparky's PC-7 PR, which ends the grant (README rule 8: "until that PR merges"). It is re-ruled to `merge:#<N>` when that PR opens.
**Class**: P3 improvement · grant *(set 2026-12-27, Thurgood, filer, rule 12, on the precedent of the onboarding trio's grants. The stream's charter is `.kiro/issues/2026-12-27-upgrade-leg-stream.md`; this record only carries the grant. The owner may re-class it.)*
**Source**: the stream's charter, "Owed acts" item 2, and design R2 § 7 (who builds what).
**Consulted**: Leonardo — owner of the leg, and of the path this one lies inside; he is asked to confirm the directory name in a comment on the PR that adds this record. Sparky — the grantee; asked to confirm the same. Not in another seat's standing scope.

---

**Grant paths**: `tests/upgrade-rehearsal/pc-7/**`

## What the path is for

- **`tests/upgrade-rehearsal/pc-7/**`**: PC-7a (source order, with the flipped-order control), PC-7b (no double-define throw) and PC-7c (built-output order, with the planted flipped bundle) and the test file the driver copies into the consumer's jest (design R2 §§ 2.5 step 8 and 3). **The directory name `pc-7` is the filer's, not the design's** (the design names the test and no path); Sparky or Leonardo corrects it in a comment before the merge, and the merged list is the one that binds.

**Not in the grant**:
- the rest of `tests/upgrade-rehearsal/**`, which is Leonardo's record;
- `scripts/upgrade-rehearsal/**`, which is Ada's.
- any `governance/**`, `.kiro/steering/**`, `.kiro/docs/ballots/**` or `canonical/agents/**` path, which an issue grant can never grant (rule 8);
- any `.github/**` path (this grant carries none).

## Activation, expiry and discipline (README rule 8)

- **Activation**: Peter's merge of the record-only PR that adds this file. Its body names this record and lists the path above.
- **Expiry**: the merge of Sparky's PC-7 PR, on Sparky's branch. A change that needs a second PR needs a successor grant, filed by Thurgood on Sparky's request (the trio's practice); it is not covered here.
- **Discipline**: the fixing PR's body cites this path list verbatim. Its `git diff --name-only` must be a subset of the list as it stood at the activating merge (`git show <activating merge>:<this path>`), apart from the records the owner already owns under rule 9. An out-of-list path is a claims-pass finding on the executing agent. A test, fixture or bite under the granted path follows the file it exercises, and the PR names that file in its body.

## Close

The fixing PR adds rule 5's dated outcome line here, naming its merge, and moves this file to `archive/` in the same PR. A grant still open at its fixing PR's merge is a walk finding (rule 11).
