# Ballot Measure: seat merges, dormant until Peter arms them — delegation ballot 2 of 2

**Date**: 2026-11-29 (drafted from 2026-11-29T15:11:07Z, `date -u`)
**Drafted by**: Thurgood (Civitas steward; owner of Task-Completion-Protocol, Core Goals and Process-Development-Workflow; holder of the CI regime's standing test-lane scope and of `merge-hold.yml`'s bounded-fix scope; owner of `tools/agent-generator/verify-gate-registration.sh`).
**Status**: **DRAFT — dormant**. Nothing here is applied, and nothing here switches on. A merge of this file's PR ratifies nothing; only Peter's dated words in this Status line do (`.kiro/docs/ballots/README.md` § "The Ratification Protocol"). **Ratifying this text does not arm it.** Seat merges switch on only by a separate `**Armed**:` line carrying Peter's dated words, written after Stacy's confirmation record shows all five preconditions in place (§ 3; Peter, 2026-11-29T14:41:31Z). F-1 asks whether ratification and arming are two acts or one.
**Armed**: not armed.
**Read at**: `origin/main` `ff0d3ff67` for every line number and before-text below. Branch protection read through the API at 2026-11-29T14:57:34Z: `strict: false`, 21 required contexts, `merge-hold` not among them, 0 approvals required, admins enforced.
**Owner**: Thurgood.
**Required reviewer**: **Stacy**, mandate: **attack each precondition's check** — can she confirm it without asking its builder? She writes the confirmation record that arming rests on (§ 4).
**Consulted**: the same two rounds and the stacking round as ballot 1 (`2026-11-29-delegation-decision-classes.md` § 12, where all twenty-one answers are spliced); the cross-reads and the stacking round, on which this ballot rests, are spliced again in § 11. One-line reads, on merging only: every seat and the outside reader — no seat merge before a required classifier exists that compares packed bytes at base and head and fails on governance, grant, ruling, pin and allow-list files (cross item 2, all nine); `merge-hold` required, `strict` on and a named reader for red push runs (all nine); a merge record naming the merging seat (Stacy, Ada, Lina, the outside reader); replace the 10-24 condition per class (Thurgood, Stacy, Data, Kenya, the outside reader, Ada, Lina, Sparky; Leonardo keeps it as the bar for widening into shipped code); Data and Kenya can live with one declared level of stacking merged base-first, Ada if the base's packed bytes are unchanged, Sparky for non-shipping units only, Stacy and the outside reader not under `strict: false`.
**Class**: LAW. It changes merge authority, which is Peter's.
**Vehicle**: Spec 131's F-2, "Trust, but verify" (`.kiro/specs/131-governance-simplification/design-outline.md` § 5), whose line "**Merge-on-green comes later**, after the compile lane and fixture are green for N releases, with consumer-facing surfaces excluded" this ballot replaces, by Peter's approval (§ 1). It is not the autonomy dial; ballot 1 is.
**Amends, at ratification (Part A)**: the charter of the seat F-2 names as reader of red push runs (one duty line); the write scope of the seat F-2 names as owner of the classifier and the merge tool; `.kiro/specs/131-governance-simplification/design-outline.md` § 5 (a dated pointer, record-only); two issue records filed under README rule 10 (§ 5).
**Amends, at arming (Part B)**: `.kiro/steering/Task-Completion-Protocol.md` § "The Merge Rule" L127, § "Completion State in the PR Flow" L77, L80 and L89, the two parent sequences' step 6 (L51, L61), § "Coherent Units" L101 and § "Key Rules" L154; `.kiro/steering/core-goals.md` L41; `governance/Process-Development-Workflow.md` L82.
**Does not amend**: the governance carve-out (TCP L129: "PRs touching governance law … stay Peter-merged"); "Agents NEVER merge their own PRs"; the Emergency Procedure. Every PR the classifier does not pass stays Peter's to merge.
**Unit**: a standalone record-first ballot. Both parts touch governance paths, so **Peter merges each part's PR**.

> ## Conflict of interest, stated first
>
> F-2 asks who builds and owns the classifier and the merge tool and who reads red push runs. My recommendation names me for the instruments, which widens my write scope; "who owns what" is Peter's class under ballot 1. I also own `verify-gate-registration.sh`, the file whose count changes. The builder of an instrument never confirms it: Stacy specifies the falsification fixtures and writes the confirmation record (§ 4), as she did for `completion-criteria-parity`'s flip (register row, 2026-10-03 entry).

---

## 1. Authority (Peter's words, verbatim, with receipt times)

Source: the orchestrator's record `consults-2026-11-27/answers-865-866/peter-role-direction-draft.md` (sha256 `061e0bf925916d89f57d50fc58d32ecdb724afa4cd59af81b02364467f2655e5`), not committed. Receipt times are the orchestrator's `date -u` at receipt.

- **Merging, first answer** (received before 2026-11-29T00:10:07Z; exact time not taken), to "Should merging change too? Today you merge every PR. One option is that agents merge on green for technical units, while governance changes stay yours.": "Agreed."
- **2026-11-29T00:13:09Z**, quoting "Or wait for what the seats say about how trustworthy today's checks are?": "Wait for the seats, please". The 10-24 condition was held for the consult.
- **2026-11-29T14:41:31Z**, to "Ballot 2 switches on by Peter's dated word once Stacy confirms all five preconditions (merge-hold required; strict on; a named seat reads failed push runs; a required classifier check on packed bytes plus ruling, grant, pin, allow-list and expected-list or self-test files; a record of which seat merged each PR): yes or no?": "Re: 2, Yes."
- **2026-11-29T14:52:02Z**, quoting "Stacy's rule in ballot 1 and Thurgood's in ballot 2, or a different combination?": "I approve." So Thurgood's stacking rule is a freedom that arms with this ballot.
- **2026-11-29T14:52:02Z**, quoting "points 1–7 of the delegation brief and the order": "I approve." The orchestrator's reading, for this ballot: two ballots; the five preconditions; **the 10-24 condition replaced — a classifier for the class that ships nothing, and per-class coverage before widening into shipped code**.
- **The condition replaced** (Peter, 2026-10-24, Spec 131 F-2, as the outline records it): "Merge-on-green comes later, after the compile lane and fixture are green for N releases, with consumer-facing surfaces excluded."

**What is approved and what is not.** Peter approved the five preconditions, arming by his dated word after Stacy's confirmation, the replacement of the 10-24 condition, and Thurgood's stacking rule in this ballot. He has not read this text. The checks that make each precondition verifiable (§ 3), the classifier's minimum exclusions, the merge tool, and the two-part structure are this draft's, marked *(drafting)* where they first appear.

## 2. What arming switches on

The statement's own words (ballot 1 § 2, "Merging", for Peter to read there): "Until a second ballot switches on, I merge every PR. That ballot lets a seat other than the author merge a PR that changes nothing shipped and touches no ruling, grant, pin, allow-list, expected list or governance file. It switches on only by my dated word, after Stacy confirms its five preconditions are in place. Merging into shipped code opens one class at a time, once a required check covers that class's risk."

**The rule, as TCP will carry it at arming** (Part B, site B1):

````markdown
- **Seat merges** *(armed <arming date> by ballot 2026-11-29-seat-merges-dormant; Peter, <his words, verbatim, with receipt time>)*. A seat other than a PR's author may merge it when: its body carries `**Seat merge**: <Seat>`; the required check `seat-merge-eligible` is green at its head, which means the PR's packed bytes equal its base's and it touches no excluded path; every other required check is green at a head that is up to date with `main`; no `**Open for Peter**:` marker is unanswered (`merge-hold`, required); and the merge goes through `.kiro/hooks/seat-merge.sh`, which refuses otherwise and writes `Merged-by: <Seat>` into the squash commit's final paragraph. Merging into shipped code opens one class at a time, each by its own ballot naming the required check that covers that class's risk. Peter can narrow this, or switch it off, by a recorded rule.
````

- **The eligible class at arming** *(drafting, from the consults)*: a PR whose `npm pack` contents are byte-identical at base and head, and that touches none of the paths in § 3 P4's minimum exclusions. The seats who counted it agree it is small: tests, scripts that do not ship, harness code other than pins, expected lists and self-tests, and some records (Thurgood R1 item 4; Leonardo R1 item 4; Ada R1 item 4; Sparky R1 item 4). It is the first class, not the goal.
- **Who is the author**: the seat on the PR body's `Agent:` line. The merging seat must differ, and the tool checks it. Under Stacy's V1 (author and merger are both `3fn`), that check reads what agents wrote; § 7 carries this.

## 3. The five preconditions: each as a check or setting that can be verified

Each row names the verification Stacy runs, the builder, and the grant the build needs. **`.github/**` always takes an issue-row grant** (`.kiro/issues/README.md` rule 8; ballot `2026-11-07-github-grants-are-issue-row-grants`); a new required context and a change to `EXPECTED_CONTEXTS`'s count are outside every standing scope and are named and admitted in that grant (Thurgood's charter, § "In Scope", the CI regime's "Never" list); a branch-protection change is Peter's act.

### P1 — `merge-hold` is a required check

- **Verify**: `gh api repos/3fn/DesignerPunk/branches/main/protection --jq '.required_status_checks.contexts'` lists `merge-hold`; `bash tools/agent-generator/verify-gate-registration.sh` passes with `merge-hold` in `EXPECTED_CONTEXTS` and the count raised by one; `.kiro/issues/2026-11-07-merge-hold-promotion-reads.md` is closed at promotion with its five clean hand-read rows and the answer forms they met, as that record requires.
- **Builders**: **Stacy**, the five hand reads (her record; today its list reads "_(none yet …)_"); **Thurgood**, the promotion PR: `EXPECTED_CONTEXTS` and its count in `verify-gate-registration.sh`, and `merge-hold.yml`'s header comment ("ADVISORY (not a required context) until five clean runs …" becomes "REQUIRED from <date>"; comment lines only, so inside the P1c bound, the deleted lines quoted in the PR body); **Peter**, the branch-protection act adding the context.
- **Grant**: an issue-row grant naming and admitting the new required context and the count change, over `tools/agent-generator/verify-gate-registration.sh`, `.github/workflows/merge-hold.yml` and `canonical/generated.lock`, activated by Peter's merge with an `**ARMING**:` line (rule 8; precedent `.kiro/issues/2026-10-03-completion-criteria-parity-flip.md`).

### P2 — up-to-date branches are required (`strict: true`)

- **Verify**: `gh api repos/3fn/DesignerPunk/branches/main/protection --jq '.required_status_checks.strict'` prints `true`.
- **Builder**: **Peter** (Settings → Branches, "Require branches to be up to date before merging"). It is recorded as his act (b) in ballot `2026-11-08-closeout-cracks.md` L87, "recorded, not applied".
- **Grant**: none; it is a setting.
- **Cost, stated**: every open PR re-runs its checks after each merge ahead of it, the macOS harness queue included (Thurgood stacking round). This applies to Peter's merges too, from the day it is set.

### P3 — a named seat reads failed push runs on `main`

- **Verify**: the named seat's charter carries the duty and its command, `gh run list --branch main --event push --status failure --limit 50 --json databaseId,workflowName,createdAt,url`; and the confirmation record shows that command's output since the previous walk, each red run with a dated read line (fixed, filed under rule 10, or infrastructure with its cause).
- **Why**: today a red push run reaches only Peter's notification for his own merge (Data R1 item 4, "Honest reach"); a seat merge removes that reach.
- **Builder**: Thurgood authors the charter line (F12′); the named seat confirms it. **Who reads is F-2.**
- **Grant**: none beyond the charter edit, which is this ballot's Part A (LAW, Peter-merged, the named seat consulted).

### P4 — a required classifier, `seat-merge-eligible`

- **Verify**: `seat-merge-eligible` is in branch protection's contexts and in `EXPECTED_CONTEXTS`, and Stacy's falsification fixtures ran on a throwaway draft PR (the parity flip's precedent), each with its run URL:
  - **ineligible**, each a replay of a merged PR's diff: #844 (a Peter-rulings evidence file), #845 and #853 (issue-row grant records), #861 (ruling records and a J-sample hash set), #867 (`harness/pins.yaml`), #894 (`scripts/governance-examples/pending.json`); a `src/generators/**` change that moves `dist/` bytes without appearing in `package.json` `files` (Stacy R1); a non-checkbox `tasks.md` hunk (Leonardo cross item 2); a `harness/expected/**` change and a `harness/ios/selftest/**` change (Kenya cross item 2);
  - **eligible**: a test-only change;
  - **green without the marker**: any PR whose body has no `**Seat merge**:` line passes, so the check never blocks a PR Peter merges.
- **Design constraints** *(drafting; the builder's design within them, Stacy's fixtures as the oracle)*:
  - **Packed bytes**: the per-file contents `npm pack` would publish, compared at the merge base and the head (a file list with per-file sha256, so timestamps do not count). Ada is consulted on this half: she owns the consumer driver and `pack-assert`'s neighbour surfaces.
  - **Minimum exclusions** (a changed path in any of these makes a marked PR ineligible): every governance path as `law-ratified` lists them (`governance/**`, `.kiro/steering/**`, `.kiro/hooks/RELEASE-FLOW.md`, `canonical/agents/**`); `.github/**`; `canonical/**`; `.kiro/docs/**`; `.kiro/issues/**`; `.kiro/specs/**` except tests; `harness/pins.yaml`, `harness/expected/**` and every `selftest/` directory; `scripts/governance-examples/pending.json`, `src/__tests__/console-allowlist.json` and any other allow-list the builder finds by grep at build; the classifier's own exclusion file and code.
  - The exclusion list is a committed file, and a change to it is itself excluded, so the classifier cannot be loosened by a seat merge.
- **Builder**: the seat F-2 names (recommended: Thurgood), with Stacy's fixtures and Ada's consult.
- **Grant**: an issue-row grant over `.github/workflows/seat-merge-eligible.yml` (new), `scripts/seat-merge-eligible.ts` and its test and fixtures (new; in no write scope today), `tools/agent-generator/verify-gate-registration.sh` (the count) and `canonical/generated.lock`, naming and admitting the new required context, activated with an `**ARMING**:` line; then Peter's branch-protection act. The standing owner afterwards is Part A's write-scope entry.

### P5 — a record of which seat merged each PR

- **Verify**: `.kiro/hooks/seat-merge.sh` exists and, on Stacy's dry run against the throwaway PR, refuses each of: no `**Seat merge**:` line; the named seat equal to the `Agent:` line; `seat-merge-eligible` not green at the head; the head behind `main`; an unanswered marker. On the eligible fixture it prints the `gh pr merge --squash` command it would run, with `Merged-by: <Seat>` in the body's final paragraph. After arming, Stacy's claims passes count squash commits whose PR carried `**Seat merge**:` and whose message lacks `Merged-by:`; each is a finding.
- **Builder**: the seat F-2 names (recommended: Thurgood, the completion tooling's owner).
- **Grant**: an issue-row grant over `.kiro/hooks/seat-merge.sh` (new; Thurgood's hook scope lists files by name, and this one is not listed); the standing owner is Part A's write-scope entry.
- **What it is not**: proof. Every merge uses Peter's credential (`.kiro/issues/2026-11-07-agents-act-through-peters-credential.md`), so `Merged-by:` is what an agent wrote. It makes a seat merge countable, not attributable.

## 4. Arming

1. Each builder's PR merges (Peter-merged; each grant activated with its `**ARMING**:` line).
2. **Stacy writes the confirmation record**, a committed file in her write scope at a path she chooses, named in the Part A record (§ 5 A4) *(drafting)*: one section per precondition, the verification above run by her, its output pasted, its date, and `confirmed` or `not confirmed — <why>`. She confirms against this ballot's text, never against a builder's description.
3. **Peter's dated word.** The session that receives it writes the `**Armed**:` line above — `**Armed**: Peter, <time, ISO 8601 UTC> — "<his words, verbatim>" — on Stacy's record <path> @ <sha>` — and commits it before any Part B site is applied (record-first).
4. **Part B is applied** exactly as written, in one Peter-merged PR.
5. **Narrowing**: Peter can switch seat merges off, or narrow the class, by a recorded rule at any time. A finding traced to a seat merge is reason to (ballot 1 § 2, "What does not change").

**Widening into shipped code, one class at a time.** Each class arms by its own later ballot, which names: the class (by path or by packed-bytes region); the required checks that measure its risk; the number of releases those checks have run required and clean; and Peter's dated word. Examples from the consults, so the bar is concrete: Android token output (`harness-android-tokens`, required since #717, one release since, v16.3.0; Data cross item 3); iOS (no iOS context is required; Kenya R1 item 4); web rendered behaviour (no browser lane; Sparky cross item 3). Leonardo's form of the bar, kept as one input to those ballots: the 10-24 condition plus Sparky's web rehearsal term (Leonardo cross item 3).

## 5. Part A: at ratification

**Site A1 — the push-run reader's duty** (in the charter of the seat F-2 names; Thurgood authors under F12′; the seat confirms):

````markdown
- **Red push runs on `main`** *(ballot 2026-11-29-seat-merges-dormant P3)*: at each session start and each walk, run `gh run list --branch main --event push --status failure --limit 50 --json databaseId,workflowName,createdAt,url` and give every red run since your last read one dated line in <the seat's read record>: fixed (the PR), filed (the record, rule 10), or infrastructure (its cause). A red run with no line at the next walk is a finding.
````

**Site A2 — the instruments' owner**: the write scope of the seat F-2 names gains `scripts/seat-merge-eligible.ts`, `scripts/__tests__/seat-merge-eligible.test.ts`, `scripts/__tests__/fixtures/seat-merge-eligible/**` and `.kiro/hooks/seat-merge.sh`, and its § "In Scope" one line saying it owns them and that owning them never authorizes changing what they exclude without a ballot (the six-roots form). A seat's write scope moves only by a `canonical/agents/**` edit, Peter-merged, every affected seat consulted.

**Site A3 — Spec 131's outline** (record-only; 131's formalizer): after the § 5 line "**Merge-on-green comes later** …", one line: `*(Pointer, <ratification date>, Thurgood, 131's formalizer; record-only. Peter approved replacing this condition, 2026-11-29T14:52:02Z: ballot 2026-11-29-seat-merges-dormant, a classifier for the class that ships nothing and per-class coverage before widening into shipped code.)*`

**Site A4 — the records owed** (README rule 10, filed in the ratification PR by their owners):
- `.kiro/issues/<date>-seat-merge-preconditions-build.md` — owner: the seat F-2 names; `**Grant paths**:` as § 3 P1, P4 and P5 list them; Trigger: the merge of the last precondition PR; Class: P2 obligation (guard) · owed-act.
- `.kiro/issues/<date>-seat-merge-arming-confirmation.md` — owner: Stacy; the § 4 step 2 record owed; Trigger: the same merge.

## 6. Part B: at arming

Before-texts at `origin/main` `ff0d3ff67`. Ballot 1 amends L51, L61 and L77 first; where it has, Part B's before-text is ballot 1's after-text, and application re-reads each before-text and stops on any mismatch.

**Site B1 — § "The Merge Rule", L127**, and the new bullet after it (the rule in § 2).

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L127):

````markdown
- **Agents open PRs; Peter merges on green** during bake-in (Spec 125-A Task 5's gate). Agents NEVER merge their own PRs.
````

**After**:

````markdown
- **Agents open PRs; Peter merges on green**, except where a seat merges under the seat-merges rule below. Agents NEVER merge their own PRs.
````

- **Removed**: "during bake-in (Spec 125-A Task 5's gate)". That gate closed; this ballot is the "recorded rule" L128 asks for.
- L128 and L129 (the carve-out) are unchanged.

**Site B2 — § "Completion State in the PR Flow", L80.**

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L80):

````markdown
6. **Peter merges on green** (see The Merge Rule below). The repository is configured **squash-merge-only** (method drift closed by configuration, not convention). The PR collapses to one commit on `main`, preserving the atomic-commit-per-unit history that serves as the release changelog spine; the PR title becomes the commit subject.
````

**After** (first sentence only; the rest unchanged):

````markdown
6. **Peter merges on green, or a seat does under § "The Merge Rule"** (see The Merge Rule below). The repository is configured **squash-merge-only** (method drift closed by configuration, not convention). The PR collapses to one commit on `main`, preserving the atomic-commit-per-unit history that serves as the release changelog spine; the PR title becomes the commit subject.
````

**Site B3 — L89.**

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L89):

````markdown
5. **Peter's merge is the authorization act.** It accepts the whole UNIT — every task in it AND their completion claims — into `main` in one platform-verified action. A parent task inside a multi-parent unit is **done-on-branch** at its own completion and **accepted at the unit's merge**; the unit merge is the single acceptance event.
````

**After**:

````markdown
5. **The merge is the authorization act** — Peter's, or a seat's under § "The Merge Rule". It accepts the whole UNIT — every task in it AND their completion claims — into `main` in one platform-verified action. A parent task inside a multi-parent unit is **done-on-branch** at its own completion and **accepted at the unit's merge**; the unit merge is the single acceptance event.
````

**Site B4 — the parent sequences' step 6 (L51, L61, as ballot 1 leaves them)**: "**The task is accepted when Peter merges the UNIT's PR**" becomes "**The task is accepted when the UNIT's PR merges** (Peter, or a seat under § "The Merge Rule")".

**Site B5 — Thurgood's stacking rule, into § "Completion State in the PR Flow" point 3 (L77 as ballot 1 leaves it)**, inserted after "Chain order alone is not a dependency." and before the `Stacked-on:` exception, byte for byte from `thurgood-stacking-solution.md` (§ 11):

````markdown
While branch protection on `main` has `strict: true`, a unit may branch from one open unit PR and declare `Stacked-on: #<PR>`, one level only. The stacked PR merges after its base, from a head updated from `main` after the base's merge, with its required checks green at that head.
````

- **Kept**: the exception "only on Peter's explicit direction" that follows it (Peter, 2026-11-29T14:58:44Z: it "stays as it is until ballot 2 arms Thurgood's rule"; arming adds the rule and does not remove the exception). Whether Peter's direction may still stack deeper than one level is his to say when he directs it.
- *Its cost, from the round*: each stacked PR re-runs CI after every merge in front of it; if the base changes, the child is reworked (Sparky). *Its limit*: a second level still waits. Stacy's and the outside reader's objection was `strict: false`; P2 removes it.

**Site B6 — § "Coherent Units", L101 (as ballot 1 leaves it)**: "stacking only on Peter's explicit direction, `Stacked-on: #<PR>`" becomes "one declared level of stacking while `strict` is on, deeper only on Peter's explicit direction, `Stacked-on: #<PR>`".

**Site B7 — § "Key Rules", L154.**

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L154):

````markdown
- **A task is accepted at the MERGE of its unit.** Agents open PRs at unit completion; Peter merges on green. Never merge your own PR. Pushes to `main` are rejected by branch protection (admins included).
````

**After**:

````markdown
- **A task is accepted at the MERGE of its unit.** Agents open PRs at unit completion; Peter merges on green, or a seat under § "The Merge Rule". Never merge your own PR. Pushes to `main` are rejected by branch protection (admins included).
````

**Site B8 — Core Goals L41, in place** (no line below moves; register rows cite L50, L55–L59 and L71).

**Before** (`.kiro/steering/core-goals.md` L41):

````markdown
- Complete tasks via the PR flow: `./.kiro/hooks/complete-task.sh "Task Name"` opens the task PR; Peter merges on green — the merge is the authorization act (see Task-Completion-Protocol)
````

**After**:

````markdown
- Complete tasks via the PR flow: `./.kiro/hooks/complete-task.sh "Task Name"` opens the task PR; Peter merges on green, or another seat under Task-Completion-Protocol § "The Merge Rule" — the merge is the authorization act *(Amended <arming date> by ballot 2026-11-29-seat-merges-dormant, site B8; prior text at `ff0d3ff67`.)*
````

**Site B9 — Process-Development-Workflow L82.**

**Before** (`governance/Process-Development-Workflow.md` L82):

````markdown
7. **[MANUAL]** **Merge = completion**: Peter merges on green — the merge accepts the work into `main` (no separate GitHub verification step; the merged PR is the verification). Release analysis runs post-merge on `main`.
````

**After**:

````markdown
7. **[MANUAL]** **Merge = completion**: Peter merges on green, or another seat under Task-Completion-Protocol § "The Merge Rule" — the merge accepts the work into `main` (no separate GitHub verification step; the merged PR is the verification). Release analysis runs post-merge on `main`. *(amended <arming date> by ballot 2026-11-29-seat-merges-dormant site B9; prior text at `ff0d3ff67`)*
````

**At application of Part B**: operative-set items for each changed unit; Stacy re-confirms and re-signs; the consumer profile follows ballot 1's F-1 ruling (under (a), adopters' rendering is unchanged: an adopter's repository has no `seat-merge-eligible` check); regenerate; straggler sweep `git grep -n -E "Peter merges|merges on green|during bake-in" -- .kiro/steering governance canonical/agents canonical/profiles/consumer .kiro/hooks`; `rebuild_index`.

## 7. Net reduction, and what survives

**What it removes, at arming**: Peter's merge act on every eligible PR; "during bake-in" (L127); the 10-24 condition as the gate on all seat merging (replaced by the classifier now and per-class ballots later); Peter's notification as the only reach of a red push run, replaced by a named reader.

**What it adds**: one classifier and its workflow, one merge tool, two required contexts (`merge-hold` promoted, `seat-merge-eligible` new), `EXPECTED_CONTEXTS` +2, a charter duty, a write-scope entry, two records, and about 285 words of always-loaded text at arming (about 267 in TCP — § 2's rule and Sites B1–B7 — and 17 in Core Goals; counted with `wc -w` over the before and after blocks, B4 and B6 estimated).

**The honest reading.** This ballot adds machinery. It passes Peter's layer test only if the merges it takes off him are worth more than the checks it adds, and the seats who counted say the first class is small (§ 2). Its larger effect is that it makes the five checks exist, and three of them (`merge-hold` required, `strict`, a push-run reader) protect Peter's own merges as well.

**Counter-argument, fold-back applied.** *Folded in*: the classifier is a check, not the author's say-so (Thurgood R1); it decides "consumer-facing" by packed bytes, not by a path list (Stacy R1; `src/generators/**` writes `dist/` without being in `files`); it fails on the records that carry authority (the outside R1's count: about 60 of the last 100 PRs touched neither a governance nor a consumer path, among them #844, #845, #853, #861, #867 and #894); it never blocks Peter's own PRs. **What survives**:
1. **One credential.** Author and merger are both `3fn` (Stacy V1). "A seat other than the author" and `Merged-by:` are agents' claims; the platform cannot tell them apart. Peter gives up his one platform-fact act, the merge, for a class where the evidence that another seat merged is what a seat wrote.
2. **One model family.** The second seat adds no independent judgement (Ada, Lina, Leonardo, Sparky, Kenya R1). Its value is that no author merges its own PR, and that rests on survivor 1.
3. **Small value.** The eligible set is mostly tests and scripts (§ 2), so the merges saved may not repay the checks built. Three of the five checks are worth having for Peter's merges anyway; the classifier and the merge tool are not.

## 8. Forks for Peter

**F-1 — one act or two.**
- **(i) Two acts** *(recommended)*: ratify this text now, which applies Part A and authorizes the builds under their grants; arm later, by a second dated word after Stacy's record. Law docs never carry a dormant clause, because Part B applies only at arming.
- **(ii) One act**: the ballot stays DRAFT until the preconditions exist; ratification is arming. The builds then rest on grants and Peter's 14:41:31Z "Yes" alone, and P3's charter duty and the instruments' owner need a ballot of their own first.
- *Surviving counter to (i)*: a ratified text freezes the classifier's design before it exists (Leonardo cross item 1). The answer offered: a design change before arming is an amendment to this ballot, read by Stacy, not a silent change.

**F-2 — who builds and owns the classifier and the merge tool, and who reads red push runs.** "Who owns what" is Peter's (ballot 1).
- **(a) Thurgood for all three** *(recommended, with the conflict stated at the top)*: he owns the CI regime's test lanes, `merge-hold.yml`'s fixes, `verify-gate-registration.sh`, the completion tooling and `stability.ts`'s demotion reads; Stacy stays the independent confirmer.
- **(b) Thurgood for the instruments; the push-run read split by lane**: Data for the Android harness contexts, Kenya for iOS, Thurgood for the rest. It follows existing lane ownership; it makes three readers to keep current.
- **(c) Stacy reads red push runs.** She is independent of every builder; it adds a standing read to the seat that already carries the most counts.

---

## 9. Census (README § "Conventions", "Instrument census")

- **Part A and Part B** `**Census**: exempt — (1) the instrument does not exist at ff0d3ff67: seat-merge-eligible and seat-merge.sh are built under P4 and P5; ran: none; count: no count`
- **Site B9** `**Census**: not in scope — governance-examples (scripts/governance-examples/check.ts --census) — Process-Development-Workflow is its ordinary input; no rule changes; the new text names no token, tag or path the before-text does not; the Part B PR pastes the --census line for the doc, at 0 failing`
- **P1** `**Census**: not in scope — merge-hold (scripts/completion-claims/merge-hold.ts) — promotion changes whether the check is required, not what it decides; its grammar and code are unchanged`

## 10. What could not be placed without stretching Peter's words

1. **"A record of which seat merged each PR"** cannot be a platform fact while every merge uses one credential. P5 makes it a countable claim; making it a fact needs a separate identity per seat (`.kiro/issues/2026-11-08-125b-u3-governance-layer.md` charters the PR-authoring identity), which Peter has not ruled for merging.
2. **N** — how many clean releases a class needs before it widens — is not in Peter's words. Each class's ballot names its N.
3. **The eligible set's exact edges** (whether completion docs or a seat's own spec docs ever qualify) are not in his words. § 3 P4 lists a minimum; widening it is a class ballot.
4. **Whether Peter's direction may still stack more than one level** once the rule arms is not ruled; Site B5 keeps the exception as it stands.

## 11. Consult record, spliced byte for byte

The nine R1 answers are spliced in ballot 1 § 12, and named here by sha256 prefix so a reader can confirm the same files: `thurgood-delegation-r1.md` `6813c2c468a8481f…`; `stacy-delegation-r1.md` `07eab31cc9863b61…`; `ada-delegation-r1.md` `70409f4102e9c1ad…`; `lina-delegation-r1.md` `e1074a678968e697…`; `leonardo-delegation-r1.md` `d904f2489307ed08…`; `kenya-delegation-r1.md` `33028379f9ce6cb8…`; `data-delegation-r1.md` `ba1e69b4eea97067…`; `sparky-delegation-r1.md` `1915a1866fefea5f…`; `outside-delegation-r1.md` `caa895715c1a52a8…`. The cross-reads and the stacking round, on which this ballot's preconditions, its replacement of the 10-24 condition and its stacking rule rest, are spliced below, each inside a four-backtick fence whose contents are the file's bytes (full sha256 under each heading).

### The cross-read, final positions

#### `thurgood-delegation-cross.md` (`67321269ab208427…`)

sha256 `67321269ab208427200b2361f0b8d37433f2371b0000b61bf3bc58c0c1b2f564`

````markdown
# Thurgood — delegation cross-read (final positions)

I read all nine R1 answers, mine included. I moved on two points, each on a cited fact.

**1. Two ballots.** Ballot 1 lands now. Ballot 2 is drafted now and stays dormant until a named check arms it. *Can I live with one ballot?* Yes, if the merge clause is dormant inside it. No, if it arms at ratification.

**2. A mix of (iii) and (iv), and I moved.** Seats merge nothing until a required classifier exists that compares packed bytes at base and head. It must also fail on grant, ruling, pin and allow-list files.
- Why I moved: the outside read found 60 "neither" PRs that carry rulings, grants, `pending.json` and a pin. Stacy found that `src/generators/**` writes `dist/` without appearing in `files`.
- Preconditions:
  - `merge-hold` made a required check (Lina: advisory);
  - `strict` turned on (Stacy V2: it is false today, and CP-6 ran without it);
  - a named reader for red push runs (Data).
- *Can I live with (i) or (ii)?* No. Records carry authority (#844, #845).

**3. Replace it per class.** A class arms once the checks that measure its risk have been required and clean for N releases. Ada's #870 shows the time-only form passing a class its lane cannot see. *Can I live with it kept as written?* Yes. It only delays.

**4. The next unit starts once the prior unit's PR merges, whoever merges it.** There is a report at each unit's end, and no stacking. *Can I live with a stop at the unit's end?* Yes. The merge wait makes it cheap.

**5. The autonomy dial.** It discharges an open record, and Req 15 makes it "NOT new machinery" (Leonardo, verified). 131's F-2 ballot cites it later. *Can I live with a new ballot?* Yes, if it closes the dial record.

**6. I agree with every addition.** "Who owns what" belongs under scope and grants: Peter changed #895's F-9. Reversibility is judged where the change reached, at the release.

**7. Use the outside read's counts plus Peter's blind sample, kept apart from Stacy's counts.** Drop "fewer forks": it rewards silence. *Can I live with Peter's draft measures?* Not as the only measures.

*Owed, mine*: Stacy is right that the health check is overdue. The newest record is `2026-10-17.md`.
````

#### `stacy-delegation-cross.md` (`256b734b3c4f8377…`)

sha256 `256b734b3c4f83776366a071830d9de2a974e8ef7db431b3dcf66d22216d8b72`

````markdown
#### [STACY DELEGATION CROSS]

I read all nine answers. I change my position in two places, each on a cited fact.

**1. Two ballots.** The merge ballot is dormant until its checks arm. I change from R1 because `merge-hold` is not required (Thurgood, verified; Lina, its header at L7). I had counted it as trustworthy. **Can you live with one ballot?** Yes, if the merge clause inside it is dormant until armed. That is equivalent.

**2. (iii) and (iv) together.** One required classifier: the packed bytes are unchanged, AND the diff touches no governance, `.github/**`, grant, ruling, pin, allow-list or harness expected-list or self-test path. I change from R1 on Outside's count: about 60 of the last 100 PRs touch neither a governance nor a consumer path, and they include #844, #845, #853, #867 and #894. My packed-bytes test alone would have let seats merge those.

The preconditions I hold as required before any seat merge:
- `merge-hold` made required;
- `strict` required;
- a named reader for red push runs (Data);
- a merge record that names the merging seat, since the author and merger are both `3fn`.

**Can you live with (ii)?** Only behind the classifier.

**3. Per class.** A class becomes seat-mergeable once the checks that measure its risk are required and clean for N releases (Data, Ada). **Can you live with it kept as written?** Yes. It costs waits, not defects.

**4. The unit's end is a report, not a stop.** The next unit starts from `main` after the merge, with no stacking. **Can you live with Thurgood's one level of `Stacked-on:`?** No. Under `strict: false`, a stack multiplies trees that no PR head carried. That is CP-6's class.

**5. Vehicle: the autonomy dial**, because it discharges an open record. But Req 15 amends only TCP. Core Goals and the charters (Thurgood's list of law sites) need the F-2 ballot. **Can you live with F-2 alone?** Yes, if the dial record is closed as superseded.

**6. I agree with all six additions.** I agree too that reversibility is judged at the release (Ada, Lina: a published version cannot be reused). One addition: "weakening a check" includes expected lists and self-tests (Kenya).

**7. Outside's counts, plus Peter's sample scoped to classification:** "was this decision one of mine?" I change from R1 on Outside's point that Peter cannot spot a technical reversal past his expertise. Drop "fewer forks", because it rewards silence.
````

#### `ada-delegation-cross.md` (`4f42eb43855af4cb…`)

sha256 `4f42eb43855af4cbbbee1afc444b276fff6c6ae67b7e044259ba20855f90c9f4`

````markdown
# [ADA CROSS] Delegation slice: final positions

I read all nine R1 answers.

**1. Two ballots; the merge ballot is drafted but dormant.** I changed my position on two facts. Stacy V1: the author and `mergedBy` are both `3fn`, so a second-seat merge cannot be checked. Thurgood: `merge-hold` is not required. *Can I live with one ballot?* Yes, if its merge clause arms on a named check.

**2. (iii) with (iv).** No seat merges until a required classifier exists. The classifier passes a PR only if two things hold:
- the `npm pack` bytes are the same at base and head;
- the PR touches no ruling, grant, pin, `pending.json`, `harness/expected/**` or selftest file (outside read).

My R1 used a tarball path list. Stacy's fact changed that: `src/generators/**` is not in `files` but writes `dist/`. Required before any seat merge:
- `merge-hold` is a required check;
- `strict` (up-to-date branches) is required;
- a named reader for red push runs (Data);
- a merge record.

*Can I live with (ii)?* Yes, as the first class under the classifier. Not without it.

**3. Replace it with the packed-bytes test for eligibility.** Any later widening into shipped paths needs per-class coverage. #870's lane stayed green because it could not see the defect class, so "N green releases" measures time, not coverage. *Can I live with it kept?* Yes. It costs only time, since nothing eligible ships.

**4.** The next unit starts once the prior unit merges. Continuing never creates a stack. *Can I live with Thurgood's one declared level?* Yes, if the base unit's packed bytes are unchanged.

**5. Ballot 1 is the dial's election** (Req 15 is "NOT new machinery"), and it closes Leonardo's record. Ballot 2 goes under F-2. *Can I live with one new ballot?* Yes, if it closes the dial record in the same act.

**6. I agree with all of them.** I add one: renaming or removing a published name (a token, a CSS property, a `DesignTokens` member, a theme-family case). Reversibility is judged at the release, and the packed-bytes test is its mechanical proxy.

**7. The outside read's counts, plus Peter's own blind sample, k reversed out of N read** (Stacy). "Fewer forks" rewards silence.
````

#### `lina-delegation-cross.md` (`6bb02beb104985c8…`)

sha256 `6bb02beb104985c81b040db314538dad370de780c6d4856561db588a6c2f5054`

````markdown
# Lina: delegation cross-read (read only)

I read all nine R1 files. Nothing committed.

**1. Two ballots.** Ballot 2 is drafted now and stays dormant until named checks arm it. *Can I live with one?* No. One ballot either ties ballot 1 to checks that do not exist yet, or ratifies merge rights before those checks exist.

**2. Changed from (i) to (iii) plus (iv): a required classifier that includes the packed-bytes test.** Two cited facts changed it:
- The outside read found 60 "neither" PRs that carry rulings, grants, `pending.json` and a pin (#844, #853, #894, #867).
- Stacy found that `src/generators/**` is not in `files` but writes `dist/`.

So my "non-shipping paths" would have let a seat loosen a guard. **Preconditions I hold as required**:
- `merge-hold` made required;
- `strict: true`;
- a named reader for red push runs;
- the classifier excludes grant, ruling, pin and allow-list files;
- a merge record that names the merging seat, since every merger shows as `3fn` (Stacy V1).

*Can I live with (ii)?* Only behind the classifier. `.kiro/issues/**` holds grant records.

**3. Replace the 10-24 condition with the packed-bytes test** for the eligible set. Any widening into shipping paths waits for per-class coverage. *Can I live with it kept?* Yes. Ballot 2 is dormant anyway.

**4. The next unit may start after the prior unit's merge, whoever merges.** Never stack. A unit report at every unit end. *Can I live with a stop at unit end?* Yes. Peter merges almost all my units anyway.

**5. The vehicle: the dial (125-B Req 15)**, if it can carry the decision classes. *Can I live with an F-2 ballot?* Yes, if it closes the dial record in the same act.

**6. Agree with every addition**, Thurgood's "who owns what" included. I add API names as burden examples: tag, prop and concept names, and native signatures. Judge reversibility at the release, mechanically, by packed bytes.

**7. Counts**: the outside read's reverts and rehearsal findings, plus Peter's own blind sample. *Can I live with Peter's two measures?* No. "Fewer forks" rewards silence, and Peter cannot judge "nothing I would have reversed" for decisions past his expertise.
````

#### `leonardo-delegation-cross.md` (`5ed792ec47834f90…`)

sha256 `5ed792ec47834f90144ee78b3b254c971813de16f6d3b07e186f889ff64d8584`

````markdown
#### [LEONARDO DELEGATION CROSS]

*All nine R1 answers read. Nothing in the repository was edited.*

**1. Two ballots.** Ballot 1 lands now. Ballot 2 is drafted only once its arming check exists, because a dormant text freezes wording before its check is real. *Can I live with a dormant ballot 2 drafted now?* Yes, if it names its arming check.

**2. I am changing my R1 from (i) to (iii) plus (iv).** Three cited facts move me.
- The outside reader's count: of the last 100 PRs, 60 touch "neither" path, and those include ruling, grant, pin and allow-list files.
- Stacy: `src/generators/**` is not in `files`, but it writes `dist/`.
- One more of my own: a merged `tasks.md` row grants write scope and is the approved plan. A seat merging its own spec docs would approve its own plan.

So for (ii): records and spec docs are not safe as a first class either. I require all four preconditions: `merge-hold` required, `strict` required, a reader for red push runs, and a classifier that also excludes grant, ruling, pin and allow-list files and `tasks.md` hunks. *Can I live with (i)?* No, because of #844, #845, #867 and #894.

**3. Replace the condition with packed bytes plus the classifier for the class that changes nothing shipped.** Keep the 10-24 condition, with Sparky's web rehearsal term added, as the bar for widening into shipped code. *Can I live with keeping it as written?* Yes. Ballot 1 is where most of the value is.

**4. The next unit starts when the prior unit merges.** Until ballot 2 arms, that merge is Peter's act. A screen spec's move from plan to build always stops for Peter (departure-timing ballot). *Can I live with a stop at every unit end?* Yes. Units are coarse.

**5. Split the vehicle:**
- Ballot 1 goes under F-2.
- Ballot 2 is the dial. Req 15 defines the dial as autonomy expansions mapped to armed checks, which is exactly ballot 2.

Either way, close the dial record. *Can I live with one F-2 ballot?* Yes, if it closes that record by citation.

**6. I agree with all six**, and add Thurgood's "who owns what". "Can be undone" should be judged at the release, by packed bytes, not by the seat deciding.

**7. Use the outside reader's counts plus Peter's blind sample (k/N), which Stacy keeps apart from her own counts.** "Fewer forks" counts only alongside the count of triggers found missed later.
````

#### `kenya-delegation-cross.md` (`046747323f190ec6…`)

sha256 `046747323f190ec608eb00d4b0b31f2ae890d7771f92b914ea4390fb1f9655e7`

````markdown
#### [KENYA CROSS] — final positions (read only; all nine r1 answers read)

**1. Two ballots.** Ballot 2 (merges) is drafted now and stays dormant. *Live with one?* Yes, if the merge clause inside it arms only on item 2's checks.

**2. (iii) with (iv).** Seats merge nothing until a required classifier exists. It fails on any change to the packed bytes and on any governance, grant, ruling, pin, allow-list, `harness/expected/**` or `harness/ios/selftest/**` path. I am changing my r1 position on cited facts:
- outside: #845, #853 and #867 are "records" and a pin;
- Stacy V1 and Thurgood: author and merger are both `3fn`;
- Thurgood: `merge-hold` is not required.

All four preconditions are required before any seat merge: the classifier, `merge-hold` required, `strict` on, and a named reader for red push runs (Data's gap). *Live with (ii)?* No, because "records-only" includes grants and rulings.

**3. Per class.** A class becomes mergeable once a required check covers its risk and the packed bytes are unchanged. *Live with keeping the condition as written?* Yes. My iOS work ships, so it costs my seat almost nothing.

**4.** The next unit starts once the prior unit merges, whoever merges it. The unit report is written at every unit end. There is no default stacking. *Live with Thurgood's one declared level?* Yes, if it merges base-first.

**5. The dial (Leonardo).** It closes an open record and adds no new one.

**6. Agree with all six.** Add Leonardo's point to the burden members: a change to what a consumer's agent recommends. Reversibility is judged at the release tag.

**7. Outside's counts plus Stacy's blind sample.** Also count native defects found at the first real-app build and traced to a delegated decision.

**Residual:** iOS has no required check, so the iOS half of every class waits on promotion.
````

#### `data-delegation-cross.md` (`0668ef0d1443d306…`)

sha256 `0668ef0d1443d306ccc3a434da67b20ceada3cb31e038e5a47fe0ccf5617b770`

````markdown
#### [DATA DELEGATION CROSS]

**Changed, on cited facts.** My R1 offered records-only PRs as the first class a seat could merge. I withdraw that. Outside's path count shows that issue-row grants (#845, #853) and ruling files (#844, #861) are records too. Stacy's V1 and Thurgood's read of #893–#899 show the author and the merger are both `3fn`, so a check cannot tell a second seat's merge from the author's. Stacy also shows `src/generators/**` is not in `files` yet writes `dist/`, so a path list cannot say what is consumer-facing.

1. **Two ballots.** Ballot 2 is written now and stays dormant until a required check arms it. *Can I live with one ballot?* No. One ballot would ratify guardrails that nothing can check today.
2. **Position (iii), then (iv).** Required before any seat merge:
   - a required classifier that fails on two things: a packed-bytes change between base and head, and any grant, ruling, pin or allow-list file, or check file (`harness/**`, `scripts/harness/**`, `.github/**`);
   - `merge-hold` made a required check;
   - `strict` required;
   - a named reader for red push runs.

   *Can I live with (ii)?* No, because of the grant records above.
3. **Make the condition per class.** A class whose packed bytes do not change needs no release count. A class that changes native output needs its lane required and clean for N releases. Android has one lane at one release, `harness-android-tokens` since `v16.3.0`; components and iOS have none. *Can I live with the condition kept as written?* Yes. It only delays ballot 2, and my eligible set is small.
4. **The unit boundary.** The next unit starts once the prior unit's PR merges, whoever merges it, and the unit report goes out. *Can I live with Thurgood's one declared level of stacking?* Yes, if it is declared with `Stacked-on:` and merges base-first.
5. **The vehicle: the Req 15 dial.** It closes an open record rather than adding one. *Can I live with a new F-2 ballot?* Yes, if it closes that record in the same act.
6. **Agree with all six items.** I would make "checks" concrete as the files that carry a merge, listed in point 2. Platform minimums belong in the burden list (Kenya's iOS 18 ruling; my API 26 ruling). "Can be undone" should be judged at the release tag.
7. **Use Outside's counts plus Stacy's blind sample of Peter's reversals.** I would add the real-app read (`2026-11-28-real-app-first-build-read.md`) traced to delegated decisions. *Can I live with Peter's two measures alone?* No. "Fewer forks reach me" rewards a seat for raising nothing.
````

#### `sparky-delegation-cross.md` (`e60fbcb01fdd8af6…`)

sha256 `e60fbcb01fdd8af6c28f4ea1f9533c46400a8b1d9e8ea3132c8287f34b789971`

````markdown
#### [SPARKY CROSS] final positions (read all nine; `main` `35456bdbc`)

**Changed, on cited facts.** I said in R1 that seats could merge "tests, scripts, harness, records" now. I withdraw that, for three reasons:
- The outside read's count puts Peter's rulings (#844, #861), grants (#845, #853), `pending.json` (#894) and a pin (#867) inside that set.
- Stacy's V1: every merger is `3fn`.
- `merge-hold` is advisory. Its header says "ADVISORY (not a required context)" (*verified*, `.github/workflows/merge-hold.yml` L6–8).

**1. Two ballots.** Ballot 2 is drafted now and dormant until its checks arm it. *Can I live with one ballot?* Yes, if its merge clause is dormant in its own text.

**2. (iii), with (iv) as the classifier.** A seat merges only when:
- a required check finds the packed bytes unchanged between base and head; and
- the diff touches no governance, grant, ruling, pin or allow-list file.

The preconditions are all four candidates: `merge-hold` required, `strict` required, a named reader for red push runs, and that classifier. *Can I live with (ii)?* No. Records carry grants and rulings unless the classifier excludes them.

**3. Replace it with the packed-bytes test** for the eligible set. Any later widening into shipped classes goes per class, through its own check. For web, that means a browser lane. The condition as written names no web check at all. *Can I live with keeping it?* Yes. It only delays merges of small value.

**4.** A unit's end does not stop for Peter. The next unit starts once the prior unit's PR has merged, and the unit report still goes out. Continuing never creates a stack. *Can I live with Thurgood's one declared level?* Yes for non-shipping units. For shipping units, no: the stack would build on code Peter has not accepted.

**5. The dial for ballot 1.** It discharges an existing record, and Req 15 is "not new machinery". F-2 carries ballot 2. *Can I live with the other vehicle?* Yes.

**6. I agree with all six additions.** I would add emitted-CSS selector shape and custom-element tag names as burden examples (Q3b; Lina item 7). Judge "can be undone" at the release, made mechanical by the packed-bytes test.

**7. The outside read's counts, plus Stacy's blind sample as Peter's own.** Add one count: a deviation with no `**Decided**:` line. "Fewer forks" alone rewards silence.
````

#### `outside-delegation-cross.md` (`c3300f9ea46c1bca…`)

sha256 `c3300f9ea46c1bca3909f529bcba5a191be95e339d7522126538f21020db5fbf`

````markdown
#### [OUTSIDE DELEGATION CROSS]

I read all nine answers. My premises are as in R1.

**1. Two ballots.** Ballot 2 is written now and stays dormant until its checks arm it. *Can I live with one ballot?* No. One ballot would arm merges on the date it is ratified, not when the checks exist.

**2. (iii), with (iv) inside it.** I change my position here on Stacy's fact: `src/generators/**` is not in `files`, but it writes `dist/`. So classify by packed bytes, governance paths, and grant, ruling, pin, allow-list and `harness/expected/**` files. **Preconditions:**
- `merge-hold` is required. Thurgood verified that it is not required today.
- `strict` is on.
- A reader is named for red push runs (Data).
- The merger's identity is distinct. Under Stacy's V1, author and merger are both `3fn`, so "a second seat merges" cannot be checked.

*Can I live with (i) or (ii)?* No. The records-only set holds Peter's rulings and grants, which nothing attributes.

**3. Replace the condition, per class, with a coverage test.** I change my position here on Ada's #870/#873 and Kenya's 49 pinned errors. Lanes stayed green for releases on classes they could not see.

**4.** The next unit starts only after Peter merges the prior unit. *Can I live with one-level stacking?* No. It compounds errors like #775.

**5. Leonardo's dial.** It closes a record and adds none. It must be the "one delegation ballot" that 131's F-2 calls for. *Can I live with the other vehicle?* Yes.

**6. Agree with all six.** "Can be undone" means the packed bytes are unchanged. Anything else is judged at the release.

**7.** Count reverts and rehearsal findings traced to a delegated decision. Add Peter's own blind sample. Report "fewer forks" as a cost figure only, never as a success measure.
````


### The stacking solution round

#### `thurgood-stacking-solution.md` (`974e38b60596fb99…`)

sha256 `974e38b60596fb9963e0ec29e65a13237bbc2bb36da2751bacef47f447c54f75`

````markdown
# Thurgood — stacking solution round (read only, `main` `35456bdbc`)

**Rule (ballot 1, a clause that stays dormant until `strict` is on):** "While branch protection on `main` has `strict: true`, a unit may branch from one open unit PR and declare `Stacked-on: #<PR>`, one level only. The stacked PR merges after its base, from a head updated from `main` after the base's merge, with its required checks green at that head."

**Why it removes B.** With `strict`, the merged tree is the head tree the checks ran on, stacked or not. CP-6 was not a stack: U12 merged without #784–#786 under `strict: false` (*verified*, `2026-11-08-closeout-cracks.md` L55, L87). The stack only multiplies the hole, and `strict` closes the hole itself. Peter's toggle is recorded there as act (b), not yet applied.

**Cost.** Each PR reruns CI after every merge in front of it, the macOS harness queue included. Sparky's objection survives: if Peter changes the base, the child is reworked. A retarget alone does not rerun checks (*unverified*, GitHub's default `pull_request` types).

**Not solved.** #775 was a merge mistake, not a tree no check ran on. A second level still waits.

**Is A worth solving?** Barely, on the record. In the last 30 merged unit PRs (#113–#781), the median from open to merge was 23 min. 25 of the 30 merged within an hour. Two took over four hours: #774 (6.1 h overnight) and #160 (34 h). No dependent unit waited on either one. #774 is U5, which only U12 depends on (*verified*, 129 `tasks.md` L135). Wave 4 opened three days after #160 merged. The longest real wait is U12, opened 37 min after #777 merged, which had been open 94 min. I took PR creation as the start time (*unverified*). Those waits were measured while Peter was in his sittings. If ballot 1 lets seats work between sittings, the wait becomes the time to his next sitting (*unverified*).
````

#### `stacy-stacking-solution.md` (`75c036f9ab5bc70a…`)

sha256 `75c036f9ab5bc70afa6d64ec30e455e0233ad5e55897d2fd1d4a9c493ab0c159`

````markdown
#### [STACY STACKING SOLUTION] (read only, `main` `35456bdbc`)

**Is Problem A worth solving? Barely, on the count.** The last 30 merged `task/*` unit PRs are #658 to #856, 2026-11-05 to 11-12 (*verified*, `gh pr list` plus each PR's commits). None declared `Stacked-on:`, and every one was based on `main`. Peter took a median of 32 minutes from PR open to merge. 8 took over an hour and 5 over four hours (#856, #672, #709, #774, #694). In four cases a dependent unit started within 10 minutes of a prior merge, branched from it: #708, #709, #711 and #777. Only one of those waited over an hour: #777 (U10) behind #774 (U5), 6h05m. During that window #775 (U11) was being worked from `main`, so the session was not idle. #777's own dependency was only U2, so the wait came from the chain wording, not from its code (*verified*, 129 `tasks.md` L135). The sample is one spec in one burst, and Peter's sittings are now bursty, so the tail may grow (*unverified*).

**Rule (ballot 1, TCP § "Completion State" point 3):** "At a unit's end the session reports, then starts any unit of the merged `tasks.md` whose declared dependencies have all merged, branching from `main`. If none is ready, it stops. Units declare their dependencies at the tasks round. Chain order alone is not a dependency."

**Cost:** a true chain still waits for Peter's sitting.

**Not solved:** parallel branches from `main` still merge untested trees under `strict: false`. That gap exists today and does not grow. It closes with ballot 2's `strict` precondition.
````

#### `outside-stacking-solution.md` (`df9bde72782e0d5b…`)

sha256 `df9bde72782e0d5ba3194108864e0913e80f9b585a8cdcbae1a8b3304685564f`

````markdown
#### [OUTSIDE STACKING SOLUTION]

**Proposed rule (ballot 1, amending TCP § "Completion State in the PR Flow" point 3):** "A dependent unit may be worked on a branch cut from the prior unit's open PR head. Its PR opens only after that unit merges, against `main`, with its head rebased onto the unit's squash commit. No PR is based on an unmerged branch, and the `Stacked-on:` exception is removed."

**What it solves.** Work goes on during the wait. Every PR's checks still run against `main`, so stacking adds no unmeasured tree. Removing the exception means the rule takes a sentence out of the law. The one stack on record (#831 on #825, both `fix/` branches) could not happen under it.

**What it costs.** If Peter asks for changes on the base, the dependent work must be rebased or redone. It also builds on code Peter has not accepted (Sparky's point). The wasted work falls on the agent, not on what ships, but it may push Peter to accept the base so the work is not lost.

**What it does not solve.** `strict: false` still lets any PR merge after `main` has moved (*verified*, branch-protection API). That is ballot 2's precondition. The dependent PR still waits for Peter's merge.

**Is A worth solving?** On the record, barely. I took the last 30 merged unit PRs (#124 to #781: specs 125-B, 127, 123 and 129).
- From PR open or last push to merge, the median was **10 minutes**, which is mostly CI time.
- Only two waited 2 hours or more: #774 (6 hours) and #160 (34 hours). In neither case did the next unit sit idle. #775 began 6.6 hours before #774 merged, and #167 began 73 hours after #160 merged.
- **No dependent unit was found waiting on Peter** (*verified*, `gh` commit and merge times. Rebases can rewrite commit times. Which units depend on which is *unverified*: I did not parse `tasks.md`).

A grows only if "continue" runs between Peter's sittings, and that is a forecast (*unverified*). If ballot 1 adds no stacking text, I accept "no rule" on this count.
````

