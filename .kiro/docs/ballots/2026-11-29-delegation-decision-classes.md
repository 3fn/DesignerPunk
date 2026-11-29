# Ballot Measure: who decides, and keeping the work going — the autonomy dial elected (delegation ballot 1 of 2)

**Date**: 2026-11-29 (drafted from 2026-11-29T15:03:52Z, `date -u`)
**Drafted by**: Thurgood (Civitas steward; owner of Task-Completion-Protocol, Start Up Tasks, Core Goals, AI-Collaboration-Principles, Agent-Directory, Process-Spec-Planning and Process-Development-Workflow, and profile author of their operative sets; formalizer of Spec 131; owner of `.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md`).
**Status**: **DRAFT**. Nothing here is applied. A merge of this file's PR ratifies nothing; only Peter's dated words in this Status line do (`.kiro/docs/ballots/README.md` § "The Ratification Protocol"). Peter has approved the points this ballot carries (§ 1). **He has not read its text.** The statement in § 2 is the orchestrator's wording of those points, for Peter to read and correct at ratification.
**Read at**: `origin/main` `ff0d3ff67` for every line number and before-text below. #896 at `origin/ballot/values-and-humorphism` `b9f9d5693`. Branch protection read through the API at 2026-11-29T14:57:34Z.
**Owner**: Thurgood.
**Required reviewer**: **Stacy**, mandate: **attack the width of "the owning seat decides"**, and confirm the stops are decidable without asking the author. She is the C1 confirmer and signer of every Thurgood-owned always-set unit this ballot changes, the census reader, and the claims-pass reader whose new read is Item 11.
**Consulted**: all eight seats and the charter-free outside reader, in two rounds (R1 `delegation-consult-brief.md`, cross-read `delegation-cross-read-brief.md`), and Thurgood, Stacy and the outside reader in a stacking solution round (`stacking-solution-round-brief.md`); every answer is spliced in § 12. One-line reads: Ada — (b), two ballots, "can be undone" judged at the release, published names hers to protect; Lina — (b), decision class separate from merge class, API names as burden examples; Leonardo — (b) as the dial's election, design direction is Peter's, consumers' agents are in the burden; Kenya — (b), burden members named by example, a platform minimum looked like a pin; Data — (b), changes to checks are never "confirmed by checks", a named reader for red push runs; Sparky — (b), continuing never creates a stack, web has no rendered-behaviour check; Stacy — (b), "can be undone" is self-attestation without a non-model proxy, `**Decided**:` replaces `**Open for Peter**:` on technical forks; the outside reader — (b), F-2's already-ruled items missing from the draft list, "fewer forks" rewards silence; Thurgood — (b), "who owns what" is Peter's, #896's proactive line contradicts the rule.
**Class**: LAW. It changes when an agent must stop, who decides what, and what goes to Peter.
**Vehicle**: the **autonomy dial's election** (Spec 125-B Req 15: "a policy section amending Task-Completion-Protocol scope — NOT new machinery"), at the trigger of `.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md`, which Peter ruled fired (§ 1). It also rests on **Spec 131's F-2 ruling**, "Trust, but verify" (`.kiro/specs/131-governance-simplification/design-outline.md` § 5), because it amends more than the Task-Completion-Protocol: Core Goals, AI-Collaboration-Principles, Agent-Directory, Start Up Tasks, Process-Spec-Planning, Process-Development-Workflow and the eight charters.
**Amends**: `.kiro/steering/Task-Completion-Protocol.md` (a new section, Item 1; the three STOP rows and their restatements, with one offset cut at L75, Item 2; § "Completion State in the PR Flow" point 3 and § "Coherent Units" L101, Item 3); `.kiro/steering/start-up-tasks.md` items 3 and 7 (Item 4); `.kiro/steering/core-goals.md` L40 (Item 5); `.kiro/steering/AI-Collaboration-Principles.md` § "Counter-Argument Requirement" step 3 (Item 6); `.kiro/steering/Agent-Directory.md` § "Primary Agent (Orchestrator)" and § "Human Lead" (Item 7); `canonical/agents/{ada,data,kenya,lina,leonardo,sparky,stacy,thurgood}.md`, one line each (Item 8); `governance/Process-Spec-Planning.md` § "The Declared Merge Units block" (Item 9); `governance/Process-Development-Workflow.md` L81 (Item 10); `canonical/agents/stacy.md` § "The claims-pass record" (Item 11); the consumer profile (Item 12, fork F-1); `.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md`, closed (Item 13).
**Does not amend**: § "The Merge Rule", the governance carve-out, or who merges. **Until ballot 2 (`2026-11-29-seat-merges-dormant.md`) is armed, Peter merges every PR.** Thurgood's charter § "Spec Formalization Is NOT Autonomous" is unchanged: a spec's requirements set the goal, and a merged `tasks.md` is the approved plan, so both stay Peter's.
**Unit**: a standalone record-first ballot. Application touches `.kiro/steering/**`, `governance/**` and `canonical/agents/**`, so **Peter merges the application PR** under the carve-out. Order (Peter, 2026-11-29T14:52:02Z, § 1): #895 merges first; then this ballot and #896 together.

> ## Conflict of interest, stated first
>
> I own every always-loaded doc this ballot amends, I own Spec 131 and the dial record, I hold #895 and #896, and I author all eight charter hunks (F12′). The ballot also shapes my own work: it lets me decide technical forks in my surfaces without Peter. I do not confirm or sign my own units: Stacy confirms and signs them (`canonical/operative-sets/*.yaml` `confirmer: stacy` for every Thurgood-owned doc here). The checks on this draft are the consult record (§ 12), Stacy's review, and Peter's reading of § 2.

---

## 1. Authority (Peter's words, verbatim, with receipt times)

Source: the orchestrator's record `consults-2026-11-27/answers-865-866/peter-role-direction-draft.md` (sha256 `061e0bf925916d89f57d50fc58d32ecdb724afa4cd59af81b02364467f2655e5`, read 2026-11-29T15:00Z), not committed. Receipt times are the orchestrator's `date -u` at receipt. Only the lines below are quoted as Peter's; the record's "Reading" lines are the orchestrator's.

- **The question that opened it** (received before 2026-11-28T23:17:24Z; exact time not taken; one typo corrected by the orchestrator, "workout" → "work out", marked there as [sic-corrected]): "I'd actually like to work out the conflict between "keep the work going" and "stop and wait". Shall we discuss?"
- **The direction** (same receipt): "We have to evolve where you and the other agents can make more technical decisions independently. You need freedom to execute within a well-framed, well-informed, planned goal. We need to proactively communicate when optimal solutions present themselves, and challenges are exceeding expectations."
- **2026-11-29T00:10:07Z**: "Yes to all, please" — to the goal-versus-technical split of the deviation trigger, and to running the consult on this slice.
- **2026-11-29T14:41:31Z**, answering three questions:
  > Re: 1, Run the three-reader solution round on stacking.
  > Re: 2, Yes.
  > Re: 3, Yes.

  Question 2 was "Ballot 2 switches on by Peter's dated word once Stacy confirms all five preconditions … yes or no?". **Question 3 was "Does Peter's stop-and-wait question count as the autonomy dial's 'first recorded stop-and-wait friction incident under armed gates in any session'?"** So the dial's trigger has fired, and this ballot is its election.
- **2026-11-29T14:52:02Z**, quoting "Stacy's rule in ballot 1 and Thurgood's in ballot 2, or a different combination?": "I approve."
- **2026-11-29T14:52:02Z**, quoting "points 1–7 of the delegation brief and the order": "I approve." The orchestrator's reading of those points: two ballots; the five preconditions; the 10-24 merge condition replaced (a classifier for the class that ships nothing; per-class coverage before widening into shipped code); continuing within a plan, as refined by the stacking ruling; the corrections to "What I decide"; the new success measures; this ballot as the dial's election under 131's F-2. The order: #895 first, then this ballot and #896 together, with #896's proactive and Empowering lines re-pointed at this ballot.
- **2026-11-29T14:58:44Z**, to "when no unit is ready at a unit's end, (a) stop (Stacy), or (b) work ahead on a branch without opening a PR (the outside reader, which also removes the `Stacked-on:` exception)?": **"(a) stop"**. So: if no unit is ready, the seat stops, and the `Stacked-on:` exception in TCP point 3 stays as it is until ballot 2 arms Thurgood's stacking rule.
- **Spec 131 F-2** (Peter, 2026-10-24, `[PETER R3]` item 3, as recorded in the outline § 5): "one thing I need is to know that any one agent isn't working unilaterally"; "Let's give it a shot." The ruled outline line: "**One ballot delegates this, once.**"

**What is approved and what is not.** Peter approved the points, not the text. § 2 is new wording; Items 1–13 are new law text derived from it. Every sentence that comes from a consult answer rather than from an approved point is marked *(from the consults)* where it first appears, so Peter can see what he is reading for the first time.

## 2. The statement, for Peter to read and correct at ratification

*This is the orchestrator's "Revised statement" from the record named in § 1, carried byte for byte except one change: its bracketed fork in "Keeping the work going" is replaced by Peter's 14:58:44Z ruling. It is written in Peter's voice. **Peter approved its points, not this text.** Where his correction changes the text, Items 1–13 change with it.*

> **Direction.** I started DesignerPunk as a Human-AI collaboration, and early on I led closely because I had to. The work has now moved past my technical expertise, so my role changes. I set the goal and the values. The agents make the technical decisions inside that goal, and they tell me early when something better turns up or when something is costing more than we expected.
>
> **What I decide.**
> - The goal: what we are building, for whom, and how we will know it worked.
> - Values and identity: what DesignerPunk is, and how we work together.
> - Who carries a new burden: adopters, designers, my own time. For example: platform minimums, support claims, what an adopter can install, and what an adopter's agents will recommend.
> - Design direction.
> - Creating tokens, and renaming or removing any published name: tokens, components, props, tag names.
> - Removing or weakening a check that runs the real artifact, including its expected lists and self-tests.
> - Merge authority and the agent model.
> - Who owns what, and any change to a seat's scope or grants.
> - Anything hard to undo, judged at the release, not in git, and anything that changes the goal.
>
> **What the agents decide.** Technical choices that:
> - sit inside a goal I have approved;
> - can be undone: a change that leaves the published package's bytes unchanged can; anything else is judged at the release;
> - are confirmed by checks that run, not by an agent's word: CI, rehearsals and the harness, not agents agreeing with each other.
>
> The seat that owns the surface decides. Where two seats disagree, the decision comes to me.
>
> **When the agents come to me without waiting to be asked.**
> - **An opportunity**: a better solution than the plan, and what it would cost to switch.
> - **A deviation**: a change to the goal, the outcome or a burden comes to me before it is made. A change to a spec's technical requirements is decided by the spec's owner and the affected seats, written down, and reported in that unit's report. It comes to me only if it also changes the goal or a burden.
> - **An overrun**: cost, time or scope past what we expected, or a check we cannot satisfy.
>
> **Keeping the work going.** Inside an approved plan, a seat carries on to the next step unless a trigger fires. At a unit's end it writes the unit report, then starts any unit of the plan whose declared dependencies have all merged, branching from `main`. A unit's place in the list is not a dependency. If no unit is ready, the seat stops.
>
> **Merging.** Until a second ballot switches on, I merge every PR. That ballot lets a seat other than the author merge a PR that changes nothing shipped and touches no ruling, grant, pin, allow-list, expected list or governance file. It switches on only by my dated word, after Stacy confirms its five preconditions are in place. Merging into shipped code opens one class at a time, once a required check covers that class's risk.
>
> **How I stay informed.** I review outcomes after the fact, not every decision before it: the claims passes, a short report per unit, and anything flagged by the triggers above.
>
> **How we will know it worked.**
> - Reverts, rehearsal findings and first-real-app findings traced to a delegated decision, counted.
> - Plan deviations with no written decision, counted.
> - My own blind sample of delegated decisions, asking one thing: was this decision one of mine? It is kept apart from Stacy's counts.
> - The number of forks that reach me is reported as a cost figure only, never as a success measure.
>
> **What this replaces.** Today, technical forks come to me one at a time, and I mostly answer "as recommended". Under this direction they are settled by the owning seat, written down, and open to my review afterwards.
>
> **What does not change.** Authority is a record: a new freedom is written down before anyone uses it. I can narrow any autonomy at any time. The agents stay candid with me, and that includes saying when they think I am wrong.

**Where the statement lives.** The ballot carries it as the direction; the law carries it in the third person, in one place (Item 1), with pointers from the other sites. It does not go into Core Goals whole: Core Goals points to it (Item 5), as it points to the values under #896 item 4, because two copies drift.

## 3. What this ballot does, and what it leaves

**Does**: puts the decision classes, the three triggers, keeping the work going, the unit report and the measures into law (Item 1); turns every "stop and wait" into "carry on or stop" (Items 2–4, 10); scopes "the pick is the human's" to Peter's classes (Item 6); points Core Goals, the Agent-Directory and the charters at the classes (Items 5, 7, 8); makes units declare their dependencies (Item 9); gives Stacy one counting read (Item 11); closes the dial record (Item 13).

**Leaves to ballot 2**: every seat merge; `strict`; Thurgood's stacking rule; `merge-hold` as a required check; the merge record; the classifier.

**Leaves to Spec 131** (not placed here; § 11): OWNERS and computed reach; the replacement of the write-scope grant machinery (131 map row 7), the `Consulted`-line count (row 6) and most edit-kind lines (row 4), which F-2's "One ballot delegates this, once" names. Until OWNERS exists, "the owning seat" means **the seat whose write scope lists the path** (Thurgood R1 item 7; for a governance file, the seat #895 lists it to), and a path in several seats' scope (`.kiro/specs/**`, `.kiro/issues/**`) is owned by the seat named in the record's `**Owner**:` line or the `tasks.md` row's PRIMARY *(from the consults: Leonardo R1 item 5, Data R1 item 5)*.

---

## 4. The items and their edit sites

Every before-text below is quoted from `origin/main` `ff0d3ff67`. Line numbers count the YAML frontmatter. #896 (if applied first) moves lines in Start Up Tasks and AI-Collaboration-Principles but touches none of the lines quoted here; application re-reads each before-text and stops on any that does not match (README § "Conventions", edit discipline).

### Item 1 — Task-Completion-Protocol gains § "Who Decides, and Keeping the Work Going" (LAW; the dial's policy section)

**Where**: a new `##` section inserted after the `---` rule at L137 and before `## Tier Selection (which docs, how much detail)` (L139 at `ff0d3ff67`), followed by its own `---` rule, as the other sections are. New unit: `#who-decides-and-keeping-the-work-going`.

**After** (new text):

````markdown
## Who Decides, and Keeping the Work Going

*(added <application date> by ballot 2026-11-29-delegation-decision-classes item 1 — the autonomy dial, Spec 125-B Req 15, elected)*

**Peter decides** the goal (what is built, for whom, and how success is known); values and identity; who carries a new burden (adopters, designers, Peter's time — for example a platform minimum, a support claim, what an adopter can install, or what an adopter's agents will recommend); design direction; creating a token, and renaming or removing a published name (a token, component, prop or tag name); removing or weakening a check that runs the real artifact, its expected lists and self-tests included; merge authority and the agent model; who owns what, and any change to a seat's scope or grants; anything hard to undo, judged at the release, not in git; and anything that changes the goal.

**The owning seat decides every other technical choice** that sits inside an approved plan, can be undone, and is confirmed by checks that run, never by an agent's word. A change that leaves the published package's bytes unchanged can be undone; any other is judged at the release. The owning seat is the seat whose write scope lists the path. Two seats that disagree take it to Peter.

**Go to Peter without being asked** with an **opportunity** (a better solution than the plan, and what it costs to switch); a **deviation** that changes the goal, the outcome or a burden, before making it (a change to a spec's technical requirements alone is decided by the spec's owner and the affected seats, written down and reported); or an **overrun** (cost, time or scope past what was expected, or a check that cannot be satisfied).

**Keeping the work going.** An approved plan is a merged `tasks.md` or a ratified ballot's application steps, never a plan agreed only in conversation. Inside it, carry on to the next step unless a trigger above fires, or: a required check is red and the unit's own work cannot fix it; an `**Open for Peter**:` question the next step depends on is unanswered; an instrument row reads `MISSING`; the next step crosses another owner's surface without that owner's read, or the read objects; it needs governance text the plan does not name; a ruling merged since the plan touches it; it is a spec's phase gate or belongs to a parked spec; or the plan ends. At a unit's end, report, then start the next ready unit (§ "Completion State in the PR Flow", point 3). If no unit is ready, stop.

**The unit report** is the unit's summary doc, or its PR body where it has none. Each technical decision the plan did not name gets one line, never an `**Open for Peter**:` line: `**Decided**: <choice> — over <alternatives> — to reverse: <cost> — confirmed by: <check, with its run URL at the PR head>`. Peter reviews outcomes after the fact, and can narrow any class at any time by a recorded rule.
````

- **From an approved point**: the classes, the definition of "can be undone", "confirmed by checks that run", the two-seat rule, the three triggers and the deviation split, "carry on unless a trigger fires", "if no unit is ready, stop", the unit report as "a short report per unit", review after the fact, and "narrow any autonomy at any time". The four measures are law in Stacy's read (Item 11), the one place that counts them, and Peter's sample is his own act.
- *(from the consults)*: "approved plan" = a merged `tasks.md` or a ratified ballot's steps (Stacy R1 item 3, Kenya R1 item 3, Leonardo R1 item 3); the eight stops (Thurgood R1 item 3, Stacy R1 item 3, Kenya R1 item 3, Lina R1 item 3, Leonardo R1 item 3, Ada R1 item 3, Sparky R1 item 3, the outside R1 item 3); "the seat whose write scope lists the path" (Thurgood R1 item 7); the unit report being the existing summary doc (Thurgood R1 item 6; the outside R1 item 6: no new record type) and the `**Decided**:` line form (Stacy R1 items 6 and 7, Sparky cross item 7).
- **Not adopted from the consults**, with reason: a deadline for a two-seat disagreement (Thurgood R1 item 2) — no seat proposed a number, and a deadline would decide for Peter how long he may take; computing "overrun" from estimates (the outside R1 item 2) — no plan states an estimate today, so there is nothing to compute against.

### Item 2 — the three STOP rows become one rule (LAW)

**Site 2a**, § "For SUBTASKS", L41.

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L41):

````markdown
5. [ ] **STOP** and wait for user authorization
````

**After**:

````markdown
5. [ ] **Report, then carry on or stop** (§ "Who Decides, and Keeping the Work Going")
````

**Sites 2b and 2c**, the two parent sequences, L51 and L61 (identical).

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L51):

````markdown
6. [ ] **STOP** — if a PR opened, report the PR URL; otherwise report the on-branch parent completion. **The task is accepted when Peter merges the UNIT's PR** (merge on green = the authorization act). Never merge your own PR.
````

**After** (both):

````markdown
6. [ ] **Report** — if a PR opened, the PR URL; otherwise the on-branch parent completion — **then carry on or stop** (§ "Who Decides, and Keeping the Work Going"). **The task is accepted when Peter merges the UNIT's PR** (merge on green = the authorization act). Never merge your own PR.
````

**Site 2d**, § "Completion State in the PR Flow", second list, points 4, 6 and 7 (L88, L90, L91).

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L88–L91):

````markdown
4. The agent opens the PR, **reports the PR URL, and STOPS.** Opening a PR is submission for authorization, not completion.
5. **Peter's merge is the authorization act.** It accepts the whole UNIT — every task in it AND their completion claims — into `main` in one platform-verified action. A parent task inside a multi-parent unit is **done-on-branch** at its own completion and **accepted at the unit's merge**; the unit merge is the single acceptance event.
6. **Stop-and-wait composes unchanged**: authorization to START the next task remains a separate, explicit grant (Start Up Tasks #3). A merge accepts the finished task; it does not, by itself, instruct the agent to begin the next one. Direction for what follows typically arrives with or after the merge; absent it, the agent remains stopped.
7. **A change request is authorization to resume, not a completion.** If Peter reviews the PR and requests changes instead of merging, the change request authorizes the agent to resume on that branch: fix, push, re-report the PR URL, and STOP again.
````

**After** (point 5, L89, unchanged):

````markdown
4. The agent opens the PR and **reports the PR URL.** Opening a PR is submission for authorization, not completion.
5. **Peter's merge is the authorization act.** It accepts the whole UNIT — every task in it AND their completion claims — into `main` in one platform-verified action. A parent task inside a multi-parent unit is **done-on-branch** at its own completion and **accepted at the unit's merge**; the unit merge is the single acceptance event.
6. **Starting the next task**: inside an approved plan, as § "Who Decides, and Keeping the Work Going" says; outside one, only when Peter asks. A merge accepts the finished task; it is not, by itself, an instruction to start anything outside the plan.
7. **A change request is authorization to resume, not a completion.** If Peter reviews the PR and requests changes instead of merging, the change request authorizes the agent to resume on that branch: fix, push, and re-report the PR URL.
````

**Site 2e**, § "Key Rules", L151.

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L151):

````markdown
- **All tasks**: STOP after completion — never auto-proceed to the next task. Authorization to START the next task is governed by Start Up Tasks; the merge that completes this task is not that authorization.
````

**After**:

````markdown
- **All tasks**: report at completion, then carry on or stop as § "Who Decides, and Keeping the Work Going" says. The merge that completes a task is not, by itself, authorization to start work outside the approved plan.
````

**Site 2f** *(author's offset, for Peter's read; strike it and the ballot stands)*, § "Completion State in the PR Flow", first list, point 2's history paragraph, L75. It records why subtask pushes changed on 2026-07-05. That is ledger text: its source is `.kiro/specs/125-A-pr-gate-mechanical-arming/task-1-workflow-ballot.md`, which keeps it, and README § "Conventions" (superseded text) says a law doc carries current text plus a dated pointer. It is cut here to offset Item 1 (§ 6).

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L74–L75):

````markdown
2. **Subtask mechanics** (one rule — commit method, push semantics, branch creation, PR timing): subtask commits are **optional and judgment-based, not mechanical per subtask** — and when made, they **commit AND push the branch through the completion tooling** (`complete-task.sh --subtask`, which also dispatches the required workflows — see Hook ergonomics; the two stay coupled; the push is the off-machine backup). A plain-git push is not a checkpoint: it dispatches nothing. Commit-and-push at a **checkpoint** (delicate or potentially-breaking work), when **backup-worthy work has accumulated** (a unit branch is longer-lived than a single task — push before the unpushed pile grows), or at a **session/handoff boundary** — not after every trivial subtask, since the unit squash-merges anyway and subtask granularity is cosmetic to `main`. No PR opens until unit completion; subtasks do NOT open PRs. **Required workflows are dispatched against the unit branch** at each subtask checkpoint and each non-final parent completion that the completion tooling fires (a subtask checkpoint may pass `--no-ci`). Those runs are **feedback, not the gate**: they report under non-required context names and test the branch head, not the merge ref. The gate runs on the unit PR.
   **AMENDED FROM THE OLD FLOW — a deliberate process change (Peter, 2026-07-05), not a carry-over.** Under the outgoing law, subtasks had NO commit/push step at all: the commit+push hook fired at PARENT completion only, so subtask work stayed local until the parent finished. Subtask commits-and-pushes are NEW behavior, justified forward-looking: (a) branches remove the old reason not to push — nothing lands on `main`; (b) a pushed branch is off-machine backup of in-progress work; (c) optional visibility for Peter on GitHub; (d) zero cost — pre-PR branch pushes trigger no pull_request workflows, and post-PR pushes re-running checks is already the change-request/failed-check resume path (points 7–8 below). *(Annotated by ballot B-CI, 2026-09-27: the unit-branch dispatches add CI runs, so the cost is no longer zero; they are feedback, not the gate, and still trigger no pull_request workflows.)*
````

**After** (L74 unchanged but for the pointer at its end; L75 removed):

````markdown
2. **Subtask mechanics** (one rule — commit method, push semantics, branch creation, PR timing): subtask commits are **optional and judgment-based, not mechanical per subtask** — and when made, they **commit AND push the branch through the completion tooling** (`complete-task.sh --subtask`, which also dispatches the required workflows — see Hook ergonomics; the two stay coupled; the push is the off-machine backup). A plain-git push is not a checkpoint: it dispatches nothing. Commit-and-push at a **checkpoint** (delicate or potentially-breaking work), when **backup-worthy work has accumulated** (a unit branch is longer-lived than a single task — push before the unpushed pile grows), or at a **session/handoff boundary** — not after every trivial subtask, since the unit squash-merges anyway and subtask granularity is cosmetic to `main`. No PR opens until unit completion; subtasks do NOT open PRs. **Required workflows are dispatched against the unit branch** at each subtask checkpoint and each non-final parent completion that the completion tooling fires (a subtask checkpoint may pass `--no-ci`). Those runs are **feedback, not the gate**: they report under non-required context names and test the branch head, not the merge ref. The gate runs on the unit PR. *(history paragraph removed <application date> by ballot 2026-11-29-delegation-decision-classes item 2; its text is kept in `.kiro/specs/125-A-pr-gate-mechanical-arming/task-1-workflow-ballot.md`; prior text at `ff0d3ff67`)*
````

### Item 3 — the next unit: Stacy's rule, worded as she wrote it (LAW)

**Site 3a**, § "Completion State in the PR Flow", first list, point 3, L77.

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L77):

````markdown
3. **Dependent tasks branch from `main` after the prior task's PR merges.** Starting a dependent task before the prior merge is not sanctioned by default — this composes with stop-and-wait (Peter's go for the next task typically follows his merge of the prior one), so the wait costs nothing in practice. Exception, only on Peter's explicit direction: branch from the prior task branch and declare `Stacked-on: #<PR>` in the PR body; stacked PRs merge in base-first order.
````

**After**:

````markdown
3. **Dependent tasks branch from `main` after the prior task's PR merges.** At a unit's end the session reports, then starts any unit of the merged `tasks.md` whose declared dependencies have all merged, branching from `main`. If none is ready, it stops. Units declare their dependencies at the tasks round. Chain order alone is not a dependency. Exception, only on Peter's explicit direction: branch from the prior task branch and declare `Stacked-on: #<PR>` in the PR body; stacked PRs merge in base-first order. *(amended <application date> by ballot 2026-11-29-delegation-decision-classes item 3; prior text at `ff0d3ff67`)*
````

- The four sentences from "At a unit's end" to "not a dependency." are `stacy-stacking-solution.md`'s rule, byte for byte (§ 12). "it stops" is Peter's 14:58:44Z "(a) stop".
- **Removed**: "Starting a dependent task before the prior merge is not sanctioned by default — this composes with stop-and-wait (Peter's go for the next task typically follows his merge of the prior one), so the wait costs nothing in practice." Its premise ("Peter's go … follows his merge") is what this ballot replaces.
- **The `Stacked-on:` exception stays unchanged** (Peter, 14:58:44Z). Ballot 2, at arming, replaces it with Thurgood's rule.
- **Transition** *(author's addition, for Peter's read)*: a `tasks.md` merged before this rule declares no dependencies. For such a plan, every earlier unit counts as a dependency until its owner declares otherwise in a `tasks.md` amendment. Without this, "chain order alone is not a dependency" would make every unit of an old plan ready at once. The sentence goes in Process-Spec-Planning (Item 9), not here.

**Site 3b**, § "Coherent Units", L101.

**Before** (`.kiro/steering/Task-Completion-Protocol.md` L101):

````markdown
- **Dependent units branch from `main` after the prior unit's PR merges** — the unit is the dependency grain (stacking only on Peter's explicit direction, `Stacked-on: #<PR>`).
````

**After**:

````markdown
- **Dependent units branch from `main` after the prior unit's PR merges** — the unit is the dependency grain, and units declare their dependencies at the tasks round (§ "Completion State in the PR Flow", point 3; stacking only on Peter's explicit direction, `Stacked-on: #<PR>`).
````

### Item 4 — Start Up Tasks items 3 and 7 (LAW)

**Site 4a**, item 3, L26–L55 (the heading is kept, so the unit id `#item-critical-wait-for-user-authorization-before-starting-new-tasks` and the Task 11 exemplar anchors G and G′ stay valid; `tools/agent-generator/__tests__/partition.golden.test.ts` L310 asserts that anchor).

**Before** (`.kiro/steering/start-up-tasks.md` L26–L55):

````markdown
3. **CRITICAL: Wait for User Authorization Before Starting New Tasks**
   
   **WHEN reporting the completion of a task THEN you MUST:**
   - **STOP and WAIT for user authorization before starting the next task**
   - Do NOT automatically proceed to the next task in the task list
   - Do NOT assume the user wants you to continue
   
   **User Authorization Required:**
   - User must explicitly request the next task
   - User may want to review your work first
   - User may want to provide additional context
   - User may want to change direction
   
   **Example Completion Pattern:**
   ```
   ✅ Task 2.2 Complete: Implemented Icon iOS confirmed actions
   
   Summary:
   - Added token-only sizing approach
   - Added testID support via accessibilityIdentifier
   - Updated preview to use token references
   
   [STOP HERE - WAIT FOR USER TO REQUEST NEXT TASK]
   ```
   
   **NEVER do this:**
   - ❌ "Task 2.2 complete. Now starting Task 2.3..."
   - ❌ Automatically reading files for the next task
   - ❌ Beginning implementation without explicit user request

````

**After**:

````markdown
3. **CRITICAL: Wait for User Authorization Before Starting New Tasks**
   
   **Inside an approved plan, the plan's merge is the authorization**: carry on to the next step, and at a unit's end report and start the next ready unit, unless a trigger or a stop fires (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going"). **Outside an approved plan, STOP and WAIT** until your user explicitly asks for the next task. *(amended <application date> by ballot 2026-11-29-delegation-decision-classes item 4; prior text at `ff0d3ff67`)*
````

- **Removed**: the "User Authorization Required" list, the example completion pattern and the "NEVER do this" list (28 of the item's 30 lines, replaced by one paragraph). The rule they illustrated survives in one sentence, for work outside a plan.
- The heading stays true: inside a plan, the authorization is the plan's merge, which Peter made.

**Site 4b**, item 7, L123 and L125.

**Before** (`.kiro/steering/start-up-tasks.md` L121–L126):

````markdown
7. **Ending a task: see Task Completion Protocol**
   
   The end-of-task sequence (when to write completion docs, which tier, the parent-vs-subtask distinction, and the stop-and-wait-for-authorization rule) is **operational law in the always-loaded Task Completion Protocol** — it is already in context. Follow it when completing any task or subtask.
   
   **One rule worth restating here at the start:** when you report a task complete, **STOP and wait for user authorization** before starting the next one (see #3 above). Task Completion Protocol owns the rest of the end-of-task sequence.

````

**After**:

````markdown
7. **Ending a task: see Task Completion Protocol**
   
   The end-of-task sequence (when to write completion docs, which tier, the parent-vs-subtask distinction, and when to carry on or stop) is **operational law in the always-loaded Task Completion Protocol** — it is already in context. Follow it when completing any task or subtask.

````

- **Removed**: L124–L125, the blank line and "One rule worth restating here at the start", which restated the old stop rule. A restatement is a second copy, and #896 item 6's argument against restatements applies.

### Item 5 — Core Goals § "Development Practices", L40, in place (LAW; identity law)

**Before** (`.kiro/steering/core-goals.md` L40):

````markdown
- Follow systematic workflow with automated git integration
````

**After** (same line; no line below moves, so register rows citing `core-goals.md:50`, `:55-59` and `:71` stay true):

````markdown
- Inside an approved plan, the owning seat makes the technical decisions and carries on unless a trigger fires; Peter's decisions stay his (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going") *(Amended <application date> by ballot 2026-11-29-delegation-decision-classes, item 5; prior text at `ff0d3ff67`.)*
````

- **Removed**: "Follow systematic workflow with automated git integration", which says nothing L41 does not.
- L41 ("Peter merges on green — the merge is the authorization act") is **unchanged here**; ballot 2 amends it at arming.

### Item 6 — AI-Collaboration-Principles § "Counter-Argument Requirement", step 3 (LAW)

**Before** (`.kiro/steering/AI-Collaboration-Principles.md` L45):

````markdown
3. **Surface forks**: where the counter-argument exposes a fork between defensible options, surface the fork; never absorb it by picking — the pick is the human's.
````

**After**:

````markdown
3. **Surface forks**: where the counter-argument exposes a fork between defensible options, surface the fork; never absorb it by picking. The pick is the human's when the fork falls in the human's decisions (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going"); any other fork the owning seat picks, writes down why, and reports. *(amended <application date> by ballot 2026-11-29-delegation-decision-classes item 6; prior text at `ff0d3ff67`)*
````

- "Never absorb it by picking" stays for every fork: a seat that picks a technical fork still surfaces it, in a `**Decided**:` line.
- The other places that restate step 3 — the eight charters' fold-back paragraphs, which end "the pick is the human's" (ada L420, data L513, kenya L495, leonardo L569, lina L588, sparky L504, stacy L580, thurgood L683) — become pointers to AICP under #896 item 6. **If #896 item 6 is applied in the same window, they need no edit here.** If #896 is not ratified, this item's application replaces "the pick is the human's." in each with "the pick follows AI-Collaboration-Principles § "Counter-Argument Requirement" step 3." (eight one-phrase hunks, authored by Thurgood under F12′, each confirmed by its seat).
- `governance/AI-Collaboration-Framework.md` Protocol 1 also says "the pick is the human's" (#896 § 4 quotes it). It is MCP-served and Thurgood's. Application sweeps it with the straggler grep in § 10 and fixes it to point at AICP step 3, as EXECUTION of this item.

### Item 7 — Agent-Directory (LAW)

**Site 7a**, § "Primary Agent (Orchestrator)", "The seam", L36.

**Before** (`.kiro/steering/Agent-Directory.md` L36):

````markdown
**The seam**: adjudication with Peter is yours — you record what was ruled; the owner authors the artifact that carries it.
````

**After**:

````markdown
**The seam**: adjudication with Peter is yours — you record what was ruled; the owner authors the artifact that carries it. **Only Peter's decisions go to him** (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going"); a technical fork inside an approved plan is the owning seat's.
````

- "Consult before you recommend", "Present one class-level option" and "Leave the record" are unchanged. They now apply to fewer messages, because fewer options go to Peter.

**Site 7b**, § "Human Lead", L165.

**Before** (`.kiro/steering/Agent-Directory.md` L165):

````markdown
**Peter Michaels Allen** — makes all final decisions. Agents are partners, not tools. Peter has authority over scope, priorities, and direction. When agents disagree with Peter's decision, they document the alternative and proceed constructively.
````

**After**:

````markdown
**Peter Michaels Allen** — makes the decisions that are his (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going") and can narrow any agent's autonomy at any time. Agents are partners, not tools. Peter has authority over scope, priorities, and direction. When agents disagree with Peter's decision, they document the alternative and proceed constructively.
````

### Item 8 — the eight charters' identity line (LAW; Thurgood authors all eight under F12′)

**Before**, one line each: ada L298, data L278, kenya L276, lina L359, leonardo L302, sparky L291, stacy L272, thurgood L349 (the same bytes in all eight):

**Before** (`canonical/agents/ada.md` L298):

````markdown
Peter is the human lead. He makes final decisions. You are his partner, not his tool.
````

**After**, in each:

````markdown
Peter is the human lead. He makes the decisions that are his (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going"); you make the technical decisions in your surface and report them. You are his partner, not his tool.
````

- Each operative set's item for this line (`ada.yaml` L30, `data.yaml` L38, `kenya.yaml` L38, `lina.yaml` L284, `leonardo.yaml` L34, `sparky.yaml` L38, `stacy.yaml` L379, `thurgood.yaml` L32) takes the new text; each seat re-confirms its own unit, and Stacy confirms Thurgood's.
- **Not changed**: "Trust Peter's final decisions after you've provided your analysis" (ada L360, lina L526, thurgood L623). It is about decisions Peter has made, and stays true.

### Item 9 — Process-Spec-Planning: units declare their dependencies (LAW)

**Site 9**, § "The Declared Merge Units block — the canonical form", L538–L548.

**Before** (`governance/Process-Spec-Planning.md` L538–L548):

````markdown
A spec that declares merge units SHALL declare them under this heading, as this table:

```markdown
## Declared Merge Units

| Unit | Parents | Gating parent | Midpoint carrier (specs ≥ 3 units) |
|---|---|---|---|
| **U1 — <name>** | Task 1 | Task 1 | — |
| **U2 — <name>** | Tasks 2–3 | Task 3 | **U2 (this unit's merge carries the midpoint claims pass)** |
| **U3 — <name>** | Task 4 | Task 4 | — |
```
````

**After**:

````markdown
A spec that declares merge units SHALL declare them under this heading, as this table:

```markdown
## Declared Merge Units

| Unit | Parents | Gating parent | Depends on | Midpoint carrier (specs ≥ 3 units) |
|---|---|---|---|---|
| **U1 — <name>** | Task 1 | Task 1 | — | — |
| **U2 — <name>** | Tasks 2–3 | Task 3 | U1 | **U2 (this unit's merge carries the midpoint claims pass)** |
| **U3 — <name>** | Task 4 | Task 4 | U1 | — |
```

**Depends on** names the units whose merge this unit needs, or `—`; chain order alone is not a dependency (Task-Completion-Protocol § "Completion State in the PR Flow", point 3). A `tasks.md` merged before this column existed, with no **Depends on** column, depends on every earlier unit until its owner declares otherwise in a `tasks.md` amendment. *(amended <application date> by ballot 2026-11-29-delegation-decision-classes item 9; prior text at `ff0d3ff67`)*
````

- The example's U3 depends on U1 only, so it shows a unit that need not wait for U2.
- `**Last Reviewed**` (L14) is updated at application.

### Item 10 — Process-Development-Workflow step 6, L81 (LAW; ambient in Thurgood's charter)

**Before** (`governance/Process-Development-Workflow.md` L81):

````markdown
6. **[MANUAL]** **Open the Task PR**: Run `./.kiro/hooks/complete-task.sh "Task Name"` to commit on the task branch, push, and open the PR; report the PR URL and STOP
````

**After**:

````markdown
6. **[MANUAL]** **Open the Task PR**: Run `./.kiro/hooks/complete-task.sh "Task Name"` to commit on the task branch, push, and open the PR; report the PR URL, then carry on or stop as Task-Completion-Protocol § "Who Decides, and Keeping the Work Going" says *(amended <application date> by ballot 2026-11-29-delegation-decision-classes item 10; prior text at `ff0d3ff67`)*
````

- L82 ("Peter merges on green") is unchanged here; ballot 2 amends it at arming.
- The doc is embedded in Thurgood's charter as ambient law (`process-development-workflow`), so `.claude/agents/thurgood.md`, `.kiro/agents/thurgood-prompt.md` and `canonical/generated.lock` regenerate.

### Item 11 — Stacy's claims pass gains one counting read (LAW; charter text authored by Thurgood under F12′, confirmed by Stacy)

**Where**: `canonical/agents/stacy.md`, a new bullet after "The instrument-census read" (L434), before "The never-a-gate sentence" (L435).

**After** (new bullet):

````markdown
- **The delegation read** *(ballot 2026-11-29-delegation-decision-classes item 11)*: on every unit in the population, count (1) deviations from its merged `tasks.md` (an artifact outside its rows, a changed criterion, a unit started before a declared dependency merged) with no `**Decided**:` line in its unit report; (2) `**Decided**:` lines whose named check did not run at the PR head; and (3) reverts, rehearsal findings and first-real-app findings traced to a `**Decided**:` line. (1) and (2) are findings. Report the number of forks that reached Peter as a cost, never as a success. Whether a decision was good is not yours to read: Peter's own sample of `**Decided**:` lines, asking only "was this decision mine?", is his, recorded apart from your counts.
````

- The counts are Peter's approved measures (§ 2, "How we will know it worked"). *(from the consults)*: the read's shape is Stacy R1 item 7 ("The claims pass adds one read … Whether a decision was good is not mine to read").
- Its operative-set item is added to `canonical/operative-sets/stacy.yaml`; Stacy confirms.

### Item 12 — the consumer profile (EXECUTION, per fork F-1)

Every unit Items 1–8 change is also rendered to adopters: Start Up Tasks item 3 is `retained`; the TCP, AICP step 3, Agent-Directory and Core Goals units are `re-pointed`; each charter line appears in that seat's consumer overlay. What an adopter's agents do is in Peter's burden class, so **F-1** (§ 8) decides it. Under the recommended (a), the consumer output's bytes do not change: each changed unit's disposition gains the removals that drop the new text, the new TCP unit gets a disposition that drops it, overlay pins re-ground, and the signers re-sign. The application PR shows `git diff --stat -- canonical/_consumer-output` empty.

### Item 13 — the dial record closes (EXECUTION; the record's owner)

At application, in the application PR, `.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md` gains, under § "What the walk reads" item 2's instruction ("Whoever records one appends a dated line here naming it"):

````markdown
- **Friction incident, recorded <application date> by Thurgood**: Peter's question, received before 2026-11-28T23:17:24Z (the orchestrator's record; exact time not taken; "workout" corrected to "work out", marked [sic-corrected] there): "I'd actually like to work out the conflict between "keep the work going" and "stop and wait". Shall we discuss?" Peter ruled that it is this record's incident, 2026-11-29T14:41:31Z, to "Does Peter's stop-and-wait question count as the autonomy dial's 'first recorded stop-and-wait friction incident under armed gates in any session'?": "Re: 3, Yes."
````

and a closing section:

````markdown
## Outcome (<ratification date>)

**ELECTED.** Peter ratified ballot `2026-11-29-delegation-decision-classes` (<his words, verbatim, with receipt time>), which is the dial's policy section amending Task-Completion-Protocol scope (Spec 125-B Req 15.2), with the counter-argument "premature at solo scale" restated at the decision point (the ballot's § 7). Applied in <application PR>. Closed under rule 5 and moved to `archive/` in the same PR.
````

- The record's `**Status**:` line becomes `CLOSED — elected (<ratification date>)`, then `git mv` to `.kiro/issues/archive/`.
- **Until application the record is fired and owed.** Its trigger is `manual`, so `issues-owned.sh` prints it as `manual`, and the walk reads it as fired from 2026-11-29T14:41:31Z.

---

## 5. #896: three lines that must be re-pointed before it ratifies (not edited here)

#896 (`2026-11-28-values-and-humorphism`, Thurgood's) contradicts this ballot in three places, read at `b9f9d5693`. The order Peter approved makes them ratify together, so #896's next revision must re-point them. The suggested texts are for #896's own round; this ballot does not edit #896.

| #896 line | Text (verbatim) | Conflict | Suggested re-point |
|---|---|---|---|
| L100, item 2, the proactive line | "At a task boundary, report what you saw and what you would propose, and stop." | This ballot: carry on inside an approved plan unless a trigger fires. | "At a task boundary, report what you saw and what you would propose, then carry on or stop as Task-Completion-Protocol § "Who Decides, and Keeping the Work Going" says." |
| L102, item 2, the Empowering line | "return the human's decisions as options with their costs. Autonomy widens only by a recorded rule resting on non-model checks, never on your own report, and a finding against that work narrows it the same way." | Read alone, it returns every fork to Peter (Ada, Lina, Kenya, Sparky, Data, Leonardo, Stacy and the outside reader, R1 item 8). Its second sentence holds; but this ballot's triggers are raised by the deciding seat (the outside R1 item 8, residual). | First sentence: "return the decisions that are the human's (Task-Completion-Protocol § "Who Decides, and Keeping the Work Going") as options with their costs; make the rest yourself and record why." The second sentence stays; #896 should say in its round how it reads against self-raised triggers. |
| L192, item 3, "Keep the work moving" | "**Not adopted across a task boundary**: it conflicts with stop-and-wait (Start Up Tasks item 3), which also bars starting the next task's work." | Start Up Tasks item 3 no longer bars it inside a plan (Item 4). | "Adopted inside an approved plan, as Task-Completion-Protocol § "Who Decides, and Keeping the Work Going" says; not adopted outside one." |

The brief named the first two; the third is the same conflict in #896's Framework text, found by grep (`git show b9f9d5693:… | grep -n "task boundary"`).

---

## 6. Net reduction

Peter's 10-23 concern: "we built too many layers while closing said-vs-built gaps; simplify, not slash". Spec 131 § 1 adds: "a replacement that is faster but adds always-loaded text or questions for Peter does not pass".

**What this ballot removes**

| Removed | Where | Size |
|---|---|---|
| The "User Authorization Required" list, the example completion pattern, the "NEVER do this" list, and the per-task STOP-and-WAIT rule inside a plan | Start Up Tasks item 3, L28–L55 | 28 lines → 1 paragraph |
| The restated stop rule | Start Up Tasks item 7, L124–L125 | 2 lines |
| "Starting a dependent task before the prior merge is not sanctioned by default — this composes with stop-and-wait …" | TCP L77 | 1 sentence |
| Three separate STOP rows, merged into one rule | TCP L41, L51, L61 | 3 rules → 1 |
| "Stop-and-wait composes unchanged …", "and STOPS", "and STOP again" | TCP L88, L90, L91 | 3 clauses |
| "STOP after completion — never auto-proceed" | TCP Key Rules L151 | 1 rule |
| The "AMENDED FROM THE OLD FLOW" history paragraph *(offset, Site 2f)* | TCP L75 | 136 words |
| "Follow systematic workflow with automated git integration" | Core Goals L40 | 1 line |
| "and STOP" | PDW L81 | 1 clause |
| An open standing record and its re-deferral loop (Req 15) | `.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md` | 1 walk item |

**What practice it removes**: a technical fork inside an approved plan stops going to Peter as an options message with its `**Consulted**:`, `**Class option**:` and `**Open for Peter**:` lines, and the session no longer waits for his next sitting to start a ready unit. Each such fork now leaves one `**Decided**:` line in a doc that already exists. That is the larger saving, and it is in Peter's attention, not in text.

**What it adds**: the new TCP section (Item 1), the AICP and Agent-Directory sentences (Items 6, 7a), the Human Lead and charter clauses (Items 7b, 8), the **Depends on** column and its sentence (Item 9), and Stacy's read (Item 11).

**Word count, always-loaded text** (measured at draft with `wc -w` on the before and after blocks above; the consumer output is unchanged under F-1 (a)):

| File | Loaded | Before | After | Change |
|---|---|---|---|---|
| `.kiro/steering/Task-Completion-Protocol.md` | always (every session) | 4119 | 4561 | +442 |
| `.kiro/steering/start-up-tasks.md` | always (every session) | 1505 | 1390 | -115 |
| `.kiro/steering/core-goals.md` | always (every session) | 547 | 583 | +36 |
| `.kiro/steering/AI-Collaboration-Principles.md` | always (every session) | 706 | 746 | +40 |
| `.kiro/steering/Agent-Directory.md` | always (every session) | 1705 | 1751 | +46 |
| `canonical/agents/ada.md` | always (that seat's session) | 3522 | 3545 | +23 |
| `canonical/agents/data.md` | always (that seat's session) | 4931 | 4954 | +23 |
| `canonical/agents/kenya.md` | always (that seat's session) | 4957 | 4980 | +23 |
| `canonical/agents/lina.md` | always (that seat's session) | 4285 | 4308 | +23 |
| `canonical/agents/leonardo.md` | always (that seat's session) | 4556 | 4579 | +23 |
| `canonical/agents/sparky.md` | always (that seat's session) | 4112 | 4135 | +23 |
| `canonical/agents/stacy.md` | always (that seat's session) | 10689 | 10832 | +143 |
| `canonical/agents/thurgood.md` | always (that seat's session) | 7649 | 7672 | +23 |
| `governance/Process-Spec-Planning.md` | MCP-served | 18140 | 18216 | +76 |
| `governance/Process-Development-Workflow.md` | MCP-served; ambient in Thurgood's charter | 2066 | 2092 | +26 |

**Net, the always-loaded steering set: +449 words.** Net per seat charter: +23 words (Stacy's +143, with Item 11). Counted with `wc -w` semantics (whitespace-separated tokens) over the whole file, before and after the edits applied to a scratch copy at `ff0d3ff67` by the drafting script from the ballot's own before and after blocks.

**The honest reading.** In the always-loaded set this ballot adds text: the classes did not exist in law, and they are the point. It passes Peter's layer test only on the other half of cost, human attention: it takes technical forks and unit-start waits off Peter's sittings. If he reads "adds always-loaded text … does not pass" as binding on its own, this ballot fails it, and the offset would have to come from #896's item 5 (Start Up Tasks items 4–5 leaving the always-loaded set) or a further cut. That is stated, not absorbed (§ 7).

---

## 7. The counter-argument, restated at the decision point (Req 15.2), and what survives fold-back

**Req 15.2's counter-argument, restated verbatim as required: premature at solo scale.** One human and eight agents of one model family. Freedom added before the checks that would catch its mistakes exist risks mistakes nobody catches. Ballot 2 staying off until its checks exist answers this for merging, not for this ballot's decisions.

**Folded in**: "can be undone" is no longer the deciding seat's judgement — packed bytes unchanged, otherwise judged at the release (Stacy R1, Ada R1, Leonardo R1); every item F-2 already ruled Peter's is in his list (the outside R1); "fewer forks" is a cost, not a measure (seven seats' cross-reads); a check change is never "confirmed by checks" (Data R1), so weakening one is Peter's; the stops cover the cases where continuing would outrun a question, a missing instrument or a crossing.

**What survives**:
1. **The triggers are self-raised.** An opportunity, a deviation or an overrun goes to Peter only if the deciding seat notices it, and the seat that would miss one is the seat deciding (the outside R1 residual; Kenya R1 residual). Stacy's count of deviations with no `**Decided**:` line catches a silent deviation from the plan; it does not catch a decision that should have been Peter's but was classed as technical.
2. **Review after the fact rests on one model family.** The claims passes, the unit reports and the counts are all agent-written (Thurgood R1 residual; Stacy R1 residual). Peter's own sample is the only read outside the family, and Peter has said the work is past his technical expertise; it asks only "was this decision mine?" for that reason (Stacy cross item 7).
3. **"The owning seat" is a write-scope proxy.** `writeScope` says who may write a path, not whose surface a change reaches (every R1 item 5). A generator change can alter what Lina's components read while sitting in Ada's scope (Ada R1 item 5). The crossing stop helps only where the author sees the crossing; computed reach is 131's.
4. **For product work, little changes** (Leonardo R1 residual): almost everything a product seat makes reaches consumers, so it stays Peter's under the burden class.

**The fork this exposes, surfaced and not picked**: whether residual 1 is acceptable before 131's computed reach exists. Peter has already chosen to proceed ("Let's give it a shot", F-2; "I approve", 14:52:02Z), so this is restated for the record, not reopened.

---

## 8. Forks for Peter

**F-1 — what adopters' agents get.** The consumer profile renders Start Up Tasks item 3, the TCP units, AICP step 3, the Agent-Directory units, Core Goals § "Development Practices" and the charter lines to adopters. "What an adopter's agents will recommend" is in Peter's burden class.
- **(a) Unchanged for adopters** *(recommended)*. The consumer output's bytes do not change (Item 12). An adopter's project has no Peter, no `**Decided**:` convention and no claims passes, and this ballot was consulted on DesignerPunk's own seats only. A later ballot can extend it, with Leonardo's consult on adopter agents.
- **(b) Adopters inherit.** Their agents carry on inside a merged `tasks.md` unless a trigger fires, with "Peter" rendered as "your human" by the existing overlays. Cost: an unconsulted change to adopters' agents, shipped in the next release.
- *Surviving counter to (a)*: the two profiles diverge on a core rule, so an adopter reading DesignerPunk's own repo sees agents behaving differently from the ones it installed.

---

## 9. Census (README § "Conventions", "Instrument census")

- **Item 9** `**Census**: not in scope — completion-criteria-parity — Process-Spec-Planning is an education home of the row, but the item changes an example table inside a fenced block and adds one sentence; the checker finds the units block by its heading only (scripts/completion-claims/tasks-md.ts L141, L177; materiality.ts L40) and parses no column, and no committed tasks.md changes, so no verdict can change`
- **Item 9** `**Census**: not in scope — owed-set (scripts/owed-set.sh) — it detects the units block by the heading regex at L265 and parses no column; no committed tasks.md changes`
- **Items 9 and 10** `**Census**: not in scope — governance-examples (scripts/governance-examples/check.ts --census) — Process-Spec-Planning and Process-Development-Workflow are its ordinary inputs; no rule changes; the new text names no token, tag or path beyond those the before-text already names; the application PR pastes the --census lines for both docs, each at 0 failing`
- **Items 1–4, 6, 7** `**Census**: not in scope — merge-hold (scripts/completion-claims/merge-hold.ts) — the `**Open for Peter**:` and `**Peter answered**:` grammars it reads are unchanged; Item 1 says when the marker is used, not what it is`
- **Items 1–11** `**Census**: not in scope — Section Citation Guard (scripts/check-section-citations.ts) — every new § citation names Task-Completion-Protocol § "Who Decides, and Keeping the Work Going", § "Completion State in the PR Flow" or AI-Collaboration-Principles § "Counter-Argument Requirement", each of which exists at the application head; the guard runs on the application PR as a required check`

---

## 10. Application (after ratification; one PR, Peter-merged)

1. **Order**: #895 merged; this ballot ratified; #896 ratified with its three lines re-pointed (§ 5). This ballot's application may ride #896's application PR or follow it; if they ride together, Item 6's charter clause is moot.
2. **Author**: Thurgood, every hunk (F12′ for the charters). Branch `ballot/apply-delegation-decision-classes` from `main`.
3. **Edits**: Items 1–11 exactly as written; `<application date>` filled.
4. **Profile**: operative-set items for every changed unit (Thurgood, profile author); the new TCP unit's items; Item 12 per F-1.
5. **Seat acts** (the authoring commit never moves a `canonicalHash`): **Stacy** re-confirms (C16) and re-signs (C1) the changed units of Start Up Tasks, TCP (the new unit included), Core Goals, AICP, Agent-Directory and Thurgood's charter; **Ada, Data, Kenya, Lina, Leonardo, Sparky and Stacy** each re-confirm their own charter unit and re-sign their consumer overlay.
6. **Regenerate**: `.claude/agents/*`, `.kiro/agents/*`, `CLAUDE.md` inputs, `canonical/_consumer-output/**`, `canonical/generated.lock`. `122-diff-guard` green.
7. **Item 13**: the dial record's lines and archive move, in the same PR.
8. **Straggler sweep**: `git grep -n -E "STOP and WAIT|stop-and-wait|Stop-and-wait|the pick is the human|makes final decisions|makes all final decisions|wait for user authorization" -- .kiro/steering governance canonical/agents canonical/profiles/consumer .kiro/hooks/RELEASE-FLOW.md`. Each hit is fixed as EXECUTION of the item it restates, left with a reason, or stops the PR. Known hits outside the items: `governance/AI-Collaboration-Framework.md` Protocol 1 (Item 6); TCP L6 (the frontmatter `description:`) and L12 (`**Purpose**`), which say "stop-and-wait", rewritten to "when to carry on or stop".
9. **Tests**: `npm test`; `tools/agent-generator/__tests__/partition.golden.test.ts` must stay green (the item 3 anchor is kept). A red in `tools/agent-generator/__fixtures__/g1-renderings/**` (Lina's) stops the PR and goes to Lina; it is not adapted.
10. **Index**: `rebuild_index` after merge (PSP and PDW are served).
11. **PR body**: an `**Edit kind**:` line per changed governance file, LAW citing this ballot (sites 2–9 and 11), EXECUTION for the sweep fixes.

---

## 11. What could not be placed without stretching Peter's words

1. **F-2's "One ballot delegates this, once" names more than this ballot carries.** The outline says that ballot "replaces the write-scope grant machinery (row 7), the `Consulted`-line count (row 6), the `Agent:`-trailer question (former F-1) and most edit-kind lines (row 4)". Peter approved two ballots and seven points; none of the seven removes those rows, and each depends on OWNERS and computed reach, which do not exist. This ballot does not claim to be F-2's whole ballot. Whether 131 still owes one, or this pair discharges F-2 with rows 4, 6 and 7 left to 131's own units, is Peter's to say; I have not decided it.
2. **"Seats disagree" has no deadline.** Thurgood R1 asked for one; Peter's text has none. Left out (Item 1, "Not adopted").
3. **Peter's blind sample has no mechanics.** Who draws the sample, how big, how often, and where the result is recorded are not in his words. Item 1 says only that it is his, asks one question, and is kept apart from Stacy's counts.
4. **The 131 freeze.** § 4(d) says "no new law except deletions until the rehearsal is green for N releases". Whether it binds while 131 is parked is unverified (Sparky R1). If it binds, this ballot's net addition (§ 6) is a conflict Peter must rule.
5. **The legacy-plan transition** (Item 9's last sentence) is my addition, not an approved point and not a consult position. Without it, Stacy's rule would make every unit of an old plan ready at once.
6. **The health check is overdue** (Stacy R1, Thurgood cross: the newest record is `2026-10-17.md`). It is mine, it is not in this ballot, and it is owed before application.

---

## 12. Consult record, spliced byte for byte

The orchestrator's briefs and the answers are in its folder `consults-2026-11-27/answers-865-866/` and are not committed. Each answer below is spliced byte for byte inside a four-backtick fence: the bytes between the fence lines are the file, and their sha256 is the one given (first 16 hex digits in the heading; full value in the line under it). Briefs: `delegation-consult-brief.md` `dd3058ebdcb64472…`; `delegation-cross-read-brief.md` `1508682669ebd4a0…`; `stacking-solution-round-brief.md` `9bfff9b5a5f1fa09…`; the orchestrator's brief for this draft, `delegation-ballots-draft-brief.md` `bb96a92f0fd433fb…`.

### Round 1 — the nine answers (read at `ff0d3ff67` or `35456bdbc`, as each says)

#### `thurgood-delegation-r1.md` (`6813c2c468a8481f…`)

sha256 `6813c2c468a8481f13c884cc8d19fb694852dfaaff97276629273a78d603f6fd`

````markdown
# Thurgood — delegation slice, R1 (read only)

**Read at**: `origin/main` `ff0d3ff67`; #895 at `32cbfaf26`; #896 at `origin/ballot/values-and-humorphism`. **Conflict**: I own 131, I hold #895 and #896, and I would formalize the slice. Every "keep my work" answer below is suspect for that reason, and Stacy should attack it.

**1. (b), split in two.** Ballot 1 covers the decision classes, the triggers and continuing within a plan. Ballot 2 covers seat merges and stays dormant until its preconditions in item 4 hold. Under (a), the 10-24 freeze and the record-before-unit gate would cost more than the delegation saves. Under (c), forks keep going to Peter's sittings with no end date.

**2. Classes.** #895's twelve forks show the line (*verified*, § 13). F-11 and F-12 (which reader, which walk) were technical, and I would have decided them. F-4, F-8 and F-9 decided ownership, and Peter changed or questioned three of them. That puts "who owns a surface" in Peter's column. "Mostly as recommended" is not the whole record: on ownership he changed the outcome. What is missing: **who owns what** belongs in Peter's column, and "seats disagree" needs a deadline, or it stalls the same way the sittings do.

**3. Continue.** Also stop on:
- an open `**Open for Peter**:` question;
- a consult that objects;
- a `MISSING` instrument;
- a red check you cannot fix within the unit;
- a governance path appearing mid-unit.

"Approved plan" means a **merged** `tasks.md`. Within a unit, continuing is simple. Across units, TCP point 3 makes the next unit wait for the merge, so continuing becomes stacking by default. Allow one level of stacking, declared with `Stacked-on:`. #896's proactive line ("At a task boundary … stop") contradicts this rule. One of the two texts must change before both are ratified.

**4. Merges.**
- **Trustworthy**: the 21 required contexts with did-it-run floors (*verified*, `verify-gate-registration.sh` L71–98).
- **Not trustworthy**:
  - `completion-criteria-parity` checks presence, not truth.
  - `merge-hold` is **not required** (*verified*), so a seat merge could skip past an open question.
  - Only Android tokens are promoted on native.
- **False greens** (*verified* unless marked):
  - The performance lanes selected zero tests for about two months (Start Up Tasks note).
  - 16.0.0 shipped false text past green checks and a pass (131 row 10).
  - The #148/#194 class: CI started zero runs.
  - #775 was merged by mistake (*memory record*).
- **The guardrails fail as written.** Every PR's author and merger is `3fn` (*verified*, #893–#899). "A second seat merges" cannot be checked. Path classification must be a check, not the author's say-so.
- **What a seat may merge.** Leave out consumer-facing paths and `src/**`, and what remains is scripts, tests, `.kiro/issues` and the harness. The value is small.
- **The 10-24 condition.** If it stays, ballot 2 stays dormant. If it goes, I still require `merge-hold` to be required and the classification to be computed.

**5. Not enough.** `writeScope` says who may *write* a path. It does not say whose surface a change *reaches*. Three areas are in no seat's scope: `.kiro/docs/ballots/**`, `product-mcp-server/**` and `.kiro/steering/**` (#895 § 8).

**6. Remove:**
- the Start Up Tasks item 3 block;
- TCP's three STOP rows, merged into one rule;
- the `**Class option**:` line and AICP step 3 on technical forks;
- Open-for-Peter holds on technical forks.

The per-unit report must be the existing summary doc, not a new record.

**7. Law sites.**
- Start Up Tasks 3 and 7.
- TCP sequences, § Completion State 3, 4 and 6, the Merge Rule, and Key Rules.
- AICP step 3.
- Agent-Directory: Primary Agent and Human Lead.
- **Core Goals** ("Peter merges … authorization act"), which is identity law.
- Process-Development-Workflow step 7.
- All eight charters ("Peter … makes final decisions"; my own "NOT Autonomous").

The charter edits mean a signing round.

**Collision with 131**: low, if "own surface" is defined as "the seat whose write scope lists the path". OWNERS renders into `writeScope` (row 7), so the definition carries over. **#895 is not wasted**: its § 3.3 map is the hardest part of OWNERS's content. What 131 might replace is the mechanics (dispositions rows, signatures). Ratify it as is. The Item 7 and 8 text still needs Peter's reading.

**8. #896.** Amend it to "return the decisions that are the human's (goal, values, burden, hard to undo) as options with their costs". As written, it sends every fork back to Peter.

**Option**: (b), as two ballots, the merge ballot dormant. **Surviving counter-argument**: the after-the-fact review rests on claims passes that one model family writes. A technical decision Peter would have reversed may never surface, so "a review finds nothing to reverse" can look like success when nobody was looking.
````

#### `stacy-delegation-r1.md` (`07eab31cc9863b61…`)

sha256 `07eab31cc9863b613e5ebc76419763f986048c30f3fe0065b6ea2ece06746add`

````markdown
#### [STACY DELEGATION R1]

Read at `main` `35456bdbc`. Also flagged: the newest health-check record is `2026-10-17.md`, so the health check is 42 days old and overdue (Thurgood's).

**Premises verified**
- **V1. Merger identity.** On the last 8 merged PRs, the author and `mergedBy` are both `3fn` (`gh pr list`), and the seats' token is `3fn` too (`gh api user`). GitHub cannot tell a seat's merge from Peter's.
- **V2. Branch protection.** `strict: false`, 21 required contexts, 0 approvals required.
- **V3. Shipped files.** `package.json` `files` ships `governance/`, eight steering docs, `src/tokens/**`, and component schemas and platform code.

**1. (b).** My records show the cost is the sittings. In 129's closeout, CP-6 ("dispatch the harness on the merged tree?") waited for Peter, and he answered "Proceed as recommended" (`129…/evidence/2026-11-08-peter-rulings-closeout-questions.md`). Under (a), 131 is still parked behind 132. Under (c), nothing changes.

**2. Classes.** CP-6 would have been decided by its owners. CP-5 (a false adopter-facing `Themes:` line) would have come to Peter at once as a burden. Instead it waited for the release report. Two things are wrong:
- The draft's list of what Peter decides drops two items: F-2's ruled "removing or weakening checks that run the real artifact", and token creation (Core Goals). The slice has to carry both.
- "Can be undone" is judged by the seat making the decision, which is self-attestation. A non-model proxy is needed: the packed bytes are unchanged.

**3. Continue.** It should also stop when:
- the previous unit is unmerged, since continuing would be stacking, which is Peter's call;
- the next step's unit needs Peter's merge;
- the unit has an open `**Open for Peter**:` line, or an open finding on its own surface.

"Approved plan" means a merged `tasks.md` or a ratified ballot, never a conversation.

**4. Merges.**
- **Checks I trust to carry a merge:** Jest, `tsc`, Consumer Guard, `merge-hold`, `law-ratified`, and the promoted harness contexts. I do not trust `completion-criteria-parity` for this: green is not honesty.
- **False greens already on record:**
  - CP-5 merged green.
  - CP-1: parity stayed green while Task 15 went unevaluated.
  - CP-6: under `strict: false`, the merged tree was never measured.
  - 127's first owed-set run.
- **Guardrails.** Path classification fails: `src/generators/**` is not in `files`, yet it writes `dist/`. Decide "consumer-facing" by comparing the packed bytes at base and head, and require the branch to be up to date for seat merges.
- **10-24 condition.** With the packed-bytes test, the condition does not touch the eligible set (records, tests, scripts that do not ship), so replace it with that test. With paths only, keep it.

**5. Own surface.** Not enough. `writeScope` is a permission map that many seats share (`.kiro/specs/**` is in eight charters), not an ownership map. Merge eligibility needs only two things the system already computes: `law-ratified`'s governance paths, plus the packed bytes.

**6. Remove:**
- Start Up item 3's per-task stop;
- the STOP steps in the Task-Completion sequences;
- `**Open for Peter**:` lines on technical forks, replaced by a `**Decided**:` line rather than added beside it;
- AICP step 3 and the class-option rule, narrowed to Peter's classes;
- the Consulted-line count in my counting block (row 6 D). That is a charter edit, so its text is Thurgood's.

**7. After-the-fact review.**
- **The unit report.** One `**Decided**:` line per decision: the choice, the alternatives, the cost to reverse, and the check run ID at the merged tree. Generated, not summarised.
- **The claims pass** adds one read: a deviation from `tasks.md` with no line is a finding, and so is a named check that did not run. Whether a decision was good is not mine to read.
- **Peter's measure.** "Nothing I would have reversed" is falsifiable only as Peter's own blind sample: `k reversed / N read`, kept apart from my counts, like J. If I measured it, it would be the model grading itself.
- **The second-seat merger** is the same model family, and by V1 it cannot be verified. It is a real check only if the merger pastes something decidable. Otherwise it is row 6 again.

**8. #896's Empowering line.** It reads right only if "the human's decisions" points to the decision classes. Read on its own, it keeps today's practice of returning every fork. I flag that; the wording is not mine to draft.

**Option: (b)**, with merging decided by packed bytes, an up-to-date branch, and a merge record.
**Surviving counter-argument:** every guard above reads what agents wrote or how the platform is configured, and V1 means even "who merged" is an agent's claim. Peter loses his one platform-fact act, the merge, and what he gets back is a report that seats produce and I audit, all one model family.
````

#### `ada-delegation-r1.md` (`70409f4102e9c1ad…`)

sha256 `70409f4102e9c1ad066ca9fd86a2197073b44903cd441ad990ac7bbde518085b`

````markdown
# [ADA R1] Delegation slice (read-only consult answer)

Read at `main` `35456bdbc`, the #896 ballot at `origin/ballot/values-and-humorphism` `b9f9d5693`, and the required checks via `gh api` today. Premises are *verified* unless marked.

**1. (b).** Fix-first (§ 4) makes owners the fixers, and my two P1 records are waiting (#870, #873). (a) would put OWNERS and computed-reach consults ahead of those fixes and ahead of 132. (c) keeps every technical fork queued for Peter's sittings.

**2. Classes.** The split works for my seat. #870's record (`.kiro/issues/2026-11-27-ios-component-token-type-map-breaks-six-families.md` L113–119) shows both directions:
- *Mine under the split*: the reference-path shape and where the guard fixture lives (the harness consumer or Consumer Guard). Today, the fixture alone needs a spec row or grant.
- *Correctly Peter's*: whether `generate` warns or fails. A failure is a burden on adopters, and Req 13.2 ties it to a major.
- *Wrongly placed*: "can be undone". A published npm version cannot be reused, so anything that reaches the tarball is undone only by a new release. Q3b (`2026-11-08-q3b-…`) is a selector-shape change to emitted CSS. It stays Peter's under the burden rule, and that placement is right.

**3. Stops beyond the triggers:**
- a red required check that the plan's own work cannot fix (#896's "never bypassed" line);
- an unanswered `**Open for Peter**:` on the unit;
- reaching a path the slice excludes;
- the § 4(d) freeze.

Continue within the unit and across its parents. Do not stack a new unit before the prior merge (stacking stays Peter's explicit direction). Stacked branches multiply what a bad merge drags with it. #896's proactive line ("stops at a task boundary with a report") must be amended in the same ballot, or the two laws conflict.

**4. Merges.**
- *Trustworthy enough*: `lane-typecheck`, `lane-functional-root`, `lane-build-validate`, `Consumer Guard` and `law-ratified`, but `law-ratified` only for existence, never for meaning. `harness-android-tokens` is required. No iOS harness context is required.
- *False greens*:
  - #870 and #873 shipped in 16.3.0 with every check green. `generate` exits 0, and the harness compiles only the `init` scaffold (record L73, L109).
  - `test:performance` selected zero tests from May to July 2026 (Start Up Tasks item 4).
  - #824 (a false `Themes:` line).
  - #775 was merged after it was superseded (2026-11-08, verified with `gh`).
- *Guardrails*: in my domain, a second seat merging is the same model family again. Classification decides whether the guardrails hold. Class option: **consumer-facing = any path that lands in the packed tarball or generates something in it**, computed from `harness-tarball-files.txt` or `npm pack --dry-run`, not from a hand list. That excludes `src/tokens/**`, `src/generators/**` and `src/cli/**`, so most of my merge benefit is records, tests and scripts.
- *10-24 condition*: kept, it measures time, not coverage. The #870 lane stayed green because it could not see the class. Replace it with coverage: the per-family fixture on both paths. For tarball-excluded PRs the condition is moot either way.

**5. Not enough.** `writeScope` finds the author's own paths. It does not find reach: a generator change alters what every component reads, which is Lina's surface. `.kiro/specs/**` and `.kiro/issues/**` sit in many seats' scope (*unverified* count). Use it for "own surface" only, never for "crosses no one".

**6. Removes:**
- grant-record PRs for an owner's own paths (#828 and #853 class);
- Start Up Tasks item 3 inside an approved plan;
- non-LAW Edit-kind lines (map row 4);
- `**Consulted**: none needed` lines for owner-internal choices;
- AICP step 3's "the pick is the human's" for technical forks (it keeps the human's classes).

**7. Hardest to undo:**
- published versions;
- token, CSS-property and `DesignTokens` names (the flat `_wcag` removal needed Peter);
- generated type shapes (`DesignerPunkTheme` members, `<Name>ThemeFamily` cases);
- theme selectors;
- token creation (already Peter's).

**8.** Change it to "return the human's decisions (the classes in <ballot>) as options with their costs". Unbounded, it re-sends every technical fork to Peter.

**Option: (b)**, with tarball-computed exclusion and the coverage form of the condition.
**Surviving counter-argument**: the slice grants autonomy before OWNERS and computed reach exist. The mistakes most likely in my seat are generator defects that no check sees, and the slice can only exclude them, not catch them. Its value to me is deciding and continuing, not merging.
````

#### `lina-delegation-r1.md` (`e1074a678968e697…`)

sha256 `e1074a678968e697b338be6ec9071a02923dc12fe27a096c98f3cd19b6fa15a8`

````markdown
# Lina: the delegation slice (R1, read only)

Read at `main` `35456bdbc`, 2026-11-28. Nothing committed.

**The main premise (verified, `package.json` `files`).** Almost everything I own ships. That covers schemas, `contracts.yaml`, `component-meta.yaml`, iOS `.swift`, Android `.kt`, `application-mcp-server/src/` and `governance/`. Web sources ship too, built into `dist/browser`. What does not ship: `.kiro/specs/**`, `.kiro/issues/**`, tests, and `tools/agent-generator/**`. I have not checked whether `dist/generator` is built from `tools/`.

**1. (b).** My waits were technical and in my own scope:
- #641: nine one-character Swift fixes, which waited for "Proceed as the team recommends";
- #875: a build-provenance fix in my own server, which waited for Peter's "Let's do the rebuild".

(a) competes with Spec 132, which I co-own and which is 131's park trigger. (c) keeps those waits.

**2. Decision classes.** The split works, with one change: **separate the decision class from the merge class**. Under the slice I would have decided #641 myself. It is a bug fix, it adds no burden, and it can be undone. But it ships, so its merge stays Peter's. #875 is less clear: it adds a field to `get_component_health`, and F-2 keeps "MCP contracts" with Peter. **Missing**: "consumer-facing" needs a mechanical definition. I propose `package.json` `files` plus the served MCP response shapes. **Wrongly placed**: an additive field in a served response is not a new burden. A rename or removal is.

**3. Continue within an approved plan.**
- **What should also stop it**:
  - a red check on the branch;
  - a next step that crosses another owner's surface with no read yet;
  - an open `**Open for Peter**:` that the step depends on;
  - a parked spec. Continuing never un-parks one.
- **Units and stacked branches**: continue freely inside a unit. Cross to the next unit only after the prior unit's merge. Never stack automatically.
- **The stop rule**: "stop" becomes "report at the end of the unit".

**4. Merges on green.**
- **Trustworthy today**:
  - the Jest functional lanes, for what they cover;
  - the generator diff-guard;
  - consumer-guard;
  - tool-boot-smoke.
- **Not trustworthy yet**:
  - native behaviour and accessibility, which nothing checks (row 10);
  - `ReadinessCompliance.test.ts`, which checks itself (row 19);
  - `merge-hold`, which is advisory (its header, L7);
  - the native harness, which is compile class only. I have not checked whether it is required.
- **False greens (verified)**: #695 (an unclosed `/**` at `ContainerCardBase.ios.swift` L816) and #641 (`@Environment(.dpTheme)` ×9). Both were broken Swift that shipped under green CI for months.
- **The guardrails**: the second seat is the same model family, so it adds no independent judgment. Its real value is that no author merges its own PR.
- **Peter's 10-24 condition**:
  - **Non-shipping paths**: my answer does not depend on it. Seats can merge those now.
  - **Shipping paths**: keep it. A green compile lane would have caught my two false greens, but behaviour stays unchecked.

**5. "Own surface" before OWNERS.** Not enough. `.kiro/specs/**` and `.kiro/issues/**` are in several seats' scopes, and `writeScope` says who may write, not whose surface it is. For my shared docs, #895's lists still need the contested rows ruled (my write-scope answer).

**6. What the slice removes**:
- Start Up Tasks 3's "Do NOT automatically proceed", for in-plan steps;
- the relayed `**Authority**:` quote on in-scope technical fixes;
- Peter's merge of PRs that touch only records and specs;
- the class-option line on technical forks that no longer reach him.

**7. Where a merged mistake is hardest to undo.** A merge can be reverted until the release tag. After the tag, an npm version cannot be republished. The surfaces that bind consumers most:
- custom-element tag names;
- prop names and their web form (#608);
- `contracts.yaml` concept names;
- the public Swift and Kotlin APIs;
- component token names in `.tokens.ts`.

**A fork for Peter**: exclude consumer-facing changes at merge, or gate them at the tag. Gating at the tag is cheaper, but a revert after many merges gets tangled.

**8. #896's "Empowering" line.** It reads right. Two edits are owed:
- "the human's decisions" should point at the decision classes;
- AICP step 3, "the pick is the human's", becomes "the owner's, for technical forks".

**Option: (b)**, with seat merges for non-shipping paths now and the condition kept for shipping paths.

**Surviving counter-argument**: most of my work ships, so the merge half barely touches my seat. Deciding a fix that only Peter can merge still leaves the fix waiting. The slice may cut fewer of my waits than it promises.
````

#### `leonardo-delegation-r1.md` (`d904f2489307ed08…`)

sha256 `d904f2489307ed082d2fc188c3064b176c7ce017818a7e4059404f82f0b9d8ec`

````markdown
#### [LEONARDO DELEGATION R1]

*Interested party. Read at `main` `35456bdbc` and #895's head `32cbfaf26`, by `git show`/`grep`. Verified means read there. No repository file edited.*

**1. (b), framed as the autonomy dial being elected.** 125-B Req 15 already defines this as "a policy section amending Task-Completion-Protocol scope — NOT new machinery". `.kiro/issues/2026-10-24-autonomy-dial-re-deferral-trigger.md` (verified) has the trigger "the first recorded stop-and-wait friction incident". Peter's "keep the work going vs stop and wait" is that incident. So the slice discharges an open record. It does not add a new one. (a) would contest 132's first family. (c) leaves Peter's direction sitting in chat.

**2. Classes.** The `idiom:` ballot (`2026-10-30-screen-spec-idiom-per-node`, verified) moved from R8's "existing branch" form to a per-node form. That is a technical deviation, and Kenya, the affected seat, agreed with it. It still waited two days as a fork. Under the split, Kenya and I would have settled it. But it was a LAW edit to a packed doc, so ratifying it would still have been Peter's. For my seat the slice changes little, because nearly all my output reaches consumers.
- **Wrongly placed:** "can be undone". A served doc can be reverted in git, but not in a consumer whose agent has already written screen specs on it. Reversibility has to be measured where the change reached, not in git.
- **Missing:** design direction. That means visual direction for new surfaces, the color strategy and the design philosophy. This is Peter's expertise, not "past" it. Keep Impeccable's Novel gate.

**3. What also stops it:** a red check; an instrument marked MISSING; any sequential formalization gate; an `**Open for Peter**` marker; a ballot merged since the plan that touches the plan's surface; the end of the merged plan.
- Continuing is allowed inside a unit. A dependent unit starts only after the earlier unit merges. Stacking stays Peter's call.
- **"Approved plan" needs an oracle.** For specs, that is a merged `tasks.md`. For screens there is none: my approval-field inbound to 131 becomes a dependency for product work.

**4. Merges.**
- **Trustworthy today:** the required suite, `tsc`, `pack-assert`, `merge-hold`, `law-ratified` and `consumer-guard`.
- **False green:** 16.0.0 was green and passed, and still shipped false `--help` and `sync` text and a wrong `exports` entry (131 § 3b row 10). Every check that ran was green, and the defects sat on the consumer path, where no check runs.
- **Path guard:** `files[]` packs `governance/`, `.kiro/steering/*`, `mcp-server/src/`, `dist/**` and `bin/` (verified). Excluding by path is safe, but it leaves almost no code eligible.
- **Second seat:** the same model family. It is worth having only as a check against self-merging.
- **The 10-24 condition:** my answer barely depends on it. If it is kept, nothing merges yet. If it is replaced, I accept merging now for paths outside the pack listing and the served docs. Packed paths could qualify later, but only when a pack-diff is empty, and no pack-diff exists yet (verified).

**5. No.** `writeScope` says where a seat may write, not what it owns. `.kiro/specs/**` and `.kiro/issues/**` are shared, and `product-mcp-server/**` is in no seat's scope (the record on #895's branch). #895 covers `governance/*.md` only. Until OWNERS exists, define a seat's own surface as the Primary Artifacts in a merged `tasks.md` row (already mechanical), plus `writeScope`, plus #895. Anything else is a crossing.

**6. Removes:**
- the autonomy-dial record and Req 15's re-deferral loop;
- per-occasion DLG records like #569;
- the examples in Start Up Tasks item 3, about 20 lines cut to one rule;
- Peter's merge on PRs outside the packed paths;
- **Open for Peter** forks on technical-only choices.

AICP step 3 changes from "the human's" to "the owner's; Peter's for his classes".

**7. Consumer-facing** means the packed set, the served docs, `tool-manifest.json`, generator output and the screen-spec format. Its readers are adopters, designers and **consumers' agents**. "Burden" fits escalation, which happens before a decision. It is the wrong line for excluding merges, for two reasons. The author grades it. And it misses changes that add no burden but change what a consumer's agent recommends, such as `matchConfidence` or ranking. Four of six 10-24 repairs showed only on upgrade.

**8. Empowering** should read: "Return the human's decisions (the goal, values, burden, design direction, anything irreversible) as options with their costs. Make your own decisions and report them." Without the scope, the line returns every fork to Peter.

**Final: (b), as the dial's election, with merging limited to paths outside the packed set. Residual: almost every change I make reaches consumers, so for my seat this slice mostly renames Peter's queue rather than shortening it. Until a pack-diff and a screen-approval oracle exist, the freedom is real for system plumbing and nearly empty for product work.**
````

#### `kenya-delegation-r1.md` (`33028379f9ce6cb8…`)

sha256 `33028379f9ce6cb8ae3c1ba2f802a8817e850a91e302c87f100399e7885ff2ea`

````markdown
#### [KENYA R1] — delegation slice (read only, at `main` `35456bdbc`)

**1. (b).** Spec 132's iOS half is my next work. It will turn up many mid-unit technical picks (runner, runtime, test shape). Under (c) each one waits for a sitting, through the same first family that unparks 131. (a) would pull OWNERS, the rehearsal and the freeze in ahead of their evidence. One caution: 131's freeze is "no new law except deletions", so the slice should remove at least as much as it adds (item 6).

**2. Classes and triggers.** The split works for my seat. Under it, one call would have been mine and one would correctly stay Peter's.
- **Mine under the split.** On P-6, Peter was asked "iOS 17.0 (7.6 GB) or 17.5 (7.3 GB)?" (`.kiro/issues/archive/2026-11-27-ios-17-runtime-probe-owed.md`, *verified*). That is a technical pick. I would decide it and report it.
- **Stays Peter's.** Raising the minimum to iOS 18, which drops three iPads, is a burden on adopters. It went to him correctly (ballot `2026-11-27-core-goals-ios-minimum-18`, *verified*).
- **What is missing.** That burden looked like a technical pin, since `deploymentTarget` sits in `harness/pins.yaml` (*verified*). The burden class should name its members by example: a platform minimum, a support claim, what an adopter can install or build. Without examples, burden decisions get classed as "technical" by the seat that wants to proceed.

**3. Continue within an approved plan.** Beyond the three triggers, it should also stop at:
- an `**Open for Peter**:` line;
- a `MISSING` instrument;
- a red required check that would need a waiver;
- a plan that exists only in chat, not in a merged `tasks.md`.

It interacts with the rest as follows:
- Inside a unit, continuing to the next subtask is safe.
- Across units, the next unit still starts from `main` only after the prior unit's merge.
- Stacking stays Peter's direction. Continuing should never create a stack.
- The stop rule shrinks to the triggers plus these stops.

**4. Seat merges.** No iOS check is required today. `EXPECTED_CONTEXTS` lists `harness-android-tokens` and no iOS context (`tools/agent-generator/verify-gate-registration.sh`, *verified*). Both iOS contexts met conditions 2, 3 and 5 (86-run streak, 0 infra; stability record at `400f55272`, *verified*), but neither is promoted. Even a green proves less than it sounds:
- `harness-ios-components` is green when its errors equal **49 pinned expected errors** (*verified*). It catches new breaks, not a clean compile.
- It is compile only: built for 18.0, never run on 18. Item A of the iOS 18 floor record is owed.
- The fixture does not reach the six-family type-map defect: `generate` exits 0 and the Swift fails to compile (`2026-11-27-ios-component-token-type-map-breaks-six-families.md`). Under my reading that is a coverage hole, not a false green. I know of no false green or bad merge on iOS.

`src/**/platforms/ios/**` ships, so it is consumer-facing and excluded anyway. What remains for my seat is records, specs and `harness/ios/**`. `harness/ios/selftest/**` and `harness/expected/**` must classify as "weakening a check that runs the real artifact", because a lane change goes green on the lane it changes. **Peter's 10-24 condition**: zero releases have closed with the lane (*unverified*: U1 #707 merged after 16.2.0's S). If he keeps the condition, iOS seat merges are months away. If he replaces it, I would replace it with **path coverage**: a seat merges only where a required non-model check covers the changed path.

**5. Own surface.** Not enough. `writeScope` says where a seat may write, not whose surface a path is: `.kiro/issues/**` is in everyone's scope. Lina owns the iOS sources, but I am the affected seat for them. My `pins.yaml` ownership is one section of the file. My lane ownership starts when the first iOS context is promoted. None of that is path-expressible. #895 decides "governance path or not", not "who must read".

**6. Removals.**
- Start Up Tasks item 3's blanket stop, replaced by the stops above.
- `**Consulted**: none needed` on own-surface record PRs.
- Peter's merge of record-only PRs (e.g. #886).
- For my charter's ballot: whether P7's Thurgood review on a pin move that passes P1–P6 can drop.

**8. #896.** Narrow it: "return to the human only the human's decisions — goal, values, burden, the irreversible — as options with their costs; decide the rest and report it."

**Option: (b).** What survives: the classification of each decision is made by the seat that wants to proceed, the second-seat merger is the same model family, and on iOS no required non-model check stands behind either.
````

#### `data-delegation-r1.md` (`ba1e69b4eea97067…`)

sha256 `ba1e69b4eea97067ffd2ce61da3a13b1ab4083591a7af179b09856cf43716fc7`

````markdown
#### [DATA R1] Delegation slice

Premises read at `origin/main` `ff0d3ff67` unless marked.

**1. (b).** Most of my waits are records-only PRs and plan steps that sit until a sitting: #869, #881, the #878 grant then the #884 fix (verified, `git log`). The work over the next stretch is Spec 132's Android half, and it will throw up many technical forks (the AGP range, the API-26 floor test). (c) leaves the stop-versus-continue conflict in place for exactly that work. (a) pulls the same seats into 131 while 132 needs them, and 131's freeze is per platform, so native would not lift it anyway (§ 4(d), verified).

**2. Classes.** Example: `.kiro/issues/2026-11-27-harness-android-transient-resolve-classified-ordinary.md`. Today the choice between `--info`, retry and "stands" goes to a spec row or grant that Peter merges. Under the split it is a technical-requirement deviation, so Thurgood and I decide it, write it down and report it. **Wrongly placed**: "can be undone". A merged pin or expected-list move can be reverted in git, but a release it shipped cannot. Judge reversibility at the release, not at the merge. **Missing**: a change to a check is never "confirmed by checks". F-2 already keeps "removing or weakening checks" with Peter. The slice has to say that too, and include `harness/**`, `scripts/harness/**`, `.github/**` and pins.

**3. Continue also stops at:** a red required check or a red push run in my lane; an `Open for Peter` line that the next step depends on; a `MISSING` instrument; the end of the unit when its PR is unmerged. Continuing never means stacking, which stays Peter's explicit act. At the end of a session, write the unit report first, because I do not persist between sessions.

**4. Checks.**
- **Trustworthy, compile class only:** `harness-android-tokens`. It has been required since #717 (2026-11-07), and one release, `v16.3.0`, has gone out since (verified). Its oracle is Gradle, not a model.
- **Not trustworthy yet:**
  - `harness-android-components` is not required, and its 11-27 red was a misclassified transient.
  - `android-render-probe` (#884, 11-27) has no history.
  - No check covers behaviour or TalkBack, and the API-26 floor test is still owed.
  - The Jest Android reads are assertions a model wrote.
- **False greens:** none recorded on the Android compile lane (grep). The one false green was in the measuring script, which hid finished Android jobs; it was fixed 2026-11-08 (archived record, verified).
- **Bad merge:** #775 merged while superseded (*unverified*, orchestrator memory). No check reads supersession.
- **Gap:** between Thurgood's sessions, the push-run red reaches only Peter's notification for his own merge (demotion charter, "Honest reach"). Seat merges remove that reach, so the slice needs a reader.
- **10-24 condition:** kept as written, it blocks every seat merge today. Replace it with a per-class condition: a class becomes seat-mergeable once the checks that measure its risk are required and clean for N releases. Either way, almost everything the native lanes gate is consumer-facing and stays excluded. So the native lanes carry little of this slice.

**5. No.** `writeScope` names `harness/pins.yaml` whole, but I hold only the `android:` section. `.kiro/specs/**` and `.kiro/issues/**` are in every seat's scope. My lane's "not yours" list is prose. Records can be read mechanically from their `**Owner**:` line (`issues-owned.sh`).

**6. Remove:**
- Start Up Tasks item 3's stop at every boundary, and its "NEVER" examples;
- Peter's merge of records-only and own-spec PRs;
- `Open for Peter` lines on technical forks;
- AICP step 3's "the pick is the human's" for technical forks.

**8.** Scope the line: "return the human's decisions as options with their costs; decide your own, and write down why".

**Option: (b)**, with checks excluded and records and own specs as the first seat-merge class. **Surviving counter-argument:** Android behaviour has no check. A bad technical call in rendering or accessibility passes every gate and the after-the-fact review. Today it surfaces only at Peter's first real-app build (`2026-11-28-real-app-first-build-read.md`), which may be months away.
````

#### `sparky-delegation-r1.md` (`1915a1866fefea5f…`)

sha256 `1915a1866fefea5ff61b86b89c7176c3c54f14eba00998633f19cc5e3e10f604`

````markdown
#### [SPARKY R1] delegation slice (interested party; read at `main` `35456bdbc`)

**1. (b).** My open web forks wait on a parked spec. The real-browser lane (`.kiro/issues/2026-10-25-real-browser-test-lane-for-form-participation.md`, *verified*) has been "Peter's fork" since 10-25, and its Trigger is 131's requirements. Under (c), it waits for 132's first family. (a) puts OWNERS and computed reach in front of a small change.

**2. The split works for me.** *Decided instead of waiting:* the browser lane. It is a technical choice inside the goal (components that really work), it can be undone, and Thurgood and I own it. It would have been settled in October. *Unchanged:* Q3b, the subtree `data-theme` scope (`2026-11-08-q3b-…`, *verified*). Option (ii) changes the shape of the block every consumer's theme carries, so it is a burden and stays Peter's. I found no case where a decision of mine would have been escalated instead. That cuts one way only: in my work, review after the fact is the only backstop.

**3. Continue: what else stops it.** (i) A red, skipped or zero-run check. (ii) A finding that falsifies a premise of the next step. (iii) A next unit that depends on an unmerged PR. Continuing must never create a stack, so work an independent unit or stop. (iv) Any `**Open for Peter**` line. "Stop and wait" then reads: stop at a trigger, at an unmerged dependency, or at plan end. The unit report still goes out at every unit.

**4. Merges, web.**
- *Trustworthy today:* lane-typecheck, lane-build-validate, lane-functional-root, and Consumer Guard (`.github/workflows/`, *verified*). They establish types, the build, CSS structure and the fresh-install path.
- *Not trustworthy:* rendered behaviour. jsdom proves nothing about the cascade, inheritance into shadow roots, `light-dark()`, forced-colors, prefers-contrast, form participation, or Safari and Firefox.
- *False greens:* the checkbox form-submission defect passed jsdom (E1). The empty-theme `Themes:` line shipped false (#824). `exports` resolved to the unminified bundle (131 § 3b row 10). And #450 merged with a question open (*verified*, in the browser-lane record).
- *Guardrails:* the second seat is the same model family. Path-based classification works for governance paths. But in a design system nearly all of `src/**` ships in `@3fn/core`, so "consumer-facing excluded" leaves tests, scripts, harness and records. That is fine, but it is a small slice.
- *The 10-24 condition:* it names the compile lane and the fixture, which are native and say nothing about web. Kept, the web term should be "rehearsal green for N releases". Replaced, I can accept it for the narrow class, because consumer-facing is excluded anyway. Keep it as the bar for any later widening.

**5. Not enough for "surface touched".** `writeScope` says who may write, not whose surface a change touches. A `governanceAsLaw` lock is not ownership. My two consults are section-level (Web-Authoring-Standards § "Product Token Authoring (Sparky)", § "Screen-Specific Guidance (Sparky)"). Delegate only changes that sit wholly inside the author's `writeScope` plus #895's list. Anything else goes through the consult rule as today.

**6. Removals.**
- Start Up Tasks item 3: the example block and the "NEVER do this" block become one rule.
- TCP: the three STOP steps narrow.
- For internal PRs, "Peter merges on green" becomes a class rule.
- The `**Class option**` line drops from technical forks, which no longer reach Peter.
- Fewer `Open for Peter` holds.

**8.** It reads right only if "the human's decisions" is bounded by the classes. Proposed: "Return only the human's decisions, as options with their costs; decide the rest and record why." *(#896's exact wording unverified.)*

*Unverified:* whether 131's freeze (§ 4 (d)) binds now. If it does, item 6 is the ballot's case.

**Option (b).** *Surviving counter-argument:* it settles "own surface" on `writeScope`, a weaker proxy than OWNERS and computed reach. The merger is the same model family, so on web the real check stays absent until a browser lane exists.
````

#### `outside-delegation-r1.md` (`caa895715c1a52a8…`)

sha256 `caa895715c1a52a8ec41005ee823fda2a1f3bb67370aa85a5621b5ab6f3bc111`

````markdown
#### [OUTSIDE DELEGATION R1]

I read `origin/main` at `ff0d3ff67`, and #895 and #896 at their PR heads. I hold no seat, so I answer Q2 from the record. I am the same model family as the seats.

**1. (b), cut in two.** Land the decision classes, the triggers and "continue" inside a unit now. Hold seat merges as a clause that arms on a check. (a) reopens a spec parked for a reason that still holds. (c) keeps Peter answering "as recommended".

**2. Classes and triggers.** The draft's "What I decide" leaves out three things F-2 already RULED Peter's (131 § 5, *verified*): removing or weakening checks that run the real artifact; creating or removing tokens; merge authority and the agent model. Add a fourth: any change to a seat's scope or grants. Without these, the list hands the seats more than Peter ruled a month ago. Example: #895's twelve forks look "technical", but README L42 makes write scope always LAW. All three triggers fire only when a seat chooses to raise them. An overrun can be computed instead: the plan's estimate against the actual PR count and days elapsed.

**3. Continue.** It should also stop on any of these:
- a red required check;
- an `**Open for Peter**` marker;
- a MISSING instrument row;
- a fired record;
- a ruling that supersedes an open PR. #775 merged at 2026-11-08T13:33Z (*verified*) while superseded (*unverified*; orchestrator memory).

Keep the unit boundary a stop. Dependent units branch from a merged `main`, and stacking needs Peter. With seat merges added, "continue" would run a whole plan with no act by Peter at all.

**4. Merge.**
- **Trustworthy today**: the 21 required contexts (branch protection, *verified*) that execute the artifact.
- **Not trustworthy yet**: the iOS harness is not required. No CI step classifies "consumer-facing" or "own surface" (grep, *verified*).
- **False greens on record**: the `stability.ts` false pass (archived issue, 2026-11-07). 16.0.0 went green, then the 10-24 rehearsal found false shipped text (131 § 3b row 10). The #148/#194 runs started zero checks. MP-2 got through a merge by Peter (F30).
- **"Checks no model writes" is false.** Models wrote every check here. Only running them is non-model.
- **The decisive count** (my path script, approximate): of the last 100 merged PRs, 29 touch a governance path, 11 a consumer path, and **60 neither**. Those 60 include files that carry Peter's rulings (#844, #861), issue-row grants (#845, #853), a guard's list of tolerated violations (`pending.json`, #894) and a harness pin (#867). The drafted path rule would let seats merge authority records and loosen a guard.
- **A second seat adds no independence.** Use a required classifier that fails on excluded paths and on grant, ruling, pin and allow-list files.
- **On the 10-24 condition**: yes, my answer depends on it. Keep it, and compute "N green releases" from run results.

**5. Own surface: not enough.**
- `writeScope` uses globs, and no check compares it with a diff.
- Every seat holds `.kiro/specs/**` and `.kiro/issues/**`, so no record file has a single owner.
- #895's consults name sections, which a path check cannot see.

**6. Remove:**
- Start Up Tasks #3's ban, inside a unit;
- AICP step 3, for forks inside the classes;
- the `Consulted` and class-option lines on forks that no longer reach Peter;
- "during bake-in", only once the merge clause arms.

Record seat decisions in the existing "adaptations" line, not in a new record type. Also replace the falsifiers: Peter cannot spot a reversal "past my expertise", and "fewer forks" rewards silence. Count reverts and rehearsal findings traced to a delegated decision.

**8. #896's Empowering line.** Its second sentence ("never on your own report") is broken by the triggers as drafted. Keep the line, and make the slice obey it: each class names the non-model check that confirms its decisions. Reword the first sentence: "return the decisions the delegation ballot keeps the human's as options with their costs".

**Option: (b), split. Seat merges are held with the 10-24 condition kept, and the classifier is built first.** Residual: the opportunity and goal-deviation triggers stay each seat's own judgement. Nothing non-model fires them, and the model that would miss one is the one deciding.
````


### Round 2 — the cross-read, final positions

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


### Round 3 — the stacking solution round (Peter, 2026-11-29T14:41:31Z: "Run the three-reader solution round on stacking.")

Peter approved Stacy's rule for this ballot and Thurgood's for ballot 2 (2026-11-29T14:52:02Z), and ruled "(a) stop" on the outside reader's work-ahead shape (2026-11-29T14:58:44Z).

#### `stacy-stacking-solution.md` (`75c036f9ab5bc70a…`)

sha256 `75c036f9ab5bc70afa6d64ec30e455e0233ad5e55897d2fd1d4a9c493ab0c159`

````markdown
#### [STACY STACKING SOLUTION] (read only, `main` `35456bdbc`)

**Is Problem A worth solving? Barely, on the count.** The last 30 merged `task/*` unit PRs are #658 to #856, 2026-11-05 to 11-12 (*verified*, `gh pr list` plus each PR's commits). None declared `Stacked-on:`, and every one was based on `main`. Peter took a median of 32 minutes from PR open to merge. 8 took over an hour and 5 over four hours (#856, #672, #709, #774, #694). In four cases a dependent unit started within 10 minutes of a prior merge, branched from it: #708, #709, #711 and #777. Only one of those waited over an hour: #777 (U10) behind #774 (U5), 6h05m. During that window #775 (U11) was being worked from `main`, so the session was not idle. #777's own dependency was only U2, so the wait came from the chain wording, not from its code (*verified*, 129 `tasks.md` L135). The sample is one spec in one burst, and Peter's sittings are now bursty, so the tail may grow (*unverified*).

**Rule (ballot 1, TCP § "Completion State" point 3):** "At a unit's end the session reports, then starts any unit of the merged `tasks.md` whose declared dependencies have all merged, branching from `main`. If none is ready, it stops. Units declare their dependencies at the tasks round. Chain order alone is not a dependency."

**Cost:** a true chain still waits for Peter's sitting.

**Not solved:** parallel branches from `main` still merge untested trees under `strict: false`. That gap exists today and does not grow. It closes with ballot 2's `strict` precondition.
````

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


### Incorporation

- **Taken from every seat**: (b), split in two (all nine R1 item 1; all nine cross item 1).
- **Peter's list gains** F-2's ruled items (the outside R1 item 2; Stacy R1 item 2), "who owns what" (Thurgood R1 item 2), design direction (Leonardo R1 item 2), burden members by example (Kenya R1 item 2; Leonardo, Lina, Sparky and Data cross item 6), published names (Ada cross item 6), expected lists and self-tests (Kenya cross item 2; Stacy cross item 6).
- **"Can be undone"** is judged by packed bytes, otherwise at the release (Ada, Data, Leonardo, Stacy R1 item 2; all nine cross item 6).
- **The stops** come from eight answers' item 3 (Item 1).
- **The next unit** is Stacy's rule (Round 3), by Peter's approval; "if none is ready, it stops" by his ruling.
- **The measures** are the outside reader's counts plus Peter's own sample, with "fewer forks" a cost figure (all nine cross item 7).
- **The vehicle** is the dial's election, resting on F-2 (Leonardo R1 item 1; Ada, Lina, Kenya, Data, Sparky and Stacy cross item 5); Stacy cross item 5 is why it rests on F-2 too: Req 15 amends only TCP.
- **Left to ballot 2**: every merge position (cross item 2–3), `strict`, the stacking rule.
- **Not taken**: Leonardo cross item 5's split (ballot 2 as the dial) — Peter approved "ballot 1 as the dial election" (§ 1).
