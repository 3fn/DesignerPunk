# Ballot Measure: the release rehearsal's upgrade leg — step 2's pre-S records, 5.1's refusal once armed, the phase-1 read, recipe step 6a

**Date**: 2026-12-27 (drafted from 2026-12-27T01:41:10Z, `date -u`)
**Drafted by**: Thurgood (Civitas steward; owner of `.kiro/hooks/RELEASE-FLOW.md` and of `governance/release-management-system.md`). Design: Leonardo, the leg's owner, `leonardo-upgrade-leg-design-r2.md` (sha256 `edb3b0fd…`), §§ 4–6 and its closing "From Thurgood" item 1. Direction: Peter's words in § 1, each with the orchestrator's receipt time; the full rulings log for this stream is carried verbatim in § 12. The orchestrator's brief: `upgrade-leg-thurgood-ballot-brief.md` (2026-12-27), `**Draft carried**: none`.
**Status**: **DRAFT (R5)**, not ratified. No edit site below is applied. A merge of this file while this line reads DRAFT records the measure and ratifies nothing. Only Peter's dated words in this Status line ratify it. *R1 head `2f75912f3`. R2 (2026-12-27) splices the seven R1 reads, four cross-reads and Leonardo's three owner answers (§ 11), folds them (`[THURGOOD R2]`), and records Peter's cadence ruling (§ 1, § 12). R2 head `4ae18ee28`. R3 splices Lina's L-2 answer and folds her conditions into site D item 2 (`[THURGOOD R3]`); Q-7 is closed. R3 head `f00e50cbd`. R4 splices the five R2 reads (Stacy, Leonardo, Ada, Kenya, Data) and Leonardo's K-3 answer, and folds them (`[THURGOOD R4]`); the cadence wording is on hold for Peter's confirmation of the orchestrator's Reading. R4 head `d64e9cdb2`. R5 records Peter's (A) on the hands-on run's timing (2026-12-27T03:09:40Z, § 1, § 12) and releases the hold.*
**Owner**: Thurgood (sites A–F, RELEASE-FLOW; site G, the recipe; site H, Stacy's charter, as drafter under F12′). The leg, its records, `pcs.yaml` and `expected.tsv` are Leonardo's; the driver is Ada's (§ 3).
**Required reviewer**: **Stacy**. Phase 1 is hers, the never-a-gate sentence binds her seat, and she is the census reader.
**Consulted seats**: **Leonardo** (owner), **Stacy**, **Ada**, **Lina**, **Sparky**, **Kenya**, **Data**. Pre-draft reads (before R1): `stacy-upgrade-leg-predraft.md` (sha256 `4c0a4beb…`), `lina-upgrade-leg-predraft.md` (`9da176d4…`), `sparky-upgrade-leg-predraft.md` (`65d6b585…`), `ada-upgrade-leg-size.md` (`953d506b…`), `ada-upgrade-leg-asks.md` (`e702b1ea…`). R1 reads of this text, cross-reads and owner answers: spliced in § 11, each with its sha256.
**Class**: LAW. Sites B, C and D make a red result refuse a release at 5.1, which nothing required before; sites E and E2 add to what phases 1 and 2 read; site H changes what Stacy's charter says phase 2 reads.
**Amends** (one application PR, Peter-merged; § 9):
- `.kiro/hooks/RELEASE-FLOW.md`: Deriving item 7 (site A); step 2 (site B); step 5.1 and one line of 5.3 (site C); a new section, § "The upgrade leg" (site D); step 6's Phase 1 bullet (site E) and Phase 2 bullet (site E2); step 6's list of the release's other records (site F).
- `governance/release-management-system.md`: recipe step 6a (site G).
- `canonical/agents/stacy.md` L400, her RELEASE row's phase-2 clause (site H), with its regenerated and signed surfaces.

**Cap**: the nine sites above (A–H, with E2). **Not in the cap** (§ 3): the write grants, the stream's opening record and the `compare.ts` export (briefed to another Thurgood session); the `offered:` catalog erratum (after Ada's change); any other edit to a charter; ballot `2026-11-27-release-records-home-now` (#863), which this ballot does not change (§ 4).
**Retroactivity**: none. Every site applies from site D's activation condition, which no commit at or before the base meets (`scripts/upgrade-rehearsal/` and `tests/upgrade-rehearsal/` do not exist at `3f44ea527`; VERIFIED, `ls`).
**Base**: `main` at `3f44ea527`. Every before-text below is quoted from that tree.

> **Conflicts, stated first.**
> - I own both amended docs, and I draft site H in Stacy's charter. The design is Leonardo's; where my text goes beyond it, the site says so with **[drafter's text — <who> reads]**, and the open line or routed question is in § 7.
> - Stacy named what she needs in order to check the leg (her pre-draft) and proposed no text. The phase-1 bullet (site E) is mine: her § 1.6 lists what her read would cover, Leonardo's § 6 carries the line's fields, and the wording is my own.

---

## 1. What Peter ruled, and what is read, not ruled

Each quotation is verbatim, with the orchestrator's receipt time. The Readings are the orchestrator's, in `peter-896-forks.md` (§ 12 carries the sections whole).

- **The leg exists, its own ballot, owner Leonardo.** 2026-11-30T13:54:43Z: "Yes, go with the team's recommendation on the rehearsal too".
- **No reduction that costs quality.** 2026-11-30T14:05:38Z: "Run the smaller-version question past Leonardo and Ada, please; but I don't want to reduce the size if it compromises quality outcomes."
- **Source, cadence, blocking.** 2026-11-30T14:37:39Z: "Go with the team's recommendation on all three". Read as: (1) the sanitized test01 snapshot, committed; (2) Leg S every release until a recorded retirement; (3) the gate arms only after a complete run of both legs with every check.
  - **(2) was not ruled by these words.** Ada picked neither cadence option, so the reading rested on the orchestrator. R1 carried it as O-1. **Peter ruled it at 2026-12-27T02:05:41Z (below).**
- **The forks.** 2026-12-26T23:47:38Z: "Let's go with Leonardo's leans on the rehearsal questions assuming what comes back from the re-run doesn't change anything." Read as: fork 1, a stale `expected.tsv` row **fails the run**; fork 2 (a), a one-time packages read token, **yes**, created by Peter; fork 2 (b), a credential in every release run, **no**. The condition: #905's iOS harness re-run (run 46435361697) changes nothing. **Met**: #905 merged (`3f44ea527`, VERIFIED `git log`); its fresh run was 29/29 green (CARRIED, the orchestrator's brief).
- **Both stages now.** 2026-12-26T23:48:45Z: "Have Leonardo send me the file list first; build both stages, please".
- **Leg S's cadence, RULED.** 2026-12-27T02:05:41Z: "Yes, save Stacy's text; go with (i) plus the hands-on run". Read as: Leg S runs every release until a recorded retirement (test01 upgrades for real, or Peter rules that no pre-123 adopter is left), **plus** one hands-on, judgment-led upgrade rehearsal of test01 at test01's real upgrade, on a scratch copy before it (as Peter ruled at 03:09:40Z, below). O-1 is closed. Site D item 2's cadence sentence stands. The hands-on run is an owed act of the stream's records (owner Leonardo), not a release step, so no site carries it. Not covered: a hands-on rehearsal at every major release (the class option), and a standing append-only scope for records (its own ballot).
- **The hands-on run's timing, RULED (A).** 2026-12-27T03:09:40Z: "Go with (A)". Read as: the hands-on run happens **at test01's real upgrade, on a scratch copy before it**: Leonardo upgrades a scratch copy of the real test01 by hand and files what he finds, then Peter upgrades the real one. This replaces "the moment Leg S retires" in the 02:05:41Z Reading. Running the copy on the same machine as the real upgrade is how (A) is run, not law, so no site carries it.
- **The snapshot's contents.** 2026-12-27T01:30:00Z, "Let's go (b)"; 01:35:17Z, "Proceed as you recommend"; 01:35:58Z, "Yes, the 827-file list is confirmed". Fork 3 is confirmed. No site here names the snapshot's contents.

## 2. The edit sites (before → after, base `3f44ea527`)

`<date>` in every pointer is the date of the application PR's merge, as its squash commit records it. A literal placeholder left in place reads `pointer-missing` under `scripts/completion-claims/edit-kind-pointers.ts`.

### Site A — RELEASE-FLOW, Deriving: item 7 (after item 6, L65)

**Before**: item 6 (L65) is the list's last item; unchanged.

**After**: one new line after L65.

```
7. **Upgrade leg**: recipe step 6a in `governance/release-management-system.md`. It runs inside step 2's pre-S dry run and inside 5.1, under § "The upgrade leg". Unlike item 6's trio, it is a release gate once armed. *(added <date> by ballot 2026-12-27-release-upgrade-leg, site A)*
```

### Site B — RELEASE-FLOW step 2: the pre-S records (a new bullet after L132)

**Before**: L132's bullet ("**before the entry says that a file, an export or a generated output was added, kept, removed or changed** …") is followed by L133's "**regenerate the token-index**" bullet; both unchanged.

**After**: one new bullet between them.

```
   - **the upgrade leg's pre-S records** (§ "The upgrade leg"): when the release branch's pushed head meets that section's activation condition, the dry run above also runs the upgrade leg on the tarball it packed and writes its record set under `tests/upgrade-rehearsal/records/<v>/` (§ "The upgrade leg" item 10), with `role: pre-S`. They are committed in the release PR. A red in them stops nothing at this step: it is found here so the release PR can fix it, remove a stale row, or carry Peter's waiver before S. They never count toward the mode or toward a complete run. *(added <date> by ballot 2026-12-27-release-upgrade-leg, site B)*
```

*"A red in them stops nothing at this step" is R2 § 4's intent: Leonardo and Ada confirm it (R1, Q-2), and the site stands as written. Ada's rule for telling a pre-S run from an S run by git alone is in site D item 1.*

### Site C — RELEASE-FLOW 5.1 (a new bullet after L146) and 5.3 (L157 amended)

**C1, before**: L146's "**Keep its output**" bullet is followed by L147's "`<S>` may be abbreviated here" bullet; both unchanged.

**C1, after**: one new bullet between them.

```
     - **The upgrade leg** (§ "The upgrade leg"; from its activation condition): the dry run at S runs the leg on the tarball it packed, passing that tarball and its sha1 to the driver, which recomputes the sha1 and refuses on a mismatch. It writes the record set under `tests/upgrade-rehearsal/records/<v>/` (§ "The upgrade leg" item 10), with `role: S`, and prints one line, `record <path> sha256 <h>`, where `<h>` is the sha256 of the set's manifest, which lists every file of the set, raw logs included, with each file's sha256. **Once the gate is armed, a check that blocks on a platform and reads `fail`, `stale` or `not-run` there makes 5.1 refuse**, under "Nothing is published" below: no tag. Before the gate is armed, the leg reports and never refuses. Right after each 5.1 run, refused or not, the operator commits that run's record set to the branch `records/upgrade-leg-<v>-S` and pushes it, before anything else is done; the sets land on `main` as § "The upgrade leg" item 10 says. *(added <date> by ballot 2026-12-27-release-upgrade-leg, site C1)*
```

**C2, before** (L157, byte-exact):

```
     - Every 5.1 refusal applies again at the tag, the closure compare and the publish-path floor included.
```

**C2, after**:

```
     - Every 5.1 refusal applies again at the tag, the closure compare and the publish-path floor included. The upgrade leg is the one exception: it runs at 5.1 only, so its records test the 5.1 tarball and not the bytes 5.3 builds (§ "The upgrade leg" item 10). *(amended <date> by ballot 2026-12-27-release-upgrade-leg, site C2; prior text at `3f44ea527`)*
```

*Why C2 exists*: `scripts/release-publish.ts` runs dry run and publish through one function, `runRelease` (L342; VERIFIED), and L157 says every 5.1 refusal applies again at the tag. Without C2, a leg wired into 5.1's checks reads as re-run at 5.3, after the tag is pushed, where a red leaves a tag with nothing published. R2 places the leg "inside `release-publish.ts --dry-run`" and does not address L157. C2 is R2's intent: Leonardo and Ada confirm it (R1, Q-3). Ada's wiring calls the driver in dry-run mode only, after pack-assert and the publish-path floor, and a unit test shows that publish and census modes never call it.

### Site D — RELEASE-FLOW: a new section, § "The upgrade leg" (before § "What changed and why (Req 4.4 justification)", L249)

**Before**: none (new section).

**After**:

```
## The upgrade leg

*(added <date> by ballot 2026-12-27-release-upgrade-leg, site D)*

The release rehearsal's upgrade leg upgrades consumer projects from an earlier release to the candidate tarball, the way an adopter would, and checks the result. Its owner is Leonardo. Its driver is `scripts/upgrade-rehearsal/driver.ts`. Its checks, with the legs, sub-legs and platforms each applies to, whether it gates, and the control that must fail, are listed in `tests/upgrade-rehearsal/pcs.yaml`; its known failures are in `tests/upgrade-rehearsal/expected.tsv`. This section sets when the leg runs, when it refuses, what it records, and what only Peter can change. The checks themselves live in those files.

1. **Activation and role.** This section, and every step that cites it, applies to a commit whose tree holds both `scripts/upgrade-rehearsal/driver.ts` and `tests/upgrade-rehearsal/pcs.yaml` (`git cat-file -e <sha>:<path>` for each). For any other commit, no step runs the leg and no record of it is owed. A run's role is decided from git alone: `role: S` when the commit is an ancestor of `origin/main` and the tag `v<version>` does not exist; `role: pre-S` when the commit is not on `origin/main`; otherwise the leg does not run, and the dry run prints a line saying so.
2. **Legs and platforms.** Leg H is a project born fresh at each run on the newest public release below the candidate, with a committed overlay. Leg S is a committed snapshot of a standing pre-123 consumer, run as two sub-legs: S-auth and S-noauth-pinned. Records write `S-noauth-pinned`; the phase-1 line shortens it to `S-noauth`. S-auth also runs with one injected copy of `Input-Radio-Base` from the tag `v11.2.1`, in the scratch copy only: test01's own `Input-Radio-Base/` directory is deleted, never overlaid, and every file of the tag's component except `__tests__`, dotfiles included, is copied in its place. Its record reads `replaces test01's copy of Input-Radio-Base`, gives the displaced copy's verdict from an S-auth report on the snapshot as committed, before the injection, and expects `unmodified`, with `matchedVersion` 11.2.1. The component is fixed at stage 2's intake, where Leonardo confirms that the displaced copy's verdict is not `modified`, or else picks another component of `v11.2.1` whose files carry the pre-104 build import. If at a run the displaced copy's verdict is `modified`, the injected copy's checks read `not-run`, with that reason. Leg S runs at every release until a recorded rule retires it, citing Peter's quoted, dated words; retiring Leg S retires both its sub-legs, and a retired leg reads `retired <record>@<sha>` and leaves the applicable set. The platforms are web and package. iOS and Android are outside the applicable set and read `not-run (no native claim)` until `pcs.yaml` lists a check for that platform. Such a check upgrades a consumer born on the prior public release, by the candidate's upgrade sequence, then regenerates it and builds it as that platform's Spec 132 D4 fixture app, with the toolchain pinned in `harness/pins.yaml`, which the leg never edits. It is listed only after that fixture app has a green, and its entry cites the check or record that carries that green. The platform's lane owner authors its entries: Kenya for iOS, Data for Android. A `not-run` from any cause, infrastructure included, counts like any other.
3. **The applicable set** of a record is `pcs.yaml` in the tree of the commit that record tested, never what the run wrote.
4. **The mode.** The gate is report-only until it is armed. It is armed at a release R when the tree of R's S holds the `role: S` record of an earlier release's tagged S (the commit `git rev-parse v<V>^{commit}` prints; where that S has several `role: S` records, the one whose file name carries the latest UTC stamp), and that record, judged against `pcs.yaml` in that earlier tagged S's tree (item 3), is complete for both legs: Leg H, S-auth and S-noauth-pinned each have at least one gating check applicable on web and on package; on each of those, the checks that ran equal the applicable set and none is `not-run`; every gating check's control reads `failed-as-expected`; and the mode was `report-only`. A refused attempt's record never arms the gate. It is one record, never a combination across releases. If Leg S is retired before such a record exists, complete means Leg H alone. Once armed, a check blocks on a platform only when such a record ran it completely there: every sub-check ran on every applicable leg and none is `not-run`, and its control reads `failed-as-expected`. So a check added later first gets a report-only release of its own. The driver computes the mode from committed records alone and writes it with the paths of the records it read, so it can be recomputed with `git show`.
5. **Refusal.** At 5.1, once armed, a blocking check whose result on a platform is `fail`, `stale` or `not-run` makes 5.1 refuse. Every check whose entry in `pcs.yaml` reads `gates: yes` names its control. An entry that reads `gates: yes` and names no control is malformed: that check counts as `not-run` on every leg and platform it lists. A gating check whose control does not read `failed-as-expected` in that run counts as `not-run`. A check that is not to gate reads `gates: no`. In `pcs.yaml`, `gates` is the string `yes` or `no`, which is how a YAML 1.2 parser reads those two words unquoted; any other value, `true` and `false` included, is malformed, and that check counts as `not-run` on every leg and platform it lists. A failure that a row of `expected.tsv` matches (`known-fail`) does not refuse. The remedy is 5.1's own: fix on a branch, re-merge, cut again. The leg runs at 5.1 only, never at 5.3.
6. **The known-failure list.** Each row of `expected.tsv` is `<pc-id>.<sub>  <leg>  <sub-leg>  <platform>  <signature>  <count>  <tag>  <basis>`, its first column `<pc-id>` alone for a check's unnamed sub-check (item 10), and matches only a failure carrying its own signature. A row for PC-3 is its own row, never covered by a row on the check whose failure set it off. Tags follow the native harness's tag rules, run in the driver by importing them from `scripts/harness/compare.ts`, which the driver never edits: a tag fails when its record is archived, has no `**Trigger**:`, or its Trigger has fired. **A row whose failure does not occur at that run is `stale`, and `stale` is a failure of its check**, as in `harness/README.md` § "When the context fails". A row's basis is `baseline` only if the row was added before that check's first blocking S on that platform, and `waiver <path>@<sha>` after it; any other basis is a finding. A row whose signature, count or scope is changed is a new row for the basis rule.
7. **Waivers.** Only Peter waives. A waiver is asked as an `**Open for Peter**:` line and answered as `**Peter answered**: <time, ISO 8601 UTC> — "<his words>" — <committed path>` (Task-Completion-Protocol § "Branch and PR Conventions"), before S: in the walk record's PR, in the release PR, or in a findings record's PR before a re-cut, never in the phase-1 record. The row's `<path>@<sha>` is an ancestor of S, holds his words, is dated before S, and lies outside the diff that adds the row.
8. **What only Peter's words change.** A change that removes a check, a sub-check, a leg, a sub-leg or a platform from the applicable set; removes the control a check's entry in `pcs.yaml` names, or changes a check from `gates: yes` to `gates: no`; or retires Leg S, narrows the gate. Its PR carries an `**Open for Peter**:` line naming the narrowing, answered by a `**Peter answered**:` line, and merges only after his answer. Adding a check does not need his words.
9. **Credentials.** No release run gives the leg a registry credential. S-auth reads a local registry the driver builds from the repository's `v11.0.0` to `v12.0.5` tags, which answers the version list from 11.0.0 up to the installed version and serves those versions' tarballs; if the list or a tarball fetch fails, every Leg S check that depends on it reads `not-run`, never `pass`. S-noauth-pinned reads `npm.pkg.github.com` with no token. Every npm process the leg runs uses a cache of its own. A raw log is committed with machine paths and token text redacted, and the driver's scan of the log directory refuses on a secret.
10. **Records.** `tests/upgrade-rehearsal/records/<v>/{pre-S,S}-<short-sha>-<UTC yyyymmddThhmmssZ>.{json,md}`, with the raw logs and the manifest beside them, never overwritten. Each record carries the line "tested: the 5.1 tarball built from S; the bytes 5.3 publishes are a separate build and were not tested", and states that it makes no visual render comparison. Each result in a record names its check, its sub-check (`sub`), its leg (`H`, `S-auth` or `S-noauth-pinned`), its platform, its result and its control, so item 4's per-check rule can be read from the record alone. In `pcs.yaml` a check lists its sub-checks as `subs`. A sub-check inherits its check's legs, platforms, `gates` and control, so a lettered part that needs its own is a check of its own: PC-3a and PC-3b, PC-7a to PC-7c and PC-12a to PC-12j are checks, while PC-4 and PC-6 are checks with `subs`. A check with no `subs` has one unnamed sub-check, whose result rows carry `"sub": null`, always written out. Every sub-check of one check on one leg and platform carries the same control value; where they differ, that check counts as `not-run` on that leg and platform. Pre-S record sets land in the release PR. Each S record set is committed and pushed to the branch `records/upgrade-leg-<v>-S` right after its 5.1 run (step 5.1); the earlier S attempts of a release are the S record sets on that branch. A refused attempt's set lands on `main` in the re-cut release PR, and the tagged S's set in the step-6 release-record PR.
11. **Never a gate, the claims pass.** The gate is the driver's refusal at 5.1. The RELEASE claims pass reads the record; it is never the gate. A discrepancy it finds goes to Peter before the tag as an `**Open for Peter**:` line, and the tag stays his act.
12. **Beside the trio.** The onboarding trio (Deriving item 6) is a finding, not a release gate. The upgrade leg, once armed, is a release gate. Both run.
```

**Drafter's notes on site D** (not law text):
- Item 1's role rule is Ada's (R1, Q-2), so a record's role can be checked from git.
- Item 2's cadence sentence stands on Peter's 2026-12-27T02:05:41Z ruling (§ 1). The hands-on run, at test01's real upgrade, on a scratch copy before it (Peter's (A), 03:09:40Z), is an owed act in the stream's records, not law here: it is no release step, and retiring Leg S still needs its own recorded rule.
- Item 2's injected copy is Leonardo's L-2 text: he keeps the pre-104 copy and takes Input-Radio-Base, not Lina's Avatar-Base. Every component in `v11.2.1`'s `core/` is also in test01's, so the copy replaces one rather than adding one. **Confirmed by Lina** (R2 asks, § 11), with three conditions now in the item: the directory is replaced, not overlaid; dotfiles are copied (the tag ships `.gitkeep` files under the component); and the record gives the displaced copy's real-snapshot verdict, with another component picked if that verdict is `modified`, so a real fork is never hidden from PC-12b. Her residual: Input-Radio-Base proves the identity branch through one file (`radio-sizing.tokens.ts`), a thinner bite than Avatar-Base's two. At R4, Leonardo's text fixes the component once, at stage 2's intake, so no one picks during a release run; a run that finds the displaced copy `modified` reads `not-run`. R2 § 2.4's last sentence was wrong: the injection tests `unmodified` at 11.2.1, not `cannot-tell`. S-noauth covers `cannot-tell` (Lina R1).
- Item 2's native join is Leonardo's L-3 text. It answers Kenya's tightening fork (D4's green proves only that a fixture app renders), names the lane owners (Kenya), keeps the pinned toolchain unmoved (Kenya), names the carrier of the green and counts an infra-caused `not-run` like any other (Data). The first native release is report-only under item 4's per-check rule.
- Items 4, 5, 6 and 8 are Leonardo's text: his R1 item 4 with Ada's V-3 (a) and (b), and his L-1 item 5 and item 8, which replace his cross-read's. Stacy and Ada hold the same rule. The cost: a check with no control cannot block, even on a real `fail` (§ 10).
- Item 9's version-list sentence is Lina's PC-12b/h point (R1).
- Item 10's timestamp closes Stacy's V-1, as Ada builds it. I applied it to pre-S records too, which collide the same way on a re-run of the same head **[drafter's text — Ada, Leonardo read]**. The branch closes V-2 as far as git can: an attempt nobody pushes stays invisible (§ 10).
- Item 9 states Peter's fork 2 (b), "no". The one-time token of fork 2 (a) is not a release step, so it is no law text here: Peter creates it, Ada uses it once outside any release run to check the other 25 tags, and it is revoked; its result is an owed act in the stream's records.

### Site E — RELEASE-FLOW step 6, the Phase 1 bullet: the upgrade-leg read (a new sub-bullet after L224)

**Before**: L224's sub-bullet, "**The governance-examples read**", is followed by L225's "**Phase 2**" bullet; both unchanged.

**After**: one new sub-bullet between them.

```
     - **The upgrade-leg read** (§ "The upgrade leg"; from its activation condition at S): phase 1 also reads the leg's `role: S` record set for S from the pushed branch `records/upgrade-leg-<v>-S`, and every earlier S attempt's set on that branch. Its record carries one line:
       `upgrade-leg <v> @ S <sha> sha1 <sha1>: H web <p/f/k/n> ctl <b>/<u> ran <r>/<a> [stale <s>], H package …, S-auth web …, S-auth package …, S-noauth web …, S-noauth package …, ios not-run (no claim), android not-run (no claim); armed yes|no; record <manifest-path> blob <blob-sha>; mode recomputed | not re-verified — <why>`
       where `<p/f/k/n>` counts pass, fail, known-fail and not-run, `<b>/<u>` counts controls reading `broken-check` and `uncontrolled`, `<r>/<a>` is ran over applicable, and `<manifest-path>` is the record set's manifest, whose blob sha binds every file it lists. It reads: the record's S equal to the S being read, to the short sha in its filename, and on `origin/main`; the manifest's sha256 equal to the `record <path> sha256 <h>` line 5.1 printed, and each file's blob sha on the branch; its sha1 equal to 5.1's; the mode, recomputed from the records it names by § "The upgrade leg" item 4's rule, never read from the record's own field and never by running the driver; ran equal to applicable; each `retired` entry in `pcs.yaml` at S resolving to its record; each `fail` with a filed record; each known-fail row's tag still able to carry an entry; each row the delta adds to `expected.tsv`, with a basis that resolves; each change in the delta that narrows the gate, with Peter's answer cited; the earlier S attempts, each with its record; and the prior findings, carried forward as `fixed-and-observed`, `fixed-not-observed` or `still-present`. A discrepancy goes to Peter before the tag as an `**Open for Peter**:` line in the phase-1 record's PR; the read is never the gate (§ "The upgrade leg" item 11). *(added <date> by ballot 2026-12-27-release-upgrade-leg, site E)*
```

**E2, Phase 2 (L225), before** (byte-exact):

```
   - **Phase 2** is a dated section appended to the same record. It reads the committed step-6 `.txt`: the rail result and the 6b two-registry record. **Its trigger is the merge of the step-6 release-record PR.**
```

**E2, after**:

```
   - **Phase 2** is a dated section appended to the same record. It reads the committed step-6 `.txt`: the rail result and the 6b two-registry record. From § "The upgrade leg"'s activation condition at S, it also reads, for each file of the leg's `role: S` record set for S, that `git rev-parse <merge>:<path>` at the step-6 release-record PR's merge equals the blob sha phase 1 cited; a mismatch is a finding routed to Peter, and a set lost before step 6 reads `not re-verified — record lost`. **Its trigger is the merge of the step-6 release-record PR.** *(amended <date> by ballot 2026-12-27-release-upgrade-leg, site E2; prior text at `3f44ea527`)*
```

*Why P-α′* (Q-1, closed in the round): R2 committed the tagged S's record only in the step-6 PR, after publish, while phase 1 reads before the tag (L223). Leonardo's cross-read text, P-α′, puts the record set in git before the read with no extra merge: 5.1 prints the manifest's sha256 (Ada builds it, covering the `.json`, the `.md` and the raw logs, Stacy's condition (a)), the set is pushed to a branch right after 5.1, phase 1 cites blob shas, and phase 2 compares them at the step-6 merge (site E2, and site H in Stacy's charter, Stacy's condition (b)). Stacy and Ada can live with it, so it is not a split. P-β (a record-only PR merged before the tag) stays the stronger form, at the cost of one more Peter merge before every tag; nobody now asks for it.

### Site F — RELEASE-FLOW step 6, the release's other records (a new bullet after L242)

**Before**: L242's bullet, "its onboarding-trio records, `tests/onboarding-trio/records/<v>/` (item 6; the trio protocol § 8);", is followed by L243's step-6 record bullet; both unchanged.

**After**: one new bullet between them.

```
   - its upgrade-leg records, `tests/upgrade-rehearsal/records/<v>/` (item 7; § "The upgrade leg"); *(added <date> by ballot 2026-12-27-release-upgrade-leg, site F)*
```

### Site G — `governance/release-management-system.md`, recipe step 6a (a new line after L42)

**Before**: L42, recipe step 6 ("**Re-run the onboarding trio** …"), ending "A regression against the recorded prior runs is a finding, not a release gate."; unchanged.

**After**: one new line after L42.

```
6a. **Run the upgrade leg** (from the first release whose commit holds `scripts/upgrade-rehearsal/driver.ts` and `tests/upgrade-rehearsal/pcs.yaml`). The upgrade leg is DesignerPunk's standing regression instrument for upgrading: it upgrades a project born on the previous public release, and a committed snapshot of a standing pre-123 consumer, to the candidate tarball, and checks the result against a committed list of checks. It runs inside the release's dry runs (RELEASE-FLOW step 2 and 5.1), not as a sitting of its own, and commits a record per run. Findings route to their owners. **Unlike step 6's trio, it is a release gate once armed**: after one complete report-only run of every check on both legs, a failure its known-failure list does not match, a listed failure that no longer occurs, or a check that did not run, stops the release before the tag. Only Peter waives a failure or narrows the checks. The rules are RELEASE-FLOW § "The upgrade leg". *(added <date> by ballot 2026-12-27-release-upgrade-leg, site G)*
```

*Reader*: this file ships (`governance/` is in `files[]`), and its audience line (L11) frames it as "DesignerPunk's own process". Step 6a names DesignerPunk's own paths, as step 6 already does.

## 3. Not in this ballot

- **The write grants** (`scripts/upgrade-rehearsal/**` for Ada; `tests/upgrade-rehearsal/**` for Leonardo, with Sparky's PC-7 path), **the stream's opening record**, and **the `compare.ts` record-lookup export** (no behaviour change): briefed to another Thurgood session, in parallel. Site D item 6 says the driver imports `compare.ts` and never edits it; that holds with or without the export (R2 § 5: a ten-line copy pinned by a test until it lands).
- **The `offered:` catalog erratum**: it waits for Ada's `sync` change. No site names the `offered:` line. Until `sync` prints it, the driver applies flags from Lina's closed allow-list (`--migrate-components`, `--repair-npmrc`, `--repair-tsconfig`, `--repair-mcp-config`, `--migrate-legacy`) matched against the report's prose, in the report's order (R2 § 2.5 step 4), so no step depends on a line that does not exist yet (Lina R1).
- **The checks' content**: `pcs.yaml`, PC-1 to PC-12, the overlay and the snapshot are Leonardo's, Ada's, Lina's and Sparky's, in those files. No site names a check's content beyond site D item 2's injected copy. Lina's PC-12b/h and PC-12i clarifications, and Fork A registering `button-cta` with `lendly-badge` unchanged (Sparky; Leonardo F-C), change no site (§ 7, Q-5).
- **The hands-on run at test01's real upgrade, on a scratch copy before it** (Peter, 2026-12-27T02:05:41Z and 03:09:40Z): an owed act in the stream's records, owner Leonardo. Retiring Leg S still needs its own recorded rule (site D item 2).
- **A standing append-only scope for `tests/upgrade-rehearsal/records/**`**: the class option Ada, Stacy and Leonardo support, `expected.tsv` excluded. It is Peter's choice, by its own ballot, and is not drafted here.
- **The register row for the driver's own decisions**, with a census mode (Ada): filed at the driver PR (§ 6).
- **A judgment-led run at every major release**: the class option of Peter's cadence ruling, not covered by his words. Not here.

## 4. Composition with #863 (`2026-11-27-release-records-home-now`, DRAFT R3 at `7a3b6ae57`)

**What each touches**:
- #863 item 2 replaces RELEASE-FLOW step 6's "**Where a release's records live.**" sentence and its three bullets (L234–L237 at its base `3a3bd072b`; the same lines, byte-exact, at `3f44ea527`; VERIFIED, `git diff 3a3bd072b origin/main` changes only L37 of the file) with one line. It lists as unchanged "the list of the release's other fixed-path records".
- This ballot adds lines elsewhere in step 6 (sites E and F) and outside it. Site F inserts into that unchanged list, after L242. No site of this ballot touches L234–L237, and #863 touches no line this ballot quotes.

**Which lands first**: **#863, on the expected order.** It is at R3, signed by Stacy, waiting on Peter's F-1 and his ratification; this ballot is at R3, with Stacy's read ahead of it.

**One file both touch, at different lines**: site H edits `canonical/agents/stacy.md` L400 (her RELEASE row); #863 item 3 edits L417 of the same file. Neither quotes the other's line, so both apply in either order, but her template unit is then edited and re-signed twice, once per application PR.

**What this ballot's sites assume**: the base `3f44ea527`, where L234–L237 still hold the interim-home text. Every before-text and anchor here is a line #863 leaves unchanged, so the sites apply byte-exact after #863. Only line numbers move: #863 turns four lines into one, so L242 becomes L239, L249 becomes L246, and nothing above L234 moves. The application PR re-reads the anchors at its own base, and the ballots README's edit discipline stops a site whose before-text does not match.

**If the order flips** (this ballot applies first): #863's before-block is still byte-exact, because no site here touches L234–L237. Its line numbers move down by the lines sites A to E add above L234 (one for A, one for B, one for C1, three for E; C2 and E2 replace a line in place, and site D lies below), and its L417 in Stacy's charter does not move, because site H changes L400 in place, so its "L234–L237 at `3a3bd072b`" still names the right text at that base. Nothing in either ballot's text changes. The phase-1 line (site E) lives in the RELEASE claims-pass record and names no directory, so it follows whichever home #863's switch makes current. Site F's records are under `tests/`, which #863 does not move.

## 5. Stacy's charter: does the phase-1 bullet need an edit? (R2 "From Thurgood" item 4)

**For site E, the phase-1 bullet: no.** `canonical/agents/stacy.md` L400, her RELEASE row, reads: "What phase 1 reads, and at which SHA, is RELEASE-FLOW step 6's Phase 1 bullet, not restated here", and "A read, never a gate." (VERIFIED, read at `3f44ea527`). Site E adds to that bullet, and site D item 11 says what her row already says. Her seat follows the bullet without an edit. Stacy read it the same way (pre-draft § 0), and noted that a counting-block line would need an edit; this ballot adds none.

**For site E2, the phase-2 bullet: yes, one clause, site H.** The same row states what phase 2 reads in its own words: "Phase 2 reads the committed step-6 record — the rail result and the two-registry record … against the published bytes". Under P-α′, phase 2 also compares the committed leg record set with the blob shas phase 1 cited, so her row would omit a phase-2 read the law requires.

### Site H — `canonical/agents/stacy.md` L400, her RELEASE row

**Before** (a substring of L400, byte-exact at `3f44ea527`):

```
the two-registry record (each registry's time[<v>], file count and sha1, equal to the publish script's recorded sha1) — against the published bytes
```

**After**:

```
the two-registry record (each registry's time[<v>], file count and sha1, equal to the publish script's recorded sha1) — against the published bytes, and, from the upgrade leg's activation condition, each file of the leg's `role: S` record set committed at the blob sha phase 1 cited (RELEASE-FLOW step 6, Phase 2)
```

Its text is mine: under F12′, charter text in a signing range is Thurgood's, and Stacy signs. Charters carry no dated pointer (ballots README § "Conventions"); the application commit names this ballot. Stacy's cross-read accepts sites E2 and H (X-1, condition (b)).

## 6. Census and overlap

**Instrument census** (`.kiro/docs/ballots/README.md` § "Conventions"; reader: Stacy):
- `scripts/release-publish.ts` (register row's commit-held scope; `census: npx tsx scripts/release-publish.ts --census`, covering tag-5.3 only, `governance/classification-map.md` L958). Sites B, C and D name an instrument change to follow (Ada's wiring of the leg into `--dry-run`), so the item is presumptively in scope.
  `**Census**: exempt — (1) the instrument does not exist at 3f44ea527: sites C1 and D require the wiring to add one decision to release-publish.ts --dry-run, refusing when the leg's verdict refuses, and the code that makes that decision (scripts/upgrade-rehearsal/driver.ts and the wiring) is absent at that SHA; ran: none; count: 0, heuristic — no commit at or before 3f44ea527 holds driver.ts and pcs.yaml, so the activation condition selects none`
  *R2*: R1's clause "which release-publish.ts --dry-run would pass through and not compute" was wrong; the wiring adds a decision (Stacy X-3 (b); Ada R1). Stacy withdrew her dispute, so nothing goes to Peter. Ada reads the wiring decision itself as on the row's `none` side (classification-map L929, last sentence: its input is the driver's verdict on the 5.1 tarball, which is not kept); Stacy reads ground (1) as true in substance. Either way this ballot's census is unchanged. **Owed, outside this ballot**: the census at the wiring PR, homed with a Trigger as an owed act in the stream's records (Stacy X-3 (a)); a new register row, with a census mode, for the driver's own commit-held decisions (the mode function, `expected.tsv` matching, the tag rules, the basis rule), filed at the driver PR (Ada X-3). The commit-held scope's "waits on the mode" still binds the wiring PR if it changes when `runRelease` runs an existing clone-reading decision; Ada's wiring PR carries a transcript test that shows it does not (an owed act in the stream's records).
- `scripts/governance-examples/check.ts` (register row `governance-examples`, `census: npx tsx scripts/governance-examples/check.ts --census`). Site G edits `governance/release-management-system.md`, a file the check loads, so the item is presumptively in scope. It changes the check's corpus, not its code, so I ran the census mode over the corpus both ways (§ 13), and re-ran it at R2 (site G unchanged).
  `**Census**: not in scope — governance-examples (scripts/governance-examples/check.ts) — site G adds no candidate the guard reads: run at 3f44ea527 after npm run build, as committed and with site G applied, --census prints byte-identical output (sha256 0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7 both ways; 1968 selected over 91 docs; governance/release-management-system.md 0:0:0 both ways), and the guard exits 0 both ways`
- `scripts/completion-claims/edit-kind-pointers.ts`, `scripts/check-section-citations.ts`: `**Census**: not in scope — edit-kind-pointers and check-section-citations — every site here is their ordinary input (pointers and § citations), read green at application; no rule they implement changes`.

**Overlap list and net words** (#896 F-3 point 1): not owed. Neither amended file is always-loaded: RELEASE-FLOW is a hook doc read at release, and the recipe is `inclusion: manual` (L3). No identity doc changes.

## 7. What stays open

**For Peter**: nothing at R2.
- **O-1, closed (RULED)**: Leg S's cadence. Peter, 2026-12-27T02:05:41Z: "Yes, save Stacy's text; go with (i) plus the hands-on run" (§ 1, § 12).

**Closed in the round** (seat answers spliced in § 11):
- **Q-1 → P-α′** (Leonardo's cross-read text; Stacy and Ada can live with it): sites C1, D items 10, E, E2 and H.
- **Q-2, Q-3**: sites B and C2 stand (Leonardo, Ada). Ada's role rule is in site D item 1.
- **Q-4**: Leonardo's L-1 text for items 5 and 8 (a control removed, or `gates: yes` → `gates: no`, needs Peter's words); mode-function changes stay out of item 8 and are caught by phase 1's recompute by item 4's rule (site E). Stacy and Ada hold the same rule.
- **Q-5**: Lina and Sparky: no site reads differently (§ 3).
- **Q-6**: Kenya and Data: Leonardo's L-3 text in site D item 2 takes their amendments and Kenya's tightening.

- **Q-7, Lina — confirmed**: a recorded replacement meets her "real snapshot plus one" condition; her three conditions are folded into site D item 2 (R3).

- **K-3, closed at R4 (second commit)**: item 4 now reads as Leonardo wrote it: the record is found in the tree of the S being cut, and judged against `pcs.yaml` in the earlier tagged S's tree (`leonardo-upgrade-leg-k3.md`, § 11). Ada's latest-stamp clause stays inside its parenthesis.

- **The hands-on run's timing, closed (RULED (A))**: Peter, 2026-12-27T03:09:40Z, "Go with (A)": at test01's real upgrade, on a scratch copy before it (§ 1, § 12).

## 8. Review round: who is asked what

R1's asks are answered (§ 11). R2 asks:

| Seat | Asked |
|---|---|
| **Stacy** (required) | The verifiability read of R4 (K-1, K-3 and K-4 here): sites C1, D (items 1, 4, 5, 8, 10), E, E2 and H against her V-1 to V-5 and E-2 residue; her sign or her objections; the census lines (§ 6, § 13). |
| **Leonardo** | That sites D and E carry his L-1 to L-3 and cross-read text as he wrote it. |
| **Ada** | Site D items 1, 9 and 10 (the role rule, the version-list sentence, the timestamp on pre-S records). |

## 9. Application (after the Status commit)

1. **The Status commit** (record-first): `**Status**: **RATIFIED (Peter, <date>)**` with his words, and the README roll entry.
2. **The application PR** (Thurgood, branch `chore/apply-release-upgrade-leg`): sites A–H. Its body carries:
   - `**Edit kind**: .kiro/hooks/RELEASE-FLOW.md — LAW (.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md)`;
   - `**Edit kind**: governance/release-management-system.md — LAW (.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md)`;
   - `**Edit kind**: canonical/agents/stacy.md — LAW (.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md)`, with the regenerated and signed surfaces (Stacy's confirmation and signature for her RELEASE row's unit);
   - the `**Consulted**:` line from § 8's reads.
3. **Checks**, pasted with results: `npm test`; `npm run test:scripts`; `npm run -s check:section-citations`; `node scripts/validate-steering-metadata.js`; `npx tsx scripts/completion-claims/edit-kind-pointers.ts --pr <N>`; the census re-run of § 13 at the PR's base; `law-ratified` and `merge-hold` green at the head; `npm run -s check:122:diff-guard`; `npx tsx tools/agent-generator/regrounding/verify-signing-chain.ts --audit --pr <N>` (never `--ci` over main squashes).
4. **Straggler sweep**, case-sensitive, over `.kiro/hooks/RELEASE-FLOW.md governance canonical/agents canonical/profiles/consumer canonical/shared .kiro/steering`:
   - `a finding, not a release gate`: the recipe's step 6 (true, the trio) and its new step 6a's contrast; any other hit is read for whether it now reads as covering the upgrade leg;
   - `Every 5.1 refusal applies again`: L157 only, as amended by C2;
   - `upgrade-rehearsal`: sites A–H only, plus the regenerated renderings of site H.
   Any other hit stops the application.
5. **Activation is not application.** The law lands before the driver; site D item 1 keeps it silent until a commit holds both files. The first release whose S meets it runs report-only, and every `fail` there is filed under `.kiro/issues/README.md` rule 10 with a `baseline` row (R2 § 5).

## 10. Recommendation, counter-argument (fold-back applied), residual

**Recommendation**: ratify sites A–H as written at R3, once Stacy signs.

**The counter-argument I ran against it**: this is a release gate written in law before its instrument exists, governed by two data files (`pcs.yaml`, `expected.tsv`) that its owners can edit by an ordinary PR. A gate whose scope is a YAML file can be narrowed by a merge nobody reads as law, and a gate that looks this rigorous earns more trust than a model registry, a self-computed mode and owner-written controls can carry.

**What I folded in**:
- The activation condition (site D item 1) keeps the law silent until the files exist, so the shipped text is never false at its reader (R-3).
- Narrowing needs Peter's words in the merge-hold grammar (item 8), so the merge-hold check holds such a PR mechanically and phase 1 lists each narrowing in the delta (site E).
- The applicable set is read from the tested commit's tree, and the mode is recomputable with `git show` (items 3, 4), so the record's own claims are never the referent.
- C2 states plainly that the 5.3 bytes are not upgrade-tested, instead of leaving L157 to say they are.
- R2: a gating check must name a control, a malformed entry counts as `not-run`, and removing a control or flipping `gates` needs Peter's words (items 5, 8); a changed signature, count or scope is a new row (item 6); only the tagged S's record arms (item 4); phase 1 recomputes the mode by item 4's text, never by running the driver (site E); the record set is in git, pushed, before phase 1 reads it (P-α′).

**What survives**:
1. **Item 8 still misses a weakened check.** A check or a control whose code is loosened keeps every row and every field of `pcs.yaml`, so item 8 cannot see it. The controls, written by the checks' owners, are the only guard. A narrowed mode function is caught only at phase 1, after it merged (Stacy R1, Q-4).
2. **The gate tests the 5.1 tarball, not the published bytes.** At 15.1.0, 16.0.0 and 16.1.0 those differed (RELEASE-FLOW 5.4). The line in every record says so. It does not close the gap.
3. **Nothing in this law can stop a release until stage 2's first complete run.** That is Peter's ruled sequence, not a defect, and it should stay in view.
4. **A check with no control cannot block** (L-1). A real `fail` on such a check is reported and stops nothing. Today PC-7b is the only candidate, and Sparky's control now covers it (jsdom throws `NotSupportedError`, VERIFIED by him).
5. **Omission.** A 5.1 run whose record set nobody pushes leaves no trace in git (V-2; Ada). The branch makes every pushed attempt enumerable, not every attempt.
6. **A record set lost before step 6.** The tarball is not kept, so nothing can recover it; phase 2 reads `not re-verified — record lost` (Stacy X-1). Pushing the set right after 5.1 makes this unlikely, not impossible.
7. **The first native upgrade regression is unguarded.** The first iOS or Android upgrade regression after Spec 132 lands is exposed for at least one release: until a native check is listed, and then for its report-only release (Kenya R1; L-3).

What's your assessment of those risks?

## 11. Review round record

Each seat's answer file is spliced below byte for byte, between its BEGIN and END markers, with its sha256. The files are in `consults-2026-11-27/answers-865-866/`, outside the repo. Stacy's cross-read was saved by the orchestrator on Peter's instruction (its own header says so).

### `leonardo-upgrade-leg-r1.md` (sha256 `67ff74cad44e4cc7575764fabbce2621e5e2d1473226af0fe0542b935d29453a`)

<!-- BEGIN SPLICE leonardo-upgrade-leg-r1.md -->
# Leonardo: upgrade leg R1 read (owner)

**Read at**: `origin/main` `3f44ea527`, 2026-12-27T01:52Z. I read #909 `2f75912f3`, #907 `57c42d61a` and #908 `12d3c35a4` with `git show`, plus my R2. I also read test01 at `1db44a5` with `git grep` only (its `status` is clean). Nothing in any worktree was written.
**Labels**: VERIFIED = I read or ran it. UNVERIFIED = nobody has checked it. REASONING = my inference.

## Three new findings (all VERIFIED)

- **F-A. Completeness can be met with nothing in it.** Site D item 4, and #907's `jq`, call a record complete when "the checks that ran equal the applicable set". Until stage 2 adds Leg S checks to `pcs.yaml`, Leg S has no applicable checks, so it passes with zero. The gate could arm on a stage-1 record alone, against Peter's ruling of 14:37:39Z.
- **F-B. Item 5 says nothing about a control that fails to bite.** R2 § 11 says a gating check whose control did not fail counts as `not-run`, which refuses once armed. Item 5 lists only `fail`, `stale` and `not-run`, so a `broken-check` would pass.
- **F-C. My R2 gave Fork A the wrong tag.** test01's forks keep the package's tag and its guard: `if (!customElements.get('button-cta')) customElements.define('button-cta', …)` (`ButtonCTA.web.ts` L690). With `lendly-cta`, nothing collides: PC-7a's flipped-order control could never flip, so it would read `broken-check` on every run. The fix: **Fork A registers `button-cta`. Fork B stays `lendly-badge`**, its own component, with no collision. This changes no site (Q-5).

## Fact 1: change the design, keep the rule strict

**Final position**: change R2 § 3, not §§ 5 and 8. Every gating check must have a control that must fail. **A check with no control does not gate.**

- **PC-7b can have a control (REASONING; Sparky confirms).** The control does not need a candidate without the guard. It needs a planted module, loaded after the fork, that calls `customElements.define('button-cta', …)` with no guard. PC-7b must then report the `NotSupportedError`. This works the way PC-7a's flipped order does. If Sparky finds it cannot be built, PC-7b becomes `gates: no`.
- **Counter-argument, folded in**: the rule pushes any check that cannot be controlled to report-only.
  - **What survives**: a real fault class that only an uncontrolled check could catch will never block a release.
  - I accept that. A check that cannot show it bites should not stop a release, and an `uncontrolled` escape would need its own narrowing rule (Q-4 (ii)).

**Ballot site D, replacement text**:

- **Item 4**, its second sentence. Replace "is complete for both legs: … and the mode was `report-only`." with: "is complete for both legs: Leg H, S-auth and S-noauth-pinned each have at least one gating check applicable on web and on package; on each of those, the checks that ran equal the applicable set and none is `not-run`; every gating check's control reads `failed-as-expected`; and the mode was `report-only`." (This covers F-A too.)
- **Item 5**, after its first sentence, add: "A gating check whose control does not read `failed-as-expected` in that run counts as `not-run`. A check whose entry in `pcs.yaml` names no control does not gate." (This covers F-B.)

**#907, end event items 1–3, replacement text** (B is now known):

> 1. The ballot is ratified and applied: `git show origin/main:.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md | grep -m1 '^\*\*Status'` reads RATIFIED, and `git show origin/main:.kiro/hooks/RELEASE-FLOW.md | grep -c 'ballot 2026-12-27-release-upgrade-leg, site D'` is at least 1.
> 2. **A `role: S` record is complete for both legs on web and package.** The check is item 4 of RELEASE-FLOW § "The upgrade leg", applied to `pcs.yaml` in the tree of the record's own S, never to what the run wrote. Run it from a checkout of `origin/main` after `npm ci` (`js-yaml` is a dependency). `check.js` is the script below.
>    ```
>    for f in $(git ls-tree -r --name-only origin/main tests/upgrade-rehearsal/records | grep '/S-[^/]*\.json$'); do
>      git show "origin/main:$f" > rec.json; S=$(jq -r .S rec.json)
>      git show "$S:tests/upgrade-rehearsal/pcs.yaml" > pcs.yaml 2>/dev/null && node check.js && echo "COMPLETE $f"
>    done
>    ```
>    ```js
>    const y=require("js-yaml"),fs=require("fs");
>    const r=JSON.parse(fs.readFileSync("rec.json","utf8")),p=y.load(fs.readFileSync("pcs.yaml","utf8"));
>    const P=["web","package"],legs=["H","S-auth","S-noauth"].filter(l=>!(p.retired||[]).some(x=>x.leg===l));
>    const want=p.checks.flatMap(c=>c.legs.flatMap(l=>c.platforms.filter(f=>P.includes(f)).map(f=>({c:c.id,l,f,g:c.gates}))));
>    const got=new Map(r.results.map(x=>[x.check+" "+x.leg+" "+x.platform,x]));
>    const bad=want.filter(w=>{const x=got.get(w.c+" "+w.l+" "+w.f);return !x||x.result==="not-run"||(w.g&&x.control!=="failed-as-expected")});
>    const cover=legs.every(l=>P.every(f=>want.some(w=>w.l===l&&w.f===f&&w.g)));
>    process.exit(r.role==="S"&&r.armed===false&&cover&&bad.length===0?0:1);
>    ```
>    The field names are fixed now, and the stage-1 template keeps them: `role`, `S`, `armed` (boolean), `modeInputs`, and `results[]` of `{check, leg, platform, result, control}`. `pcs.yaml` holds `checks[]` of `{id, legs, platforms, gates, control}` and `retired[]` of `{leg, record}`. Retiring Leg S is a `pcs.yaml` edit under item 8, so this one command also covers item 5's "or" branch.
> 3. **A later release's `role: S` record is armed on that record**: `git show origin/main:<it> | jq -e --arg c "<the COMPLETE path>" '.role=="S" and .armed==true and (.modeInputs|index($c)!=null)'`.

I ran `check.js` on four planted cases in my scratchpad (VERIFIED):

| Case | Exit code |
|---|---|
| complete | 0 |
| Leg H only (F-A) | 1 |
| Leg S retired | 0 |
| a `broken-check` control | 1 |

## Fact 2

**Final position**: I confirm `tests/upgrade-rehearsal/pc-7/**`.
- It holds the jest test the driver copies in, the PC-7a flipped-order entry, the PC-7b unguarded-define control and the PC-7c output scan with its flipped bundle entry.
- Fork A and Fork B stay in `overlay/`, which is mine.
- My grant must not overlap it (see #908). Please relay this as my confirmation. I am read-only, so I cannot comment on the PR.

## #909 § 7

- **Q-1: P-α.** Phase 1 reads the record as 5.1 wrote it, which is the same precedent as 5.1's tally. One fold: **the driver prints `record <path> sha256 <h>` in 5.1's output.** Phase 1 then reads the hash from the log it already reads, not from a file handed over, and step 6 commits both the record and the log.
  - P-β's extra Peter merge before every tag is a real wait, given his pace, and it buys little: the gate is the refusal at 5.1, not the record's commit.
  - **Residual**: from 5.1 until step 6, the record exists only on the operator's machine. A mismatch is found at phase 2, after the tag.
  - If Stacy picks P-β, that is a split, and it goes to Peter.
  - **Final position: P-α, with the printed sha256.**
- **Q-2.** Yes, this is R2 § 4's intent. A pre-S run tests a branch head, not S, so it can never be the gate. **Final position: site B as written.**
- **Q-3.** Yes, the leg runs at 5.1 only. A red at 5.3 would leave a pushed tag with nothing published.
  - Whether `runRelease`'s publish mode can be kept from calling the driver is Ada's to answer. I'd want a test asserting that it never does.
  - **Residual**: the published bytes are not upgrade-tested. The class fix is for 5.3 to publish 5.1's tarball, or for 5.1 to build the way 5.3 does. That is Ada's and Thurgood's, outside this ballot.
  - **Final position: C2 as written.**
- **Q-4.** Widening to a sub-check and a platform: yes.
  - **(ii), in the form Fact 1 leaves it: yes.** Add "changes a check from gating to non-gating" to item 8.
  - **(i): no.** Item 4 is law, so a mode function that departs from it is a defect, not a narrowing. That defect is caught only if phase 1 recomputes the mode by item 4's rule. So site E's "the mode, recomputed from the records it names" should add "by § 'The upgrade leg' item 4's rule, not by running the driver". A recompute with the driver's own code agrees with itself.
  - **Also, in item 6**: "A row whose signature, count or scope is changed is a new row for the basis rule". Without it, a loosened signature narrows the gate unseen. This answers part of Thurgood's residual 1.
  - **Final position**: item 8 plus the gating flip; the item 6 sentence; the site E clause.

## #907: I accept it with these changes

1. End event items 1–3: the replacement text above. Owed act 1 becomes "only if the ballot's stem changes before ratification".
2. "Nothing in this record depends on it except the end event's 'or' branch" is not true. O-1 also decides whether Leg S runs at later releases. Replace it with: "If Peter corrects the cadence, Leonardo re-writes the end event by a dated line."
3. Scope:
   - stage 1 adds Lina's PC-3b unit test;
   - stage 2 adds the injected pre-104 copy, the written `.npmrc` and `SANITIZED.md`.
4. Owed act 5: "each stage's PRs", naming them: Ada's driver, `offered:` line and RS-7 wiring; Sparky's PC-7; Lina's PC-3b test; my `pcs.yaml`, overlay and schema; and the stage-2 PRs.
5. **A new owed act 6: the one-time check of 25 tags with Peter's read token** (fork 2 (a)). The ballot's drafter note says its result is recorded here, but #907 has no item for it. Done when Ada appends a dated result line (matched or mismatched, per tag) and Peter confirms the token is revoked.
6. **A new owed act 7: who writes the records** (the standing record's last bullet is wrong).
   - Records and `expected.tsv` rows land in up to three PRs per release, with different authors: the release PR (pre-S records and rows), a re-cut release PR, and the step-6 PR.
   - Rule 8 gives a grant one fixing PR, so "one grant per release" does not hold.
   - Thurgood brings Peter the choice before the first release whose S meets activation: one grant per PR, or a standing append-only scope for `tests/upgrade-rehearsal/records/**` and `expected.tsv`, by its own ballot. **The second is the class option.**
7. `**Consulted**:` should cite this read.

## #908: my two grants

Rule 8 grants "exactly those paths". Both of my grants list `tests/upgrade-rehearsal/**`, so the prose exclusions (records, fixtures, `pc-7`) bind nothing, and the two grants are identical. **Replace the lists:**

- **Stage 1**: `tests/upgrade-rehearsal/README.md`, `tests/upgrade-rehearsal/pcs.yaml`, `tests/upgrade-rehearsal/expected.tsv`, `tests/upgrade-rehearsal/overlay/**`, `tests/upgrade-rehearsal/schema/**`.
  - `expected.tsv` holds only its header at this stage. Its rows come at release, under item 6 of #907 above.
  - Drop "and its first rows".
- **Stage 2**: `tests/upgrade-rehearsal/fixtures/test01/**`, `tests/upgrade-rehearsal/fixtures/injected/**`, `tests/upgrade-rehearsal/pcs.yaml`.
  - "Exactly the list Peter confirmed" becomes "the 827 confirmed files, plus the written `.npmrc` (the pin line only) and `SANITIZED.md`: 829 files". As written, those two files would be a finding.
  - Drop `expected.tsv` from this grant.
- **Both**: the `**Consulted**:` lines drop "Sparky's PC-7 path lies inside this path".
- **For Ada's grant**: control fixtures go under her path or are made at run time. None goes under mine, except PC-7's.

**Final position**: #909 is fine to proceed with Fact 1's design-side fix, F-A to F-C, and Q-1 to Q-4 as above. #907 and #908 should be merged only with the changes listed.
<!-- END SPLICE leonardo-upgrade-leg-r1.md -->

### `stacy-upgrade-leg-r1.md` (sha256 `3b7c2205da8df8e157586cc71e14eda1923c2dfc39d89e1aa49bc3e76392523d`)

<!-- BEGIN SPLICE stacy-upgrade-leg-r1.md -->
#### [STACY R1] — upgrade leg: #909 § 7 Q-1 and Q-4, verifiability of #909 and #907, the census lines, Fact 1

**Read at**: base `3f44ea527`; #909 `2f75912f3`, #907 `57c42d61a`; design R2. Read only. Under the mirror clause I say what can't be decided and why. I don't supply replacement text.

**Q-1 (P-α or P-β).** P-α leaves the record of the tagged S outside git from phase 1 until the step-6 PR merges, which is after publish. A copy that is lost or differs then surfaces at phase 2, when nothing can be fixed. Under P-β, git holds the record (`<path>@<sha>`) before I read it, and that is the line I asked for at pre-draft. It also needs no charter edit. The 5.1-tally handover is a precedent for P-α (VERIFIED, 16.3.0 pass L52/L61), but it covers a few lines, not a record set with raw logs. P-β costs Peter an extra merge before every tag, and § 7 says that cost is his to accept. **Final position: P-β on verifiability; the pick goes to Peter as his cost.** Under either option, see V-4 for the write grants.

**Q-4 (item 8's reach).** (ii) **Yes.** Changing a control to `uncontrolled` is a field diff in `pcs.yaml`, so git can decide it, and it can arm the gate under Fact 1's fix. Item 8 also misses a class Thurgood didn't list: (iii) a `gates: yes → never` flip, which keeps the row in the applicable set and stops it blocking (UNVERIFIED that the schema will spell it so; R2 § 3 has a "Gates?" column). (i) **Not as a "narrows" test.** Nobody can decide from git that a change to the mode function narrows the gate. Keyed on its file path, the rule would catch every bug fix. My phase-1 "mode recomputed" will recompute from site D item 4's text, not by re-running the driver, so a narrowed function surfaces as a discrepancy routed to Peter. **Final position: (ii) and (iii) in; (i) out of item 8, caught at phase 1. Residual: only at release time, after the change merged.**

**Fact 1.** VERIFIED: R2 § 3 sets PC-7b to `uncontrolled`, and § 5, § 8 and site D item 4 require every control to read `failed-as-expected`. As written, the gate never arms. The control field has three values, so the completeness definition must say how `uncontrolled` counts, whatever Sparky finds for PC-7b. The coupling: if completeness tolerates `uncontrolled`, then setting it has to be a narrowing that needs Peter's words (Q-4 (ii)). Otherwise an owner can arm the gate by editing the file. **Final position: the definition side changes (Leonardo's text), and Q-4 (ii) goes with it. A real PC-7b control from Sparky is welcome, but it doesn't close the class.**

**Census, `release-publish.ts` line: wrong ground, effect probably right.** Ground (1) is "the instrument does not exist at `<sha>`". The registered instrument is `release-publish.ts`, under the commit-held scope's `checks[]`, and it exists at `3f44ea527` (VERIFIED). `driver.ts` is on no register row. The ground that fits is the owner's own field (classification-map L929, last sentence): "A decision added later is on the NOT-none side unless its input is … the release tarball, which is not kept (A11)". The wiring's refusal reads the driver's verdict on the 5.1 tarball, so it falls on the `none` side, which is ground (2). Placing it there is Ada's word to give, not mine. What stays open: if the wiring changes when `runRelease` runs any existing clone-reading decision (C2 needs publish mode not to run the leg), then the wiring PR is an in-scope item on those decisions and waits on their mode. Only that PR's diff can show it. **Final position: re-ground on (2) with Ada's placement in her R1, and it needs no Peter. If it stays on (1), I dispute it, and under the README it goes to Peter.**
**Census, governance-examples line: VALID, reproduced.** I ran a `git archive` of `3f44ea527` in a scratch repo with `node_modules` linked (lockfile `cmp`-equal) and built it (exit 0). `--census` gives sha256 `0e3af163…73a7` as committed and the same with the site G diff applied (`git apply` clean); `diff` is empty, `release-management-system.md 0:0:0`, and the guard exits 0 both ways. I didn't run the two other not-in-scope lines; I agree with the in-scope call on reading.

**Verifiability, #909** (bound 1: can it be decided from git and the record without asking?)
- V-1 **The record path collides.** The path is keyed `S-<short-sha>`, items 10 and C1 say "never overwritten", and every attempt keeps its record. A second 5.1 run on an unchanged S (an environment red) has nowhere to go.
- V-2 **"every earlier S attempt, each with its record"** (C1, E) can't be enumerated. An attempt that wrote no committed record leaves no trace in git, so a missing one reads as no attempt.
- V-3 **Undefined terms.** Item 4's "ran it completely", which decides whether a single check blocks, is undefined: all its sub-checks? its control `failed-as-expected`? Also undecided: whether a refused attempt's `role: S` record can arm the gate, or only the tagged S's record.
- V-4 **Grants don't match the PRs.** Records land in the release PR (pre-S), a re-cut PR, and the step-6 PR or a record-only PR. Under rule 8 a grant covers one fixing PR (VERIFIED, README L17), and #907's standing record plans one grant per release. Those PR authors also aren't Leonardo.
- V-5 **My line lacks control states.** The phase-1 line carries `<p/f/k/n>` but no count of `broken-check` or `uncontrolled` controls. Thurgood's residual 1 makes the controls the only guard, so my read needs those counts on the line.
- Sites A, F and G and items 1, 6, 7, 9 and 11 can be decided as written. Item 11 is the sentence I asked for.

**Verifiability, #907 end event.** As written, no item is decidable.
- E-1 Item 1: `git log -- ballots/$B.md` never shows the application commit, because application PRs don't touch the ballot file (VERIFIED: #889 and #887). The commit has to be found from the site pointers in RELEASE-FLOW.
- E-2 Item 2 reads `.applicable` from the record, which is what the run wrote. Site D item 3 forbids that: the referent is `pcs.yaml` at the tested commit. It never checks that each leg, sub-leg and platform is present, or that the mode was `report-only`. Its `all(...)` passes on an empty list (VERIFIED, `jq -n '[]|all(.=="x")'` → true), so a renamed field gives a silent COMPLETE. Fact 1 also applies, and native `not-run` entries may break `counts["not-run"]==0`.
- E-3 Item 3: `jq -e '.armed'` exits 0 on the string `"no"` (VERIFIED). R2 § 6's field list has no `armed` field. The check also reads the record's own claim, not a recomputation.
- E-4 Item 4: `grep -vc '^#'` counts a header line and blank lines as rows.
- E-5 The clause "the template wins, a dated line replaces the command" needs one condition: the replacement must be shown to fail on a planted incomplete record before anyone relies on it.

**Not re-verified**: the other two census lines (by run); `pcs.yaml` and the schema (they don't exist yet).
<!-- END SPLICE stacy-upgrade-leg-r1.md -->

### `ada-upgrade-leg-r1.md` (sha256 `4399fbd5b40e94e9c8d3666c9735a4b2495bce6f264ba0470f95576fbd49a63e`)

<!-- BEGIN SPLICE ada-upgrade-leg-r1.md -->
# Ada: the upgrade leg's R1 round (read only)

**Seat**: Ada. **Read at**: `origin/main` `3f44ea527`; #909 at `2f75912f3`, #908 at `12d3c35a4`, #906 at `a9f69e56c`; design R2; my `ada-upgrade-leg-asks.md`. I wrote only this file (2026-12-27, `date -u` 01:48Z).

## Q-2: does a red at the pre-S run (site B) stop nothing?
- **Yes. That is R2 § 4's intent.** R2 § 4 refuses only at 5.1, and pre-S runs exist to find reds and stale rows early. VERIFIED by reading.
- **The wiring needs one rule from git**, so that nobody has to assert the role:
  - `role: S` when the target is an ancestor of `origin/main` and tag `v<version>` does not exist;
  - `role: pre-S` when the target is not on `origin/main` (step 2 already allows that, with a warning: RELEASE-FLOW L132, VERIFIED);
  - otherwise the leg does not run, and a line says so.
- At pre-S, the dry run's exit never depends on the leg. A driver crash is recorded as `not-run`, with its reason.
- **Final position**: site B is right. I ask Thurgood for one sentence in site D that names the role rule, so that Stacy can check a record's role from git.

## Q-3: does the leg run at 5.1 only (site C2)?
- **Intent: yes.** A refusal at 5.3 would come after the tag is pushed.
- **The wiring can keep publish mode from running it.** VERIFIED: `BuildArgs` is `'dry-run' | 'publish'` (`release-publish.ts` L96–102), and `runRelease` branches on `args.mode` (L353).
  - The call goes in the dry-run path, after pack-assert and the publish-path floor.
  - A unit test, run through `deps`, shows that publish and census modes never call the driver.
- **Class option** (Stacy's and Thurgood's to place; not mine): the leg record carries the 5.1 sha1, and 6b records the published sha1. One phase-2 field, `5.3 sha1 equal | differs`, would replace the fixed disclaimer with a fact computed at each release. Cost: one field.
- **Final position**: C2 is right, and the wiring will exclude 5.3, pinned by a test.

## Fact for site D items 4, 6 and 9 (VERIFIED)
- **The 5.1 clone is depth 1** (`git fetch -q --depth 1`, L401). These all need full history and tags:
  - the tag rules: `firedState` walks first-parent history;
  - the `baseline`-basis check;
  - the check that a waiver's commit is an ancestor of S;
  - stage 2's registry, built from the `v11`–`v12` tags.

  `compareRepo` refuses a shallow clone; `makeRecordLookup` does not check.
- **So the driver reads git by SHA from the operator's checkout:**
  - it refuses if that repo is shallow;
  - it requires that repo's S to equal the clone's HEAD;
  - it records the ref state it read: the `origin/main` sha and an `ls-remote --tags` hash.

  No site text changes.
- **Site D item 4 repeats Fact 1** ("every control reads `failed-as-expected`"). The mode function is mine, and I can't write it until Leonardo picks a side.

## #908: my two grants
- **The paths are right. One defect.** The discipline clause requires the fixing PR's diff to be "a subset of the list … apart from the records the owner already owns". The stage-1 PR carries the wiring (`scripts/release-publish.ts`, my standing scope). As written, that clause fails it.
  - **Fix**: add "apart from paths in the grantee's standing write scope, each named in the PR body", or list `scripts/release-publish.ts`.
- **Stage 1 in one PR: yes, and no new instrument is needed.** Rule 8 gives the grant to "the fixing PR's branch … until that PR merges". The unit branch can run across 4.5–6 sessions, with `--subtask` checkpoints.
- **Order**:
  1. #906 merges first, so the ten-line copy never exists.
  2. The `offered:` line and the catalog export (below), in their own PR under my standing scope. Lina reviews it. It ships to adopters and needs a CHANGELOG line.
  3. The stage-1 PR, with the driver and the wiring together. The wiring must not land after `driver.ts`: once `driver.ts` and `pcs.yaml` are both on `main`, site B binds the next step-2 dry run.
- **The PR order is free between mine and Leonardo's `pcs.yaml` PR.** Whichever merges second pastes a report-only dry run of its head.
- **If review wants a split**, the instrument already exists: successor grants, filed by Thurgood. Each costs one record PR that Peter merges.
- **Final position**: stage 1 in one PR, and stage 2 likewise, once the subset clause is fixed.

## `SYNC_COMPLETE_ALL_CLEAR` (VERIFIED)
- **Where it is**: a module-local constant at `index.ts` L838, built from `ALL_CLEAR_MESSAGE` (exported at `Reporter.ts` L50). Copying that formula into the driver would bring back the duplicated-derivation drift.
- **Plan**:
  - Move it into `Reporter.ts`, the catalog, as an export that `index.ts` imports. The output does not change, and `sync`'s golden tests pin it. It rides in the `offered:` PR.
  - The driver loads both constants from the candidate's installed `dist/cli/sync/Reporter.js` by absolute path. The file ships (`dist/**/*.js`), and an absolute file path bypasses `exports`, the same way `consumer.ts` L435 loads `loadConfig`.
  - If the export is missing, PC-3a and PC-3b read `not-run`, with that reason. The driver never falls back to a literal.
- **Final position**: export it from the catalog, in the `offered:` PR.

## #906: does `makeRecordLookup`'s signature serve the driver?
- **It serves S as it stands**: at 5.1, `base = { kind: 'none' }` and `ground = S`. VERIFIED: the lookup reads only `base.kind` and `base.sha`.
- **Pre-S fits badly.** There, the merge base should be `readable`, so that a re-rule in the release PR stops a lapse, as the harness reads it. But `BaseState`'s readable arm requires five fields only the harness uses (`lists`, `pins`, `protectedSet`, `changedPaths`, `recordText`). The driver would have to fabricate them or cast.
- **Ask**: type the parameter as `{ kind: 'none' } | { kind: 'unreadable' } | { kind: 'readable'; sha: string }`. `BaseState` stays assignable, and `compareRepo`'s call does not change.
- **Final position**: merge #906 with that narrower type. Without it, it still works, with a cast at pre-S.

## The census line (asked by the ballot § 8; Stacy reads it)
- **Right for the ballot.** The ballot changes no decision of `release-publish.ts`.
- **The wiring PR adds a decision**: refusing on the leg's verdict. That verdict mixes live input (registry installs) with commit-held input (the mode, `expected.tsv`, the tag rules).
- I'll write its census line in that PR, with a `--census` mode for the driver's commit-held parts (UNVERIFIED cost, about 0.25).
- **Final position**: Thurgood's exempt line is right; the census is owed at the wiring PR.

## Counter-argument, after fold-back
- **The objection**: one stage-1 PR spanning 5–7 sessions is a large diff to review.
- **Folded in**: it cannot gate before stage 2's first complete run, so it gets at least one report-only release first.
- **What survives**: a report-only release does not test the mode function itself. The record states a mode, and nothing re-derives it until arming. Phase 1's "mode recomputed" has to be a real recomputation from the named records, not a read of the field. That is Stacy's line to hold.
<!-- END SPLICE ada-upgrade-leg-r1.md -->

### `lina-upgrade-leg-r1.md` (sha256 `a3c86eb344c427555ede5c4863db1c2de440c9752d394a8ffa337fb75a81e3c9`)

<!-- BEGIN SPLICE lina-upgrade-leg-r1.md -->
# Lina: upgrade leg R1 (Q-5; sync and Migration in #909's sites)

Read only. Read at `origin/main` `3f44ea527`'s tree (working checkout) plus tags `v11.2.1`, #909's ballot at `2f75912f3`, R2 §§ 2.4, 2.5, 9 and the PC-12 row. V = verified in code or tags; U = unverified.

## Q-5, part 1: PC-12a–j as R2 writes them

R2's PC-12 row carries my ten assertions, with Ada's correction to 4, as I wrote them in the pre-draft. Two things in R2's wording I would change, neither touching a ballot site:

1. **PC-12b and PC-12h depend on the version list, not only on a token.** V: `Migration.ts` L416 lists versions with `npm view @3fn/core versions --json`; if it returns nothing, the range is empty, nothing is fetched, and every unmatched file is `cannot-tell`. V: if the oldest listed version is newer than the floor `11.0.0` (L424), forks also become `cannot-tell`, never `modified`. So S-auth must serve a version list that **includes 11.0.0 and every version up to the installed one**, and the tarballs for them. R2 § 2.5 step 0 says "own npm cache"; a cache alone does not answer `npm view`. Ada's git-tag registry would (V: tags `v11.0.0`, `v11.2.0`, `v11.2.1`, `v11.3.0` … exist; `v11.1.0` does not, which is harmless, since the floor is a lower bound and the list need not be dense). Please state in `pcs.yaml` that PC-12b/h are **not-run, not pass,** if the list or a tarball fetch fails (`fetchLog`/`failed` is in the assessment), so a registry failure cannot read as a clean S-auth.
2. **PC-12i (`core/` warning before and after)** is a log line from the component-index load, not from `sync`. The check needs to name the command whose output carries it (the MCP probe or the build), or it will grep the wrong stream. U: which command prints it; Ada's driver has to pick one and PC-12i should say so.

Final position: PC-12a–j stand as R2 writes them with those two clarifications. No ballot site depends on them.

## Q-5, part 2: the injected pre-104 copy (R2 § 2.4)

R2's boundary is right (V): `v11.2.1`'s `init.ts` never mentions `rewriteBuildImports`, so `loadTransform` returns the **identity** for it (L173–L199), and its components import `../../../build/tokens` (V: `Avatar-Base/avatar.tokens.ts` L21). So an untransformed copy from `v11.2.1` hashes as `unmodified` against `11.2.1` and is removed under `--migrate-components`. That is the pre-104 side of PC-12h. Requirements for the injection to prove anything:

- **Pick a component whose `.ts` files contain a build import**, and so differ between the identity form and the transformed form. `Avatar-Base` does (V). A component with no build import would pass on both sides and prove nothing.
- **Pick a name that test01 does not already hold under `core/`**, or the injection overwrites a real copy and the record stops being "the real snapshot, plus one". U: test01's name list; the intake compares against `git ls-tree v11.2.1 src/components/core/`.
- **Copy all of the component's files** from the tag, `__tests__` excluded (L228 skips it), or the verdict is `modified` with deleted files rather than `unmodified`.
- **Expected result**: `unmodified`, `matchedVersion` 11.2.1, removed by the flag. It matches at 11.2.1 even though 11.3.0–11.8.x have an unknown transform, because a match beats a poisoned version (L497 order). If it comes back `cannot-tell`, that is the registry-list failure above, not a migration fault.
- **R2 § 2.4's last sentence is only half right.** It says the injection "matches no public version" and so exercises `cannot-tell`. V: this one matches `11.2.1`, so it exercises the **unmodified** path, on the identity branch. To exercise `cannot-tell` on S-auth you need a second injection, a copy edited by one byte from a version in 11.3.0–11.8.x (unknown transform, so it can never be called modified or unmodified there) or a copy unlisted by any version. I would not add it unless Leonardo wants that path covered in S-auth; S-noauth already covers `cannot-tell` for every copy. Correct the sentence either way.

Final position: the injection is sound as R2 designs it, with the four conditions above and the sentence corrected. Cost: about an hour inside Leonardo's 0.75–1 session estimate.

## Anything in #909's sites that touches `sync` or Migration

V: no site changes `sync` or Migration behaviour. Two touch points only:

- **The `offered:` catalog erratum** (the ballot's L175) waits for Ada's `sync` change; I own the closing lines it would sit beside. Until it lands, R2 step 4 cannot read an `offered:` line; the driver falls back to my pre-draft's closed allow-list against the report's prose. State that fallback in the ballot, or step 4 reads as depending on a line that does not exist yet. U: whether that is already in the ballot's text.
- **PC-3's two closing strings** are mine to confirm: `ALL_CLEAR_MESSAGE` (`Reporter.ts` L50) and `SYNC_COMPLETE_ALL_CLEAR` (`index.ts` L838, not exported; Ada's question). A grep for the first string matches both, since the second contains the first as a suffix. Nothing in the ballot restates either string.

Final position: no site reads differently once my read is settled, subject to the `offered:` fallback sentence above. Q-5 is answered for Lina.

## Counter-argument, folded

**Counter**: asking the leg to prove the pre-104 side with a hand-injected copy tests my assertion, not an adopter state; no pre-123 adopter holds a pre-104 copy, since test01's first commit is after the boundary.
**Folded**: the injection is recorded as `injected` and its PC-12h result is named as coming from it (R2 § 2.4).
**Surviving**: it tests that Migration still handles a state nobody now holds, at a session's cost, in a leg whose purpose is real adopters. Cutting PC-12h's pre-104 half and writing "pre-104 side not covered, no adopter holds it" is defensible. That is a fork for Peter/Leonardo; I lean to keep it, because the code path is cheap to break and the leg is the only thing that would notice.
<!-- END SPLICE lina-upgrade-leg-r1.md -->

### `sparky-upgrade-leg-r1.md` (sha256 `b2ade3fa1c7f1397ed840db09d3aa50c93b0295d6eb6b52b278a2f77bea330e7`)

<!-- BEGIN SPLICE sparky-upgrade-leg-r1.md -->
# Sparky: upgrade leg R1 (Q-5 web half, Fact 2, Fact 1)

Read: brief, #909 § 7, R2 §§ 2.3, 3, 9, 10. Code at origin/main.

## Q-5, the overlay's tags: one real problem
- VERIFIED: the package registers `button-cta` behind a guard (`ButtonCTA.web.ts` L688-689). The guard is on that tag name only.
- VERIFIED: R2 § 9 sets fork A's tag to `lendly-cta`.
- **Consequence (reasoning)**: a fork registering `lendly-cta` never collides with the package's `button-cta`. PC-7a's order check and its flipped-order control would then pass or flip vacuously, because the package could not "win" a tag it never defines. F-7's failure is the same tag name defined twice, the fork first. Fork A must define `button-cta` itself (it is a copy of the prior release's source, so it already does, unchanged), as test01's real forks do. That is a name collision by design, which is what PC-7 exists to test.
- Fork B `lendly-badge` (an adopter's own component, no package tag of that name) is right as it is. It exercises "yours" and not PC-7. `overlay-manifest.json` should list `button-cta` for fork A and `lendly-badge` for fork B, with a field saying which tags collide with the package. PC-7 reads the colliding ones only.
- Fix owner: Leonardo (overlay). Cost: none, it is a naming change before the overlay is written.
- Layout: no preference beyond R2. One thing I need: the fork's module must be importable without side effects other than its own define, so the test controls import order.
- Bundle step: esbuild of a page script importing fork A, then `@3fn/core`. Right. One caveat, UNVERIFIED: esbuild preserves import order for side-effect imports, but a `sideEffects: false` field on the package could let it drop or reorder the package import. PC-7c would catch that, which is the point of running it. The planted flipped-order bundle for PC-7c's control comes from the same esbuild config with the import lines swapped; I build it in the test, not Leonardo in the overlay.
- Does any #909 site read differently once settled? No. No site names tags. The only change is in R2 § 9 and the manifest.

## Fact 2, my path
`tests/upgrade-rehearsal/pc-7/**` is acceptable. It holds the jest test, the planted flipped-order and unguarded-stub fixtures, and the control cases. Boundaries: Leonardo owns `overlay/` (I only read the manifest); Ada's driver copies the test file from `pc-7/` into the consumer (R2 step 8) and records `assertionsRan`. I need Ada's step hook and her copy-source path stated in her grant. One fixing PR is enough, about 0.75 to 1.25 sessions.

## Fact 1, can PC-7b have a control that must fail?
Yes, if the control targets the check's detector rather than the candidate. Plant a small unguarded module in `pc-7/` that calls `customElements.define('button-cta', Stub)` unconditionally, import it after the fork, and assert that the check reports the `NotSupportedError`. That control must fail as the check, so it is `failed-as-expected`. If it throws nothing, the detector is broken (`broken-check`).
- UNVERIFIED: that jsdom throws `NotSupportedError` on a double define. I expect it does (it implements the registry's duplicate-name check), but I have not run it; I will confirm it first thing, and if it does not, PC-7b stays `uncontrolled`.
- What it does not prove: that the real candidate lacks or keeps the guard. A real unguarded candidate cannot be produced, which is R2's "a throw needs a candidate without the guard". The control proves the detector can see the failure, and no more. The record should say so.
- This removes the contradiction on the control side: PC-7b becomes `failed-as-expected` and § 8's end-event `jq` passes as written. The other route (exempting PC-7b from the end event) works too. Which side changes is Leonardo's call. I would take mine, since it keeps a real control instead of a named exception.

## Counter-argument
A planted stub tests my own test's wiring, not the product. If the end event only needs the word "controlled", a stub control is weaker than an honest `uncontrolled` with a reason. What survives: the stub shows the detector works, so a PC-7b that never throws is a result with a meaning. But it adds a fixture to keep. Cheap, but not free. A fork for Leonardo and Stacy, not mine to pick.

**Final position**: Q-5: no site changes, but fork A must register `button-cta`, not `lendly-cta`, or PC-7 is vacuous; `lendly-badge` is fine. Fact 2: `tests/upgrade-rehearsal/pc-7/**` is right. Fact 1: yes, PC-7b can carry a planted unguarded-stub control that must fail, pending my first-run check that jsdom throws; the alternative (exempt PC-7b) is Leonardo's and Stacy's call.
<!-- END SPLICE sparky-upgrade-leg-r1.md -->

### `kenya-upgrade-leg-r1.md` (sha256 `c2982812b0986be344192d35c0ba8a9ec43ba76e0d89d0d86d69315fbba31685`)

<!-- BEGIN SPLICE kenya-upgrade-leg-r1.md -->
# Kenya, upgrade leg R1 (iOS lane)

**Seat**: Kenya. Read only; nothing written but this file.

## Q-6: the native join rule (R2 § 4; ballot site D item 2)

Rule as drafted: iOS joins "at the first release after its first green on Spec 132's D4 fixture app", until then `not-run (no native claim)`, outside the applicable set.

**Position: accept the rule's shape, with two amendments to the wording.**

1. **Outside the applicable set is right.** VERIFIED: nothing iOS-side can run the leg today. The D4 app is not built (132 is at design-outline; `design-outline.md` L51-53 say Q12/Q13 and the range numbers are provisional until it builds). So `not-run (no native claim)` is the true state, and it must never block web or package.
2. **"First green on D4" is under-defined (amend).** D4 is a fixture app build and a render lane. Its first green says the app compiles and renders. It does not say an *upgrade* of an iOS consumer works. What the upgrade leg would test on iOS is whether a consumer's pinned `DesignerPunk` Swift module/manifest, regenerated by `npx designerpunk generate`, still compiles after the candidate's upgrade sequence. That is a different check from D4's. Wording: "joins at the first release after its first green on a Spec 132 D4 run **that built the fixture app from a generate run of a released tarball**" (or the equivalent: the D4 green must be on the generate path the leg exercises). If Leonardo and Ada judge D4's green already covers that, I accept the shorter text; I cannot confirm that from the outline. UNVERIFIED.
3. **Who writes the PC list for iOS is unnamed (amend).** `pcs.yaml` rows applicable to `ios` need an owner at join time. Name it: Kenya authors the iOS rows, Leonardo owns the file. Otherwise the join release arrives with no applicable checks and the "complete" test passes vacuously.
4. **Runner constraint.** An iOS leg needs a macOS runner and the pinned Xcode from `harness/pins.yaml`. Any iOS row in the leg takes that pin; it must not carry its own. Say so at the join, and say the leg does not move `harness/pins.yaml`'s `ios:` section (my repair-only grant).

**Counter-argument to my own position.** Keeping iOS out until D4 is green could mean the first iOS upgrade regression ships unseen, because D4 is green only on a fresh app. Residual (survives): yes, the first iOS-adopter upgrade after 132 lands is exposed for at least one release. Cheaper than a leg that cannot run, but it is a real window; the ballot should name it, not call it "no claim" silently. **Final position: Q-6 accept with amendments 2-4; amendment 2 is a fork for Leonardo/Ada (shorter or longer join condition), not mine to pick.**

## #906: `compare.ts` `makeRecordLookup` (charter review)

- Charter: `compare.ts` is Thurgood's; I review changes outside Kotlin-named declarations. `GitReader` and `makeRecordLookup` are not Kotlin-named, so this is mine to read.
- VERIFIED from `gh pr diff 906`: the body of the lookup moves verbatim from `compareRepo` into an exported function (`record` was a closure over `git`, `headSha`, `base`, `ground`; all four now parameters); `compareRepo` calls `makeRecordLookup(git, headSha, base, ground)` in its place; `GitReader` gains `export`. The removed and added bodies match line for line (`rootText`, `ruledInDiff`, `firedState`, cache, archive/missing branches).
- **No behaviour change for the iOS lane. Final position: no objection.** The iOS lane reaches `compare.ts` through `SwiftParseInput` and the tag rules; both go through the same `record` function, still built once per `compareRepo` call with the same arguments and cache lifetime. `parse-swift.ts` and `probe-swift.ts` are not touched.
- UNVERIFIED: I did not run the suite. The three new tests cover each `where` state and the cache; the third asserts agreement with `compareRepo` on an archived tag, on the iOS tokens context, which is the case I care about. I would want the CI run of the iOS contexts at the PR head cited, since a refactor of shared code is exactly where "every iOS context green" should be on the record.
- Minor: exporting `GitReader` widens the surface for the upgrade driver beyond the lookup. Not an iOS concern; Ada's call.

## Not asked, noted

- Fact 1 (R2's end-event contradiction on PC-7b): web/package; outside my lane, no view.
<!-- END SPLICE kenya-upgrade-leg-r1.md -->

### `data-upgrade-leg-r1.md` (sha256 `79a28e8429b76b0913396c7c0e63c8ce681b3a0505dc2ebc1291f186664e9109`)

<!-- BEGIN SPLICE data-upgrade-leg-r1.md -->
# Data, upgrade leg R1 (Android lane)

Read: #909 § 7 Q-6 and site D item 2; R2 § 4; #906's diff at `a9f69e56c` against base `3f44ea527`. Read only; nothing written elsewhere.

## Q-6: the native join rule for Android

The rule: "a native platform joins at the first release after its first green on Spec 132's D4 fixture app", otherwise `not-run (no native claim)`, and native stays outside the applicable set.

- **I accept the rule for Android, with one point to make exact.** The "outside the applicable set" half is what protects web and package, and it is the half I care about. I can live with the join half.
- **UNVERIFIED**: whether a D4 fixture app has a green on Android today. I did not check Spec 132's state, and I won't assume one.
- **Ambiguity I need closed before the rule is law**: "its first green on the D4 fixture app" does not say which green counts. It could be the `harness-android-*` required checks, which I own and which are not an upgrade test. It could be a D4 build from a pre-123 consumer upgraded in place. Only the second says anything about an upgrade. If the first is meant, Android would join the gate by a green that never exercised the upgrade path. I read R2 as meaning the D4 app's own green, and the ballot text should say "the D4 fixture app's first green on Android" and name the check or record that carries it, so the join is decidable from git (Stacy's bound 1).
- **Who sets the join**: the join is a fact I report, not a decision I take. I propose that it is recorded in the same `expected.tsv`/record vocabulary as the per-check baseline (the platform's first complete report-only `S` record), so my part is to supply the D4 green and the lane owner (me) does not edit the mode function.
- **Android-specific cost to name**: the first Android baseline needs a JDK, the Gradle resolve and the pinned `compileSdk`/`minSdk` from `harness/pins.yaml`. An environment-only red here (runner image, JDK, registry host) is mine to repair under the native-lane-ownership ballot, and it would show up in the leg as `not-run`. Once Android is applicable, a `not-run` blocks 5.1, so an infra red in my lane would refuse a tag with no PR author at fault. That is the cost of joining. I would ask that the ballot say a `not-run` from an infra cause on a native platform follows the same refusal as any other, so nobody expects a quiet exemption.
- **Counter-argument**: the cleaner position is that Android never joins until Peter says so, because a gate that an environment-only red can close is a poor gate. The surviving residual is that a later release is the cheapest moment to learn this, in report-only mode, before arming for that platform. The per-check baseline rule (R2 § 5) already makes the first release on a platform report-only, so the risk is bounded.

**Final position (Q-6)**: no objection to the rule. Change the join text to name the D4 green's carrier (check name or record) and say an infra-caused `not-run` on a native platform refuses 5.1 like any other.

## #906: charter review of the `compare.ts` change

- **VERIFIED by reading the diff**: the change hoists the `record` closure out of `compareRepo` into `makeRecordLookup(git, headSha, base, ground)`, and `compareRepo` calls it once at the same point with the same four values. The body is moved without edits. The cache stays per call, and `compareRepo` builds one lookup, so cache scope is the same. The only other change is `class GitReader` becoming `export class GitReader`. Behaviour is unchanged.
- **VERIFIED for my lane**: `scripts/harness/parse-kotlin.ts` imports only `KOTLIN_COMPILE_TASKS`, `parseKey`, and types from `./compare`. `harness/android/lane.ts` imports types only. `probe-kotlin.ts` does not import it. None of these touches `GitReader`, the record lookup, or `compareRepo`. A new export cannot change them.
- **Charter scope**: I review `compare.ts` outside Swift-named declarations. The two touched declarations are not Swift-named, so the review is mine, and I have no objection.
- **UNVERIFIED**: I did not run the test suite; the three added tests read as correct against the code. `firedState` is already exported with a `GitReader` parameter, so exporting the class only closes an existing gap.
- **One note, not a blocker**: `makeRecordLookup` takes `BaseState`, which is exported (L561). Fine.

**Final position (#906)**: no behaviour change for the Android lane; no objection.
<!-- END SPLICE data-upgrade-leg-r1.md -->

### `leonardo-upgrade-leg-r1-cross.md` (sha256 `9ebe80e8dddfa368affdacf5d1cf9783ceff179e6137d2d0cb81ac14b0c727bd`)

<!-- BEGIN SPLICE leonardo-upgrade-leg-r1-cross.md -->
# Leonardo: upgrade leg R1 cross-read (X-1, X-2)

**Read**: every R1 answer (`stacy-`, `ada-`, `lina-`, `sparky-`, `kenya-`, `data-`, and mine), plus RELEASE-FLOW L139–L142 and L218–L226 at `3f44ea527`. Read only.

## X-1: when the tagged S's record is committed

**Stacy's point stands, and it changes my position.** Under P-α, the record set, raw logs included, sits outside git from 5.1 until after publish. A lost or altered copy is found only at phase 2. My printed sha256 binds the bytes, but it leaves them on one machine.

**What I now propose, P-α′** (no extra merge, and in git before the read):
1. Right after 5.1, the operator commits the leg's `role: S` record set to a branch, `records/upgrade-leg-<v>-S`, and **pushes it**.
2. Phase 1 reads it from that pushed commit and cites it as `<path> blob <blob-sha>`.
   - A blob sha is git's own content address, so it survives the step-6 squash.
   - If GitHub has deleted the branch, the commit is still reachable through `refs/pull/<n>/head`, as long as a PR was opened from the branch.
3. The set lands on `main` in the step-6 PR. Phase 2 checks `git rev-parse <merge>:<path>` against each cited blob sha.
   - This keeps P-α's site E2, and site H (Stacy's charter clause).

**What P-α′ fixes and what it leaves**:
- It removes "outside git" and "lost before phase 2".
- What survives against P-β: the record is not on `main`, and nobody has reviewed or merged it before the tag. If Stacy's bound needs a merged commit, not just a pushed one, P-α′ does not meet it.

**Final position**: P-α′.
- I **can live with P-β**. It is the stronger form of verifiability, and its only cost is Peter's extra merge before each tag.
- If Stacy doesn't accept P-α′, the pick goes to Peter, with P-α′ and P-β side by side and each one's cost.

## X-2: what "complete" means for a check with no control

**Stacy's point stands, and it changes my position.** My rule ("no control, no gate") throws away a real `fail`. A control guards against a **false pass**. An uncontrolled check that fails is still evidence, and blocking on it is worth keeping. Her coupling closes the escape I was guarding against: setting `uncontrolled` needs Peter's words. So the definition changes. Sparky's stub control for PC-7b is still welcome, but it doesn't close the class.

**One text, which I offer for both of us.** Stacy's mirror clause means the drafting is mine; the read is hers.

- **Site D item 4**, from its second sentence: "It is armed at a release when the `role: S` record of an earlier release's tagged S (`v<V>^{}`), in that S's tree, is complete for both legs:
  - Leg H, S-auth and S-noauth-pinned each have at least one gating check applicable on web and on package;
  - on each of those, the checks that ran equal the applicable set, and none is `not-run`;
  - each gating check's control reads `failed-as-expected`, or reads `uncontrolled` where that check's entry in `pcs.yaml` names no control;
  - and the mode was `report-only`.

  A refused attempt's record never arms the gate. It is one record, never a combination across releases. If Leg S is retired before such a record exists, complete means Leg H alone. Once armed, a check blocks on a platform only when such a record **ran it completely** there: every sub-check on every applicable leg, none `not-run`, its control as above." This also closes Stacy's V-3.
- **Item 5**, add: "A gating check whose control reads `broken-check`, or reads `uncontrolled` where `pcs.yaml` names a control, counts as `not-run`."
- **Item 8**, its list becomes: "removes a check, a sub-check, a leg, a sub-leg or a platform from the applicable set; removes the control that a check's entry in `pcs.yaml` names; changes a check from gating to non-gating; or retires Leg S".
- **Mode-function changes stay out of item 8.** Site E's clause becomes: "the mode, recomputed from the records it names by § 'The upgrade leg' item 4's rule; never read from the record's own field, and never by running the driver". This is Ada's residual and Stacy's (i).
- **#907's `check.js`** changes one predicate. A gating check passes when its control is `uncontrolled` and its `pcs.yaml` entry has no control, or when it reads `failed-as-expected`. `w.g&&x.control!=="failed-as-expected"` becomes `w.g&&x.control!==(w.n?"uncontrolled":"failed-as-expected")`, where `n:!c.control` is carried in `want`. The check also keeps only the tagged S's record (`git rev-parse v<V>^{}` equals `.S`).
  - Per Stacy's E-5, the four planted cases are re-run before anyone relies on the check, with a fifth case added: an uncontrolled check with no control in `pcs.yaml` must still read complete.

**Residual**: an uncontrolled check's `pass` proves nothing, and a complete record can now contain one. Peter's words gate each control's removal, and phase 1's line counts `uncontrolled` (Stacy's V-5), so this stays visible, not hidden.

**Final position**: the joint text above.
- I can live with Stacy's position as she stated it. This text is meant to be hers, put in words.
- If she can't accept "a refused attempt's record never arms the gate", that clause can come out with no effect on anything else.
<!-- END SPLICE leonardo-upgrade-leg-r1-cross.md -->

### `stacy-upgrade-leg-r1-cross.md` (sha256 `53e58eb7b076215cc778f45c2cbf046b90b1a33c802d6a457272ed569f8dcb26`)

<!-- BEGIN SPLICE stacy-upgrade-leg-r1-cross.md -->
#### [STACY R1-cross] — upgrade leg, X-1 to X-5
**Read**: all seven R1 answers. Read only. I wrote no ballot or record text. Where a text is asked for, I accept or reject the owner's text and name what it still fails to decide (mirror clause).

*(Saved by the orchestrator, verbatim from Stacy's hand-back, on Peter's instruction received 2026-12-27T02:05:41Z: "Yes, save Stacy's text". The auto-mode classifier had denied Stacy's own write of this file.)*

**X-1 (Q-1). Final position: P-α, with Leonardo's printed sha256. I can live with it, so this is not a split.** I'm moving for a reason that is new since my R1: the hash now comes from 5.1's own output line, so it is no longer a file someone hands over. My P-β case was that the evidence must last between 5.1 and step 6. The gate is the 5.1 refusal; the record's commit never was the gate. Conditions that keep it decidable:
- (a) the printed line covers every file of the record set: `.json`, `.md` and the raw logs.
- (b) sites E2 and H apply, so phase 2 compares the committed copy with the hash phase 1 named, and a mismatch is a finding routed to Peter.
Residual, for the ballot's § 10: if the record is lost before step 6, nothing can recover it, because the tarball is not kept. The row then reads `not re-verified — record lost`.

**X-2. Final position: Leonardo's text is the one text, and I accept it.** Under it, a check with no control does not gate. Making a control `uncontrolled` is therefore a move from gating to non-gating, which item 8, with his addition, makes need Peter's words. So an owner can no longer arm the gate by editing a file. I also accept his item 6 sentence and his site E clause, "by item 4's rule, not by running the driver". Ada's residual is mine to hold: my recompute will be independent of the driver, and `check.js` is a cross-check, not my referent.
What the text still leaves undecided: a `pcs.yaml` entry with `gates: yes` and no control. Item 5 says it does not gate, but item 4 and `check.js` (through `w.g`) count it as gating, so the gate can never arm. That fails in the safe direction, but the two items disagree. The fix is one rule for that state, worded by Leonardo.

**X-3. Final position: dispute withdrawn; it does not go to Peter.** Ada's answer is stronger than my ground (2), which would have exempted the decision for good. She gives the wiring PR its census line and a `--census` mode for the driver's commit-held parts. That makes ground (1) true in substance: the code that makes the decision is absent at `3f44ea527`. Two conditions:
- (a) the census owed at the wiring PR gets a home with a trigger: a #907 owed act or the stage-1 row.
- (b) Thurgood's clause "would pass through and not compute" is contradicted by Ada, since the wiring adds a decision. The wording is his to fix, and it does not change the ground.
The commit-held scope's rule, "waits on the mode", still binds the wiring PR if it changes when `runRelease` runs an existing clone-reading decision.

**X-4. I agree with F-A and F-B.** F-A is the same vacuous-truth class as my E-2. Leonardo's text closes my E-1, E-3 and the vacuous `all` in E-2. His four planted cases are not re-run by me. Still missing:
- **V-1**: a second 5.1 run on the same S still collides on `S-<short-sha>`.
- **V-2**: earlier S attempts still can't be enumerated from git.
- **V-3**: per-check "ran it completely" is still undefined. It is also still undecided whether a refused attempt's `role: S` record can arm; `check.js` counts it.
- **V-5**: F-B folds `broken-check` into `not-run`, so my phase-1 line needs a separate control count.
- **E-2 residue**: `check.js` takes S from the record's own `.S`, not checked against the filename's short-sha or against `main`. It takes report-only from `.armed===false`, the record's own claim. Duplicate result keys collapse in the `Map`, so the last entry wins. A `retired[]` entry's record is not checked to resolve.
- **E-4**: the `grep -vc '^#'` row count is unchanged.

**X-5. Final position: a standing append-only scope is the right class answer for `records/**`, but not for `expected.tsv`.**
- Append-only can be decided at each merge: added files only (`--diff-filter=A`), zero deletions, and paths under `records/<v>/` for the release's own `<v>`.
- `expected.tsv` is the gate's exception list, not evidence; a row there narrows the gate. It stays under per-act grants, with items 6 and 7 read at phase 1.
- For the class, the same scope should cover `tests/onboarding-trio/records/**`.
Strongest counter-argument: append-only governs the shape of a write, not whether the record is true. A standing scope also removes Peter's grant merge, the one act that names who may write the evidence my audit reads. Only the S record has a hash bound to a log. Pre-S and refused-attempt records rest on their author alone. That is a residual, and the choice is Peter's, by its own ballot.
I agree with Ada's #908 subset-clause fix, which names standing-scope paths in the PR body. It can be decided from the PR body and the charter.
<!-- END SPLICE stacy-upgrade-leg-r1-cross.md -->

### `ada-upgrade-leg-r1-cross.md` (sha256 `f182f88fdb397409df6ed748c73ed680aa363272efc5d176dc4680f0d72ecca0`)

<!-- BEGIN SPLICE ada-upgrade-leg-r1-cross.md -->
# Ada: upgrade leg R1 cross-read (X-1, X-3, X-4, X-5)

**Seat**: Ada. I read all seven R1 answers, and checked `governance/classification-map.md` L929 at `3f44ea527`. Read only; I wrote only this file. **Labels**: VERIFIED (I read it), REASONING (my inference), UNVERIFIED (nobody checked).

## X-1: P-α or P-β, from the driver's side
- **Neither option changes the driver in substance.** The driver writes the same record set either way. Who commits that set, and when, is outside the driver.
- **One thing I'll build under both options:**
  - The driver writes a manifest listing each file of the record set with its sha256, raw logs included.
  - 5.1's output prints `record <path> sha256 <manifest-hash>`, as Leonardo asks. Hashing only the `.json` would leave the logs unbound.
  - Cost: about 0.1 session. X-5 below uses the same hash.
- **Stacy's V-1 is mine, and it applies under both options.**
  - The problem: `S-<short-sha>` collides when 5.1 runs again on the same S.
  - The fix: `S-<short-sha>-<UTC yyyymmddThhmmssZ>`, which is never reused.
- **Stacy's V-2 is not decidable from what the driver writes.** An attempt whose record nobody commits leaves nothing in git. Only the commit rules can close it.
- **Final position**: no preference between P-α and P-β. I can live with either.

## X-3: the census line
- **I give the word, on ground (2).** The sentence is mine (L929, VERIFIED): "A decision added later is on the NOT-none side unless its input is state of the kind named first, or the release tarball, which is not kept (A11)".
- **Why ground (2) holds**: the wiring adds one decision: refuse when the driver refuses. Its input is the driver's verdict on the 5.1 tarball, and that tarball is not kept. The verdict also depends on live registry reads. Both put the decision on the `none` side.
- **Stacy's open point, made decidable**: the wiring PR moves no existing decision.
  - The call is added in dry-run mode only, after pack-assert and the publish-path floor.
  - A test shows that the `deps.run` transcript for publish and census modes is identical before and after the PR. The same holds for dry-run up to the new call.
- **Correction to my R1**: I said a census was "owed at the wiring PR". More exactly:
  - The wiring decision itself is `none`.
  - What is owed is a register row, with a census mode, for the driver's own commit-held decisions: the mode function, `expected.tsv` matching, the tag rules and the basis rule. That row is filed at the driver PR. `driver.ts` is on no row today (Stacy).
- **Final position**: re-ground Thurgood's line on (2).

## X-4: F-A, F-B and Leonardo's replacement text
- **I agree with F-A and F-B.** Leonardo's item 4 closes F-A: no leg × platform may be empty of gating checks. His item 5 closes F-B: a control that does not bite counts as `not-run`.
- **"No control, no gate" also meets Stacy's coupling.** Setting a check to `uncontrolled` becomes a gating-to-non-gating flip. That flip is in item 8, so it needs Peter's words.
- **What it still misses:**
  1. **V-1**: the path collision. Fixed driver-side, as in X-1.
  2. **V-2**: unenumerable attempts. Open.
  3. **V-3 (a)**: "ran it completely", in the per-check blocking rule, is still undefined. Proposed: "every sub-check ran and not one is `not-run`, and its control reads `failed-as-expected`".
  4. **V-3 (b)**: which earlier record can arm. Proposed: "the record of the S that release's tag names" (`git rev-parse v<v>^{commit}`). Otherwise a report-only S that was re-cut arms the gate.
  5. **V-5**: the phase-1 line carries no counts of `broken-check` or `uncontrolled`. The driver will write those counts.
  6. **E-4**: `expected.tsv`'s row count still counts the header and blank lines. Not addressed.
  7. **E-5**: Leonardo ran his script on planted cases. The condition still has to be written for any later replacement of the command.
  8. **A name mismatch (VERIFIED by reading)**: item 4 says `S-noauth-pinned`, while `check.js` and the phase-1 line say `S-noauth`. The driver writes one enum, so one spelling must win. I propose `S-noauth-pinned` in the data and the short form only on the line.
  9. **Retirement in `check.js` (REASONING; I did not run it)**: `want` is built from `c.legs` and never filtered by `retired`. A retirement written `{leg: "S"}` matches neither `S-auth` nor `S-noauth`. His "Leg S retired → 0" case passes only if retirement also edits each check's `legs`. The rule for which it is should be stated.
  10. **E-3, second half**: end-event item 3 still reads the record's own `armed`. Item 4's rule recomputes nothing there.
- **I accept Leonardo's record field names** (`role`, `S`, `armed`, `modeInputs`, `results[]`). I add `attempt` (the timestamp) and `manifestSha256`.
- **Final position**: take his item 4 and item 5 text, plus items 3, 4, 8 and 9 of the list above.

## X-5: a standing append-only scope for records
- **Yes for `tests/upgrade-rehearsal/records/**`, not for `expected.tsv`.**
  - Records are never overwritten, so "added only" is mechanically checkable: under that path, every entry of `git diff --name-status` is `A`.
  - `expected.tsv` is not append-only. Stale rows must be removed (fork 1), and adding or removing a row is the gate's narrowing surface. It stays under items 6 and 8, written by its owner.
- **Strongest counter-argument: the scope that writes records is the scope that can arm the gate.** The mode arms from committed `role: S` records, so a fabricated "complete" record added under that scope arms it. Append-only limits edits. It does not stop a forged record, or a red one left out.
- **Folded in (driver-side; I can build it)**: the mode counts a `role: S` record only when two things hold:
  - its S is the commit its release's tag names;
  - its manifest sha256 equals the hash printed in that release's 5.1 log, as committed in step 6's `.txt`.

  With that binding, a forged record is inert. This works under both P-α and P-β.
- **What survives**: omission. A red attempt nobody commits is still invisible (V-2), and no write scope closes that.
- **My #908 clause** (R1, still owed): the stage-1 grant's subset rule must exempt the grantee's standing scope, or list `scripts/release-publish.ts`.
- **Final position**: a standing append-only scope over `records/**` only, by its own ballot, with the arming binding above. I can live with one grant per PR, at three record PRs per release, but it costs Peter more and buys no more safety.
<!-- END SPLICE ada-upgrade-leg-r1-cross.md -->

### `sparky-upgrade-leg-r1-cross.md` (sha256 `9a3aa7a1978ea832723204334f63b178fb22287a4377707e4d3620be5db34756`)

<!-- BEGIN SPLICE sparky-upgrade-leg-r1-cross.md -->
# Sparky: X-6 (double define of `button-cta` in jsdom)

**Result: VERIFIED. A second `customElements.define('button-cta', B)` throws `NotSupportedError` (a `DOMException`); the first class stays registered.**

Setup, matching the repo: jest.config.js sets `testEnvironment: 'node'`, and web tests opt in with a per-file `/** @jest-environment jsdom */` annotation. I copied that: a scratch config with `testEnvironment: 'node'` and the annotation in the test file. Jest 30.1.3 and `jest-environment-jsdom` 30.2.0 are from the repo's node_modules. Throwaway folder: `/private/tmp/claude-501/-Users-3fn-Documents-Work-Projects-Kiro-DesignerPunk-v2/2b12756f-4507-4804-a670-8900c65ec7d2/scratchpad/x6` (`jest.config.js`, `dbl.test.js`). Nothing was written in the main checkout.

Command: `"$R/node_modules/.bin/jest" -c jest.config.js` (run from the scratch folder, `R` = the main checkout)

Output:
```
  console.log
    name= NotSupportedError ctor= DOMException
PASS ./dbl.test.js
  ✓ double define of button-cta throws NotSupportedError (8 ms)
Tests: 1 passed
```
The test also asserts `customElements.get('button-cta') === A` after the failed second define. It passed.

Limit: this used two stub classes, not the real `ButtonCTA` module (TS, needs a transform). The jsdom behaviour is the premise PC-7b's unguarded-stub control needs, and it holds. It does not test the package's guard (VERIFIED separately by reading L688-689).

So my R1 caveat is closed: PC-7b can carry a planted unguarded-stub control that must fail.
<!-- END SPLICE sparky-upgrade-leg-r1-cross.md -->

### `leonardo-upgrade-leg-r2-asks.md` (sha256 `8ad998050bcaad7c85a15b1546b81273d462d94e42b09f805101b3d496c351d2`)

<!-- BEGIN SPLICE leonardo-upgrade-leg-r2-asks.md -->
# Leonardo: three owner answers before Thurgood's R2 (L-1 to L-3)

**Read**: `stacy-` and `ada-upgrade-leg-r1-cross.md`; `kenya-` and `data-upgrade-leg-r1.md`; `lina-upgrade-leg-r1.md`. I also ran read-only `git ls-tree` and `git grep` on `v11.2.1` and on test01 at `1db44a5` (test01's status is clean). Nothing was written except this file.

## L-1: one rule for `gates: yes` with no control

We crossed. Stacy moved to my R1 rule ("no control, no gate"), and I moved to hers. **I am going back to my R1 rule**, and I am stating it as a schema rule so that items 4 and 5 and `check.js` agree.
- Stacy and Ada now both hold this rule.
- `check.js` as I wrote it at R1 already implements it, so I withdraw my cross-read's `n` flag.
- **What it costs**: a check with no control can't block, even on a real `fail`. Today the only candidate for that is PC-7b, and Sparky's stub control covers it once X-6 confirms that jsdom throws.

**Item 5, replacing both of my earlier additions**:
> "Every check whose entry in `pcs.yaml` reads `gates: yes` names its control. An entry that reads `gates: yes` and names no control is malformed: that check counts as `not-run` on every leg and platform it lists. A gating check whose control does not read `failed-as-expected` in that run counts as `not-run`. A check that is not to gate reads `gates: no`."

**Item 4**: my R1 text, plus Ada's V-3 (a) and (b), unchanged otherwise. A malformed entry then makes the record incomplete, so it fails in the safe direction and the two items agree.

**Item 8**: "removes the control a check's entry in `pcs.yaml` names, or changes a check from `gates: yes` to `gates: no`".

**Leg names**: I accept Ada's spelling. The data writes `S-noauth-pinned`; the phase-1 line keeps the short form.

## L-2: the injected pre-104 copy

**Keep it.**
- The identity-transform branch for pre-104 copies is cheap to break, and only this leg would notice.
- It costs about an hour.
- Per Lina, R2 § 2.4's last sentence is corrected: the injection tests `unmodified` at 11.2.1, not `cannot-tell`. S-noauth covers `cannot-tell`.

**Two of Lina's conditions can't both hold** (VERIFIED):
- Every one of the 34 components in `v11.2.1`'s `src/components/core/` is also in test01's `core/`, 34 of 34. So no component name is both in the tag and absent from test01.
- The injection therefore **replaces** one real copy rather than adding one. The record reads "replaces test01's copy of `<C>`".

**The choice of component**:
- Lina named Avatar-Base. In test01 it holds 2 of the 8 files that use the post-104 import form.
- **I'd take Input-Radio-Base instead.** Its `v11.2.1` form has the build import (VERIFIED), and its test01 copy holds only 1 of the 8.
- With it, the post-104 side of PC-12h keeps 7 files across 6 components.
- Lina's other two conditions stand: copy every file of the component except `__tests__`, and expect `unmodified` with `matchedVersion` 11.2.1.

**Lina to confirm** that a recorded replacement meets her "real snapshot plus one" point.

## L-3: when a native platform joins

**Yes, the join should wait for something stronger.** Kenya and Data are right that D4's green proves a fixture app renders; it proves nothing about an upgrade. Making D4 the join trigger would let a platform join on evidence that tests nothing the leg tests.

**Proposed text for site D item 2** (replacing the native sentence):
> "iOS and Android are outside the applicable set and read `not-run (no native claim)` until `pcs.yaml` lists a check for that platform. Such a check upgrades a consumer born on the prior public release, by the candidate's upgrade sequence, then regenerates it and builds it as that platform's Spec 132 D4 fixture app, with the toolchain pinned in `harness/pins.yaml`, which the leg never edits. It is listed only after that fixture app has a green, and its entry cites the check or record that carries that green. The platform's lane owner authors its entries. A `not-run` from any cause, infrastructure included, counts like any other."

**Why this shape**:
- Item 4's per-check rule already makes the platform's first release report-only. So no extra arming rule is needed, and Data's infrastructure risk gets a report-only release before it can refuse.
- **Kenya's window** goes in the ballot's § 10 as a named residual: the first iOS or Android upgrade regression after 132 lands is unguarded for at least one release.

**Ada**: not for R2's text. She is needed at 132's tasks round, where #907 already routes the native join. The questions there are whether her driver can host Xcode and Gradle steps inside 5.1 on the operator's machine, and at what runtime.

## Peter's cadence ruling (2026-12-27T02:05:41Z), as it reaches #907

Three changes to the record:
1. **The "not ruled" paragraph is now ruled.** Replace it with his words and their reading: Leg S runs every release until it is retired, plus one hands-on run.
2. **A new owed act, mine**: one hands-on rehearsal of test01 at its real upgrade.
   - It is done on a scratch copy before Peter upgrades test01 itself.
   - It is recorded under the stream (or the standing record, after the end event).
   - Its trigger is `manual`: test01's upgrade is an event only Peter and I see.
   - It is done when I append its dated result line.
3. **The same event is one of Leg S's retirement grounds.** The owed act's text should say that retiring Leg S still needs its own recorded rule with Peter's words. The hands-on run does not retire the leg.

**The ballot**: O-1 is answered. Site D item 2's cadence sentence stands. The hands-on run is a record-level act, not a release step, so the law text doesn't need it.
<!-- END SPLICE leonardo-upgrade-leg-r2-asks.md -->

#### [THURGOOD R2]

*2026-12-27. Folded; nothing re-litigated. Every change cites the answer that carries it.*

- O-1: ruled by Peter, 2026-12-27T02:05:41Z; closed (§ 1, § 7, § 12).
- Q-1 → P-α′: C1 prints the manifest line and pushes the set; D item 10 names the branch and where each set lands; E cites blob shas; E2 compares them at the step-6 merge; H is now a site (§ 5). Leonardo's cross-read; Stacy X-1 (a), (b); Ada X-1.
- Q-2, Q-3: B and C2 unchanged; D item 1 gains Ada's role rule.
- Items 4, 5, 6, 8 and site E's recompute clause: Leonardo's text (R1 item 4 with Ada's V-3 (a), (b); L-1 for items 5 and 8; his item 6 sentence; his cross-read's site E clause). F-A, F-B closed by items 4 and 5.
- Stacy's V-1 (timestamped record names, D item 10; I extended it to pre-S), V-2 (the branch enumerates pushed attempts, D item 10, E; residual 5), V-3 (D item 4), V-5 (`ctl <b>/<u>` on the line), E-2 residue as it touches phase 1 (S against the filename and `main`; the mode never read from the record's own field; `retired` entries resolve). E-4 and the rest of E-2 concern #907's end-event commands; they are the records session's.
- Ada: one spelling (`S-noauth-pinned` in records, `S-noauth` on the line); retiring Leg S retires both sub-legs (D item 2), which `check.js`'s filter can key on (#907).
- Census: R1's "would pass through and not compute" corrected (Stacy X-3 (b)); the wiring-PR census and the driver's register row are owed outside this ballot (§ 6).
- Lina: the version list and its `not-run` (D item 9); the `offered:` fallback (§ 3); R2 § 2.4's `cannot-tell` sentence corrected (D notes). L-2: Leonardo keeps the pre-104 copy and takes Input-Radio-Base (D item 2), pending Lina (Q-7).
- Kenya, Data: Leonardo's L-3 text in D item 2; Kenya's window in § 10 residual 7.
- Sparky: Fork A registers `button-cta`, Fork B stays `lendly-badge`; PC-7b's control verified; no site changes.

### `lina-upgrade-leg-r2-l2.md` (sha256 `00c5f3142b0bf6fd4503f290a6c19c81f26a7485ad7552064558666f1a260e5c`)

<!-- BEGIN SPLICE lina-upgrade-leg-r2-l2.md -->
# Lina: L-2, the injected pre-104 copy (R2 asks)

Read only. V = verified; U = unverified.

**Confirm, with two conditions.** A recorded replacement meets my "real snapshot plus one" point, because my point was that the record must say which result came from the injection. Leonardo is right that my two conditions (a name test01 lacks; the real copies untouched) cannot both hold if all 34 of the tag's components are in test01 (his count, U by me). My name condition falls, and the record line "replaces test01's copy of Input-Radio-Base" does the work it was for.

**Input-Radio-Base is sound.** V: `v11.2.1` has `radio-sizing.tokens.ts` L17 `import { defineComponentTokens } from '../../../build/tokens'`, so the identity branch (init never mentions `rewriteBuildImports`) is the only way it can hash as `unmodified`. It is the one `.ts` file in that component with the pre-104 form (the others are `types.ts`, `InputRadioBase.web.ts` and the rest, which I did not check for the import; U), so the injection proves the identity branch through one file. That is enough, but it is a thinner bite than Avatar-Base's two; a failure would show in one file's hash.

**Conditions the replacement must meet:**
1. **Replace the directory, do not overlay it.** V: `Migration.ts` judges every file under the copy (`listFiles`, only `__tests__` skipped). Any test01 file in the old copy that `v11.2.1` does not ship stays in the directory and is not in the package's file set, so it never matches and the component reads `modified`. Delete test01's `Input-Radio-Base/` first, then copy the tag's tree.
2. **Copy all non-`__tests__` files, dotfiles included.** V: the tag ships `.gitkeep` files under the component, `platforms/ios/` and `platforms/web/`. A `git archive` of the component path brings them; a glob that skips dotfiles does not, and the missing files make it a fork (`deletedFiles`).
3. **Record the replacement and what it displaced**: the displaced copy's verdict from the real-snapshot run, so the record shows the same component's result before and after replacement. Without it the PC-12b/PC-12h counts move by one component with no explanation.

**Expected result:** `unmodified`, `matchedVersion` 11.2.1, removed by `--migrate-components` (requires the registry to list 11.0.0 through the installed version, as in my R1 answer).

**Surviving**: a replaced copy is no longer a snapshot of test01's real state. Leonardo's record line covers that. If the displaced copy was itself `modified` in test01, replacing it hides a real fork from PC-12b; check the real-snapshot verdict of Input-Radio-Base first and pick another component if it was a fork (U; nobody has run it).
<!-- END SPLICE lina-upgrade-leg-r2-l2.md -->

#### [THURGOOD R3]

*2026-12-27. Folded Lina's L-2 answer; nothing else changes.*

- Site D item 2: the injected copy replaces test01's `Input-Radio-Base/` directory whole, copies every non-`__tests__` file with dotfiles, records the displaced copy's real-snapshot verdict, and uses another pre-104 component if that verdict is `modified`. Her name condition falls, as she says, because the record line names the replacement.
- Q-7 closed as confirmed (§ 7); site D's note records her residual.

### `stacy-upgrade-leg-r2-read.md` (sha256 `cccfbdc0ae603c2d37c079262ce91919bb5687b76fa23a1b12d06e9a2556d9d7`)

<!-- BEGIN SPLICE stacy-upgrade-leg-r2-read.md -->
#### [STACY R2] — upgrade leg, the verifiability read of #909 R3 (`f00e50cbd`), #907 (`1123f4f49`), #908 (`19217a9d8`) and #906 (`5706cd755`)

**Read only.** My scratch work was in a throwaway repo in my scratchpad, with nothing written in the main checkout. Under the mirror clause I say what can't be decided and why, and I write no replacement text.

**What landed (VERIFIED by reading the heads):**
- **V-1**: the UTC stamp in record names. I accept its extension to pre-S records.
- **V-2**: the attempts branch, with residual 5 named. I accept that.
- **V-3**: per-check "ran it completely" is defined, and a refused attempt never arms.
- **V-4**: owed act 8 covers it (but see K-5).
- **V-5**: `ctl <b>/<u>` is on the line.
- **E-1 to E-5**: all landed.
- **X-1 (a) and (b)**: landed, along with residual 6.
- **X-2**: L-1's malformed-entry rule is in.
- **X-3 (a) and (b)**: owed act 9; the wording is corrected.
- **X-5**: owed act 8 carries the counter-arguments.
- **Before-texts at base**: site H matches exactly once in `stacy.md`, and site E2 exactly once in RELEASE-FLOW (`grep -cF` = 1 each). Site G's scratch diff is byte-identical to R1's, so my R1 census reproduction still stands (`0e3af163…` both ways). I did not re-run the census with site H applied, so that run is Thurgood's.

**#907's `check.js`, re-run.** I extracted the code byte-for-byte from `1123f4f49` and rebuilt all 16 of Thurgood's planted cases. **16/16 match.** I rebuilt the three-release loop: it prints `COMPLETE` for the second release and `ARMED-RECORDED` for the third. A refused 1.1.0 attempt that looks complete and has landed on `main` is correctly rejected. My own probes found two cases that falsely read COMPLETE:
- **K-1, the YAML type of `gates`.** The law spells it `gates: yes` and `gates: no` (items 5 and 8). js-yaml 4.2.0 parses unquoted `yes` as the **string** `"yes"` (VERIFIED). `check.js` tests `gates===true`, so an entry written as the law spells it counts as non-gating.
  - With every entry spelled that way, nothing is ever COMPLETE.
  - With mixed spellings, an entry reading `gates: yes` with no control and a `broken-check` control passes as **COMPLETE**, exit 0 (VERIFIED). Item 5 calls that entry malformed and `not-run`.
  - The driver will face the same parse.
- **K-2, unknown names dropped without notice.** A gating check whose `pcs.yaml` leg is spelled `S-noauth`, the short form the phase-1 line uses, drops out of `want`. The record is COMPLETE, exit 0, with that check never run (VERIFIED). A platform typo (`Web`) behaves the same way. A name `check.js` does not know should fail the check, not shrink the set.

**Still undecidable:**
- **K-3, #909 site D item 4.** The text reads "the `role: S` record of an earlier release's tagged S …, **in that S's tree**". That record is committed after that S, so it is never in that tree. The phrase can be read two ways: the record committed in the current S's tree, or the record evaluated against the earlier S's `pcs.yaml` (which item 3 already covers). The driver and my recompute need one reading.
- **K-4, sub-check grain.** Item 4's per-check rule requires that "every sub-check ran", but the fixed `results[]` fields (`check, leg, platform, result, control`) carry no sub-check. Neither the driver, nor `check.js`, nor I can evaluate the rule unless the schema records a sub-check or declares that `check` ids are sub-check ids.
- **K-5, #907 owed act 8's trigger.** Its trigger is `release:next:phase-1`, but the pre-S records land in the release PR at step 2, before phase 1. Stage 1 could merge in the middle of a cycle, and then Peter's choice is due before its trigger fires. The event that owes it is the activation merge, when `driver.ts` and `pcs.yaml` are both on `main`.
- **K-6, #908 Leonardo stage 2.** "The 827 confirmed files" has its referent, `leonardo-test01-file-list.md`, outside the repository, and test01 isn't in it either. So a claims pass cannot decide the 829-file extent from git. The list, or its sha256, has to be in git.
- **Minor**: the phase-1 line's `record <path> blob <blob-sha>` doesn't say which file's blob it means. Owed act 9's `manual` trigger fires on a PR opening, which git does not record.

**#906**: a type-only narrowing plus one added test. `git diff --numstat 3f44ea527 5706cd755` shows zero deletions in `compare.test.ts`. I see no behaviour change. My ARMING read applies at its merge, because `compare.ts` is an instrument path.

**Final position**:
- **Sign #906.**
- **Sign #909 once these change:**
  - K-3: item 4's tree reading.
  - K-1, law side: `gates` written as the schema parses it, so the law and the file have one spelling.
  - K-4: the sub-check grain, recordable.
- **Sign #907 once these change:**
  - K-1 and K-2 in `check.js`: a non-boolean `gates` value or an unknown leg or platform fails the check, shown with planted cases.
  - K-4: the field list.
  - K-5: owed act 8 keyed on the activation merge.
- **Sign #908 once K-6's referent is in git.**

The texts are their owners' to write.
<!-- END SPLICE stacy-upgrade-leg-r2-read.md -->

### `leonardo-upgrade-leg-r2-read.md` (sha256 `6174eae7bb12450795d66c28afafaf4e2471e889a7d689db38ae0d3cefdb07a8`)

<!-- BEGIN SPLICE leonardo-upgrade-leg-r2-read.md -->
# Leonardo: owner's R2 read of #909 (R3), #907 and #908

**Read at**: #909 `f00e50cbd`, #907 `1123f4f49`, #908 `19217a9d8`, with `git show`. I ran `check.js` and `js-yaml` in my scratchpad only. Nothing was written except this file.

## Did my text land?

**Yes, as I wrote it**:
- site D item 4: my R1 text, with Ada's V-3 (a) and (b);
- item 5 and item 8: my L-1 text;
- item 6: the "new row" sentence;
- item 2: the native join, my L-3 text word for word, and Lina's three injection conditions;
- site E: the clause "by item 4's rule, never by running the driver", plus the control counts and the blob shas;
- C1, E2 and H: P-α′.

**§ 10**: I accept residuals 1–7 as stated. Residual 7 (the native window) and residual 4 (no control means no block) are the two I would keep in front of Peter.

**#908**: my path lists, the 829 files, and Fork A as `button-cta`, all as I wrote them. Sparky's `pc-7/**` is confirmed.

## The timestamp on pre-S names: accept

A pre-S run repeated on the same head, after an environment red, collides exactly as S does, so the same fix applies. **One change**: site B still writes `pre-S-<short-sha>.{json,md}`. Replace it with "a record set under `tests/upgrade-rehearsal/records/<v>/` named as § 'The upgrade leg' item 10 says". Otherwise site B and item 10 disagree.

## Changes I need

**1. #907's `check.js` never finds a complete record when `pcs.yaml` is written the way the law spells it. This blocks the end event.** (VERIFIED)
- Items 5 and 8 write `gates: yes` and `gates: no`. `js-yaml` 4.2.0, a YAML 1.2 parser, reads `yes` as the string `"yes"`, not `true`. I checked: `{"a":"yes","b":"no","c":true}`.
- `check.js` L81 tests `c.gates===true`. So every gating check reads as non-gating, `cover` is never true, and nothing is ever COMPLETE.
- In my scratchpad, Thurgood's `check.js` exits **1** on a complete record with `gates: yes`. The corrected line below exits **0**, and exits **1** on `gates: true`.
- Thurgood's 16 cases presumably wrote `gates: true`.
- **Replace in L81**: `g:c.gates===true,bad:c.gates===true&&!c.control` with `g:c.gates==="yes",bad:!["yes","no"].includes(c.gates)||(c.gates==="yes"&&!c.control)`.
- **The schema rule, mine**: `gates` is the string `yes` or `no`, and any other value is malformed. Ada's driver must parse it the same way, so I am flagging it for her.
- Re-run the 16 cases with `gates: yes`.

**2. Site D item 2: no per-run pick by me.** "Leonardo picks another component" can't happen during a release run. Replace that sentence with:
> "The component is fixed at stage 2's intake, where Leonardo confirms that the displaced copy's verdict is not `modified`, or else picks another component of `v11.2.1` whose files carry the pre-104 build import. If at a run the displaced copy's verdict is `modified`, the injected copy's checks read `not-run`, with that reason."

**3. The cadence reading, in #909 § 1 L35 and #907 L33.** "at its real upgrade, the moment Leg S retires" conflicts with #907 owed act 7, which says "on a scratch copy of test01 before Peter upgrades test01 itself".
- Retirement follows the real upgrade, and a rehearsal comes before it.
- Make both read "at test01's real upgrade, on a scratch copy before it (#907 owed act 7)".
- This is the orchestrator's Reading, so they should confirm it reads Peter's words this way.

**4. #908, the stage-2 grant**:
- "Lina to confirm" is stale. She confirmed at R3, so cite `lina-upgrade-leg-r2-l2.md`.
- Add: "the committed injected copy is byte-equal to `git archive v11.2.1 src/components/core/Input-Radio-Base` (all files except `__tests__`, dotfiles included), and the intake shows it". This ties `fixtures/injected/**` to the tag, as site D item 2 does.

**Final position**: I sign #909 R3, #907 and #908 with changes 1–4. Change 1 blocks #907: its end event cannot fire as written. Changes 2–4 are small text fixes.
<!-- END SPLICE leonardo-upgrade-leg-r2-read.md -->

### `ada-upgrade-leg-r2-read.md` (sha256 `3971faac942b81c691a860b130dbde4c3e14f3c5d8151a01e8af4c193276188a`)

<!-- BEGIN SPLICE ada-upgrade-leg-r2-read.md -->
# Ada: upgrade leg R2 read (read only)

**Seat**: Ada. **Read at**: #909 `f00e50cbd`, #907 `1123f4f49`, #908 `19217a9d8`, #906 `5706cd755`, against `3f44ea527`, read with `git show` and `git diff`. I wrote only this file (2026-12-27T02:40Z). All findings below are VERIFIED by reading unless marked otherwise.

## Did my asks land?

| Ask | Where | Landed? |
|---|---|---|
| Role rule from git | site D item 1 | **Yes**, as I wrote it. |
| Timestamped names | site D item 10 | **Yes.** I **accept** the pre-S extension: a re-run of the same release-branch head collides the same way. |
| Subset clause | #908, both Ada grants | **Yes.** It names standing-scope paths in the PR body, `release-publish.ts` and the `offered:` files by name. |
| `base` narrowing | #906 `5706cd755` | **Yes.** It is type-only (`BaseState` stays assignable), `compareRepo`'s call is unchanged, and a new test covers `{ kind: 'readable', sha }`. |
| Census wording | ballot § 6 | **Yes in substance**: both readings are recorded, Stacy withdrew, and ground (2) is homed in #907 owed act 9. **One sentence is false today**: see change 3. |
| Owed register row | #907 owed act 10; ballot § 3 | **Yes, but the wrong writer**: see change 4. |
| Spelling, retirement filter, `attempt` and `manifestSha256` | #907 L75–89 | **Yes.** `{leg: S}` retires both sub-legs. |

## Changes I need (four, each small)

1. **Site B still names the old pre-S path**: `records/<v>/pre-S-<short-sha>.{json,md}` (ballot L59). Item 10 now adds a timestamp, so the two disagree.
   - **Replace with**: "writes its record set under `tests/upgrade-rehearsal/records/<v>/` (§ "The upgrade leg" item 10)". C1 already uses this form.

2. **Item 4 is ambiguous once names carry timestamps.** A tagged S can have two `role: S` records, for example a 5.1 re-run after an environment red, or any re-run in report-only. Item 4 says "the `role: S` record of an earlier release's tagged S" and does not say which one counts, so I can't write the mode function deterministically.
   - **Add after "(the commit `git rev-parse v<V>^{commit}` prints)"**: "; where there are several, the one whose file name carries the latest UTC stamp".
   - This is the one phase 1 read before the tag.

3. **Ballot § 6's R2 note ends**: "Ada's transcript test shows it does not." That test does not exist yet, so the sentence asserts a result nobody has run.
   - **Replace with**: "Ada's wiring PR carries a transcript test that shows it does not (#907 owed act 9)."

4. **#907 owed act 10 says "Filed by Ada in the driver PR"**, but the register row lives in `governance/classification-map.md`.
   - That is a governance path. It is outside my write scope, and no issue grant can grant it (rule 8).
   - The census fields were written "by: thurgood … on the owner's word, Ada" (precedent at L958).
   - **Replace with**: "Written by Thurgood as register steward, on Ada's word given in the driver PR, in that PR or a record PR beside it, with its `**Edit kind**:` line." "Done when" then follows that PR's merge.

**Optional nit, not required**: in item 1, "the tag `v<version>` does not exist" could say "at `origin` (`git ls-remote`)", the way 5.3 reads tags. A stale local tag set only matters for a dry run of an already-released commit.

## Does anything block stage 1 once these merge?

**No.**
- **The schema is fixed**: the record fields and `pcs.yaml`'s `checks[]` and `retired[]` are set in #907 L87.
- **`offered:` is not a hard dependency**: until it exists, the driver uses the stated allow-list fallback (ballot § 3).
- **Its order is set**: #906, then `offered:`, then the driver with the wiring (owed act 5).
- **The depth-1 clone (R1)** is a driver duty and needs no law text. The driver reads history and tags by SHA from the operator's checkout, and refuses when that checkout is shallow.

**The one real exposure, not a block**: I'd begin the driver after #909 is ratified, not just drafted. Items 4–6 define the mode, the matching rule and the basis rule, and changing them after the code exists means rework. Building the steps, cache, records and secret scan can start at once.

**Final position**: I sign #906 and #908 as they stand. I sign #909 and #907 with changes 1–4 above.
<!-- END SPLICE ada-upgrade-leg-r2-read.md -->

### `kenya-upgrade-leg-r2-read.md` (sha256 `ea16960ba077cd289134c0a9b29f425c2ed8b6cd3a19b7554376cf758b9a4e03`)

<!-- BEGIN SPLICE kenya-upgrade-leg-r2-read.md -->
# Kenya, upgrade leg R2 read (iOS lane)

Read only. Sources: `git show 5706cd755`; `git show f00e50cbd:.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md` (site D item 2, § 11 note on L-3, risk 7).

## #906 `5706cd755`, the `base` narrowing

- VERIFIED from the diff: only the `base` parameter's type changes, from `BaseState` to the union `{kind:'none'} | {kind:'unreadable'} | {kind:'readable'; sha}`, plus a doc comment and a reformatted signature. The function body is untouched, and `compareRepo`'s call is untouched.
- **No behaviour change for the iOS lane.** It is a compile-time type change only. The body reads `base.kind` and `base.sha` as before, and `compareRepo` passes a `BaseState`, which is assignable. `parse-swift.ts`, `probe-swift.ts` and the Swift-input path do not see it.
- UNVERIFIED: I did not run `tsc` or the suite. The assignability claim rests on `BaseState`'s readable variant carrying `sha`, which the pre-existing body already relied on. I'd want the iOS contexts green at the PR head cited, as in R1.

## #909 site D item 2, the native-join text (L-3)

**It holds for the iOS lane.** My R1 amendments landed:
- The join condition is now tied to a check that upgrades a consumer from the prior public release by the candidate's sequence, regenerates it, and builds it as the D4 fixture app. That is longer than the shorter rule and answers my fork.
- The check is listed only after the fixture app has a green, and its entry cites the carrier of that green.
- Kenya authors the iOS entries.
- The toolchain is pinned in `harness/pins.yaml`, "which the leg never edits". This covers my `ios:` repair-only grant.
- Risk 7 now names the exposed release before and during the first report-only release, which was my residual.

Two small notes, neither a block:
1. "Regenerates it and builds it as the fixture app" assumes the D4 app's build command is stable enough to cite in `pcs.yaml`. 132's D4 is still unbuilt, so I will write the iOS entry only when it is. That is the rule working as written.
2. A native check needs a macOS runner. The ballot says nothing on that, and it need not. It is a stage-2 driver matter for Ada and me at the join, and I'll raise it in the entry's record.

**Final position: sign.** No changes needed from the iOS lane.
<!-- END SPLICE kenya-upgrade-leg-r2-read.md -->

### `data-upgrade-leg-r2-read.md` (sha256 `948770d3730a663febb185d5eec1898a286fd001c33135bae1b0020b1ea35d0d`)

<!-- BEGIN SPLICE data-upgrade-leg-r2-read.md -->
# Data, upgrade leg R2 read (Android lane)

Read: `5706cd755` against `a9f69e56c` (#906), and site D item 2 at `f00e50cbd` (#909). Read only.

## #906, commit `5706cd755` (the `base` narrowing)

- VERIFIED: the diff touches only the `base` parameter's type, from `BaseState` to `{kind:'none'} | {kind:'unreadable'} | {kind:'readable'; sha: string}`, plus a test and a doc line. The body is unchanged.
- VERIFIED: `BaseState`'s `unreadable` member carries a `reason` and its `readable` member carries more fields. A `BaseState` value is assignable to the narrowed type, and `compareRepo` still passes one. The body reads only `base.kind` and `base.sha`.
- VERIFIED: my lane's files (`parse-kotlin.ts`, `lane.ts`, `probe-kotlin.ts`) use none of `makeRecordLookup`, `GitReader` or `BaseState`. Nothing in my lane can change.
- UNVERIFIED: I did not run `tsc` or the suite.

No behaviour change for the Android lane.

## #909 site D item 2, native join text (L-3)

It holds for Android. Both R1 asks landed:
- The carrier of the green: "its entry cites the check or record that carries that green".
- An infra-caused `not-run`: "A `not-run` from any cause, infrastructure included, counts like any other."

I also read these points:
- "The platform's lane owner authors its entries: ... Data for Android" matches my charter (`harness/android/**`, `pins.yaml` `android:` repair moves). The leg "never edits" `harness/pins.yaml`, which keeps the toolchain pins mine.
- The Android check is listed only after the fixture app has a green. That is UNVERIFIED today, since 132 is at the outline stage and no D4 app is built. So Android stays `not-run (no native claim)`, outside the applicable set.
- Residual, not a blocker: an infra red in my lane will refuse 5.1 once Android is listed. The ballot says so (§ 10 item 7 and the item 2 sentence). I accept that cost, and I own the repair path.

**Final position**: sign. #906's `5706cd755` has no behaviour change for Android, and the L-3 text holds for my lane. No changes needed.
<!-- END SPLICE data-upgrade-leg-r2-read.md -->

#### [THURGOOD R4]

*2026-12-27. Folded the R2 reads; nothing re-litigated. Kenya and Data sign with no change; Ada and Leonardo sign with the changes below; Stacy signs once K-1, K-3 and K-4 read one way.*

- Site B: the pre-S record set is named as item 10 says, as C1 already does (Ada 1; Leonardo).
- Item 4: where a tagged S has several `role: S` records, the one with the latest UTC stamp in its file name counts (Ada 2).
- Item 5: `gates` is the string `yes` or `no`, as the schema parses it; any other value is malformed and counts as `not-run` (Stacy K-1; Leonardo 1).
- Item 10: each result names its sub-check (Stacy K-4).
- Item 2: the injected component is fixed at stage 2's intake; a run that finds the displaced copy `modified` reads `not-run` (Leonardo 2).
- Site E: the record reference names the manifest, whose blob binds the set (Stacy, minor).
- § 6: the transcript test is owed by Ada's wiring PR, not shown yet (Ada 3).
- K-3: routed to Leonardo; item 4's phrase is unchanged until he writes it (§ 7).
- Cadence timing: on hold for Peter (§ 7). Leonardo's text is not applied.
- Not taken: Ada's optional nit (`v<version>` read at `origin` by `git ls-remote` in item 1).
- #907 and #908 changes (`check.js` K-1 and K-2, K-5, owed act 10's writer, K-6, the stage-2 grant) are the records session's.

### `leonardo-upgrade-leg-k3.md` (sha256 `8f2b7fc1d15fc7cf906449b9959f29b7a7af4a922a1fd9a10b09e2ee170c61c7`)

<!-- BEGIN SPLICE leonardo-upgrade-leg-k3.md -->
# Leonardo: K-3 and the sub-check names (owner)

Read only. Source: `stacy-upgrade-leg-r2-read.md` K-3 and K-4.

## 1. K-3: the replacement for "in that S's tree"

**The meaning I intend**:
- The record is found in the tree of the S **being cut**.
- It is judged against `pcs.yaml` in the tree of the **earlier** S it tested, as item 3 already says.

In #909 site D item 4, replace "It is armed at a release when the `role: S` record of an earlier release's tagged S (the commit `git rev-parse v<V>^{commit}` prints), in that S's tree, is complete for both legs:" with:

> "It is armed at a release R when the tree of R's S holds the `role: S` record of an earlier release's tagged S (the commit `git rev-parse v<V>^{commit}` prints), and that record, judged against `pcs.yaml` in that earlier tagged S's tree (item 3), is complete for both legs:"

The rest of item 4 is unchanged. Its "such a record" in the per-check sentence then carries both halves.

## 2. `sub` and `subs`: accepted, with three rules

**1. What a sub inherits.** A sub-check inherits its check's `legs`, `platforms`, `gates` and `control`.
- A lettered part that needs its own legs, platforms, gates or control is **its own check**, not a sub.
- So `PC-3a`, `PC-3b`, `PC-7a`, `PC-7b`, `PC-7c` and each `PC-12a` to `PC-12j` are check ids (their controls or legs differ).
- `PC-4` (subs `a`–`c`) and `PC-6` (subs `a`–`f`) are checks with `subs`, because each shares one control.
- This keeps item 8's "removes a sub-check" and "removes the control" separate acts.

**2. The unnamed sub-check.** A check with no `subs` has one unnamed sub-check. Its result rows carry `"sub": null`, written and never omitted, so a duplicate key is exact.
- `expected.tsv`'s first column is `<pc-id>.<sub>` for a named sub, and `<pc-id>` alone for the unnamed one.

**3. Control values.** Each result row carries the control result of its check on that leg and platform. Every sub of one check, leg and platform carries the same value, and `check.js` treats a difference as a fail.

**Final position**: K-3 as above. `sub` and `subs` are accepted as the record format's names, with rules 1–3.
<!-- END SPLICE leonardo-upgrade-leg-k3.md -->

#### [THURGOOD R4, second commit]

*2026-12-27. Leonardo's K-3 answer and the `sub` names, folded.*

- Item 4's opening: Leonardo's exact replacement, with Ada's R4 latest-stamp clause kept inside the parenthesis (his text was written against R3, before that clause). The rest of item 4 is unchanged.
- Item 6: the first column is `<pc-id>.<sub>`, or `<pc-id>` alone for the unnamed sub-check.
- Item 10: `sub` and `subs`, with Leonardo's three rules: a sub-check inherits its check's legs, platforms, `gates` and control (PC-3a/b, PC-7a–c and PC-12a–j are checks; PC-4 and PC-6 have `subs`); an unnamed sub-check writes `"sub": null`; all sub-checks of one check, leg and platform carry one control value. **[drafter's text — Leonardo, Stacy read]** "where they differ, that check counts as `not-run` on that leg and platform" is my law-side rendering of his "a difference fails", chosen so a mismatch makes a record incomplete (item 4) and refuses once armed (item 5).
- Cadence timing: still on hold.

#### [THURGOOD R5]

*2026-12-27. Peter's (A) on the hands-on run's timing, carried; the hold is released.*

- § 1: the 02:05:41Z Reading now says "at test01's real upgrade, on a scratch copy before it", and a new entry carries 03:09:40Z's "Go with (A)" with its Reading.
- Site D item 2: its law text never carried the hands-on run (Leonardo L-2: a record-level act, not a release step), so there was no "the moment Leg S retires" to replace there. The new wording is in item 2's drafter's note and in § 3; the law text is unchanged. The same-machine point is method, left out.
- § 7: the hold is closed as ruled. § 12 carries the log through L339.

## 12. Peter's words, carried verbatim

From `consults-2026-11-27/answers-865-866/peter-896-forks.md` (outside the repo; sha256 `d268d9ca3e2424a297259fe3f258ba5b41bae6b2ddc17823261d26824953efd4` at R5, `5e564f28…` at R2; at R1 the file ended at L319, sha256 `5da046cf…`), its sections from "The upgrade rehearsal" (2026-11-30T13:54:43Z) to "The hands-on run's timing: RULED (A)" (2026-12-27T03:09:40Z), byte-exact (the log's L245 to its end, L339; L320–L331 added at R2, L332–L339 at R5). The Readings in it are the orchestrator's.

<!-- BEGIN CARRIED LOG -->
## The upgrade rehearsal (received 2026-11-30T13:54:43Z)

Put to Peter: the team's recommendation from the order consult (add-on E; `*-order-131-*.md`): start the release rehearsal's upgrade leg now, as a per-release instrument by its own small RELEASE-FLOW ballot, separate from the freeze (Thurgood consented to the re-homing as 131's formalizer); owner Leonardo, beside the onboarding trio (his offer; Stacy's lean); report-only for one release, then blocking (Leonardo; Stacy's default, matching item 6's trio). Peter, verbatim:

> "Yes, go with the team's recommendation on the rehearsal too"

**Reading** (orchestrator): go; owner Leonardo; report-only for the first release it runs in, then a failing upgrade leg blocks the tag. Its own ballot, outside the delegation stream (a ballot Peter opens, so exempt from that stream's stop rule). Not covered: N for the freeze and anything else in 131's F-7 or F-12 beyond this instrument's owner.

## The upgrade leg's size (received 2026-11-30T14:05:38Z)

Leonardo's design (`leonardo-upgrade-leg-design.md`) costs about 9–15 build sessions against the consult's 1–5. The orchestrator proposed asking Leonardo and Ada for a smaller first version (Leg H only, PC-1, PC-2, PC-3, PC-6), unvetted. Peter, verbatim:

> "Run the smaller-version question past Leonardo and Ada, please; but I don't want to reduce the size if it compromises quality outcomes."

Not a ruling on scope or on test01. Brief: `upgrade-leg-size-brief.md`.

## The upgrade leg: source, cadence, blocking (received 2026-11-30T14:37:39Z)

Put to Peter after the size consult (`leonardo-upgrade-leg-size.md`, `ada-upgrade-leg-size.md`; both: build the full design, in two stages, no cut passes his test): (1) Leg S's source, a sanitized committed snapshot of test01 or a synthetic born from 13.0.0; (2) Leg S's cadence, every release until a recorded retirement or one hands-on rehearsal at test01's real upgrade; (3) whether the flip to blocking waits until both legs have run with every check, which changes his 13:54:43Z "report-only for one release". Peter, verbatim:

> "Go with the team's recommendation on all three"

**Reading** (orchestrator):
1. **Source: the sanitized test01 snapshot, committed.** Leonardo recommends it; Ada: "If Peter consents, test01 is better." This is Peter's consent to commit a sanitized copy of test01.
2. **Cadence: every release, until a recorded retirement** (when test01 upgrades for real, or Peter rules no pre-123 adopter is left). Leonardo's design and size answer recommend it; **Ada named this a fork for Peter and picked neither.** Read as (i) because it is the only option a seat recommended; flagged to Peter for correction.
3. **Blocking waits for a complete run of both legs with every check**, then a failure outside the known list blocks the tag. Ada recommends it; Leonardo's design § 4 already ties the flip to a complete run. This amends the 13:54:43Z reading's "report-only for the first release": report-only lasts until both stages have run completely.
Also covered: the full design, built in two stages in one stream (stage 1, Leg H with every applicable check plus Ada's registry-pin check, inside the release dry run; stage 2, Leg S); the early Run F dropped (Leonardo); Ada's separate driver script. Not covered: the write grant for that script's path (routed as a grant record, Peter's merge).

## The upgrade leg's forks (received 2026-12-26T23:47:38Z)

Put to Peter on 2026-12-26 (from `leonardo-upgrade-leg-design-r2.md` § 10): (1) a stale known-failures row fails the run or gets one release's grace [Leonardo: fail]; (2a) a one-time packages-scope read token, used outside any release and revoked, Peter creates it [Leonardo: yes]; (2b) a read-only credential in every release run [Leonardo and Ada: no]; (3) confirm the public test01 snapshot's contents; (4) build both stages now or stage 1 first. Peter, verbatim:

> "Let's go with Leonardo's leans on the rehearsal questions assuming what comes back from the re-run doesn't change anything."

**Reading** (orchestrator): (1) a stale row **fails the run**; (2a) **yes**, Peter creates the token himself; (2b) **no**. Conditional on #905's iOS harness re-run (run 46435361697) not changing anything; that run tests native components on a records-only PR and does not bear on these forks, which the orchestrator will confirm when it finishes. **Not covered** (Leonardo stated no lean): (3) the snapshot's public contents and (4) the build schedule. Asked separately.

## The snapshot's contents and the build schedule (received 2026-12-26T23:48:45Z)

Peter, verbatim: "Have Leonardo send me the file list first; build both stages, please"

**Reading** (orchestrator): (3) not yet confirmed; Leonardo sends Peter the snapshot's exact file list first, and Peter confirms or strikes files after reading it. (4) **build both stages now**; blocking still waits for a complete run of both.

---

## The snapshot's two personal files: Peter's question (received 2026-12-27T01:25:50Z)

Peter: "#905 merged. Re: the two build files, If this is test01 (my portfolio page for DesignerPunk) and it has my background info, shouldn't my career info be there? Honest thoughts?"

**Reading (orchestrator):** A question, not yet a ruling between (a) and (b). Checked: `peter-michaels-allen-resume.json` is already committed on public `origin/main` and holds more than `career.ts` does (employers, roles and dates, plus an email). The two files hold no email, phone or address; `index.astro` holds a LinkedIn URL. So (b) hides nothing that the repo doesn't already publish. The photograph is a separate question that Peter's words don't cover.

Peter, follow-up (received 2026-12-27T01:27:12Z): "So, even if I updated the contents, the information stays?"

**Reading (orchestrator):** A question; no ruling yet. Answered: yes, git history keeps every committed version, and outside copies may exist too.

Peter, follow-up (received 2026-12-27T01:29:08Z): "So it's just part of the old records, and new info would be part of the newer records, right?"

**Reading (orchestrator):** A question; no ruling yet. Answered: yes for the résumé; the snapshot gets no newer versions, because it is frozen on purpose.

## The snapshot's two personal files: RULED (b) (received 2026-12-27T01:30:00Z)

Peter: "Let's go (b)"

**Reading (orchestrator):** (b). In `src/pages/index.astro` and `src/scripts/career.ts`, only the personal strings are replaced, with neutral text of the same shape. Each replacement is listed in `SANITIZED.md` next to the snapshot. Not covered by these words: the rest of the kept list, still unconfirmed, and the photograph, which stays out as Leonardo left it. Nothing from test01 is committed until Peter confirms the list.

## The snapshot's other personal content: RULED (received 2026-12-27T01:35:17Z)

Peter: "Proceed as you recommend"

**Reading (orchestrator):** These words cover the recommendation in my message just before. Items 1–6 that Leonardo flagged stay as they are, because 1–5 are already public in current files on `main` and 6 is only a filename. Leonardo's extra replacements stay, the thanks list included. `SANITIZED.md` gets one line saying it covers the career copy and the thanks list only. Not covered, so not taken as ruled: the 827-file kept list, which is still unconfirmed, and the class option (a personal-content scan step for future snapshots), which I presented without recommending it.

## The test01 snapshot's kept list: CONFIRMED (received 2026-12-27T01:35:58Z)

Peter: "Yes, the 827-file list is confirmed"

**Reading (orchestrator):** Leonardo's 827-file list (leonardo-test01-file-list.md) from test01 at `1db44a5` is confirmed, with the (b) edits and the `SANITIZED.md` scope line as ruled. Peter's earlier gate, "Have Leonardo send me the file list first", is met. Building both stages may proceed.

## Leg S's cadence: RULED; Stacy's cross-read file (received 2026-12-27T02:05:41Z)

Put to Peter on 2026-12-27 (#909 § 7 O-1): (i) Leg S every release until a recorded retirement; (ii) one hands-on rehearsal at test01's real upgrade; or the orchestrator's recommendation, (i) plus that hands-on run at the moment Leg S retires. Also asked: whether to save Stacy's cross-read text, after the auto-mode classifier denied her write to `stacy-upgrade-leg-r1-cross.md`. Peter, verbatim:

> "Yes, save Stacy's text; go with (i) plus the hands-on run"

**Reading (orchestrator):**
1. **Cadence**: Leg S runs every release until a recorded retirement (when test01 upgrades for real, or Peter rules that no pre-123 adopter is left), **plus** one hands-on, judgment-led upgrade rehearsal of test01 at its real upgrade, the moment Leg S retires. This replaces the 2026-11-30T14:37:39Z Reading of cadence, which is now ruled rather than read.
2. **Stacy's file**: the orchestrator saves her cross-read text verbatim, as she sent it, to `stacy-upgrade-leg-r1-cross.md`.

**Not covered:** the class option (a hands-on rehearsal at every major release, for all upgrade paths); the standing append-only scope for records, which goes to its own ballot.

## The hands-on run's timing: RULED (A) (received 2026-12-27T03:09:40Z)

Put to Peter on 2026-12-27, after he asked for more context: what "at test01's real upgrade" means for the hands-on run. (A) a rehearsal on a copy first: when Peter decides to upgrade test01, Leonardo copies the real test01 to a scratch folder, upgrades the copy by hand, notes and files what he finds, then Peter upgrades the real one. (B) the real upgrade itself is the hands-on run, with no separate copy. Orchestrator recommended (A), with the folded counter-argument: run the copy on the same machine as the real upgrade, and Leonardo may stay on hand during the real one. Peter, verbatim:

> "Go with (A)"

**Reading (orchestrator):** The hands-on run happens **at test01's real upgrade, on a scratch copy before it**: Leonardo upgrades a scratch copy of the real test01 by hand, files what he finds, and then Peter upgrades the real one. This replaces "the moment Leg S retires" in the 02:05:41Z Reading. Folded into the recommendation, and taken as how (A) is run, not as law: the copy runs on the same machine as the real upgrade. Not covered: whether Leonardo must attend the real upgrade (optional).
<!-- END CARRIED LOG -->

## 13. Census appendix

Run in a scratch worktree at `3f44ea527` (`git worktree add --detach`), `node_modules` linked from the main checkout (`package-lock.json` byte-identical, `cmp`), after `npm run build` (exit 0).

- As committed: `npx tsx scripts/governance-examples/check.ts --census` exit 0; output sha256 `0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7` (the same digest #896 reports as current at `ff0d3ff67`); last line `selected: 1968 (1949 token-name candidates, 4 declared paths, 1 token-file shapes, 14 import lines) over 91 docs; predicate v1, file-shape rule v1, attribute predicate v2`. The guard (`check.ts`, no flag): exit 0.
- With site G applied (the diff below, which also applies with `git apply` at `3f44ea527`): the same command, exit 0, output sha256 `0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7`, `diff` empty. Its line for the edited doc reads `governance/release-management-system.md\t0:0:0` both ways. The guard: exit 0, the same report line.
- Delta: none.
- **Re-run at R2** (2026-12-27), in a fresh scratch worktree at `3f44ea527`, same setup, after `npm run build` (exit 0), with sites A–H applied by script (every before-text and anchor matched exactly once; site H's before-text once in `canonical/agents/stacy.md`): `--census` sha256 `0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7` both ways, `diff` empty; guard exit 0; `check:section-citations` PASS; `validate-steering-metadata` PASS. Site G is unchanged from R1, so the scratch diff below stands.
- **Re-run at R4** (2026-12-27), fresh scratch worktree at `3f44ea527`, same setup, `npm run build` exit 0, sites A–H at R4 applied by script (every anchor matched once): `--census` `0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7` both ways, no delta; guard exit 0; `check:section-citations` PASS; `validate-steering-metadata` PASS.
- Also run on the same tree with sites A–G applied (P-α's brackets left as written): `npm run -s check:section-citations` PASS (192 citations); `node scripts/validate-steering-metadata.js` PASS.

The scratch diff for site G, verbatim:

```diff
diff --git a/governance/release-management-system.md b/governance/release-management-system.md
index 87aea4a0e..4d77a7f27 100644
--- a/governance/release-management-system.md
+++ b/governance/release-management-system.md
@@ -40,6 +40,7 @@ The operational sequence lives in `.kiro/hooks/RELEASE-FLOW.md` (the PR-gated re
 4. **Hand-author the notes and the consumer CHANGELOG entry** — two artifacts for two readers. **(a) The release notes** at `docs/releases/release-X.Y.Z.md` (v14.0.0 is the format precedent): the full delta, internal changes included. They are DesignerPunk's record and do not ship in the package. **(b) One entry in the root `CHANGELOG.md`**: consumer-facing changes only, in plain language for the people who install the package, hand-authored and never generated from the delta. The entry accumulates under `## [Unreleased]` as work merges, and the release PR retitles it to the version, with no date in the heading (RELEASE-FLOW step 2). *(Amended 2026-10-29 by ballot 2026-10-26-release-flow-batch-16-1, RS-34; prior text at `08b9c7a8e`.)* A release with no consumer-facing change still gets an entry that says so. `CHANGELOG.md` ships in the package. Both ride the release PR with the version bump and any token-index regeneration.
 5. **Publish per RELEASE-FLOW.md** (repo-internal): release PR → the release owner merges (commit **S**) → a dry-run pack at S → **tag S** (`git tag -a vX.Y.Z <S> && git push origin vX.Y.Z`) → **one tarball**, built by the publish script in a fresh clone at the tag and published unchanged to every registry → verify both registries (same sha1) → **then** the GitHub release (`gh release create vX.Y.Z --notes-file docs/releases/release-X.Y.Z.md`). Never publish from a working checkout, never `--ignore-scripts`, never a folder publish.
 6. **Re-run the onboarding trio** (from release 4). The persona trio is DesignerPunk's standing regression instrument for onboarding: three cold persona runs against the packed artifact, each on its committed fixture and from its frozen prompt. Release 4's runs are Spec 123's own (Task 25). From the next release, the release runs them under the same protocol and commits the records. The obligation's owner and trigger are kept in its committed tracking record (Spec 123 Task 28.4), which the monthly Civitas health check walks. Findings route to their owners. **Each persona record of a release's trio carries one disposition line per prior finding — `fixed-and-observed` / `fixed-not-observed` / `still-present` — where a prior finding is one the previous release's trio recorded and did not disposition `fixed-and-observed`; a `fixed-and-observed` finding is not carried again.** A regression against the recorded prior runs is a finding, not a release gate.
+6a. **Run the upgrade leg** (from the first release whose commit holds `scripts/upgrade-rehearsal/driver.ts` and `tests/upgrade-rehearsal/pcs.yaml`). The upgrade leg is DesignerPunk's standing regression instrument for upgrading: it upgrades a project born on the previous public release, and a committed snapshot of a standing pre-123 consumer, to the candidate tarball, and checks the result against a committed list of checks. It runs inside the release's dry runs (RELEASE-FLOW step 2 and 5.1), not as a sitting of its own, and commits a record per run. Findings route to their owners. **Unlike step 6's trio, it is a release gate once armed**: after one complete report-only run of every check on both legs, a failure its known-failure list does not match, a listed failure that no longer occurs, or a check that did not run, stops the release before the tag. Only Peter waives a failure or narrows the checks. The rules are RELEASE-FLOW § "The upgrade leg". *(added <date> by ballot 2026-12-27-release-upgrade-leg, site G)*
 
 ## Discovering What Changed and Why
 
```
