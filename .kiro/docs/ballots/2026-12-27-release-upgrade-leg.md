# Ballot Measure: the release rehearsal's upgrade leg — step 2's pre-S records, 5.1's refusal once armed, the phase-1 read, recipe step 6a

**Date**: 2026-12-27 (drafted from 2026-12-27T01:41:10Z, `date -u`)
**Drafted by**: Thurgood (Civitas steward; owner of `.kiro/hooks/RELEASE-FLOW.md` and of `governance/release-management-system.md`). Design: Leonardo, the leg's owner, `leonardo-upgrade-leg-design-r2.md` (sha256 `edb3b0fd…`), §§ 4–6 and its closing "From Thurgood" item 1. Direction: Peter's words in § 1, each with the orchestrator's receipt time; the full rulings log for this stream is carried verbatim in § 12. The orchestrator's brief: `upgrade-leg-thurgood-ballot-brief.md` (2026-12-27), `**Draft carried**: none`.
**Status**: **DRAFT (R1)**, not ratified. No edit site below is applied. A merge of this file while this line reads DRAFT records the measure, ratifies nothing and answers no open line in § 7. Only Peter's dated words in this Status line ratify it.
**Owner**: Thurgood (sites A–F, RELEASE-FLOW; site G, the recipe). The leg, its records, `pcs.yaml` and `expected.tsv` are Leonardo's; the driver is Ada's (§ 3).
**Required reviewer**: **Stacy**. Phase 1 is hers, the never-a-gate sentence binds her seat, and she is the census reader.
**Consulted seats**: **Leonardo** (owner; design R2 folds in the pre-draft reads below), **Stacy** (`stacy-upgrade-leg-predraft.md`, sha256 `4c0a4beb…`), **Lina** (`lina-upgrade-leg-predraft.md`, `9da176d4…`), **Sparky** (`sparky-upgrade-leg-predraft.md`, `65d6b585…`), **Ada** (`ada-upgrade-leg-size.md`, `953d506b…`; `ada-upgrade-leg-asks.md`, `e702b1ea…`). Each was read before this draft; none has read this text. Their R1 reads of it are asked in § 8.
**Class**: LAW. Sites B, C and D make a red result refuse a release at 5.1, which nothing required before; site E adds to what phase 1 reads.
**Amends** (one application PR, Peter-merged; § 9):
- `.kiro/hooks/RELEASE-FLOW.md`: Deriving item 7 (site A); step 2 (site B); step 5.1 and one line of 5.3 (site C); a new section, § "The upgrade leg" (site D); step 6's Phase 1 bullet (site E); step 6's list of the release's other records (site F).
- `governance/release-management-system.md`: recipe step 6a (site G).

**Cap**: the seven sites above, and site H in `canonical/agents/stacy.md` only if Q-1 goes to P-α (§ 5). **Not in the cap** (§ 3): the write grants, the stream's opening record and the `compare.ts` export (briefed to another Thurgood session); the `offered:` catalog erratum (after Ada's change); any other edit to a charter; ballot `2026-11-27-release-records-home-now` (#863), which this ballot does not change (§ 4).
**Retroactivity**: none. Every site applies from site D's activation condition, which no commit at or before the base meets (`scripts/upgrade-rehearsal/` and `tests/upgrade-rehearsal/` do not exist at `3f44ea527`; VERIFIED, `ls`).
**Base**: `main` at `3f44ea527`. Every before-text below is quoted from that tree.

> **Conflicts, stated first.**
> - I own both amended docs. The design is Leonardo's; where my text goes beyond it, the site says so with **[drafter's text — <who> reads]**, and the open line or routed question is in § 7.
> - Stacy named what she needs in order to check the leg (her pre-draft) and proposed no text. The phase-1 bullet (site E) is mine: her § 1.6 lists what her read would cover, Leonardo's § 6 carries the line's fields, and the wording is my own.

---

## 1. What Peter ruled, and what is read, not ruled

Each quotation is verbatim, with the orchestrator's receipt time. The Readings are the orchestrator's, in `peter-896-forks.md` (§ 12 carries the sections whole).

- **The leg exists, its own ballot, owner Leonardo.** 2026-11-30T13:54:43Z: "Yes, go with the team's recommendation on the rehearsal too".
- **No reduction that costs quality.** 2026-11-30T14:05:38Z: "Run the smaller-version question past Leonardo and Ada, please; but I don't want to reduce the size if it compromises quality outcomes."
- **Source, cadence, blocking.** 2026-11-30T14:37:39Z: "Go with the team's recommendation on all three". Read as: (1) the sanitized test01 snapshot, committed; (2) Leg S every release until a recorded retirement; (3) the gate arms only after a complete run of both legs with every check.
  - **(2) is not ruled for this ballot's purposes.** Ada picked neither cadence option, so the reading rests on the orchestrator, not on a team recommendation, and the log flags it for Peter to correct. Site D item 2 depends on it. It is carried as an `**Open for Peter**:` confirmation (§ 7, O-1).
- **The forks.** 2026-12-26T23:47:38Z: "Let's go with Leonardo's leans on the rehearsal questions assuming what comes back from the re-run doesn't change anything." Read as: fork 1, a stale `expected.tsv` row **fails the run**; fork 2 (a), a one-time packages read token, **yes**, created by Peter; fork 2 (b), a credential in every release run, **no**. The condition: #905's iOS harness re-run (run 46435361697) changes nothing. **Met**: #905 merged (`3f44ea527`, VERIFIED `git log`); its fresh run was 29/29 green (CARRIED, the orchestrator's brief).
- **Both stages now.** 2026-12-26T23:48:45Z: "Have Leonardo send me the file list first; build both stages, please".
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
   - **the upgrade leg's pre-S records** (§ "The upgrade leg"): when the release branch's pushed head meets that section's activation condition, the dry run above also runs the upgrade leg on the tarball it packed and writes `tests/upgrade-rehearsal/records/<v>/pre-S-<short-sha>.{json,md}`, with `role: pre-S`. They are committed in the release PR. A red in them stops nothing at this step: it is found here so the release PR can fix it, remove a stale row, or carry Peter's waiver before S. They never count toward the mode or toward a complete run. *(added <date> by ballot 2026-12-27-release-upgrade-leg, site B)*
```

*"A red in them stops nothing at this step" is my reading of R2 § 4, which ties refusal to 5.1 alone* **[drafter's text — Leonardo, Ada read]** (§ 7, Q-2).

### Site C — RELEASE-FLOW 5.1 (a new bullet after L146) and 5.3 (L157 amended)

**C1, before**: L146's "**Keep its output**" bullet is followed by L147's "`<S>` may be abbreviated here" bullet; both unchanged.

**C1, after**: one new bullet between them.

```
     - **The upgrade leg** (§ "The upgrade leg"; from its activation condition): the dry run at S runs the leg on the tarball it packed, passing that tarball and its sha1 to the driver, which recomputes the sha1 and refuses on a mismatch. It writes `tests/upgrade-rehearsal/records/<v>/S-<short-sha>.{json,md}`, with `role: S`. **Once the gate is armed, a check that blocks on a platform and reads `fail`, `stale` or `not-run` there makes 5.1 refuse**, under "Nothing is published" below: no tag. Before the gate is armed, the leg reports and never refuses. Every S attempt keeps its record: a refused attempt's record is committed in the re-cut release PR, and the tagged S's record as § "The upgrade leg" item 10 says. *(added <date> by ballot 2026-12-27-release-upgrade-leg, site C1)*
```

**C2, before** (L157, byte-exact):

```
     - Every 5.1 refusal applies again at the tag, the closure compare and the publish-path floor included.
```

**C2, after**:

```
     - Every 5.1 refusal applies again at the tag, the closure compare and the publish-path floor included. The upgrade leg is the one exception: it runs at 5.1 only, so its records test the 5.1 tarball and not the bytes 5.3 builds (§ "The upgrade leg" item 10). *(amended <date> by ballot 2026-12-27-release-upgrade-leg, site C2; prior text at `3f44ea527`)*
```

*Why C2 exists*: `scripts/release-publish.ts` runs dry run and publish through one function, `runRelease` (L342; VERIFIED), and L157 says every 5.1 refusal applies again at the tag. Without C2, a leg wired into 5.1's checks reads as re-run at 5.3, after the tag is pushed, where a red leaves a tag with nothing published. R2 places the leg "inside `release-publish.ts --dry-run`" and does not address L157. C2 follows R2 **[drafter's text — Leonardo, Ada read]** (§ 7, Q-3).

### Site D — RELEASE-FLOW: a new section, § "The upgrade leg" (before § "What changed and why (Req 4.4 justification)", L249)

**Before**: none (new section).

**After**:

```
## The upgrade leg

*(added <date> by ballot 2026-12-27-release-upgrade-leg, site D)*

The release rehearsal's upgrade leg upgrades consumer projects from an earlier release to the candidate tarball, the way an adopter would, and checks the result. Its owner is Leonardo. Its driver is `scripts/upgrade-rehearsal/driver.ts`. Its checks, with the legs, sub-legs and platforms each applies to, whether it gates, and the control that must fail, are listed in `tests/upgrade-rehearsal/pcs.yaml`; its known failures are in `tests/upgrade-rehearsal/expected.tsv`. This section sets when the leg runs, when it refuses, what it records, and what only Peter can change. The checks themselves live in those files.

1. **Activation.** This section, and every step that cites it, applies to a commit whose tree holds both `scripts/upgrade-rehearsal/driver.ts` and `tests/upgrade-rehearsal/pcs.yaml` (`git cat-file -e <sha>:<path>` for each). For any other commit, no step runs the leg and no record of it is owed.
2. **Legs and platforms.** Leg H is a project born fresh at each run on the newest public release below the candidate, with a committed overlay. Leg S is a committed snapshot of a standing pre-123 consumer, run as two sub-legs: S-auth and S-noauth-pinned. Leg S runs at every release until a recorded rule retires it, citing Peter's quoted, dated words; a retired leg reads `retired <record>@<sha>` and leaves the applicable set. The platforms are web and package. iOS and Android are outside the applicable set and read `not-run (no native claim)`; a native platform joins at the first release after its first green on Spec 132's D4 fixture app.
3. **The applicable set** of a record is `pcs.yaml` in the tree of the commit that record tested, never what the run wrote.
4. **The mode.** The gate is report-only until it is armed. It is armed at a release when an earlier release's `role: S` record, in S's tree, is complete for both legs: for Leg H and for both sub-legs of Leg S, on web and package, the checks that ran equal the applicable set, none is `not-run`, every control reads `failed-as-expected`, and the mode was `report-only`. It is one record, never a combination across releases. If Leg S is retired before such a record exists, complete means Leg H alone. Once armed, a check blocks on a platform only when an earlier `role: S` record ran it completely, in report-only, on that platform, so a check added later first gets a report-only release of its own. The driver computes the mode from committed records alone and writes it with the paths of the records it read, so it can be recomputed with `git show`.
5. **Refusal.** At 5.1, once armed, a blocking check whose result on a platform is `fail`, `stale` or `not-run` makes 5.1 refuse. A failure that a row of `expected.tsv` matches (`known-fail`) does not. The remedy is 5.1's own: fix on a branch, re-merge, cut again. The leg runs at 5.1 only, never at 5.3.
6. **The known-failure list.** Each row of `expected.tsv` is `<pc-id>.<sub-check>  <leg>  <sub-leg>  <platform>  <signature>  <count>  <tag>  <basis>`, and matches only a failure carrying its own signature. A row for PC-3 is its own row, never covered by a row on the check whose failure set it off. Tags follow the native harness's tag rules, run in the driver by importing them from `scripts/harness/compare.ts`, which the driver never edits: a tag fails when its record is archived, has no `**Trigger**:`, or its Trigger has fired. **A row whose failure does not occur at that run is `stale`, and `stale` is a failure of its check**, as in `harness/README.md` § "When the context fails". A row's basis is `baseline` only if the row was added before that check's first blocking S on that platform, and `waiver <path>@<sha>` after it; any other basis is a finding.
7. **Waivers.** Only Peter waives. A waiver is asked as an `**Open for Peter**:` line and answered as `**Peter answered**: <time, ISO 8601 UTC> — "<his words>" — <committed path>` (Task-Completion-Protocol § "Branch and PR Conventions"), before S: in the walk record's PR, in the release PR, or in a findings record's PR before a re-cut, never in the phase-1 record. The row's `<path>@<sha>` is an ancestor of S, holds his words, is dated before S, and lies outside the diff that adds the row.
8. **What only Peter's words change.** A change that removes a check, a sub-check, a leg, a sub-leg or a platform from the applicable set, or that retires Leg S, narrows the gate. Its PR carries an `**Open for Peter**:` line naming the narrowing, answered by a `**Peter answered**:` line, and merges only after his answer. Adding a check does not need his words.
9. **Credentials.** No release run gives the leg a registry credential. S-auth reads a local registry the driver builds from the repository's `v11.0.0` to `v12.0.5` tags; S-noauth-pinned reads `npm.pkg.github.com` with no token. Every npm process the leg runs uses a cache of its own. A raw log is committed with machine paths and token text redacted, and the driver's scan of the log directory refuses on a secret.
10. **Records.** `tests/upgrade-rehearsal/records/<v>/{pre-S,S}-<short-sha>.{json,md}`, never overwritten. Each record carries the line "tested: the 5.1 tarball built from S; the bytes 5.3 publishes are a separate build and were not tested", and states that it makes no visual render comparison. The tagged S's record is committed [P-α: in the step-6 release-record PR | P-β: by a record-only PR merged after 5.1 and before 5.2].
11. **Never a gate, the claims pass.** The gate is the driver's refusal at 5.1. The RELEASE claims pass reads the record; it is never the gate. A discrepancy it finds goes to Peter before the tag as an `**Open for Peter**:` line, and the tag stays his act.
12. **Beside the trio.** The onboarding trio (Deriving item 6) is a finding, not a release gate. The upgrade leg, once armed, is a release gate. Both run.
```

**Drafter's notes on site D** (not law text):
- Item 2's cadence sentence ("Leg S runs at every release until …") rests on the reading in § 1 that is open (§ 7, O-1). If Peter corrects it to one hands-on rehearsal at test01's real upgrade, item 2 loses that sentence, item 4's "both sub-legs of Leg S" changes with it, and site E's line drops the S columns after that release.
- Item 2's native-join sentence is R2 § 4's rule, which Kenya and Data have not read (R2 § 9: "Not blocking"). Routed (§ 7, Q-6).
- Item 8 is R2 § 5's "Removing a check, or a sub-leg, … needs a recorded rule with Peter's words", widened by me to a sub-check and a platform, because each removes a row of the applicable set the same way **[drafter's text — Leonardo, Stacy read]** (§ 7, Q-4). I did **not** add a change to the mode function or a control set to `uncontrolled` to item 8. Each can narrow the gate too; whether either belongs in item 8 is Leonardo's and Stacy's to read (Q-4).
- Item 9 states Peter's fork 2 (b), "no". The one-time token of fork 2 (a) is not a release step, so it is no law text here. It is Peter's to create, Ada's to use once outside any release run, then revoked, and its result is recorded under the stream's opening record (the other Thurgood session's brief).
- Item 10's bracket is the one fork this draft cannot close (§ 7, Q-1). It stays bracketed until Leonardo and Stacy answer, or Peter does.

### Site E — RELEASE-FLOW step 6, the Phase 1 bullet: the upgrade-leg read (a new sub-bullet after L224)

**Before**: L224's sub-bullet, "**The governance-examples read**", is followed by L225's "**Phase 2**" bullet; both unchanged.

**After**: one new sub-bullet between them.

```
     - **The upgrade-leg read** (§ "The upgrade leg"; from its activation condition at S): phase 1 also reads the leg's `role: S` record for S, and the record of each earlier S attempt of this release. Its record carries one line:
       `upgrade-leg <v> @ S <sha> sha1 <sha1>: H web <p/f/k/n> ran <r>/<a> [stale <s>], H package …, S-auth web …, S-auth package …, S-noauth web …, S-noauth package …, ios not-run (no claim), android not-run (no claim); armed yes|no; record <ref>; mode recomputed | not re-verified — <why>`
       where `<p/f/k/n>` counts pass, fail, known-fail and not-run, `<r>/<a>` is ran over applicable, and `<ref>` is [P-α: `<path> sha256 <h>`, the record as 5.1 wrote it | P-β: `<path>@<sha>`]. It reads: the record's S equal to the S being read; its sha1 equal to 5.1's; the mode, recomputed from the records it names; ran equal to applicable; each `fail` with a filed record; each known-fail row's tag still able to carry an entry; each row the delta adds to `expected.tsv`, with a basis that resolves; each change in the delta that narrows the gate, with Peter's answer cited; the earlier S attempts, each with its record; and the prior findings, carried forward as `fixed-and-observed`, `fixed-not-observed` or `still-present`. A discrepancy goes to Peter before the tag as an `**Open for Peter**:` line in the phase-1 record's PR; the read is never the gate (§ "The upgrade leg" item 11). *(added <date> by ballot 2026-12-27-release-upgrade-leg, site E)*
```

**[P-α only] E2, Phase 2 (L225), before** (byte-exact):

```
   - **Phase 2** is a dated section appended to the same record. It reads the committed step-6 `.txt`: the rail result and the 6b two-registry record. **Its trigger is the merge of the step-6 release-record PR.**
```

**[P-α only] E2, after**:

```
   - **Phase 2** is a dated section appended to the same record. It reads the committed step-6 `.txt`: the rail result and the 6b two-registry record. From § "The upgrade leg"'s activation condition at S, it also reads that the step-6 release-record PR commits the leg's `role: S` record for S with the sha256 phase 1 named. **Its trigger is the merge of the step-6 release-record PR.** *(amended <date> by ballot 2026-12-27-release-upgrade-leg, site E2; prior text at `3f44ea527`)*
```

*Why the bracket*: R2 § 4 commits the tagged S's record "in the step-6 record PR", and R2 § 6's line names it as `record <path>@<sha>`. Phase 1 runs on S before the tag (L223), and the step-6 PR merges after publish. So at phase 1 that commit does not exist yet (VERIFIED, by reading L223 against step 6). The two ways out:
- **P-α**: phase 1 reads the record as 5.1 wrote it, as phase 1 already reads 5.1's tally from the log (`.kiro/specs/123-consumer-distribution/completion/claims-pass-release-16.3.0.md` L52, and L61's heading: "handed over; I read the log"), and names its sha256. Phase 2 then confirms the committed copy (site E2). Cost: a phase-2 read, and with it Stacy's charter edit (§ 5).
- **P-β**: the S record lands by its own record-only PR after 5.1 and before 5.2, which L139 allows ("A later record-only PR never changes what is tagged or published"), and phase 1 reads it at that merge. Cost: one more PR for Peter to merge before every tag; no phase-2 change and no charter edit.

Neither is picked here (§ 7, Q-1).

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
- **The `offered:` catalog erratum**: it waits for Ada's `sync` change.
- **The checks' content**: `pcs.yaml`, PC-1 to PC-12, the overlay and the snapshot are Leonardo's, Ada's, Lina's and Sparky's, in those files. No site names a check's content, so no site depends on Lina's PC-12a–j or on Sparky's tags (§ 7, Q-5).
- **A judgment-led upgrade run**: R2 § 11's surviving point 1, a question for Peter that R2 leaves "outside this stream's scope, for the standing record". Not here.

## 4. Composition with #863 (`2026-11-27-release-records-home-now`, DRAFT R3 at `7a3b6ae57`)

**What each touches**:
- #863 item 2 replaces RELEASE-FLOW step 6's "**Where a release's records live.**" sentence and its three bullets (L234–L237 at its base `3a3bd072b`; the same lines, byte-exact, at `3f44ea527`; VERIFIED, `git diff 3a3bd072b origin/main` changes only L37 of the file) with one line. It lists as unchanged "the list of the release's other fixed-path records".
- This ballot adds lines elsewhere in step 6 (sites E and F) and outside it. Site F inserts into that unchanged list, after L242. No site of this ballot touches L234–L237, and #863 touches no line this ballot quotes.

**Which lands first**: **#863, on the expected order.** It is at R3, signed by Stacy, waiting on Peter's F-1 and his ratification; this ballot is at R1, with a review round, Stacy's read and two seat questions ahead of it.

**What this ballot's sites assume**: the base `3f44ea527`, where L234–L237 still hold the interim-home text. Every before-text and anchor here is a line #863 leaves unchanged, so the sites apply byte-exact after #863. Only line numbers move: #863 turns four lines into one, so L242 becomes L239, L249 becomes L246, and nothing above L234 moves. The application PR re-reads the anchors at its own base, and the ballots README's edit discipline stops a site whose before-text does not match.

**If the order flips** (this ballot applies first): #863's before-block is still byte-exact, because no site here touches L234–L237. Its line numbers move down by the lines sites A to E add above L234 (one for A, one for B, one for C1, three for E; C2 and E2 replace a line in place, and site D lies below), so its "L234–L237 at `3a3bd072b`" still names the right text at that base. Nothing in either ballot's text changes. The phase-1 line (site E) lives in the RELEASE claims-pass record and names no directory, so it follows whichever home #863's switch makes current. Site F's records are under `tests/`, which #863 does not move.

## 5. Stacy's charter: does the phase-1 bullet need an edit? (R2 "From Thurgood" item 4)

**For site E, the phase-1 bullet: no.** `canonical/agents/stacy.md` L400, her RELEASE row, reads: "What phase 1 reads, and at which SHA, is RELEASE-FLOW step 6's Phase 1 bullet, not restated here", and "A read, never a gate." (VERIFIED, read at `3f44ea527`). Site E adds to that bullet, and site D item 11 says what her row already says. Her seat follows the bullet without an edit. Stacy read it the same way (pre-draft § 0), and noted that a counting-block line would need an edit; this ballot adds none.

**For P-α's site E2, the phase-2 bullet: yes, one clause.** The same row states what phase 2 reads, in its own words: "Phase 2 reads the committed step-6 record — the rail result and the two-registry record … against the published bytes". Under P-α, phase 2 also reads the committed leg record against the sha256 phase 1 named. Her row would then omit a phase-2 read the law requires, so P-α adds a site H: in L400, after "the two-registry record (each registry's time[<v>], file count and sha1, equal to the publish script's recorded sha1)", insert ", and, from the upgrade leg's activation condition, the leg's `role: S` record committed with the sha256 phase 1 named". **Site H exists only if P-α is chosen.** Its text is mine; under F12′ charter text in a signing range is mine and the seat signs. Under P-β there is no site H.

## 6. Census and overlap

**Instrument census** (`.kiro/docs/ballots/README.md` § "Conventions"; reader: Stacy):
- `scripts/release-publish.ts` (register row's commit-held scope; `census: npx tsx scripts/release-publish.ts --census`, covering tag-5.3 only, `governance/classification-map.md` L958). Sites B, C and D name an instrument change to follow (Ada's wiring of the leg into `--dry-run`), so the item is presumptively in scope.
  `**Census**: exempt — (1) the instrument does not exist at 3f44ea527: the refusal sites C1 and D add is the verdict of scripts/upgrade-rehearsal/driver.ts, absent at that SHA, which release-publish.ts --dry-run would pass through and not compute; ran: none; count: 0, heuristic — no commit at or before 3f44ea527 holds driver.ts and pcs.yaml, so the activation condition selects none`
  *For the census reader*: whether the wiring is a change to the commit-held scope's own decisions, whose census mode "is built at the first in-scope item that changes one of them" (classification-map L929), is a fair dispute. If Stacy reads it so, the line goes to Peter as the README says, and the wiring PR waits on that mode.
- `scripts/governance-examples/check.ts` (register row `governance-examples`, `census: npx tsx scripts/governance-examples/check.ts --census`). Site G edits `governance/release-management-system.md`, a file the check loads, so the item is presumptively in scope. It changes the check's corpus, not its code, so I ran the census mode over the corpus both ways (§ 13).
  `**Census**: not in scope — governance-examples (scripts/governance-examples/check.ts) — site G adds no candidate the guard reads: run at 3f44ea527 after npm run build, as committed and with site G applied, --census prints byte-identical output (sha256 0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7 both ways; 1968 selected over 91 docs; governance/release-management-system.md 0:0:0 both ways), and the guard exits 0 both ways`
- `scripts/completion-claims/edit-kind-pointers.ts`, `scripts/check-section-citations.ts`: `**Census**: not in scope — edit-kind-pointers and check-section-citations — every site here is their ordinary input (pointers and § citations), read green at application; no rule they implement changes`.

**Overlap list and net words** (#896 F-3 point 1): not owed. Neither amended file is always-loaded: RELEASE-FLOW is a hook doc read at release, and the recipe is `inclusion: manual` (L3). No identity doc changes.

## 7. What stays open

**For Peter** (each is also carried in the PR body, where the merge-hold check reads it and holds the merge):

- **O-1** **Open for Peter**: Leg S's cadence. The orchestrator read your 2026-11-30T14:37:39Z "Go with the team's recommendation on all three" as Leg S running **at every release until a recorded retirement** (test01 upgrades for real, or you rule no pre-123 adopter is left). Ada named this a fork and picked neither option, so it was not a team recommendation. Site D item 2 is written on that reading. Confirm it, or rule one hands-on rehearsal at test01's real upgrade instead?

**Routed to seats** (asked in their R1 reads, § 8; any split goes to Peter as its own `**Open for Peter**:` line, under the one bounded process):

- **Q-1, Leonardo and Stacy**: P-α or P-β for the tagged S's record (site D item 10, site E, and site H under P-α)? If they split, or if either finds P-β's extra merge before every tag is Peter's cost to accept, it goes to him.
- **Q-2, Leonardo and Ada**: site B says a red at step 2's pre-S run stops nothing there. Is that R2 § 4's intent?
- **Q-3, Leonardo and Ada**: site C2 says the leg runs at 5.1 only, never at 5.3, so the bytes 5.3 publishes are never upgrade-tested. Is that R2's intent, and can the wiring keep `runRelease`'s publish mode from running it?
- **Q-4, Leonardo and Stacy**: site D item 8 widens R2's "a check, or a sub-leg" to a sub-check and a platform. Does it also cover (i) a change to the mode function that makes a check block later or on fewer platforms, and (ii) a control set to `uncontrolled`? I left both out.
- **Q-5, Lina and Sparky**: R2 § 9 left Lina's read of PC-12a–j as written in `pcs.yaml` and of the injected pre-104 copy, and Sparky's read of the overlay's tags (`lendly-cta`, `lendly-badge`) and the bundle step, unconsulted. No site names them, so this ballot does not depend on them. Confirm that no site here reads differently once they are settled.
- **Q-6, Kenya and Data**: site D item 2's native join ("a native platform joins at the first release after its first green on Spec 132's D4 fixture app", R2 § 4). Unread by either (R2 § 9: "Not blocking").

## 8. Review round: who is asked what

| Seat | Asked |
|---|---|
| **Stacy** (required) | The verifiability read: is every site decidable from git and the record without asking me (bound 1)? Site E as her phase-1 read; Q-1; Q-4; the census lines (§ 6, § 13); my § 5 answer. |
| **Leonardo** | Sites A–G against R2 §§ 4–6; Q-1 to Q-4. |
| **Ada** | Sites B, C and D items 4, 5, 6, 9 and 10 against what the driver and the wiring will do; Q-2; Q-3; the `release-publish.ts` census line. |
| **Lina**, **Sparky** | Q-5. |
| **Kenya**, **Data** | Q-6. |

## 9. Application (after the Status commit)

1. **The Status commit** (record-first): `**Status**: **RATIFIED (Peter, <date>)**` with his words and his answer to O-1, and the README roll entry. Q-1's outcome, P-α or P-β, is named in it; the other bracket is struck before ratification, never at application.
2. **The application PR** (Thurgood, branch `chore/apply-release-upgrade-leg`): sites A–G (and H under P-α). Its body carries:
   - `**Edit kind**: .kiro/hooks/RELEASE-FLOW.md — LAW (.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md)`;
   - `**Edit kind**: governance/release-management-system.md — LAW (.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md)`;
   - under P-α, `**Edit kind**: canonical/agents/stacy.md — LAW (…)`, with the regenerated and signed surfaces;
   - the `**Consulted**:` line from § 8's reads.
3. **Checks**, pasted with results: `npm test`; `npm run test:scripts`; `npm run -s check:section-citations`; `node scripts/validate-steering-metadata.js`; `npx tsx scripts/completion-claims/edit-kind-pointers.ts --pr <N>`; the census re-run of § 13 at the PR's base; `law-ratified` and `merge-hold` green at the head. Under P-α, also `npm run -s check:122:diff-guard` and `verify-signing-chain.ts --audit --pr <N>`.
4. **Straggler sweep**, case-sensitive, over `.kiro/hooks/RELEASE-FLOW.md governance canonical/agents canonical/profiles/consumer canonical/shared .kiro/steering`:
   - `a finding, not a release gate`: the recipe's step 6 (true, the trio) and its new step 6a's contrast; any other hit is read for whether it now reads as covering the upgrade leg;
   - `Every 5.1 refusal applies again`: L157 only, as amended by C2;
   - `upgrade-rehearsal`: sites A–G (and H) only.
   Any other hit stops the application.
5. **Activation is not application.** The law lands before the driver; site D item 1 keeps it silent until a commit holds both files. The first release whose S meets it runs report-only, and every `fail` there is filed under `.kiro/issues/README.md` rule 10 with a `baseline` row (R2 § 5).

## 10. Recommendation, counter-argument (fold-back applied), residual

**Recommendation**: ratify sites A–G as written once Q-1 is closed and O-1 is answered.

**The counter-argument I ran against it**: this is a release gate written in law before its instrument exists, governed by two data files (`pcs.yaml`, `expected.tsv`) that its owners can edit by an ordinary PR. A gate whose scope is a YAML file can be narrowed by a merge nobody reads as law, and a gate that looks this rigorous earns more trust than a model registry, a self-computed mode and owner-written controls can carry.

**What I folded in**:
- The activation condition (site D item 1) keeps the law silent until the files exist, so the shipped text is never false at its reader (R-3).
- Narrowing needs Peter's words in the merge-hold grammar (item 8), so the merge-hold check holds such a PR mechanically and phase 1 lists each narrowing in the delta (site E).
- The applicable set is read from the tested commit's tree, and the mode is recomputable with `git show` (items 3, 4), so the record's own claims are never the referent.
- C2 states plainly that the 5.3 bytes are not upgrade-tested, instead of leaving L157 to say they are.

**What survives**:
1. **Item 8 catches only removals from the applicable set.** A weakened check, a control that no longer bites, or a looser signature keeps every row and narrows nothing item 8 can see. The controls (every gating check must show its control failing in every run) are the only guard, and they are written by the checks' owners. Q-4 asks about two more classes; others will exist.
2. **The gate tests the 5.1 tarball, not the published bytes.** At 15.1.0, 16.0.0 and 16.1.0 those differed (RELEASE-FLOW 5.4). The line in every record says so. It does not close the gap.
3. **Nothing in this law can stop a release until stage 2's first complete run.** That is Peter's ruled sequence, not a defect, and it should stay in view.

What's your assessment of those risks?

## 11. Review round record

*(Empty at R1. Seat entries are spliced here as written, each stamped `[SEAT R1]`.)*

## 12. Peter's words, carried verbatim

From `consults-2026-11-27/answers-865-866/peter-896-forks.md` (outside the repo; sha256 `5da046cf3a16786df952e40cf854b490749dd239b585b8ae5bcc7ef9649e3679` at 2026-12-27T01:41Z), its sections from "The upgrade rehearsal" (2026-11-30T13:54:43Z) to "The test01 snapshot's kept list: CONFIRMED" (2026-12-27T01:35:58Z), byte-exact (the log's L245 to its end, L319). The Readings in it are the orchestrator's.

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
<!-- END CARRIED LOG -->

## 13. Census appendix

Run in a scratch worktree at `3f44ea527` (`git worktree add --detach`), `node_modules` linked from the main checkout (`package-lock.json` byte-identical, `cmp`), after `npm run build` (exit 0).

- As committed: `npx tsx scripts/governance-examples/check.ts --census` exit 0; output sha256 `0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7` (the same digest #896 reports as current at `ff0d3ff67`); last line `selected: 1968 (1949 token-name candidates, 4 declared paths, 1 token-file shapes, 14 import lines) over 91 docs; predicate v1, file-shape rule v1, attribute predicate v2`. The guard (`check.ts`, no flag): exit 0.
- With site G applied (the diff below, which also applies with `git apply` at `3f44ea527`): the same command, exit 0, output sha256 `0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7`, `diff` empty. Its line for the edited doc reads `governance/release-management-system.md\t0:0:0` both ways. The guard: exit 0, the same report line.
- Delta: none.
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
