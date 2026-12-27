# Grant: write scope for the upgrade leg — the registry, the snapshot intake and PC-12 (stage 2)

**Date**: 2026-12-27
**Owner**: Ada (the grantee). **Filed by**: Thurgood, under README rule 10, on the path list design R2 § 8 names (`leonardo-upgrade-leg-design-r2.md`) and Peter's routing of the write grant as "a grant record, Peter's merge" (the 2026-11-30T14:37:39Z Reading, carried in `.kiro/issues/2026-12-27-upgrade-leg-stream.md`). Rule 9 governs every later edit.
**Trigger**: `manual` — the event that owes the close is the merge of Ada's stage-2 driver PR, which ends the grant (README rule 8: "until that PR merges"). It is re-ruled to `merge:#<N>` when that PR opens.
**Class**: P3 improvement · grant *(set 2026-12-27, Thurgood, filer, rule 12, on the precedent of the onboarding trio's grants. The stream's charter is `.kiro/issues/2026-12-27-upgrade-leg-stream.md`; this record only carries the grant. The owner may re-class it.)*
**Source**: the stream's charter, "Owed acts" item 2, and design R2 § 7 (who builds what).
**Consulted**: Leonardo — the design's owner, who lists this path in R2 § 8. Ada: the grantee; she is asked to confirm the list in a comment on the PR that adds this record, and her standing scope (`scripts/` files for release tooling) is not read or adjudicated here, because a grant adds to it and never narrows it. Not in another seat's standing scope.

---

**Grant paths**: `scripts/upgrade-rehearsal/**`

## What the path is for

- **`scripts/upgrade-rehearsal/**`**: stage 2's driver additions: the git-tag registry that serves S-auth from the `v11.0.0`–`v12.0.5` tags, the S-auth and S-noauth-pinned sub-legs, the snapshot intake, PC-12a–j with their controls, the one-time check of the 25 other tags against GitHub Packages (which needs the read token Peter creates; the token is never committed), and their tests (design R2 § 7, stage 2).

**Not in the grant**:
- `scripts/harness/**`;
- `tests/upgrade-rehearsal/**`, which is Leonardo's;
- stage 1's pieces, which took the stage-1 grant.
- any `governance/**`, `.kiro/steering/**`, `.kiro/docs/ballots/**` or `canonical/agents/**` path, which an issue grant can never grant (rule 8);
- any `.github/**` path (this grant carries none).

## Activation, expiry and discipline (README rule 8)

- **Activation**: Peter's merge of the record-only PR that adds this file. Its body names this record and lists the path above.
- **Expiry**: the merge of Ada's stage-2 driver PR, on Ada's branch. A change that needs a second PR needs a successor grant, filed by Thurgood on Ada's request (the trio's practice); it is not covered here.
- **Discipline**: the fixing PR's body cites this path list verbatim. Its `git diff --name-only` must be a subset of the list as it stood at the activating merge (`git show <activating merge>:<this path>`), apart from the records the owner already owns under rule 9 and apart from paths in the grantee's standing write scope, each named in the PR body. An out-of-list path is a claims-pass finding on the executing agent. A test, fixture or bite under the granted path follows the file it exercises, and the PR names that file in its body.

## Close

The fixing PR adds rule 5's dated outcome line here, naming its merge, and moves this file to `archive/` in the same PR. A grant still open at its fixing PR's merge is a walk finding (rule 11).
