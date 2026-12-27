# Grant: write scope for the upgrade leg — the test01 snapshot and the pre-104 injected copy (stage 2)

**Date**: 2026-12-27
**Owner**: Leonardo (the grantee). **Filed by**: Thurgood, under README rule 10, on the path list design R2 § 8 names (`leonardo-upgrade-leg-design-r2.md`) and Peter's routing of the write grant as "a grant record, Peter's merge" (the 2026-11-30T14:37:39Z Reading, carried in `.kiro/issues/2026-12-27-upgrade-leg-stream.md`). Rule 9 governs every later edit.
**Trigger**: `manual` — the event that owes the close is the merge of Leonardo's stage-2 PR (the unit that commits the snapshot), which ends the grant (README rule 8: "until that PR merges"). It is re-ruled to `merge:#<N>` when that PR opens.
**Class**: P3 improvement · grant *(set 2026-12-27, Thurgood, filer, rule 12, on the precedent of the onboarding trio's grants. The stream's charter is `.kiro/issues/2026-12-27-upgrade-leg-stream.md`; this record only carries the grant. The owner may re-class it.)*
**Source**: the stream's charter, "Owed acts" item 2, and design R2 § 7 (who builds what).
**Consulted**: Leonardo — the grantee and the design's owner, who lists this path in R2 § 8. Not in another seat's standing scope.

---

**Grant paths**: `tests/upgrade-rehearsal/fixtures/test01/**`, `tests/upgrade-rehearsal/fixtures/injected/**`, `tests/upgrade-rehearsal/pcs.yaml`

## What the path is for

- **`fixtures/test01/**`**: the confirmed test01 snapshot at `1db44a5` with the (b) replacements, its `SANITIZED.md` (with the scope line Peter's 2026-12-27T01:35:17Z answer asked for) and the written `.npmrc`. The extent is **the 827 confirmed files** ("Yes, the 827-file list is confirmed", 2026-12-27T01:35:58Z) **plus the written `.npmrc` (the pin line only) and `SANITIZED.md`: 829 files**, and it is decided from git: the paths are listed, one per line, in `.kiro/issues/2026-12-27-upgrade-leg-test01-kept-paths.md` as it stood at the activating merge (`git show <activating merge>:<that path>`). The stage-2 PR's `git diff --name-only` under `tests/upgrade-rehearsal/fixtures/test01/` equals that list, and its body cites the list by that path. A file outside it is a claims-pass finding.
- **`fixtures/injected/**`**: the injected pre-104 copy, which replaces one of test01's real copies (the record says which; Leonardo's answer L-2 takes Input-Radio-Base, which Lina confirmed in `lina-upgrade-leg-r2-l2.md`). **The committed injected copy is byte-equal to `git archive v11.2.1 src/components/core/Input-Radio-Base`** (all files except `__tests__`, dotfiles included), and the intake shows it (the archive's file list and their hashes against the committed ones).
- **`pcs.yaml`**: the rows stage 2 adds (PC-12 and the S legs).

**Not in the grant**:
- `tests/upgrade-rehearsal/expected.tsv` and `tests/upgrade-rehearsal/records/**`, which are written at release;
- stage 1's pieces, which took the stage-1 grant;
- any `governance/**`, `.kiro/steering/**`, `.kiro/docs/ballots/**` or `canonical/agents/**` path, which an issue grant can never grant (rule 8);
- any `.github/**` path (this grant carries none).

## Activation, expiry and discipline (README rule 8)

- **Activation**: Peter's merge of the record-only PR that adds this file. Its body names this record and lists the path above.
- **Expiry**: the merge of Leonardo's stage-2 PR (the unit that commits the snapshot), on Leonardo's branch. A change that needs a second PR needs a successor grant, filed by Thurgood on Leonardo's request (the trio's practice); it is not covered here.
- **Discipline**: the fixing PR's body cites this path list verbatim. Its `git diff --name-only` must be a subset of the list as it stood at the activating merge (`git show <activating merge>:<this path>`), apart from the records the owner already owns under rule 9. An out-of-list path is a claims-pass finding on the executing agent. A test, fixture or bite under the granted path follows the file it exercises, and the PR names that file in its body.

## Close

The fixing PR adds rule 5's dated outcome line here, naming its merge, and moves this file to `archive/` in the same PR. A grant still open at its fixing PR's merge is a walk finding (rule 11).
