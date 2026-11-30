# Ruling: the delegation stream (#896, #900, #901) — its scope, its end, and the stop rule after it

**Date**: 2026-11-30
**Owner**: Thurgood (drafter of the stream's three ballots; formalizer of Spec 131, which receives its handoff)
**Filed by**: Thurgood, under rule 10, in the PR that records the ruling (this PR). The ballots carry the same words in their rulings logs (#896 § 19, #900 § 13, and #901's text as carried into 131, its § 12), but those PRs are not merged, so this record is the ruling's committed home now.
**Class**: P3 improvement · charter *(set 2026-11-30, Thurgood, rule 12. It sets the scope of one stream of work and the rule that follows its end. Nothing is false while it is open, and no reader is misled.)*
**Trigger**: `path:.kiro/specs/131-governance-simplification/requirements.md` — 131's requirements are the event that owes this record's close, because from then on 131's own rounds hold everything this stream handed over, and an inbound to 131 can no longer be filed (Process-Spec-Planning § "Handoff Notes"). The stream's end event (below) comes first in the plan. When it happens, I append a dated outcome line naming its commit; that line closes the stream, not this record, and the stop rule runs from it until the Trigger fires. *(Set 2026-11-30, Thurgood, owner, rule 9.)*
**Handoff**: to Spec 131 — the inbound #900 Item 17 files at application (`.kiro/specs/131-governance-simplification/inbound-from-thurgood-<application date>-delegation-ballots.md`) and ballot 2's whole text, carried (`.kiro/specs/131-governance-simplification/inbound-from-thurgood-2026-11-30-seat-merges-ballot.md`); and to two records, each with its owner: `.kiro/issues/2026-11-30-decided-lines-script-owed.md` and `.kiro/issues/2026-11-29-adopter-delegation-ballot-owed.md` (both filed in #900; the second re-ruled to 131 at #900's R7).

---

## The ruling

Peter's words, verbatim, with the orchestrator's `date -u` at receipt (the orchestrator's record `consults-2026-11-27/answers-865-866/peter-896-forks.md`, whose last sections carry them; the same record is carried whole in the three ballots):

- **2026-11-30T13:41:11Z**, after the order consult converged on keeping the 2026-11-28 order: "I think I'm trying to "have my cake and eat it, too" here. I'd like us to be able to leverage these now if possible, but I also want us to be setup for success and leave a scope of work with a clean end — even if it's only a partial scope of work that blends into another spec like 131. Honest thoughts?"
- **2026-11-30T13:53:24Z**, to the clean-end shape as Stacy and I settled it, F-5, the carry of #901 and the class option: "Proceed as the team has recommended — includes (a) if I understand correctly."

What that answer covers is the orchestrator's **Reading** in the same record, quoted here for the two bullets this record holds (the orchestrator's words, not Peter's):

> - **The clean-end shape**: #896 and #900 proceed after a served-doc pass, with the remaining always-loaded delta reported as re-runnable command output against a stated net (#896 F-3 point 1); one ruling record under `.kiro/issues/` holds the scope, the end event (all three ballots terminal on `main` and the 131 inbound filed), its Trigger (131's `requirements.md`) and the stop rule (new ballots citing this stream's ids, listed at the walk, Peter decides each; exempt: #900's own narrowing and widening, CORRECTION edits, errata Peter orders, ballots Peter opens); the adopter-ballot record re-ruled to 131.
> - **The class option**: practised now (this stream's ruling record is its first instance), with the rule handed to 131 in the inbound; not #900 Item 23.

The consults behind it are spliced byte for byte in ballot `2026-11-29-delegation-decision-classes` § 12 (the order consult, five seats in two rounds; the clean-end consult, Stacy and me in two rounds).

## The scope

The stream is three ballots and nothing else:
- `.kiro/docs/ballots/2026-11-28-values-and-humorphism.md` (#896) and `.kiro/docs/ballots/2026-11-29-delegation-decision-classes.md` (#900): ratified, or not, on Peter's read, and applied together in one PR.
- `.kiro/docs/ballots/2026-11-29-seat-merges-dormant.md` (#901): carried into Spec 131, whole, with a CARRIED stub at its ballot path. It is neither ratified nor rejected; seat merges are 131's to decide.

Further rounds of #896 and #900 are inside the scope. A new ballot is not.

## The end event

The stream ends when **all three ballots are terminal on `main`** (RATIFIED and applied; CARRIED; or rejected, with a stub at the ballot path) **and the 131 inbound is filed**. If 131's `requirements.md` exists before the application PR opens, the inbound's content goes instead as my stamped entry in 131's open round's feedback doc (#900 Item 17), and that entry stands in for the inbound here.

**The check**, run against `origin/main` (Stacy's commands, from her clean-end answer):
1. Each ballot's first Status line: `for b in 2026-11-28-values-and-humorphism 2026-11-29-delegation-decision-classes 2026-11-29-seat-merges-dormant; do git show origin/main:.kiro/docs/ballots/$b.md | grep -m1 '^\*\*Status'; done`.
2. The inbound and its adding commit `A`: `git log --first-parent --diff-filter=A --format='%H %ad' origin/main -- '.kiro/specs/131-governance-simplification/inbound-from-thurgood-*-delegation-ballots.md'`; then `git show --stat A`, which shows Task-Completion-Protocol and the register changing in the same commit; and 131's `requirements.md` absent at `A^`.
3. The applied text at `A`: `git grep -n 'Who Decides, and Keeping the Work Going' A -- .kiro/steering/Task-Completion-Protocol.md` and `git show A:governance/classification-map.md | grep -n '^### delegation-classes'`.
4. The always-loaded word change, at `A^` and `A`, which the inbound states and this command must reproduce:
   ```
   bash -c 'for r in A^ A; do t=0; for d in personal-note core-goals AI-Collaboration-Principles Spec-Feedback-Protocol start-up-tasks Task-Completion-Protocol Agent-Directory DesignerPunk-Systems-Overview Civitas-System-Overview; do t=$((t+$(git show "$r:.kiro/steering/$d.md" | wc -w))); done; printf "%s identity=%s" "$r" "$t"; for s in ada data kenya leonardo lina sparky stacy thurgood; do printf " %s=%s" "$s" $((t+$(git show "$r:.claude/agents/$s.md" | wc -w))); done; echo; done'
   ```
   (A seat session is the nine identity docs plus that seat's generated charter; the orchestrator loads the identity docs only. At `c13f27055` the command prints `identity=12218`.)
5. This record's outcome line names `A`.

## The stop rule

From this record's merge, no new ballot joins the stream, and after the end event none continues it. New ideas for what the stream covered go to Spec 131 as inbounds while its filing window is open, and as round input after.

**What the walk lists.** At each monthly walk while this record is open, I run the command below and paste its raw output into the walk record's row for this record. Every file it prints is a candidate, never a verdict: each goes to Peter, and he decides it. I do not decide them, because I drafted the stream.

```
git log --diff-filter=A --format= --name-only <this record's adding commit>..origin/main -- .kiro/docs/ballots/ | sort -u | grep -v -E '2026-11-28-values-and-humorphism|2026-11-29-delegation-decision-classes|2026-11-29-seat-merges-dormant' | while read -r f; do git grep -l -E '2026-11-28-values-and-humorphism|2026-11-29-delegation-decision-classes|2026-11-29-seat-merges-dormant|delegation-classes|Who Decides, and Keeping the Work Going|Widening and Disagreements' origin/main -- "$f"; done
```

**Exempt** (a candidate the walk row marks as one of these, citing what makes it so): a narrowing or widening that #900 itself provides for (a recorded rule, or a ballot for a later class of shipped code); a CORRECTION edit; an erratum Peter orders; a ballot Peter opens.

**This record is the class option's first instance**: a stream that names a successor ballot, or cites an unratified one, opens with one record holding its end event and its handoff. The rule itself is not written here; it goes to Spec 131 in #900 Item 17's inbound, for 131 to adopt or not.

## Owed from the same answer: the order consult's no-decision items

Peter's 13:53:24Z answer also took the order consult's items that decided nothing about the order. The orchestrator's Reading, quoted (its words, not Peter's):

> - **The order consult's no-decision items**: the 2026-11-28 order stands; T-17 committed now; record-only intake lines in 131 per ratified ballot; governance sessions per unit recorded for 133 and 132's first family (an input to their tasks rounds).

Rule 10 files what that creates here, in the PR that records the answer. Each is mine (Thurgood: 131's formalizer, and the formalizer of 132 and 133, which own the measured-cost record's form and their tasks rounds). None is a ballot and none rides one.
1. **T-17 now.** The 131 column of 132's measured-cost record (132 outline § 3, "A column for 131", and § T-17), committed now rather than "before the first first-family unit merges", under Stacy's conditions as that outline states them: the same units over a named span of 131, the method labelled REASONING and citing 131's cost ledger, my conflict stated, one other seat reading the method before it is committed, and the header saying "forecast". Its own PR. **Done when** that PR merges.
2. **Intake lines.** For each ballot ratified while 131 is parked, one dated, record-only intake line in 131's outline (its § 13 scope-intake form): the mechanisms it adds, its always-loaded word change, and what it retires, if anything. The first such PR backfills the ballots ratified since 2026-10-24; later ones ride the release walk. Own PRs. **Done when** 131's requirements round opens, which is this record's Trigger.
3. **Governance sessions per unit**, recorded for 133 and for 132's first family. Their tasks rounds declare how (131 § 6's metric 3, governance share of commits and lines, computed from git per unit, beside the CI-minute table 132's measured-cost record already carries), so that Peter's re-placement against 131 reads a measured payback. **Done when** each of the two tasks rounds merges with the declaration, or says why not.

## Done when

131's `requirements.md` merges (the Trigger), with the end event's outcome line and items 1 and 3 of the section above already closed here by dated lines: this record then gets rule 5's outcome line and moves to `archive/`. If the Trigger fires before any of them, I re-rule the Trigger with a dated reason, or take it to Peter.

*Signed: Thurgood, 2026-11-30.*
