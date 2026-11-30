# Inbound to Spec 131: seat merges, dormant until Peter arms them — delegation ballot 2 of 2, carried whole (2026-11-30)

**Author**: Thurgood (drafter of the ballot carried here; formalizer of Spec 131)

> **Carry record (2026-11-30, Thurgood).** Peter, received 2026-11-30T13:53:24Z (the orchestrator's `date -u` at receipt), to the team's recommendation that this ballot be carried into Spec 131: "Proceed as the team has recommended — includes (a) if I understand correctly." The orchestrator's Reading of that answer, quoted from its record (carried whole in § 12 below): "**#901 carried into 131**: its whole text moved into 131 as an inbound, a CARRIED stub at its ballot path (Spec 128 precedent); #900 corrects only the sites that would read false; the seat-merge scope stays `proposed`. § 2's merging sentence is Peter's to correct at ratification." The recommendation came from the clean-end consult, Stacy's and mine in two rounds, spliced in ballot `2026-11-29-delegation-decision-classes` § 12. It changes Peter's approval of two ballots (2026-11-29T14:52:02Z, "I approve."), and he was told so when he answered.
>
> **This file is the ballot draft, moved whole** from `.kiro/docs/ballots/2026-11-29-seat-merges-dormant.md` (its last revision R3, `abed5347f`), by `git mv`. Nothing in it is summarised. The old path keeps a stub that points here, because register row `delegation-classes`, which ballot `2026-11-29-delegation-decision-classes` (Item 14) adds, names the ballot by that path.
>
> **It is context for 131, never an obligation and never direction** (Process-Spec-Planning § "Handoff Notes"). It decides nothing for 131. **It was not ratified and not rejected.** Its forks F-1 and F-2 (§ 8) are carried open, as questions for 131's rounds; nothing Peter ruled about merging is lost, because his words are in § 1 and § 12 here and in ballot 1 § 13.
>
> **What 131 reads it for.** Whether seat merges belong in 131's delegation (131's F-2, "Trust, but verify"), and in what form: the five preconditions (§ 3) as checks that can be confirmed without asking their builder; the arming act (§ 4); the merge-class widening rule, checked against ballot 1's Item 16 (§ 4); the surviving counter-arguments (§ 7); and the four items § 10 could not place. Until 131 decides, Peter merges every PR, as today.
>
> Below this point the text is the ballot as it stood at R3. The only changes are the title line above, this block, the Status line, the two fork headings in § 8 and the rulings log in § 12, each marked with this carry date.

# Ballot Measure (carried): seat merges, dormant until Peter arms them — delegation ballot 2 of 2

**Date**: 2026-11-29 (drafted from 2026-11-29T15:11:07Z, `date -u`; **R2 from 2026-11-29T17:03:27Z**: the rulings log committed, seat merges recorded as `proposed` in the register, and ballot 1's R2, `34d9b03cf`, read through; **R3 from 2026-11-30T03:33:16Z**: § 4 checked against Peter's class option, which ballot 1 Item 16 adopts, and the rulings log re-carried)
**Drafted by**: Thurgood (Civitas steward; owner of Task-Completion-Protocol, Core Goals and Process-Development-Workflow; holder of the CI regime's standing test-lane scope and of `merge-hold.yml`'s bounded-fix scope; owner of `tools/agent-generator/verify-gate-registration.sh`).
**Status**: **CARRIED into Spec 131 (2026-11-30, Peter)**. Not ratified and not rejected; no fork of this ballot is ruled. *(Carried 2026-11-30; the carry record above. The Status line at R3, `DRAFT — dormant`, is at `abed5347f`.)*
**Armed**: not armed.
**Read at**: `origin/main` `ff0d3ff67` for every line number and before-text below. Branch protection read through the API at 2026-11-29T14:57:34Z: `strict: false`, 21 required contexts, `merge-hold` not among them, 0 approvals required, admins enforced.
**Owner**: Thurgood.
**Required reviewer**: **Stacy**, mandate: **attack each precondition's check** — can she confirm it without asking its builder? She writes the confirmation record that arming rests on (§ 4).
**Consulted**: the same two rounds and the stacking round as ballot 1 (`2026-11-29-delegation-decision-classes.md` § 12, where all twenty-one answers are spliced); the cross-reads and the stacking round, on which this ballot rests, are spliced again in § 11. One-line reads, on merging only: every seat and the outside reader — no seat merge before a required classifier exists that compares packed bytes at base and head and fails on governance, grant, ruling, pin and allow-list files (cross item 2, all nine); `merge-hold` required, `strict` on and a named reader for red push runs (all nine); a merge record naming the merging seat (Stacy, Ada, Lina, the outside reader); replace the 10-24 condition per class (Thurgood, Stacy, Data, Kenya, the outside reader, Ada, Lina, Sparky; Leonardo keeps it as the bar for widening into shipped code); Data and Kenya can live with one declared level of stacking merged base-first, Ada if the base's packed bytes are unchanged, Sparky for non-shipping units only, Stacy and the outside reader not under `strict: false`.
**Class**: LAW. It changes merge authority, which is Peter's.
**Vehicle**: Spec 131's F-2, "Trust, but verify" (`.kiro/specs/131-governance-simplification/design-outline.md` § 5), whose line "**Merge-on-green comes later**, after the compile lane and fixture are green for N releases, with consumer-facing surfaces excluded" this ballot replaces, by Peter's approval (§ 1). It is not the autonomy dial; ballot 1 is.
**Amends, at ratification (Part A)**: the charter of the seat F-2 names as reader of red push runs (one duty line); the write scope of the seat F-2 names as owner of the classifier and the merge tool; `.kiro/specs/131-governance-simplification/design-outline.md` § 5 (a dated pointer, record-only); two issue records filed under README rule 10; `governance/classification-map.md` row `delegation-classes`, its seat-merge scope (a history line, site A5) (§ 5).
**Amends, at arming (Part B)**: `.kiro/steering/Task-Completion-Protocol.md` § "The Merge Rule" L127, § "Completion State in the PR Flow" L77, L80 and L89, the two parent sequences' step 6 (L51, L61), § "Coherent Units" L101 and § "Key Rules" L154; `.kiro/steering/core-goals.md` L41; `governance/Process-Development-Workflow.md` L82; `governance/classification-map.md` row `delegation-classes`, its seat-merge scope `proposed` → `armed` (site B10).
**Does not amend**: the governance carve-out (TCP L129: "PRs touching governance law … stay Peter-merged"); "Agents NEVER merge their own PRs"; the Emergency Procedure. Every PR the classifier does not pass stays Peter's to merge.
**Unit**: a standalone record-first ballot. Both parts touch governance paths, so **Peter merges each part's PR**.

> ## Conflict of interest, stated first
>
> F-2 asks who builds and owns the classifier and the merge tool and who reads red push runs. My recommendation names me for the instruments, which widens my write scope; "who owns what" is Peter's class under ballot 1. I also own `verify-gate-registration.sh`, the file whose count changes. The builder of an instrument never confirms it: Stacy specifies the falsification fixtures and writes the confirmation record (§ 4), as she did for `completion-criteria-parity`'s flip (register row, 2026-10-03 entry).

---

## 1. Authority (Peter's words, verbatim, with receipt times)

Source: the orchestrator's records `consults-2026-11-27/answers-865-866/peter-role-direction-draft.md` (sha256 `26ed2e4a656e5be6…` at R2; `061e0bf9…` at the first draft, before its last two sections were added) and `peter-896-forks.md` (`924f0076da663eb1…` at R3; `5265d1429742d27a…` at R2), **both carried whole in § 12**, so that this ballot rests on no uncommitted file (Stacy, `stacy-three-challenges.md` item 3). Receipt times are the orchestrator's `date -u` at receipt.

- **Merging, first answer** (received before 2026-11-29T00:10:07Z; exact time not taken), to "Should merging change too? Today you merge every PR. One option is that agents merge on green for technical units, while governance changes stay yours.": "Agreed."
- **2026-11-29T00:13:09Z**, quoting "Or wait for what the seats say about how trustworthy today's checks are?": "Wait for the seats, please". The 10-24 condition was held for the consult.
- **2026-11-29T14:41:31Z**, to "Ballot 2 switches on by Peter's dated word once Stacy confirms all five preconditions (merge-hold required; strict on; a named seat reads failed push runs; a required classifier check on packed bytes plus ruling, grant, pin, allow-list and expected-list or self-test files; a record of which seat merged each PR): yes or no?": "Re: 2, Yes."
- **2026-11-29T14:52:02Z**, quoting "Stacy's rule in ballot 1 and Thurgood's in ballot 2, or a different combination?": "I approve." So Thurgood's stacking rule is a freedom that arms with this ballot.
- **2026-11-29T14:52:02Z**, quoting "points 1–7 of the delegation brief and the order": "I approve." The orchestrator's reading, for this ballot: two ballots; the five preconditions; **the 10-24 condition replaced — a classifier for the class that ships nothing, and per-class coverage before widening into shipped code**.
- **2026-11-29T16:33:43Z**, #896 F-3 point 4, "Agreed.": "A register row in `governance/classification-map.md` records the delegated classes with their evidence and dated widenings and narrowings. Seat merges are recorded as `proposed`, not `dormant`." Ballot 1 item 14 adds the row, with this ballot's seat-merge scope at `proposed`; this ballot moves that scope (sites A5 and B10).
- **2026-11-30T03:23:35Z**, adopting the class option "every rule that widens agent freedom states which outside-the-model detector its evidence comes from, and treats a zero with no detector as no evidence.": "Let's also go with the class option." Its placement is ballot 1 Item 16, a ballots README bullet; this ballot is checked against it (§ 4).
- **The condition replaced** (Peter, 2026-10-24, Spec 131 F-2, as the outline records it): "Merge-on-green comes later, after the compile lane and fixture are green for N releases, with consumer-facing surfaces excluded."

**What is approved and what is not.** Peter approved the five preconditions, arming by his dated word after Stacy's confirmation, the replacement of the 10-24 condition, and Thurgood's stacking rule in this ballot. He has not read this text. The checks that make each precondition verifiable (§ 3), the classifier's minimum exclusions, the merge tool, and the two-part structure are this draft's, marked *(drafting)* where they first appear.

## 2. What arming switches on

The statement's own words (ballot 1 § 2, "Merging", rewritten at ballot 1's R2, for Peter to read there): "I merge every PR until a second ballot is switched on, and I switch it on only by my dated word, once Stacy confirms that its five preconditions are in place. It lets an agent merge another agent's PR when the PR changes nothing we ship and touches nothing that carries authority: no ruling, grant, pin, allow-list, expected list or governance file. After that, merges into code we ship are opened up class by class, and each class only when a required check covers what could go wrong with it."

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

**Checked against the class option** (ballot 1 Item 16, adopted by Peter 2026-11-30T03:23:35Z; R3). This ballot widens agent freedom twice: arming, and each later class into shipped code. **Both comply as written; no text changes.**
- **Arming** rests on Stacy's confirmation record, and each of its five sections pastes a detector outside the model: the branch-protection API's output (P1, P2, P4), `verify-gate-registration.sh`'s result (P1, P4), a fixture run's URL (P4), the merge tool's dry-run output (P5) and `gh run list`'s output (P3). The eligible class is defined by packed bytes and an exclusion list, both computed.
- **Each later class** arms by its own ballot naming "the required checks that measure its risk" and "the number of releases those checks have run required and clean". A required check is a detector outside the model. A class with no such check has no evidence to cite: the consults' own examples say no iOS context is required and no browser lane exists.
- **One reading, stated**: "run required and clean" could count a release in which the check ran but never over the class's changes, which is a zero with no detector. Item 16 already treats that as no evidence, and it binds the later ballot as it is drafted. Adding "over that class's changes" here would say it twice, so I have not.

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

**Site A5 — the register's seat-merge scope** (EXECUTION; #896 F-3 point 4). Ballot 1 item 14 creates row `delegation-classes` with a scope for seat merges at `check_state: proposed`. At this ballot's ratification the row gains one history line:

````markdown
  - { date: <ratification date>, change: "seat-merge scope: ballot 2026-11-29-seat-merges-dormant RATIFIED, Part A applied; check_state stays proposed, not dormant (no check exists, and dormant means an armed check that selects nothing). Arms only by Peter's dated word after Stacy's confirmation record (the ballot's § 4)", by: thurgood }
````

If ballot 1's item 14 has not been applied when this ballot ratifies, Part A adds the row as ballot 1 item 14 writes it, with only the seat-merge scope, and ballot 1's application adds the other scope. The history line is the row's pointer (README § "Conventions", "Where the pointer is owed").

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
7. **[MANUAL]** **Merge = completion**: Peter merges on green, or, for DesignerPunk's own seats, another seat under Task-Completion-Protocol § "The Merge Rule" — the merge accepts the work into `main` (no separate GitHub verification step; the merged PR is the verification). Release analysis runs post-merge on `main`. *(amended <arming date> by ballot 2026-11-29-seat-merges-dormant site B9; prior text at `ff0d3ff67`)*
````

**Site B10 — the register's seat-merge scope arms.** In row `delegation-classes`, the seat-merge scope's `check_state: proposed` becomes `armed`, and the row gains a history line naming the `**Armed**:` line's words, Stacy's confirmation record by path and SHA, and the branch-protection read showing `seat-merge-eligible` and `merge-hold` required. Each later class of shipped code that opens is a new scope entry on the row, by its own ballot (§ 4).

**Site B9, scoped at R2.** `governance/` ships raw to adopters (ballot 1 item 12), and an adopter's repository has no seat-merge rule. So B9's after-text reads "Peter merges on green, or, for DesignerPunk's own seats, another seat under Task-Completion-Protocol § "The Merge Rule"". This applies ballot 1's F-5 point 3 rule (Peter, 2026-11-29T16:42:49Z, "Re: 1, Yes.") to the same kind of line; it is my reading of that rule for this site, for Peter's read.

**At application of Part B**: operative-set items for each changed unit; Stacy re-confirms and re-signs; the consumer profile follows ballot 1's F-1 ruling (under (a), adopters' rendering is unchanged: an adopter's repository has no `seat-merge-eligible` check); regenerate; straggler sweep `git grep -n -E "Peter merges|merges on green|during bake-in" -- .kiro/steering governance canonical/agents canonical/profiles/consumer .kiro/hooks`; `rebuild_index`.

## 7. Net reduction, and what survives

**What it removes, at arming**: Peter's merge act on every eligible PR; "during bake-in" (L127); the 10-24 condition as the gate on all seat merging (replaced by the classifier now and per-class ballots later); Peter's notification as the only reach of a red push run, replaced by a named reader.

**What it adds**: one classifier and its workflow, one merge tool, two required contexts (`merge-hold` promoted, `seat-merge-eligible` new), `EXPECTED_CONTEXTS` +2, a charter duty, a write-scope entry, two records, a register history line at ratification and a scope change at arming, and about 285 words of always-loaded text at arming (about 267 in TCP — § 2's rule and Sites B1–B7 — and 17 in Core Goals; counted with `wc -w` over the before and after blocks, B4 and B6 estimated).

**The overlap list owed at arming** (the convention #896 item 8 adds, Peter's F-3 point 1). Part B is an always-loaded change, so its arming PR carries the list, measured then, because Part B's before-texts are ballot 1's after-texts and only exist once ballot 1 applies. Its terms are fixed now: `Peter merges|merges on green|merge-on-green|during bake-in|Merged-by|Seat merge|Stacked-on|stack`. A first read at `ff0d3ff67`: the "Peter merges" and "merges on green" hits are this ballot's sites B1–B9 (**replaced**) and TCP L128–L129, the delegation rule and the governance carve-out (**kept**: this ballot is the recorded rule L128 asks for, and the carve-out stands); `Stacked-on` hits TCP L77 and L101 (**replaced**, B5 and B6). The per-seat net is stated at arming.

**The honest reading.** This ballot adds machinery. It passes Peter's layer test only if the merges it takes off him are worth more than the checks it adds, and the seats who counted say the first class is small (§ 2). Its larger effect is that it makes the five checks exist, and three of them (`merge-hold` required, `strict`, a push-run reader) protect Peter's own merges as well.

**Counter-argument, fold-back applied.** *Folded in*: the classifier is a check, not the author's say-so (Thurgood R1); it decides "consumer-facing" by packed bytes, not by a path list (Stacy R1; `src/generators/**` writes `dist/` without being in `files`); it fails on the records that carry authority (the outside R1's count: about 60 of the last 100 PRs touched neither a governance nor a consumer path, among them #844, #845, #853, #861, #867 and #894); it never blocks Peter's own PRs. **What survives**:
1. **One credential.** Author and merger are both `3fn` (Stacy V1). "A seat other than the author" and `Merged-by:` are agents' claims; the platform cannot tell them apart. Peter gives up his one platform-fact act, the merge, for a class where the evidence that another seat merged is what a seat wrote.
2. **One model family.** The second seat adds no independent judgement (Ada, Lina, Leonardo, Sparky, Kenya R1). Its value is that no author merges its own PR, and that rests on survivor 1.
3. **Small value.** The eligible set is mostly tests and scripts (§ 2), so the merges saved may not repay the checks built. Three of the five checks are worth having for Peter's merges anyway; the classifier and the merge tool are not.

## 8. Forks for Peter

**F-1 — one act or two.** *(Carried open into Spec 131, 2026-11-30.)*
- **(i) Two acts** *(recommended)*: ratify this text now, which applies Part A and authorizes the builds under their grants; arm later, by a second dated word after Stacy's record. Law docs never carry a dormant clause, because Part B applies only at arming.
- **(ii) One act**: the ballot stays DRAFT until the preconditions exist; ratification is arming. The builds then rest on grants and Peter's 14:41:31Z "Yes" alone, and P3's charter duty and the instruments' owner need a ballot of their own first.
- *Surviving counter to (i)*: a ratified text freezes the classifier's design before it exists (Leonardo cross item 1). The answer offered: a design change before arming is an amendment to this ballot, read by Stacy, not a silent change.

**F-2 — who builds and owns the classifier and the merge tool, and who reads red push runs.** *(Carried open into Spec 131, 2026-11-30. "Who owns what" stays Peter's.)* "Who owns what" is Peter's (ballot 1).
- **(a) Thurgood for all three** *(recommended, with the conflict stated at the top)*: he owns the CI regime's test lanes, `merge-hold.yml`'s fixes, `verify-gate-registration.sh`, the completion tooling and `stability.ts`'s demotion reads; Stacy stays the independent confirmer.
- **(b) Thurgood for the instruments; the push-run read split by lane**: Data for the Android harness contexts, Kenya for iOS, Thurgood for the rest. It follows existing lane ownership; it makes three readers to keep current.
- **(c) Stacy reads red push runs.** She is independent of every builder; it adds a standing read to the seat that already carries the most counts.

---

## 9. Census (README § "Conventions", "Instrument census")

- **Part A and Part B** `**Census**: exempt — (1) the instrument does not exist at ff0d3ff67: seat-merge-eligible and seat-merge.sh are built under P4 and P5; ran: none; count: no count`
- **Site B9** `**Census**: not in scope — governance-examples (scripts/governance-examples/check.ts --census) — Process-Development-Workflow is its ordinary input; no rule changes; the new text names no token, tag or path the before-text does not; the Part B PR pastes the --census line for the doc, at 0 failing`
- **P1** `**Census**: not in scope — merge-hold (scripts/completion-claims/merge-hold.ts) — promotion changes whether the check is required, not what it decides; its grammar and code are unchanged`

## 10. What could not be placed without stretching Peter's words

*R2: these four stay as they are. The brief for the joint pass asked only that this ballot's F-1 and F-2 stay open, which they do (§ 8).*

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

---

## 12. Rulings (Peter), carried whole

**Source.** The orchestrator's two records, carried below byte for byte inside four-backtick fences (Stacy, `stacy-three-challenges.md` item 3; #895 § 13's practice). Receipt times are the orchestrator's `date -u` at receipt. In each record, only quoted words are Peter's; the framing of each question and the "Reading" lines are the orchestrator's, as the records mark them. The first record's "Revised statement" section is the orchestrator's wording; ballot 1 § 2 does not carry it, and this ballot quotes ballot 1's R2 statement instead (§ 2). Since R2 the second record has eleven more sections, the same bytes as ballot 1 § 13 and #896 § 19 carry. *(Carried 2026-11-30: the second record is re-carried as it stands after its four 2026-11-30 afternoon sections were added, among them the answer that carries this ballot; sha256 `51dcdd9dceee11db2bc4cc0b2f21393e298e958a141eaba27aa733fcb11c026d`, `924f0076…` at R3.)*

#### `peter-role-direction-draft.md` (`26ed2e4a656e5be6…`)

sha256 `26ed2e4a656e5be6e86c12ea121ebc4478bb714aab8baaea8595ae9b88d2767c`

````markdown
# Peter's role and agent autonomy: a draft for Peter to correct

**Status**: DRAFT by the orchestrator, for Peter to correct. It is not a ruling, a record or law. Only Peter's own corrected words count.

## Peter's words (verbatim)

Received before 2026-11-28T23:17:24Z; the exact receipt time was not taken. The orchestrator corrected one typo ("workout" → "work out"), marked [sic-corrected]:

> I'd actually like to work out [sic-corrected] the conflict between "keep the work going" and "stop and wait". Shall we discuss?

> Well, part of this is recognition that we're getting out of my technical expertise. I initially started this project under the ideal of Human-AI collaboration, and I took a leader role at the start was necessary for a number of reasons. In recognizing that, we have to refine our relationship and my role to some degree.
> We have to evolve where you and the other agents can make more technical decisions independently. You need freedom to execute within a well-framed, well-informed, planned goal. We need to proactively communicate when optimal solutions present themselves, and challenges are exceeding expectations.

Received 2026-11-28T23:17:24Z: "Draft it for me to correct, please"

---

## Draft statement (the orchestrator's words, written in Peter's voice for him to correct)

**Direction.** I started DesignerPunk as a Human-AI collaboration, and early on I led closely because I had to. The work has now moved past my technical expertise, so my role changes. I set the goal and the values. The agents make the technical decisions inside that goal, and they tell me early when something better turns up or when something is costing more than we expected.

**What I decide.**
- The goal: what we are building, for whom, and how we will know it worked.
- Values and identity: what DesignerPunk is, and how we work together.
- Who carries a new burden: adopters, designers, my own time.
- Anything hard to undo, and anything that changes the goal.

**What the agents decide.** Technical choices that:
- sit inside a goal I have approved;
- can be undone;
- are confirmed by checks that no model writes, such as CI, rehearsals and the harness, not by agents agreeing with each other.

The seat that owns the surface decides. Where two seats disagree, the decision comes to me.

**When the agents come to me without waiting to be asked.**
- **An opportunity**: a better solution than the plan, and with what it would cost to switch. Or an agent needs to deviate [sic-corrected: "deliniate"] from the planned goal or technical requirements of a spec.
  - *Split (orchestrator's proposal; Peter answered "Yes to all, please" at 2026-11-29T00:10:07Z):* a change to the goal, the outcome or a burden comes to me before it is made. A change to a spec's technical requirements is decided by the spec's owner and the affected seats, written down, and reported in that unit's report. It comes to me only if it also changes the goal or a burden.
- **An overrun**: cost, time or scope past what we expected, a check we cannot satisfy

**How I stay informed.** I review outcomes after the fact, not every decision before it. That means the claims passes, a short report per unit, and anything flagged by the triggers above.

**What this replaces.** Today, technical forks come to me one at a time, and I mostly answer "as recommended". Under this direction they are settled by the owning seat, written down, and open to my review afterwards.

**What does not change.** Authority is a record: a new freedom is written down before anyone uses it. I can narrow any autonomy at any time. The agents stay candid with me, and that includes saying when they think I am wrong.

## A scenario (draft)

A seat is partway through a planned unit and finds a technical choice the plan did not name, such as which trigger a record uses or how to split a file. Today the choice waits for my next sitting. Under this direction, the seat makes the call, writes down why, and carries on. If the choice changes the goal, pushes a new burden onto adopters, or costs more than planned, the seat raises it with me straight away instead.

## How we will know it worked (draft)

- Fewer forks reach me, and the ones that do are mine: intent, values, burden, the goal.
- Work stops waiting on my sittings for technical calls.
- A review after the fact turns up no technical decision I would have reversed. If it does, autonomy narrows for that class of decision.

## Questions for Peter

1. Does the list of what you decide match what you mean? Is anything missing, or anything there you would rather hand off? "I've made a few edits for your review."
2. Should merging change too? Today you merge every PR. One option is that agents merge on green for technical units, while governance changes stay yours. "Agreed."
3. Stop-and-wait. Is the change you want "agents carry on to the next step of an approved plan unless a trigger fires", or something narrower? "I think that works."
4. Where should this live: as the framing for Spec 131 (governance simplification), or as its own ballot sooner? Is there anything in 131 that can inform this thinking? I'm thinking we could potentially take aim at this scope of work from it, or potentially do the whole thing now. Honest thoughts?

## Peter's answers to the orchestrator's follow-up (verbatim)

Received before 2026-11-29T00:10:07Z (exact receipt time not taken): Peter edited the draft in place. He added to the opportunity trigger "Or an agent needs to deliniate from the planned goal or technical requirements of a spec." and removed "or" from the overrun line. He answered question 1 "I've made a few edits for your review.", question 2 "Agreed.", question 3 "I think that works." and question 4 "Is there anything in 131 that can inform this thinking? I'm thinking we could potentially take aim at this scope of work from it, or potentially do the whole thing now. Honest thoughts?"

The orchestrator then asked three questions:
1. Is "deliniate" meant as "deviate", and does Peter want the goal-versus-technical split?
2. Does "Agreed" on merging replace his 2026-10-24 condition ("Merge-on-green comes later, after the compile lane and fixture are green for N releases, with consumer-facing surfaces excluded"), or keep it?
3. Should the orchestrator run the consult on option (b), the delegation slice carved out of 131 now, and include the #895 question?

Peter, received 2026-11-29T00:10:07Z: "Yes to all, please"

Reading: question 1 is a yes. Question 3 is a yes. **Question 2 is not answered.** It asked him to choose between replacing and keeping the condition, and "yes" picks neither. It has been put back to him.

Peter, received 2026-11-29T00:13:09Z, quoting the orchestrator's option "Or wait for what the seats say about how trustworthy today's checks are?": "Wait for the seats, please". Question 2 (the 10-24 merge condition) is held for the consult results.

## Delegation brief: Peter's answers (verbatim)

Before these answers, the orchestrator corrected its delegation brief: Thurgood moved to "no stacking" in his cross-read (`thurgood-delegation-cross.md` point 4), so no reader's final position holds stacking. The brief had said Thurgood was for one level.

The orchestrator asked:
1. Stacking: write its conditions into ballot 2 as a later step, or run a three-reader solution round (Thurgood, Stacy, the outside reader)?
2. Ballot 2 switches on by Peter's dated word once Stacy confirms all five preconditions (merge-hold required; strict on; a named seat reads failed push runs; a required classifier check on packed bytes plus ruling, grant, pin, allow-list and expected-list or self-test files; a record of which seat merged each PR): yes or no?
3. Does Peter's stop-and-wait question count as the autonomy dial's "first recorded stop-and-wait friction incident under armed gates in any session" (`.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md`)?

Peter, received 2026-11-29T14:41:31Z:
> Re: 1, Run the three-reader solution round on stacking.
> Re: 2, Yes.
> Re: 3, Yes.

Reading:
- 1: the round runs; brief `stacking-solution-round-brief.md`.
- 2: ballot 2 arms only by Peter's dated word, after Stacy confirms all five preconditions in place. Arming is not automatic.
- 3: the dial's trigger has fired. Ballot 1 is drafted as Peter's election of the dial. The record is Thurgood's, so Thurgood appends the dated incident line and closes it with ballot 1 (one ruling, one record: Thurgood files).
- Still unanswered: points 1–7 of the delegation brief as a whole, and the order (#895 first, then ballot 1 and #896 together). Stacking is now pending the round, so point 4 is not settled.

## Stacking round and the delegation brief: Peter's approvals (verbatim)

The orchestrator presented the stacking solution round (`*-stacking-solution.md`) and asked:
1. "Stacy's rule in ballot 1 and Thurgood's in ballot 2, or a different combination?"
   - Stacy's rule: at a unit's end the session reports, then starts any unit of the merged `tasks.md` whose declared dependencies have all merged, branching from `main`; if none is ready, it stops; units declare dependencies at the tasks round; chain order alone is not a dependency.
   - Thurgood's rule: while `strict: true`, a unit may branch from one open unit PR with `Stacked-on: #<PR>`, one level only; the stacked PR merges after its base, from a head updated from `main`, required checks green at that head.
2. When nothing is ready: stop (Stacy) or work ahead without opening a PR (outside reader)?

Still open from earlier: "points 1–7 of the delegation brief and the order".

Peter, received 2026-11-29T14:52:02Z, quoting question 1: "I approve."
Peter, received 2026-11-29T14:52:02Z, quoting "points 1–7 of the delegation brief and the order": "I approve."

Reading:
- Stacy's rule goes in ballot 1; Thurgood's goes in ballot 2 as a freedom that arms with ballot 2 (`strict` is one of its preconditions).
- Points 1–7 approved: two ballots; the five preconditions; the 10-24 condition replaced (classifier for non-shipping; per-class coverage before widening into shipped code); point 4 as refined by the stacking ruling above; the corrections to "What I decide"; the new success measures; ballot 1 as the dial election under 131's F-2.
- Order approved: #895 first, then ballot 1 and #896 together, with #896's proactive and Empowering lines re-pointed at ballot 1.
- **Not answered: question 2** (stop, or work ahead without opening a PR). Carried as a fork into ballot 1's draft.
- The revised statement below is new wording. Peter's approval covers the points, not this text; he reads the text in ballot 1 before ratifying.

## Revised statement (the orchestrator's fold of the approved points; new text for Peter to read)

**Direction.** I started DesignerPunk as a Human-AI collaboration, and early on I led closely because I had to. The work has now moved past my technical expertise, so my role changes. I set the goal and the values. The agents make the technical decisions inside that goal, and they tell me early when something better turns up or when something is costing more than we expected.

**What I decide.**
- The goal: what we are building, for whom, and how we will know it worked.
- Values and identity: what DesignerPunk is, and how we work together.
- Who carries a new burden: adopters, designers, my own time. For example: platform minimums, support claims, what an adopter can install, and what an adopter's agents will recommend.
- Design direction.
- Creating tokens, and renaming or removing any published name: tokens, components, props, tag names.
- Removing or weakening a check that runs the real artifact, including its expected lists and self-tests.
- Merge authority and the agent model.
- Who owns what, and any change to a seat's scope or grants.
- Anything hard to undo, judged at the release, not in git, and anything that changes the goal.

**What the agents decide.** Technical choices that:
- sit inside a goal I have approved;
- can be undone: a change that leaves the published package's bytes unchanged can; anything else is judged at the release;
- are confirmed by checks that run, not by an agent's word: CI, rehearsals and the harness, not agents agreeing with each other.

The seat that owns the surface decides. Where two seats disagree, the decision comes to me.

**When the agents come to me without waiting to be asked.**
- **An opportunity**: a better solution than the plan, and what it would cost to switch.
- **A deviation**: a change to the goal, the outcome or a burden comes to me before it is made. A change to a spec's technical requirements is decided by the spec's owner and the affected seats, written down, and reported in that unit's report. It comes to me only if it also changes the goal or a burden.
- **An overrun**: cost, time or scope past what we expected, or a check we cannot satisfy.

**Keeping the work going.** Inside an approved plan, a seat carries on to the next step unless a trigger fires. At a unit's end it writes the unit report, then starts any unit of the plan whose declared dependencies have all merged, branching from `main`. A unit's place in the list is not a dependency. [FORK, not ruled: if no unit is ready, the seat stops / works ahead without opening a PR.]

**Merging.** Until a second ballot switches on, I merge every PR. That ballot lets a seat other than the author merge a PR that changes nothing shipped and touches no ruling, grant, pin, allow-list, expected list or governance file. It switches on only by my dated word, after Stacy confirms its five preconditions are in place. Merging into shipped code opens one class at a time, once a required check covers that class's risk.

**How I stay informed.** I review outcomes after the fact, not every decision before it: the claims passes, a short report per unit, and anything flagged by the triggers above.

**How we will know it worked.**
- Reverts, rehearsal findings and first-real-app findings traced to a delegated decision, counted.
- Plan deviations with no written decision, counted.
- My own blind sample of delegated decisions, asking one thing: was this decision one of mine? It is kept apart from Stacy's counts.
- The number of forks that reach me is reported as a cost figure only, never as a success measure.

**What this replaces.** Today, technical forks come to me one at a time, and I mostly answer "as recommended". Under this direction they are settled by the owning seat, written down, and open to my review afterwards.

**What does not change.** Authority is a record: a new freedom is written down before anyone uses it. I can narrow any autonomy at any time. The agents stay candid with me, and that includes saying when they think I am wrong.

**The counter-argument restated at this election (Req 15.2):** "premature at solo scale". One human and agents of one model family; freedom added before the checks exist risks mistakes nobody catches. Ballot 2 staying off until its checks exist answers this for merging, not for ballot 1's decisions.

## The "nothing ready" fork: Peter's ruling (verbatim)

The orchestrator asked: when no unit is ready at a unit's end, (a) stop (Stacy), or (b) work ahead on a branch without opening a PR (the outside reader, which also removes the `Stacked-on:` exception)?

Peter, received 2026-11-29T14:58:44Z: "(a) stop"

Reading: ballot 1's "Keeping the work going" closes with "If no unit is ready, the seat stops." The `Stacked-on:` exception in TCP point 3 stays as it is until ballot 2 arms Thurgood's rule. The fork in the revised statement above is settled as (a).

## After the Humorphism essays: Peter's answer (verbatim)

The orchestrator asked:
1. Run three challenges from the essays past Thurgood and Stacy for ballot 1: seats propose widening a class with evidence; one place to see the trust record; Peter can inspect the orchestrator's memory notes about him.
2. Bring #896 F-3 next, with the class option "always-loaded text absorbs or replaces what it overlaps, in the same change, with the net stated".
3. Would Peter like to see the orchestrator's memory notes about him?

Peter, received 2026-11-29T16:14:02Z: "Yes to all three, please"

Reading: the consult runs, and the class option is added to it, since it touches Thurgood's surface. F-3 comes after the consult. The memory notes are shown to Peter.

## Memory notes: Peter's answers (verbatim), received 2026-11-29T16:33:43Z

- To "You may want it cut down to a one-line pointer, or removed" (the new-job note): "Let's cut it." The orchestrator reads this as remove, and said so to Peter. A one-line pointer can be added back on his word.
- To "Is 'bursty, with long gaps' still true?" (the NYC note): "Still true."
````

#### `peter-896-forks.md` (`51dcdd9dceee11db…`)

sha256 `51dcdd9dceee11db2bc4cc0b2f21393e298e958a141eaba27aa733fcb11c026d`

````markdown
# Peter's answers to #896's forks (values and Humorphism ballot), verbatim with `date -u` receipt times

Ballot: `.kiro/docs/ballots/2026-11-28-values-and-humorphism.md` on `ballot/values-and-humorphism`, § 15.

- F-1: received 2026-11-28T21:48:25Z — "(A)". The orchestrator put it to him as: "(a) Recommended: at the top of Principles, beside the values. A guard sentence goes with them: write the answers down only when a decision is hard to reverse or affects a lot of people or files." The ballot's text of option (a): "In AICP, under the definitions, with the written-answer guard beside them (item 1)."
- F-2: NOT ruled. Peter asked, received 2026-11-28T21:50:00Z or earlier (the message came in alongside a background notification; the orchestrator's next `date -u` read 2026-11-28T21:53:05Z, and the exact receipt time was not taken): "I want these to be read and understood by all agents on load as they frame how the agents work together. IIRC, we framed these almost as an extension of the Human-AI Agent framework, but different. Honest thoughts?" The orchestrator answered with a revised (c): all seven traits as practice lines in AICP, scoped to people and seats. It asked Peter to confirm two points: (1) all seven as practice lines; (2) scope widened to seat-to-seat. Peter, received 2026-11-28T21:53:05Z: "Let's consult the team, please". Neither point is confirmed.
- F-2: received 2026-11-29T15:43:58Z, "Points 1–5 as written, file the record". The question put to him was "points 1–5 as written, with the Domain Respect overlap filed as a record for 131? Or change any part?" The points:
  1. All seven traits go in AICP, each as one line naming what it asks and its limit, the limit naming an existing rule. The naming-only sentence is dropped.
  2. The traits cover seat-to-seat work too, with one precedence line: where a record governs (a brief, a write scope, a signing act, stop-and-wait), the record decides what is done and the trait shapes how.
  3. Adaptive stays with work with people only.
  4. Instruments and mechanical duties are exempt.
  5. About 40 more always-loaded words.
  - The orchestrator also told him that ballot 1 (#900) re-points the Proactive and Empowering lines.
  - Reading: F-2 is ruled as points 1–5. The record of the Domain Respect overlap (Ada's, Lina's and Thurgood's charters) is filed for Spec 131's cleanup. Thurgood owns and files it, as 131's owner.
- F-7: received 2026-11-29T15:58:56Z, "Let's read them first, but two thoughts (not conditions, requirements, etc. — just thoughts) going in: 1. I don't want to mindlessly add more context to add more. All context should thoughtfully added and edited without redundancies and critical points highlighted. 2. To the "not all at once" perspective, I believe at one point we surfaced that some of the principles were already present in our existing ways of working. So my view, unless there's pushback, would be that we've all ready at least cleared that hurdle at least in-part. Honest thoughts?"
  - The question put to him: (a) caution 3 is met, or (b) the orchestrator also reads the five autonomy essays before ballot 1 ratifies.
  - Reading: F-7 is (b); the five essays are read first. Peter labels his two thoughts as not conditions. They are recorded, not ruled.
- F-3: received 2026-11-29T16:33:43Z. Peter quoted "Points 1–5 as written?" and answered "Agreed." He quoted "Core Goals: (a) a pointer, or (b) cut it?" and answered "(a)".
  - The question put to him: points 1–5, from Thurgood's and Stacy's consults (`thurgood-three-challenges.md`, `stacy-three-challenges.md`):
    1. Every always-loaded change carries an overlap list (a grep of the always-loaded set for the new text's terms, each hit marked absorbed, replaced, or kept with a reason; a missing list is a Stacy finding) and states its net words, per seat session too. The target is a stated net, not net-zero. It lives in the ballots README § "Conventions".
    2. Thurgood redrafts #896 (R3) and ballot 1 (#900) together, in one pass. He cuts the union of both seats' named overlaps, which takes the growth to about +510 to +565, and commits Peter's quoted rulings into each ballot.
    3. Ballot 1 gets one sentence: Peter can narrow any class; a seat may propose widening one, on Stacy's findings counts, never approval counts; Peter decides.
    4. A register row in `governance/classification-map.md` records the delegated classes with their evidence and dated widenings and narrowings. Seat merges are recorded as `proposed`, not `dormant`.
    5. The orchestrator's memory notes are its own practice. A memory note is never the record of a ruling.
  - The Core Goals fork: (a) replace its role line with a short pointer, keeping the change visible in an identity doc; or (b) cut it outright.
  - Reading: all five points are agreed; Core Goals is (a), a pointer.
- F-4: received 2026-11-29T16:34:55Z, "(a), please".
  - The question put to him: (a) Item 6, the charters' restatements of AICP becoming pointers, goes in this unit, applied in the joint PR with ballot 1's charter edits; or (b) separately (its own PR, or Spec 131).
  - Reading: (a).
- F-5 with ballot 1 F-1: received 2026-11-29T16:42:49Z, "Re: 1, Yes."
  - The question put to him: points 1–5, from Leonardo's, Lina's and Thurgood's `*-adopter-coupling.md`:
    1. #896 F-5 (a), shipped to adopters, with ballot 1 F-1 (a), adopters unchanged.
    2. The consumer overlay renders Empowering ("return the human's decisions as options with their costs") and Proactive ("…and stop") in their pre-ballot-1 wording.
    3. The re-pointed Framework and PDW lines that ship raw in `governance/` are scoped to "DesignerPunk's own seats". Ballot 1's adopters-unchanged claim and evidence are corrected to check `governance/` too.
    4. A check at application: no "Who Decides" pointer in `canonical/_consumer-output/`.
    5. A record is filed for a later adopter ballot, with Leonardo consulted.
- Check before the redraft: received 2026-11-29T16:42:49Z, "Re: 2, Yes". Thurgood checks whether adopters' agents load the raw `.kiro/steering` copies shipped in the package.
- F-6: received 2026-11-29T16:42:49Z, NOT ruled. Peter: "Re: 3, Leaning (c), but the the relevant agents have proposals to mitigate concerns or improve the direction they collectively agree to? A very specific instance that could be applicable is I've found the operator often starts writing spec that should have been immediately handed off to Thurgood. Extracted, I suppose my concern is ensuring that triggers for each agent to step in will be recognized.Honest thoughts?"
- F-6 follow-up: received 2026-11-29T16:44:44Z, "I agree with the class option. Also, we should run a consultation."
  - The orchestrator had proposed (c′): the pilot runs as a solution round. Each seat names up to three cited times it should have been brought in, with Peter's instance as item 1 ("the operator often starts writing spec that should have been immediately handed off to Thurgood"). For each, it proposes a recognizable trigger, mechanical where possible (for example, a check comparing a commit's `Agent:` line with the write scope of the files it touches), and a habit rule where no check can see. An outside reader checks the set, and it is filed as one record feeding 131.
  - The class option: triggers that hand work to a seat are mechanical wherever possible, with habit rules only for what no check can see.
  - Reading: the class option is agreed. F-6 is not yet ruled; a consultation on (c′) runs first.
- F-6: received 2026-11-29T16:50:06Z, "(c′) as sharpened, please".
  - The question put to him: (c′) as sharpened, from the nine `*-f6-triggers.md` answers.
    - A pilot at application. Each seat names up to three cited times it was brought in late or not at all, and proposes for each a trigger labelled mechanical, habit or none, naming the event it watches. Each seat has at most one habit rule.
    - Item 1 is Peter's instance, with its three cited cases: Spec 127's #175, #178 and #179; #276; and the 2026-11-29 "Revised statement".
    - The seats' named moments seed the pilot.
    - The `Agent:`-versus-`writeScope` check is at most advisory, feeding Stacy's claims pass. It is not the fix for Peter's case.
    - The candidate fixes for his case: the outside reader's brief-citation PR check; Thurgood's `**Draft carried**:` brief line; a Claude Code hook (unverified); and the habit rule, which the orchestrator has adopted as practice.
    - One outside cross-check; one record feeding 131 § 7.
  - Reading: F-6 is (c′) as sharpened. All of #896's forks F-1 to F-7 are now ruled.

## The joint redraft's three flagged deviations: Peter's answers (verbatim), received 2026-11-29T22:29:13Z

The orchestrator asked:
1. The traits section is +58 words, not "about 40": (a) keep it, or (b) cut it back to about 40.
2. Two trait lines changed meaning ("Earn autonomy" now rests widening on Stacy's findings counts; "Contribute without being summoned" now says "a decision that is the person's"): accept both, or keep the old wording for "Earn autonomy"?
3. Ballot 1 F-8: (a) "checks that run, never an agent's word", or (b) "checks that no model writes".

Peter: "Re: 1, (a)
Re: 2, how was this recommendation formed?
Re: 3, Could you provide me a fuller context of my words, please?"

Reading:
- 1 is ruled: (a), keep the traits section at +58 words.
- 2 is a question, not an answer. Not ruled.
- 3 is a question, not an answer. Not ruled. The orchestrator owes a correction: the phrase "checks that no model writes" was the orchestrator's wording in the first draft statement, written in Peter's voice; Peter edited that draft in two other places and left this line as it was. The orchestrator's message called it "your own words" and "your original wording", which overstated it.

## Item 2 and F-8: Peter's answers (verbatim), received 2026-11-30T03:09:38Z

The orchestrator had answered Peter's two questions: item 2's history (Ada's earlier caution, F-3 point 3, Thurgood's fold), with a suggested Ada and Stacy read; and F-8's history (the phrase was the orchestrator's first-draft wording, which Peter left as it was).

Peter: "Re: Item 2, Run it past Ada and Stacy, please.
Re: Item 3, It somehow reads awkward to me, but I'm not super confident in my view. What are your honest thoughts on something like "mechanical checks, not written assertions"?"

Reading:
- Item 2: the Ada and Stacy read runs (`item2-earn-autonomy-consult-brief.md`). Not ruled.
- F-8: a question, with a wording Peter offers tentatively. Not ruled. Peter's words are not to be carried into the ballot until he picks a wording.

## Ballot 1 F-8: Peter's ruling (verbatim), received 2026-11-30T03:11:59Z

The orchestrator offered: (a) "Mechanical checks, not an agent's claim" (recommended); (b) "Mechanical checks, not written assertions", as Peter wrote it; (c) something else. Its reasons: "assertion" already means a test check in this repo's law docs; "claim" matches what Stacy audits.

Peter, quoting "(a) "Mechanical checks, not an agent's claim" (recommended).": "Agreed."

Reading: F-8 is ruled (a). Ballot 1's law text (Item 1) and every line that carries the same phrase read "mechanical checks, not an agent's claim". F-8's fork text is also corrected to say the earlier phrase "checks that no model writes" was the orchestrator's first-draft wording, which Peter left as it was. Thurgood files it, in ballot 1. The wording of where the phrase sits around it is Thurgood's; any change of meaning beyond the swap comes back to Peter.

## Item 2 ("Earn autonomy") and its class option: Peter's ruling (verbatim), received 2026-11-30T03:23:35Z

The orchestrator presented Ada's and Stacy's converged fix (`ada-item2-cross.md`, `stacy-item2-cross.md`), within F-3 point 3:
1. A count names what it covers: the class's `**Decided**:` lines.
2. Only findings from detectors outside the model count: reverts, required checks, rehearsals and first-real-app builds.
3. A zero counts only where one of those ran over that class.
4. A claims-pass finding can narrow a class but never widen it.
5. Peter's latest release sample for the class is cited, never a gate; if it holds none, the proposal says so and Peter may draw some.
6. Peter decides, by a recorded rule.
Plus: "Contribute without being summoned" scoped, DesignerPunk's own seats to ballot 1's classes, elsewhere "anything consequential" (Ada's wording, Stacy accepts).
Options: (a) adopt the shared fix and the scoped line (recommended); (b) keep the old "Earn autonomy" line; (c) something else.
Class option: "every rule that widens agent freedom states which outside-the-model detector its evidence comes from, and treats a zero with no detector as no evidence."

Peter: "(a), please. Let's also go with the class option."

Reading:
- Item 2 is ruled (a): the shared fix, points 1–6, and the scoped "Contribute" line.
- The class option is adopted. Its placement and wording are Thurgood's; the meaning is the sentence quoted above.
- Not adopted: the orchestrator's earlier class option on term clashes in the overlap list (Peter's F-8 "Agreed." quoted option (a) only).
- Thurgood files all of these, in #896 and ballot 1 (#900); ballot 2 (#901) is checked against the class option.

## Ballot 1 F-2 (is this 131's "one delegation ballot"?): Peter's ruling (verbatim)

The orchestrator presented F-2: (a) these ballots are 131's delegation, with 131's three pieces left to its own units; (b) 131 still owes its own delegation ballot.

Peter, received 2026-11-30 (before the ruling below; exact time not taken): "My thought is to leave an inbound for 131 to evaluate if what we've accomplished with this effort satisfies the needs and requirements 131 intended, and the spec can be updated accordingly. Honest thoughts?"

The orchestrator agreed, with three adjustments, and asked: "shall I record F-2 as your third option: an inbound for 131 to judge whether these ballots meet its needs, ballot 1 worded so it doesn't claim to, and Thurgood filing the inbound, with ballot 1's application?"

Peter, received 2026-11-30T03:41:40Z: "Yes, record F-2 that way, please."

Reading:
- F-2 is ruled as a third option, (c). Ballot 1 does not claim to be, or to satisfy, Spec 131's "one delegation ballot". It cites 131's F-2 ruling as part of its authority, and names the inbound.
- Thurgood files an inbound in `.kiro/specs/131-governance-simplification/` with ballot 1's application. It reports what these ballots delegate and what they leave untouched, for 131 to judge against its own aims and update the spec accordingly. It holds context, not an obligation, and it decides nothing for 131.
- Thurgood, as 131's owner, reads this shape before ballot 1's wording changes; anything he raises comes back to Peter.

## Ballot 1 F-3 (seat disagreements): Peter's proposal and ruling (verbatim)

The orchestrator presented F-3: (a) no deadline; (b) a deadline in days; (c) no deadline, never out of sight, optionally with a solution round first.

Peter, received 2026-11-30 (before the ruling below; exact time not taken): "Here's a thought: rather than "time", what if we used "process"? What if: 1. When there's a disagreement, each agent evaluates the other's proposal to provide feedback. 2. The agents revise their proposals on the feedback they accept and share the revised proposals. 3. The agents collectively decide between the proposals. 4. If there's still disagreement, either consult another relevant agents or me.
Honest thoughts?"

The orchestrator offered four refinements:
1. Agreement picks the option but is not the evidence: the mechanical checks still confirm the result, and the record keeps both original positions.
2. Step 3 asks each agent for its final position and "can you live with theirs?", never a vote, without saying who leans which way; a swap counts as unresolved.
3. One round of steps 1–2, then step 3 or step 4.
4. Another agent is consulted for what it knows, never to break a tie; a tie comes to Peter.
And two smaller points: a disagreement over a matter in Peter's list (who owns a surface, a burden, something hard to undo) goes straight to Peter; what reaches Peter after step 4 comes with both final proposals and stays on the open list until he rules.

Peter, received 2026-11-30T04:17:18Z: "With the four refinements, please, then run Thurgood and Stacy"

Reading:
- F-3 is ruled: Peter's four-step process, with the four refinements.
- The two "smaller points" were offered in the same message but are not named in "the four refinements". They are carried as questions for the Thurgood and Stacy read and come back to Peter; they are not ruled.
- Thurgood (author) and Stacy (her counts read the record) read the shape before Thurgood writes it in.

## Ballot 1 F-3 additions, the two open points and the class option: Peter's ruling (verbatim), received 2026-11-30T04:24:41Z

The orchestrator presented Thurgood's and Stacy's converged reads (`thurgood-f3-cross.md`, `stacy-f3-cross.md`) and asked:
1. The two open points: (i) a disagreement over a matter in Peter's list, including whether a matter is in it, goes straight to Peter; (ii) what reaches Peter after step 4 arrives as an `**Open for Peter**:` line with both final proposals and stays open until he rules. Adopt both (recommended), or not.
2. The additions: a disagreement starts with a seat's written objection, and an objection left with no record is a finding; when both seats can live with the other's option the owning seat picks, and Peter picks where neither owns the surface; a committed record, each seat writing its own entries (original proposal and review of the other's, revised proposal, final position and live-with answer, outcome and confirming check; the orchestrator's briefs cited), in the spec's feedback doc for spec work and a committed file otherwise (not an issue record), cited by the `**Decided**:` line; the orchestrator relays without drafting and the owning seat is accountable; the sites (ballot 1 Item 1's sentence, one Item 11 count, Civitas-System-Overview's "Peter arbitrates" line re-pointed, Peter's statement line rewritten and marked † for him to correct at ratification; AICP and Agent-Directory unchanged). Yes, or changes.
Class option: "one bounded process with a kept record, and only what it can't settle reaches you."

Peter: "Re: 1, Adopt both
Re: 2, Yes
Let's also pursue the class option"

Reading:
- Both open points are adopted. The additions are approved as listed.
- The class option is adopted: every disagreement between agents, not only two seats over a surface, is settled by the one bounded process with a kept record, and only what it cannot settle, or what is in Peter's list, reaches him. Its placement and wording are Thurgood's; where it reaches beyond ballot 1's decision classes (for example spec feedback rounds), he names each place for Peter's ratification read.
- Peter's statement line is rewritten by Thurgood, marked †, and is Peter's to correct at ratification; Peter has not read the new wording.

## The word growth, the orchestrator as a party, and ballot 1 F-4: Peter's answers (verbatim), received 2026-11-30T04:37:29Z

The orchestrator asked:
1. "Move the disagreement steps (and possibly the widening rule) to a looked-up doc, keeping one sentence in every session: yes or no."
2. "When I'm a party: (i) another seat relays (Thurgood, unless he's the other side); (ii) both sides' entries come straight to you." (Recommended (ii).)
3. "F-4 from my last message: (a); (b); or (b) with the list from a script, plus a default number of lines or pick freely."

Peter: "Re: 1, Yes. Re: 2, (ii). Re: 3, (b) with the list from a script, plus a default number of lines or pick freely"

Reading:
- 1: the disagreement steps move to a served (looked-up) doc; one sentence stays always-loaded. **Not yet confirmed**: whether "Yes" also covers the widening rule, which the question named only as "possibly". Asked back.
- 2: ruled (ii). When the orchestrator is one side, both sides' entries go straight to Peter.
- 3: F-4 is (b) with the list produced by a script. **Not yet confirmed**: Peter repeated "a default number of lines or pick freely" without choosing between them. Asked back. The script shape goes to Stacy and Thurgood before it is written in, as the orchestrator said it would.

## The two confirmations: Peter's answers (verbatim), received 2026-11-30T04:46:06Z

The orchestrator asked:
1. "Does your "Yes" also move the 76-word widening rule, or only the disagreement steps?"
2. "(i) A default of five lines … (ii) Pick freely each time … (iii) Both: the script offers five, some drawn at random, and you can take more, fewer or others." Both seats and the orchestrator recommended (iii); the seats' shape is a seeded random draw of five (seed: S's SHA), with Peter's free picks recorded apart.

Peter: "Re: 1, rule to the looked-up doc
Re: 2, As you and the seats recommend, please"

Reading:
- 1: both move to a served (looked-up) doc: the disagreement steps and the widening rule. One sentence for each stays always-loaded, pointing there.
- 2: F-4 is (b), the list from a script, with (iii): a seeded random draw of five plus any lines Peter picks, his picks recorded apart. The number is Peter's to change at any sitting. The script's shape is Thurgood's and Stacy's converged reads (`thurgood-f4-script.md`, `stacy-f4-script.md`).

## Ballot 1 F-6 (old plans with no dependencies) and its class option: Peter's ruling (verbatim), received 2026-11-30T04:50:44Z

The orchestrator presented F-6: (a) keep Thurgood's Item 9 sentence (in a plan merged before ballot 1, every earlier unit counts as a dependency until the plan's owner says otherwise; recommended); (b) strike it, and each owner declares dependencies before the next unit of an old plan starts.
Class option: "when a new rule meets old records written without it, the default keeps the old behaviour, and the owner can opt in."

Peter: "(a), and let's address the class option"

Reading:
- F-6 is ruled (a): the Item 9 sentence stays.
- The class option is adopted. Its placement and wording are Thurgood's; the meaning is the sentence quoted above. Where it would change an existing rule's treatment of old records, he names the place for Peter's ratification read.

## Ballot 1 F-7 (the TCP history paragraph): Peter's ruling (verbatim), received 2026-11-30T04:53:04Z

The orchestrator presented F-7: (a) cut the 136-word paragraph (recommended); (b) keep it. Its view: (a) with a one-line pointer to ballot 125-A Task 1 left in place (about 10 words). Class option offered: "always-loaded docs carry the current rule plus at most a pointer to its history, never the history itself."

Peter: "Consult Thurgood, please. The two of you decide between (a) with or without the pointer"

Reading:
- F-7 is ruled (a): the paragraph is cut.
- Whether a pointer stays is delegated to Thurgood and the orchestrator, to decide together. If they disagree, under F-3 (ii) (the orchestrator as a party) both positions go to Peter.
- The class option was not addressed, so it is not adopted.

## Ballot 1 F-5: discussion, and the order consult (received 2026-11-30T13:18:22Z)

*Not a ruling. F-5 stays open.* Peter asked to have (a) and the class option expanded; asked "Was the freeze intended to start before, or as part of, 131?" (orchestrator: the record does not say; evidence both ways laid out); asked "And what's the risk of going with (c) over the recommeded (a)?"; then asked "What if we just did 131?" The orchestrator read that as putting 131 ahead of 132's first family, which changes the (x′) order Peter ruled on 2026-11-05, and proposed a blind consult. Peter, verbatim:

> "Yes, run the consult with all five seats, please"

The five seats: Thurgood, Leonardo, Stacy, Kenya, Data. Brief: `order-131-vs-132-consult-brief.md`.

**Correction (orchestrator, same day):** the "(x′) order" in the entry above is stale. Peter's 2026-11-28T03:45:37Z pivot ("Yes to 1, U2 before 132, keep 131. …") put 133's token half ahead of 132; 132's outline is settled, not a placeholder. Kenya caught it; the consult brief carries a CORRECTION section.

## The order consult's result, and the clean-end shape (received 2026-11-30T13:41:11Z)

*Not a ruling on F-5, #901 or the ratification test.* The order consult (two rounds, five seats; `order-131-vs-132-consult-brief.md`, `order-131-cross-read-brief.md`, and the ten `*-order-131-*.md` answers) converged on keeping the 2026-11-28 order. Peter then said, verbatim:

> "I think I'm trying to "have my cake and eat it, too" here. I'd like us to be able to leverage these now if possible, but I also want us to be setup for success and leave a scope of work with a clean end — even if it's only a partial scope of work that blends into another spec like 131. Honest thoughts?"

The orchestrator proposed a shape (its words, in `clean-end-consult-brief.md`). Peter, verbatim:

> "Yes, brief Thurgood and Stacy on that shape, please. Read them into the class option for consideration, too, please."

## Ballot 1 F-5, #901 carried, the clean-end shape and its class option (received 2026-11-30T13:53:24Z)

Put to Peter (orchestrator's summary, after the order consult and the clean-end consult with its cross-read; answer files `*-order-131-*.md` and `*-clean-end*.md`): (1) F-5, where the order consult converged on (a); (2) carry #901 into 131, a change to his 2026-11-29T14:52:02Z approval of two ballots; (3) the clean-end shape as the two seats settled it; (4) the class option, practised now and handed to 131. The upgrade rehearsal was named as separate and still open. Peter, verbatim:

> "Proceed as the team has recommended — includes (a) if I understand correctly."

**Reading** (orchestrator): yes, (a) is the team's recommendation. Covered, as recommended:
- **F-5 (a)**: the freeze is not in force until 131 puts it in place. The inbound ballot 1 leaves for 131 lists the law these ballots add. Native's exemption is handed to 131 as the team's principle: when the freeze applies, it exempts law that a spec already in the order (132, 133) names in its requirements or tasks; whether native's freeze starts at 132's first green or is in force with that exemption is left to 131's requirements round.
- **#901 carried into 131**: its whole text moved into 131 as an inbound, a CARRIED stub at its ballot path (Spec 128 precedent); #900 corrects only the sites that would read false; the seat-merge scope stays `proposed`. § 2's merging sentence is Peter's to correct at ratification.
- **The clean-end shape**: #896 and #900 proceed after a served-doc pass, with the remaining always-loaded delta reported as re-runnable command output against a stated net (#896 F-3 point 1); one ruling record under `.kiro/issues/` holds the scope, the end event (all three ballots terminal on `main` and the 131 inbound filed), its Trigger (131's `requirements.md`) and the stop rule (new ballots citing this stream's ids, listed at the walk, Peter decides each; exempt: #900's own narrowing and widening, CORRECTION edits, errata Peter orders, ballots Peter opens); the adopter-ballot record re-ruled to 131.
- **The class option**: practised now (this stream's ruling record is its first instance), with the rule handed to 131 in the inbound; not #900 Item 23.
- **The order consult's no-decision items**: the 2026-11-28 order stands; T-17 committed now; record-only intake lines in 131 per ratified ballot; governance sessions per unit recorded for 133 and 132's first family (an input to their tasks rounds).

**Not covered** (named to Peter as separate and open): the upgrade rehearsal (go, owner, report-first or blocking). Not stretched to it.

## The upgrade rehearsal (received 2026-11-30T13:54:43Z)

Put to Peter: the team's recommendation from the order consult (add-on E; `*-order-131-*.md`): start the release rehearsal's upgrade leg now, as a per-release instrument by its own small RELEASE-FLOW ballot, separate from the freeze (Thurgood consented to the re-homing as 131's formalizer); owner Leonardo, beside the onboarding trio (his offer; Stacy's lean); report-only for one release, then blocking (Leonardo; Stacy's default, matching item 6's trio). Peter, verbatim:

> "Yes, go with the team's recommendation on the rehearsal too"

**Reading** (orchestrator): go; owner Leonardo; report-only for the first release it runs in, then a failing upgrade leg blocks the tag. Its own ballot, outside the delegation stream (a ballot Peter opens, so exempt from that stream's stop rule). Not covered: N for the freeze and anything else in 131's F-7 or F-12 beyond this instrument's owner.
````
