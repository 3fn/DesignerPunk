# Grant: write scope for the upgrade leg — `pcs.yaml`, the overlay, the record template and `expected.tsv` (stage 1)

**Date**: 2026-12-27
**Owner**: Leonardo (the grantee). **Filed by**: Thurgood, under README rule 10, on the path list design R2 § 8 names (`leonardo-upgrade-leg-design-r2.md`) and Peter's routing of the write grant as "a grant record, Peter's merge" (the 2026-11-30T14:37:39Z Reading, carried in `.kiro/issues/2026-12-27-upgrade-leg-stream.md`). Rule 9 governs every later edit.
**Trigger**: `manual` — the event that owes the close is the merge of Leonardo's stage-1 PR (the unit that carries `pcs.yaml`, the overlay and the record template), which ends the grant (README rule 8: "until that PR merges"). It is re-ruled to `merge:#<N>` when that PR opens.
**Class**: P3 improvement · grant *(set 2026-12-27, Thurgood, filer, rule 12, on the precedent of the onboarding trio's grants. The stream's charter is `.kiro/issues/2026-12-27-upgrade-leg-stream.md`; this record only carries the grant. The owner may re-class it.)*
**Source**: the stream's charter, "Owed acts" item 2, and design R2 § 7 (who builds what).
**Consulted**: Leonardo — the grantee and the design's owner, who lists this path in R2 § 8. Not in another seat's standing scope.

---

**Grant paths**: `tests/upgrade-rehearsal/README.md`, `tests/upgrade-rehearsal/pcs.yaml`, `tests/upgrade-rehearsal/expected.tsv`, `tests/upgrade-rehearsal/overlay/**`, `tests/upgrade-rehearsal/schema/**`

## What the path is for

- **`README.md`, `pcs.yaml`, `expected.tsv`, `overlay/**` and `schema/**`** under `tests/upgrade-rehearsal/`: the committed check list `pcs.yaml`, the overlay (the two forks, `overlay-manifest.json`, the bundle step; fork A registers `button-cta` and fork B `lendly-badge`), the record schema and template, and `expected.tsv` with its header only (design R2 §§ 3–7, stage 1). The rows of `expected.tsv` come at release, under the ballot's items 6 and 7, not here. `tests/` is not packed (design R2 § 6, VERIFIED against `files[]`).

**Not in the grant**:
- `tests/upgrade-rehearsal/fixtures/**` (stage 2), `tests/upgrade-rehearsal/records/**` (written at release) and `tests/upgrade-rehearsal/pc-7/**` (Sparky's record, his own grant);
- any `governance/**`, `.kiro/steering/**`, `.kiro/docs/ballots/**` or `canonical/agents/**` path, which an issue grant can never grant (rule 8);
- any `.github/**` path (this grant carries none).

## Activation, expiry and discipline (README rule 8)

- **Activation**: Peter's merge of the record-only PR that adds this file. Its body names this record and lists the path above.
- **Expiry**: the merge of Leonardo's stage-1 PR (the unit that carries `pcs.yaml`, the overlay and the record template), on Leonardo's branch. A change that needs a second PR needs a successor grant, filed by Thurgood on Leonardo's request (the trio's practice); it is not covered here.
- **Discipline**: the fixing PR's body cites this path list verbatim. Its `git diff --name-only` must be a subset of the list as it stood at the activating merge (`git show <activating merge>:<this path>`), apart from the records the owner already owns under rule 9. An out-of-list path is a claims-pass finding on the executing agent. A test, fixture or bite under the granted path follows the file it exercises, and the PR names that file in its body.

## Close

The fixing PR adds rule 5's dated outcome line here, naming its merge, and moves this file to `archive/` in the same PR. A grant still open at its fixing PR's merge is a walk finding (rule 11).
