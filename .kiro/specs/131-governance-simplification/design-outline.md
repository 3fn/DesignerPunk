# Design Outline: 131 — Governance Simplification

**Date**: 2026-10-24
**Spec**: 131-governance-simplification
**Author**: Thurgood (spec formalization), briefed by the orchestrator
**Status**: **R3 — planning, paused at the edge of requirements.** R1 and R2 are incorporated. R3 folds in Peter's three rulings (F-9 → § 4; F-2 → § 5 "Trust, but verify"; F-6 → § 5's release findings report; `feedback/design-outline.md` § "[PETER R3]"). The ledgers are § "[THURGOOD R2]" and § "[THURGOOD R3]". Everything not marked **RULED** is still a proposal. Under the stop rule (Peter, 2026-10-24), 131 pauses here while Spec 129 goes ahead; the order is 129 → 131 → 128 → 130 (Priority, below). It resumes on Spec 129 progress, per Peter's priority order, and his go. Execution starts only after the full spec process. **Pointer refresh, 2026-11-04** (Peter: "(a) Pointer refresh only now, like 128's"; no ruling changed): the 16.2.0 baseline is `evidence/2026-11-04-baseline-16.2.0.md`; when the round opens, its facts are produced fresh by `evidence/spec-facts.sh` (usage in `evidence/README.md`), and the inbounds in this directory are read from their files, not from this outline.
**Priority**: after Spec 129, then 128, then 130. Peter, 2026-10-24: "Yes, immediately after 129: 129 → 131 → 128 → 130" (`.kiro/issues/2026-10-18-spec-priorities-by-outcome.md` § "Walk log").
**Source**: `synthesis-2026-10-23.md` (v4.1), history, cited by § / F# / P# / L#. Where they differ, this outline is current.

> **Conflicts, stated.**
> - **The author wrote much of what this spec retires** (F31) **and owns code it would delete**: `diff-guard.ts` and `regrounding/{freshness,signatures,c1,verify-signing-chain}.ts` are mine (ballot `2026-10-17-standing-write-scope-six-roots` § 4, Option B). Read the "Delivered?" cells with that in mind.
> - **Stacy specified several of these layers**; some proposed cuts are hers. **Lina built the disposition modules**, which import my `signatures.ts`.
> - **Every seat is one model family.** Seat agreement is low-independence evidence; what counts is command-verified fact (synthesis § 1) and real use (§ 3a).
> - **Required reviewer: Stacy.** One charter-free outside read runs each round.

---

## 1. The problem, in Peter's words

- **Concern (2026-10-23)**: we built too many layers while closing said-vs-built gaps; simplify, not slash.
- **Aim**: "I really want this project to be as self-governed and self-sustaining by the agents as possible; and many of these choices and directions to operate holistically, sustainably, thoroughly, and thoughtful have been in service of that aim."
- **The problem (2026-10-24)**: "what would governance simplification mean while sustaining, or enhancing, the outcomes that the accountability layers we aim to remove provide?"
- **Vehicle (2026-10-24)**: "If we were going to do this, I would want to do it in a spec and would consider this planning. Execution would begin after we follow spec development processes and I complete the series of open issues I'm resolving in the PRs that I've been keeping you aware of."
- **Gates (2026-10-24)**: "I'm not waiving the sequential gates."
- **What a signature is for (2026-10-24)**: "the signature isn't the outcome; the outcome is that output is clean, useful, works as intended, is achieving the goal in a way that aligns with the values we discussed earlier."

- **The layer test (2026-10-24)**: "A layer can go when its outcome is sustained by something that provides parity, or enhancement, at cheaper cost or faster execution, or is knowingly dropped for a stated reason." (`[PETER R2]` item 1)

**So**: simplification is measured by outcomes, not layers removed. The layer test above is the rule. **Cost includes context and human attention**, not only maintenance: a replacement that is faster but adds always-loaded text or questions for Peter does not pass (`[PETER R2]` orchestrator note; agreed by Stacy, Lina and the outside read in R2). Where a layer never delivered, simplifying means building the replacement.

---

## 2. Settled context (pointers only)

- **Rulings in this spec** (`[PETER R3]`): F-9, the spine (§ 4); F-2, the self-governance boundary (§ 5); F-6, Peter's read (§ 5). Peter also kept `[OUTSIDE R2]`'s line about the orchestrator's auto-memory (item 1).
- **Rulings before this spec**: synthesis § "Rulings". 16.1.0 ships under current rules through its tag (item 0a, (i)). P1's scope (i) is a hypothetical planning input (item 1a). No suspension record is issued outside this spec.
- **Facts**: synthesis § 1, F1–F31, corrected here at F3 (row 1) and F24 (§ 3a). **Tests** A1–A4: synthesis § 0. **Closed**: L3, L5, L6, L8; L7 superseded.
- **Out of scope, gap stated**: "validated or experimental" is the existing product tier (`governance/DesignerPunk-Integration-Guide.md` § "Governance Gradient"; `governance/MCP-Relationship-Model.md` § "Promotion Path", L157; `governance/Product-Token-Governance.md` L24), as Peter recalled (`[PETER R1]` item 1). The gap is wiring and exercise: no intake step routes a request into the tier, promotion has never run, Tier 3 triage has no charter owner, and nothing serves product data in this repo. The Product MCP itself is **built, not conceptual**: `product-mcp-server/src/index.ts` defines 14 tools (including `get_product_tokens`, `get_screen_spec`, `rebuild_product_index`), Spec 081 (2026-04-09); `build:mcp` bundles it to `dist/mcp/product-mcp.js`; it is wired in `.kiro/settings/mcp.json`, in five product charters' tool lists, and in the consumer config template (`src/cli/templates/mcp-config.json.template`, `PRODUCT_DIR ./product`, scaffolded from `src/cli/templates/product/`). Its default `product/` directory does not exist here. The "conceptual" label in Civitas-System-Overview L39 and DesignerPunk-Systems-Overview L180 was wrong and is corrected; the record, which also corrects the "Spec 081" provenance above, is `.kiro/issues/archive/2026-10-27-civitas-overview-product-mcp-provenance-false.md`. The gap is filed with its owners, outside 131 (`[PETER R0]` item 4).

---

## 3. The outcome map: fix-first's backlog (rows PROPOSAL)

Under the ruled spine (§ 4), the map is the backlog, not the plan. A row is worked when fix-first reaches it or when it names an outcome fix-first leaves unmet. Before any deletion unit cites a mechanism, that mechanism gets a row, including the ballot audit's unmapped ones (`evidence/2026-10-24-ballot-audit.md` § 3; `[STACY R2]`).

### 3a. The binding constraint: fixing, not detecting

The system finds defects faster than it fixes them.
- **Use happened, and found real defects.** test01's repo has had no commit since 2026-06-15 and no consumer tracks releases; F24's "use stopped" overstated it. Two rehearsals ran on copies: Lina's on 2026-10-02 and the 2026-10-24 run (`evidence/2026-10-24-test01-upgrade-rehearsal.md`).
- **The 10-02 findings were carried, not fixed.** In `.kiro/issues/2026-10-02-one-hop-upgrade-rehearsal-tracked-residuals.md`, R2, R4 and R6 lapsed twice, were waived for 16.0.0, and are still open. R4 is the same false "✅ Everything DesignerPunk manages is up to date" that 10-24 found again (test01 F-9); R2 is test01 F-1's `.npmrc` class. The trigger meets the 16.1.0 walk; a third lapse goes to Peter as spec-or-drop.
- **The 10-24 findings are unfiled**, and F17's three Swift defects still have no records (`[ADA R1]`).

So the records system re-rules what it should repair. **Every row is judged against this**: better detection that moves no fix is not an enhancement. Metric 4 measures fix latency for this reason.

### 3b. The map

*Outcome*: what the layer was built for, from its own ballot or requirement. *Delivered?*: evidence. *Verdict*: **S** sustains · **E** enhances · **D** knowingly dropped · **B** never delivered, build the replacement. *Check*: who acts / the non-model check.

**Unmeasured rows** (`[OUTSIDE R1]` item 6): the 16.1.0 RELEASE pass, which runs under current rules anyway, supplies rows 4, 6 and 12 (`[STACY R1]` item 16). A row still unmeasured at requirements is kept if it costs one checkable line, otherwise **D**, with "unmeasured" as the reason.

| # | Layer | Outcome (source) | Delivered? | What carries it | Verdict | Check |
|---|---|---|---|---|---|---|
| 1 | Consumer-profile signatures, C1 routing | Shipped agents re-grounded on the consumer's repo, signed by the owning seat; "assent should cost at least as much as refusal" (Spec 123 Req 11; 11.5.2; 11.5.4; 11.5.6) | **Refusals stopped; signing did not.** **Refusals**: 25 at the first render, each resolved, 0 standing (`claims-pass-midpoint.md` L215); **0 refusals issued since** (15.1.0 L311; 16.0.0 L311; none added in #397, #445 or #451, by grep of `verdict: refuse` over their diffs). **Signatures** keep being issued: 15.1.0 and 16.0.0 count assents (kenya 4/4, data 4/4, stacy 3/3; leonardo 2/2, sparky 1/1), then #397 (123 first signatures), #445 (20 by 7 seats) and #451 (Sparky, Ada re-signed). So the cost is live and recurring, and what stopped is refusal. Blind re-judgment disagreed in 9 of 46 (15.0.0 L267). 11.5.6 predicted "holds syntactically and fails attentionally" | The outcome is output that works (§ 1); the per-release rehearsal measures it. The changed-path list (row 3) shows owners where to look | Per-row assent **D**; **E** rests on the rehearsal, not a read (**F-10**) | Rehearsal owner / its exit and served-corpus probe |
| 2 | Signing chain: `verify-signing-chain`, fixtures, routes floor, hold act, link 4, local `check-agent-trailer.ts` | "Assurance that the seat whose signature appears is the seat that signed" (`2026-10-01-signing-act-chain.md` § 1) | About 6 signing-shape ballots in 22 days, none from shipped bytes (F21) | Moot once row 1 goes; honest error moves to row 7 | **D** | n/a |
| 3 | Freshness sweep in `runGuard` (F6) | An operative item never changes silently after confirmation (Spec 123 C16; Req 11.6.5d) | **Unmeasured**: no recorded re-sign changed shipped text (`[STACY R1]` item 2). Cost: volatile metadata reddened the gate | `readConsumerSpans` (`derive.ts` L571) joined to `git diff <last-tag>` over `canonical/_consumer-output/**`: changed rendered lines per release, by owner (`[LINA R1]` item 2) | **S** at release grain (**F-3**); operative sets lose readers (**F-11**) | CI prints the list |
| 4 | Edit-kind lines | Whether an edit needs a ballot is "decidable without consulting the author" (`2026-10-18-governance-edit-kinds.md` § 1) | **Unread**: ratified after the last pass; one dry run (CL OB-12) | "A LAW edit cites its ballot". Most other edit-kind lines are replaced by the F-2 delegation ballot (§ 5) | LAW **S**; the rest go with the delegation, after 16.1.0's reading | Git: the ballot reads RATIFIED |
| 5 | Delegated-tier line, audit | End ambiguous silence; feed tier recalibration (`2026-09-19-delegated-tier-capture.md` §§ 1, 4) | Present 31/31, divergent 4/31, 1 contradiction found (MP-4). **Recalibration use: none**; the model-selection doc unchanged since 2026-07-09 (`[STACY R1]` item 4) | Nothing | **D** | n/a |
| 6 | Consulted-line count | Options reach Peter vetted by owners (`2026-09-28-orchestrator-consult-first.md` § 1) | Present 43/43; 9 spot-checks clean; **never produced a finding** (`[STACY R1]` item 5) | The consult rule; computed reach under the F-2 delegation (§ 5), which replaces the count | Behaviour **S**; count **D** | None, knowingly |
| 7 | Write-scope grants (tasks-row, issue-row), ARMING reads, activation query | (a) Seats can do their seated work (`2026-09-26-tasks-row-write-scope-grant.md` § 1). (b) Decidable reads of `.github/**` changes (`2026-10-20-grant-ci-deletions-and-activating-merge-read.md` § 1) | (a) Yes. (b) Partly; out-of-scope edits recurred four times, once past a Peter merge (F30) | (a) One OWNERS file, rendered into the charters' read-only clause and Kiro `allowedPaths`; on Claude Code the barrier is behavioural either way (`[LINA R1]` items 4–5). (b) Computed reach mapped through OWNERS, with the crossed owners' evidence-bearing reads (§ 5, F-2 ruling). The delegation ballot replaces the grant machinery and the `Agent:`-trailer question | (a) **S**, only with OWNERS in the same unit; (b) **B** | OWNERS vs changed paths, in CI |
| 8 | Census at draft | No hand count ratified where an instrument computes it (`2026-10-19-instrument-census-at-draft.md` § 1) | One catch, from a stop condition (F22) | One sentence: run it | Sentence **S**; apparatus **D** | The instrument |
| 9 | Subtask completion docs (S-4) | Adaptations get recorded (`2026-09-19-completion-audit-standards-package.md` § S-4) | Present 148/151; 30.3 unwritten, owner disputed (16.0.0 L377); downstream reading unmeasured | One adaptations line in the parent doc | **S** | Parity reports the line |
| 10 | Claims-pass shape (P6) | Claims match what shipped (A1); RELEASE, SYMPTOM non-negotiable (`2026-09-17-spec-127-outline-settle.md` § 11.4) | **Partly.** Passes caught packaging and text defects on the claims they listed (F14), not on the consumer's path: after 16.0.0's pass, 10-24 found false shipped text (`--help`, the `sync` all-clear) and packaging defects (`exports` → unminified bundle). Behaviour: never (F13) | Rehearsal (consumer path); pack-diff before the tag (F27); 129's lane (compile class on native). Native behaviour needs simulator and emulator targets (`[KENYA R1]` 3; `[DATA R1]` 4) | **E per platform at green**, compile class and consumer path; behaviour stays outside, stated (**F-14**) | Stacy / pack-diff, rehearsal, lane results |
| 11 | EDUCATION route (F29) | The docs stop teaching the wrong thing (127 settle § 11.4) | Yes; a growth engine | Defaults to delete or narrow | **S** | Implications that add vs narrow, computed from pass records (`[STACY R1]` item 9) |
| 12 | Instruments block → evidence-command column | No parent starts with evidence that doesn't exist (`2026-09-28-parent-instrument-existence-check.md` § 1) | **Yes**: about 58 self-reported gaps vs 1 by a pass; Task 28 resolved 5 `MISSING` before code. The header grammar failed 3 times (MP-3, CL-2) | The block as a column, run at branch cut | Block **S**; header **D** | The commands' exits |
| 13 | Issues README, 12 → about 5 rules | A3: problems recorded, routed, read when their event fires (`2026-10-18-obligation-drain-and-release-falsity-floor.md` § 1) | **Partly**; § 3a lives here: triggers produce re-rulings, not repairs; F17 never filed | Filing rule with owner and trigger; a component field (row 19's `knownDefects`); the reporter files when handing a defect over | **S** cheaper; **E** only if fix latency falls | Metric 4 |
| 14 | Register → a table | Each rule's enforcement owner addressable (125-B Req 1) | Yes | Table form | **S** | `audit:coverage-map` |
| 15 | Charters around duties; scope → OWNERS | Charters state the scope practice uses (six-roots § 1) | Yes | OWNERS, rendered; shaped by § 7 | **S** | diff-guard |
| 16 | Record-first ratification, shortened | A2: authority is a committed record | Yes | Kept, shorter | **S** | git |
| 17 | Process law in the shipped and served corpus (P8) | Consumer agents get content about their own repo (Spec 123 Req 12) | **No**: 84 `governance/` docs ship (F15). After an upgrade the docs MCP served 9 of 83 while rating matches `strong` (10-24 F-8), defeating Certainty Calibration | Move process law out; keep the token docs consumers select from (`[ADA R1]` P8 list), native samples labelled or stripped first (F18); a short consumer-authored always-set | **B** | Leonardo, Ada, Lina / **served-doc count after install and upgrade**, not the pack listing |
| 18a | Ada's four hooks | none stated | All four are user-triggered prompts; none enforces (F23) | Nothing | **D** | n/a |
| 18b | Token-creation review | No autonomous token creation (Core Goals; no ballot) | **Unmeasured in practice**: it is Peter's merge, and nothing marks a token-adding PR (`[ADA R1]` (b) 5) | Candidate: a generated tokens-added/removed PR line from `token-index/` | **S** | Peter / validators check fit, not need |
| 18c | Component-token **usage** approval | "Using them should be a deliberate decision" (Token-Governance § "Component Token Usage") | Unmeasured | Narrowed to creation (P9) | **D**; residual: "is the semantic tier insufficient?" is asked only at creation | n/a |
| 19 | Readiness claims (P2) | A consumer knows what they can use, per platform (schema; `Component-Readiness-Status.md`; no ballot) | **No**: four answers (F11; `Component-Quick-Reference.md` L38–53). `ReadinessCompliance.test.ts` checks the indexer against its own patterns (`[LINA R1]` 6) | One served answer per platform: `compiles: {verb, sha, result}`, generated (Android has two compiles; iOS attributes from the whole-package `-wmo` run); `contractEvidence` (iOS `runtime` for 2 components, else `none`); `knownDefects` from records. Prose columns generated or deleted. `compiles: unverified` may land before 129 | **B**, closing per platform at green | Lina / lane results |
| 20 | Peter's sample of Stacy-signed acts | An independent check on the verifier (signing ballot § 5.3) | **Never ran**: 0/297, 0/309 (F4) | Peter reads reports (`[PETER R0]` 2): the generated release findings report (§ 5, F-6 ruling) | **D**, recorded "never ran" | The report's check list |

### 3c. What the map shows

- **Never delivered** (17, 19, 7(b)) needs building. Row 1 delivered once and decayed. Row 20 is dropped, not rebuilt: it asks Peter for a review he says he cannot do.
- **Deletions with nothing replacing them**: 2, 5, 6's count, 8's apparatus, 12's header, 18a, 18c.
- **Row 7 is the trap**: the grants enabled work; without OWNERS the refusals return.
- **Only use finds new classes.** Four of the six 10-24 repairs exist only on upgrade, where a fresh-install fixture cannot look (`[LEONARDO R1]` 4). So the rehearsal carries rows 1 and 10.

### 3d. Adds vs removes (answers `[OUTSIDE R1]` item 5)

A *mechanism* is a standing rule, check, record type or duty someone runs or maintains; one-time acts (§ 7, migrations) are excluded.
- **Removes 14**: signatures and C1 (1); signing chain (2); freshness sweep (3); EXECUTION/CORRECTION lines (4); delegated-tier line (5); Consulted count (6); grants, ARMING reads, activation query (7a); census apparatus (8); subtask docs (9); mandatory MIDPOINT and broad ARMING (10); instruments header (12); Ada's hooks (18a); usage approval (18c); Peter's sample (20).
- **Adds 11**: OWNERS; computed-reach check under the delegation ballot (was "touch report"); changed-path list; per-release rehearsal, now a blocking release gate; release findings report; pack-diff before tag; admission rule; metrics script; readiness fields; and two the F-9 ruling brought in, the freeze (B (d)) and the record-before-unit gate (§ 4). Both of those end on their own: the freeze lifts at N green releases per platform, and the gate ends with 131. **Five replace a removed mechanism**: OWNERS ← grants and C1's unit→seat map; computed-reach check ← ARMING reads, the activation query, the Consulted count and the `Agent:`-trailer question; changed-path list ← freshness; report ← Peter's sample; readiness fields ← prose columns and the self-checking test.
- **Net −3**; −1 if Peter also takes the two remaining add-forks (F-4, F-10). The freeze, F-5's add, is ruled in. On neither side: reshapes that keep a mechanism smaller (census sentence, evidence column, README, register table, the parent doc's adaptations line; subtask docs count as removed because their record type goes), 129's fixture and ratchet, and Ada's candidate tokens-added line.

---

## 4. The spine: fix-first (RULED, F-9)

Peter, 2026-10-24: "Re: F-9, proceed as recommended." (`[PETER R3]` item 2). **B, fix-first, is the spine; the map (§ 3) is its backlog.** Its source is `[OUTSIDE R1]` item 7.

- **(a) Owners fix the 10-02 and 10-24 findings.** Lina's 10-02 R2/R4/R6 fix is **the first measured fix** (`[LINA R2]`). B (a) belongs to the owners (§ 8).
- **(b) The rehearsal becomes a scripted release step with one owner**: "the rehearsal passes on a scratch copy of a standing consumer", plus one design task by its agents (`[LEONARDO R1]` 4). It **names the existing onboarding persona trio rather than running beside it** (`.kiro/issues/2026-10-15-123-onboarding-trio-recurring.md`; `[LEONARDO R2]`). Web and package run today, in about 35 minutes; native waits for 129.
- **(c) The true deletions.** **The missing map rows come first**: a mechanism gets a row before any deletion cites it (`[STACY R2]`; ballot audit § 3).
- **(d) The freeze**: no new law except deletions until the rehearsal is green for N releases, then retire rows nobody missed. The freeze is **per platform** (`[DATA R2]`): a web-and-package green does not lift it for a native platform. It **exempts CORRECTION edits** (`[ADA R2]`), so fixes to false text are never frozen.

**Two mechanisms make fix-first more than a hope:**
1. **A failing rehearsal blocks the release tag, and that failure is the record's trigger** (`[SPARKY R2]` P-b). A waiver is Peter's decision, made in the release findings report. This is the answer to Peter's CI question (`[PETER R2]` item 2): the check *is* the rule.
2. **No 131 unit opens while a finding it cites has no record** (`[OUTSIDE R2]` item 1). This is a gate on an existing event, not a new layer.

B (b) and (c) are 131's first unit (§ 9). A map row beyond them is admitted only when it names an outcome B leaves unmet.

*Considered and not taken*: **A, the map as the spine**, working every row to its verdict. It is thorough, and it is the most governance work.

---

## 5. Design principles and outcomes (PROPOSAL, except the two RULED items)

**Peter's definitions (2026-10-24), verbatim (typos corrected at his request; Holistic as he amended it in `[PETER R2]` item 3):**
- **Thorough**: that all decisions have been made by a clear, informed understanding of the problem space and the dependencies a solution relies on or creates.
- **Sustainable**: the solution is scalable and elegantly manages exponential weight of load-bearing supports in the long-term
- **Holistic**: consideration for the needs of stakeholders in the blast radius of a decision or solution, and that additional burdens placed on them are appropriately acknowledged, mitigated and supported
- **Thoughtful**: multiple solutions were explored, the solutions were evaluated from an immediate, intermediate, and long-term perspective, stakeholders were consulted, dissenting options were used to better inform solutions, solutions were tested to ensure they delivered on their purposes

Where the values live is the values ballot's question (R1 ask (c)).

*(Pointer, 2026-11-28, Thurgood, 131's formalizer; record-only, no ruling changed. The values ballot now exists, drafted outside 131 at Peter's "File the record; (b) draft it now." (2026-11-28T13:03:42Z): `.kiro/docs/ballots/2026-11-28-values-and-humorphism.md`, DRAFT, PR #896. Its obligation is `.kiro/issues/2026-11-28-values-ballot-owed.md`. The park line in § 13 is unchanged: R1 ask (c) never gated the ballot on 131's phases.)*

**Two additions, kept after R1:**
1. **Proportionality**: the effort to satisfy the values scales with irreversibility and blast radius; the values always apply (`[PETER R0]` 9).
2. **One question per value** (`[SPARKY R1]` 2). A value is never cited as evidence, only its answer (`[STACY R1]` 18). Written answers are owed only where proportionality calls for them, or this becomes row 5 again. *Thorough*: is each named dependency verified? *Sustainable*: does this need another mechanism to work? *Holistic*: who is in the blast radius (consumers, the designer, Peter's time, future agents' context)? *Thoughtful*: what is the success check, and when is it re-run after shipping? **The rehearsal is that re-run's home** for consumer-facing changes.

**Agent-native inside, human-legible at the edge** (`[PETER R0]` 5): executable over declarative; derivation over attestation; a small always-set; machine-readable state; independence through different tools, not headcount; stop rules. Each design proposal names which it uses.

**Transparency** (`[PETER R0]` 6) is generated from state and checks, never agent-written:
- **CLI final lines derive from post-conditions** (served-doc count, configured directories exist, output count vs the last run), not bookkeeping (`[ADA R1]` class option). All three silent 10-24 failures were bookkeeping all-clears. Product code, Ada's; 131 states the outcome.
- **The release findings report (RULED, F-6)**. Peter, 2026-10-24: "(i) sounds good" (`[PETER R3]` item 4).
  - **Generated from checks and state, never written as an agent's summary.** No page cap (`[PETER R0]` 2).
  - **It opens with what's changing and why** (Peter's shape).
  - **Order**: (1) decisions for Peter; (2) findings ranked by severity; (3) a machine-generated list of every check that ran.
  - **Every decision put to Peter carries four things** (Peter's shape): the problem(s); the options; the risks and opportunities of each option; and, where applicable, how to keep it from happening again. The last is the class-level option, in his words.
  - **Every shipped claim either cites a check that ran or reads `owed — needs <actor>`**, broken down by platform (`[STACY R1]` 14). Unverified wording stays closed.
  - **It includes the deletion list** from "Trust, but verify" below.
  - **Peter's read** is of the decisions and the owed items, and of whether the system put design decisions to him (`[LEONARDO R2]`). It replaces row 20's sample, and there is no separate sampled read of shipped claims.

**Trust, but verify (RULED, F-2).** Peter, 2026-10-24 (`[PETER R3]` item 3): "one thing I need is to know that any one agent isn't working unilaterally"; "This needs to apply to more than rules though: it's everything. Tools, schemas, processes... everything in the system depends on everything in the system — that's why teamwork is foundational"; "If an agent is assigned a task, they should consider 'who's the right teammate to review this? who can help better inform the work? who's impacted by this?'"; "Let's give it a shot."
- **Agents act on their own within their own surface.**
- **The scope is everything**: rules, tools, schemas, processes and generated output, not only rules.
- **Crossing a surface needs a read.** A change whose computed reach crosses another owner's surface needs those owners' evidence-bearing reads, saying what was checked and what was found. Any flagged dependency stops it, and a disagreement goes to Peter.
  - **Reach is computed** from references, imports, schema consumers, CLI flags and exported names, doc anchors and routes, CI usage, and generator inputs. It is mapped to owners through the one OWNERS map.
- **The author adds teammates and never removes them.** The author proactively adds the teammates who can review, inform the work, or are impacted in ways the computation can't see. The author cannot remove the computed ones.
- **Always cross-checked**: removals and contract changes (renames, schema or interface shape, CLI behaviour, served anchors).
- **Proportionality applies**: depth scales with reach and irreversibility.
- **What stays Peter's**:
  - identity-level law (Core Goals, the values, the agent model, merge authority);
  - anything consumer-facing (MCP contracts, readiness, release notes, served docs);
  - removing or weakening checks that run the real artifact;
  - token creation and removal.
- **Process-rule deletions are batched** per release. Each is listed in the release findings report with the removed sentence and its reason. A regression traced to a deletion restores the rule and returns that class to Peter. There is no deletion sampling.
- **One ballot delegates this, once.** It replaces the write-scope grant machinery (row 7), the `Consulted`-line count (row 6), the `Agent:`-trailer question (former F-1) and most edit-kind lines (row 4).
- **Merge-on-green comes later**, after the compile lane and fixture are green for N releases, with consumer-facing surfaces excluded.
- **A known limit**: seats cannot yet call each other directly. The author names the teammates it needs and why, and the orchestrator routes.
- *What survives*: implicit dependencies nobody wrote down; rubber-stamp reads; slower cross-seam changes. The reviewers are one model, so they bring different knowledge, not different judgment.

**Outcome requirements, for the requirements phase:**
- **O-1 · The designer is supported**: a consumer's agent answers "can I use X on iOS?" and "which token for Y?" from served truth, with confidence that drops when its sources do (`[LEONARDO R1]` 1).
- **O-2 · A1 on the consumer path**: upgrade and fresh install on the release candidate succeed by the docs alone, and their final lines are true.
- **O-3 · A3 as repair**: fix latency falls.
- **Admission**: any future layer names the unmet outcome requirement it serves (L1 part 1).

**Self-sustaining requires**: non-model sensors that execute the artifact; computed signals with a reader and trigger (§ 6); sunsets with falsifiers, never counters that reward finding nothing (`[STACY R1]` 8); one OWNERS file; real use and Peter's direction as the outside source of purpose; and **a proactive learning loop** (`[PETER R2]` item 4; every R2 entry converged on its shape):
- **Learn, then act or preserve**, at the first occurrence. *Act* defaults to fix, delete or narrow. *Preserve* puts the learning where it is read when it matters: a check, the operating rules, or the owner's records. It is not a new ballot.
- **Count recurrences of the mistake, not applications of the learning.** An application count is self-report from seats that don't persist across sessions, and it rewards citing the learning. A finding that matches a recorded learning cites it.
- **Promote on recurrence to an executable check**, where one can exist: at **N=1** for P0 or irreversible classes, **N=2** for consumer-visible ones.
- **A recurrence after promotion means the promotion failed.**

**Peter's role** shrinks to direction, identity, the independent check read as reports, and what "Trust, but verify" keeps his. It goes no lower than that, since every seat is one model family.

---

## 6. Metrics (PROPOSAL)

One script computes them; the output prints into the release findings report on the release PR (**F-15**).

| # | Metric | Dir. | Gaming, and the guard |
|---|---|---|---|
| 1 | Peter's required decisions per release | ↓ | By not asking. Guard: "Open for Peter" lines counted with answers. Limit: counts only written questions |
| 2 | Share of shipped claims verified by checks that **execute the artifact** | ↑ | By counting text readers (#453's guards). Guard: checks classed *executes* / *reads text* / *model*; only the first counts (`[DATA R1]` 5). Denominator committed at a sha first; native starts at 0 |
| 3 | Governance share of commits and lines | ↓ | By batching. Guard: lines under `.kiro/`, `governance/`, `canonical/`, **`tools/agent-generator/**`** |
| 4 | **Fix latency**: P0/P1 filing → fixing PR merged | ↓ | By not filing (F17) or re-classing. Guard: count pass, SYMPTOM and rehearsal findings with no record; downgrades carry a dated reason |
| 5 | Rules retired ≥ added | ≥ | By splitting. Guard: law words and required checks |

Metrics 1 and 3 can rightly move the wrong way; they are signals, not targets.

**For 129's lane, stated as a requirement**: "no rise" keys on diagnostic fingerprints (message plus declaration name), so 26 fixes cannot cover 26 new defects; an inventory floor (declarations per file) stops an emptied file reading as a fix; distinct diagnostics; `-wmo` mandatory (`[KENYA R1]` 2). Baseline from the packed tarball at the arming sha (`[ADA R1]`).

---

## 7. Design-phase input: the two-part seat review

Peter, 2026-10-24. **After the values ballot ratifies**, each seat reviews, through the four values and the collaboration principles, (1) **its own area** and (2) **its seams** with other seats and system areas, explicitly including **the orchestrator seam** (briefs that failed the seats).
- Each item is **stop**, **simplify** or **fix**, and cites its record or incident.
- **Net reduction**: an addition names what it retires.
- **Three items per part.**
- Each seam is reviewed from both sides, and the views are paired.
- **Mechanical handoffs over prose protocols** (e.g. the reporter files the record when handing a defect to its owner, F17).
- **One charter-free cross-check** reads the set for self-serving proposals (F31).

*(Pointer, 2026-11-28, Thurgood, record-only: the values ballot's fork F-6 asks Peter when this review runs, now that the ballot can ratify while 131 is parked: (a) when 131's requirements round reopens, (b) at the ballot's application, or (c) a pilot of the orchestrator seam at application and the rest when 131 reopens. Until he rules, this section reads as written. Ballot: `.kiro/docs/ballots/2026-11-28-values-and-humorphism.md` § 11 and § 15.)*

Outputs feed each charter rewrite (P7), the OWNERS file and Agent-Directory's routing table. It precedes design.md, so design starts from the seats' evidence.

---

## 8. Dependencies

- **Spec 129 owns the lane and the harness; the consumer fixture's proposed home is 129 too** (all four R1 answers). It runs on the harness's pack → init → generate driver; building it in 131 builds that driver twice (`[LEONARDO R1]` 5; `[KENYA R1]` 1; `[DATA R1]` 1). Each leg is the platform's host target plus one screen; content is Leonardo's and includes a consumer-owned fork (`[LINA R1]`). Keeper: **F-12**; unit: **F-13**.
- **Native theme emission.** 26 of 39 iOS and 25 of 39 Android component files read a theme nothing emits; 129 or 128 ownership is open in 129's outline (L59). **A native platform's rows 10 and 19 change only at that lane's green. If 128 owns emission, native rows 10 and 19 stay B through 131.**
- **The rehearsal does not wait for 129.** 16.1.0 and 16.2.0 have shipped; whether it re-ran is read from the release records.
- **The findings are their owners'**, owed now under the existing filing rule, and no 131 unit opens while one it cites has no record (§ 4): 10-02 R2/R4/R6 (Lina's record); the 10-24 CLI items (Ada, consulting me on `shared/mcpConfig/**` and `SteeringDirCheck.ts`, Lina on test01 F-3/F-5); component items (Lina); test01 F-1/F-2's install doc (mine, `scripts/derive-install-doc.ts`, Ada consulted); the Product MCP "conceptual" label in the two overview docs (mine, § 2).
- **Peter's open release PRs**: closed with 16.2.0's S (`4d10202b2`); both 16.1.0 and 16.2.0 shipped under current rules.
- **Spec 123 amendments**: removing rows 1–2 amends Req 11.5 and VALVE-1 (F19); Peter ratifies.
- **Removal gate (P5)**: consumer `sync`/`derive` must not break when signatures are absent.
- **The 28 P3 improvement records routed here by Peter's fork D** (R11 line 16; § 13's 2026-11-01 second batch) are read in the requirements round, to "inform the spec, be combined or inform other proposals". They do not gate 16.2.0's S, and no 131 unit waits on them.

---

## 9. Tasks phase: ideas, noted only

**"Pure deletion"** means a unit that removes a mechanism and edits only its importers, its CI steps and the law sentences citing it, adding nothing.
- **Unreplaced deletions first**: rows 2, 5, 6's count, 8's apparatus, 12's header, 18a. Row 2 is a two-seat code change plus shared core: my `diff-guard.ts` and `regrounding/` files; Lina's importers (`dispositions.ts` L65 imports `signatures.ts`; L280–283 check each row's `signature`); `hash.ts` and `operative-sets.ts`. Each seat is consulted on the other's.
- **The rehearsal step** (B (b)) lands in the first unit.
- **OWNERS lands no later than the signature deletion, in the same unit**, via a new source in `source.ts`/`schema.ts` rendered through `adapters/cc.ts` and `adapters/kiro.ts`. Earlier forces re-signing 123 `writeScope[...]` rows; later leaves no unit→seat map (`[LINA R1]` 4). Row 7's grants go in that unit, replaced by the F-2 delegation ballot, which needs OWNERS to compute reach (§ 5).
- **Replaced deletions** (rows 1, 3, 20) wait for their replacement, or carry a **D** Peter rules.

---

## 10. Forks

**Closed** (`[PETER R3]`, 2026-10-24):
- **F-9 · The spine**: closed by the F-9 ruling (item 2). B, fix-first, with its conditions and two mechanisms (§ 4).
- **F-2 · Where self-governance stops**: closed by the F-2 ruling (item 3), "Trust, but verify" (§ 5).
- **F-6 · Peter's read**: closed by the F-6 ruling (item 4), the generated release findings report (§ 5). It has no separate sampled read.
- **F-1 · The `Agent:`-trailer check**: closed by the F-2 ruling. The one delegation ballot replaces the question.
- **F-8 · Signatures as partnership**: closed. R2 answered it (the outcome is working output; a seat's own-voice found items carry the partnership), and its remainder is F-10.
- **F-5 is narrowed**, not closed: the freeze itself is ruled in as B (d), per platform and CORRECTION-exempt. Its exemption question stays open below.

**Open, for the requirements phase** (attributed; Peter picks):
- **F-3 · Freshness gap**, narrowed to the first reduced release by the changed-path list.
- **F-4 · The word budget**: a new check in a spec about additions.
- **F-5 · The freeze's exemption**: does it exempt 129? *R1 evidence* (`[ADA R1]`, against her own objection): F17 still unfiled; four P1s with no fixing PR.
- **F-7 · Unset numbers**: freeze N; N green rehearsals for B (d); N before (c); word budget; regeneration time.
- **F-10 · An owner read of changed paths (P10b)**: keep it, with Stacy's falsifier (a SYMPTOM traced to a changed path whose owner recorded `found: none`) replacing the zero-found sunset; or drop it and let the rehearsal carry row 1. *Against keeping* (outside): `surviving: []` becomes "found: none".
- **F-11 · Operative item lists**: what reads cite, or gone with their readers (`[LINA R1]` 3).
- **F-12 · Fixture keeper**: Leonardo or Stacy (`[DATA R1]` 1). Kenya proposes platform seats maintain their legs without verifying. Data at first read harness charter § 4 as ruling that out, then converged in R2 (`[DATA R2]`): charter § 4 forbids claim verification, not keeping the lane running; lane faults go to the platform seat, output faults to Ada and Lina. The fork itself is unchanged. Stacy flags the rehearsal burden if it lands on her seat (`[STACY R2]`).
- **F-13 · Fixture unit**: inside 129's harness unit, or a follow-on (`[KENYA R1]` 1).
- **F-14 · Claims-pass length**: cap the record near 3k words with an uncapped generated report, or no cap anywhere (`[STACY R1]` 13).
- **F-15 · Metrics reader**: the release report Peter reads, or Stacy's RELEASE record (adds to her seat).

---

## 11. Counter-argument, and the values applied to this revision

**Strongest counter**: this is still governance work; the most outcome per hour is the owners' fixes and 129's lane. **Fold-back added** approach B, § 3a and the count; R3's ruling added the blocking rehearsal gate and the record-before-unit gate. **What survives**: B depends on owners fixing, which § 3a says is not happening. The two gates make an unfiled or unfixed finding block a release or a 131 unit. They do not make a fix happen.

**Where the revision still strains:**
- **Thorough**: rows 3, 4, 9 (downstream), 18b and 18c stay unmeasured, and the unmeasured rule can drop a layer that worked uncounted. Computed reach misses dependencies nobody wrote down (§ 5).
- **Sustainable**: net −3 standing mechanisms, two of them self-ending. The rehearsal is about 35 minutes per release on one owner, now a blocking gate with no backup owner yet (F-12).
- **Holistic** (as amended): native consumers get non-compiling output until 129 is green. Seats are asked to cut duties they carry (F31). The burdens are acknowledged; support for the rehearsal owner is still open (F-12).
- **Thoughtful**: B is reasoned, not tested; its cheapest test is the 16.1.0 candidate (§ 8). "Trust, but verify" is a trial ("Let's give it a shot"); its falsifier is a regression traced to a deletion.

---

## 12. Left out on purpose

Requirements, design and tasks (the gates hold); restating the synthesis; the release work; the values ballot's content (its own file); the product-tier wiring (§ 2).

---

## 13. Scope intake, 2026-10-30 (record only: it names records and inputs, and settles nothing) — Thurgood

**Authority**: Peter's delegation, `DLG@d34fc77868f649d3c67bd1b1da47bc6f2a805920` (`.kiro/issues/archive/2026-10-30-release-16-2-peter-rulings-and-delegation.md` § "Delegation"), under which the collective's disposition sheet r2.1 (session scratch, not committed) routed the records below here, in rows A1 and A3. The form is the one Peter's fork-1 ruling set for Spec 129, `R5@d34fc77868f649d3c67bd1b1da47bc6f2a805920`: a record-only amendment naming records in an outline counts as rule 11's spec answer. R5 fork 2 and R8 item 3 (below) are Peter's own words on the two capture lines. R8 is cited `R8@0184efb3fd7b2956677351fdf84899767a5ac74a` (#570's squash).

**Nothing changes in this outline's status or order.** It stays paused at the edge of requirements (Status line), and it comes after Spec 129 (Peter, 2026-10-24: "129 → 131 → 128 → 130"). Nothing below is a requirement, a verdict on a map row, or a ruling. Each record keeps its own owner; the requirements round decides where it lands.

**Records routed here** (row numbers are § 3b's map):

| Record (`.kiro/issues/`) | Owner | Map row | Note |
|---|---|---|---|
| `2026-09-28-full-survival-assent-signal-instrument.md` | Thurgood | 1 | A report-mode instrument that counts the per-row assents row 1 proposes to drop (per-row assent, **D**). If the drop holds, the instrument has nothing left to count. |
| `2026-10-25-issues-owned-fired-ignores-outcome-lines.md` | Thurgood | 13 | |
| `2026-10-26-issues-owned-register-row-checks.md` | Thurgood | 8, 13 | |
| `2026-10-26-signing-chain-audit-false-verdicts.md` | Thurgood | 2 | |
| `2026-10-26-signing-chain-delegate-audit-not-run-trigger-d.md` | Thurgood | 20 | **Peter-sample half only.** The delegate half closes at 16.2.0's phase 1 if Lina's delegate file shows k = N. |
| `2026-10-26-rule-11-standing-records-lapse-reading.md` | Thurgood | 13 | Below. |
| `2026-10-24-token-promotion-three-routes-never-run.md` | Ada | 15 | Ada's offer, conditional on my concurrence (given); Stacy added it to this list. It is LAW in a served doc plus charter sender lines that row 15 rewrites, so it falls under § 4 (d)'s freeze. Stacy's phase-1 re-read of its present-tense served sentence stands. |
| `2026-10-24-native-theme-emission-owner-stated-two-ways.md` | Thurgood | — (the requirements round assigns it) | Which spec emits native theme types: Token-Governance and Spec 129's charter say 129, while § 8 here says it is open. Its Trigger is already `path:` on this spec's `requirements.md`. Until now no outline named it. |
| `2026-10-24-token-creation-review-no-pr-signal.md` | Ada | — (the requirements round assigns it) | "Creating any token requires human review", but in practice the review is Peter's merge, and nothing marks a PR as adding or removing tokens. Its Trigger is already `path:` on this spec's `requirements.md`. Until now no outline named it. |
| `2026-10-29-governance-paths-four-lists.md` | Thurgood | — (the requirements round assigns it) | Four lists give different answers to "which paths are governance paths"; the requirements round settles one list and one home. Its Trigger is already `path:` on this spec's `requirements.md`. Until now it was named only in an inbound. |
| `2026-10-30-product-mcp-screen-spec-no-approval-state.md` | Leonardo | — (the requirements round assigns it) | "A screen spec has no field that records the human lead's approval, so the departure-timing boundary for product work cannot be read from the spec". Routed here by its `**Routed**:` line (#583, Leonardo's form A; Trigger unchanged, awaiting fork B). Added 2026-11-01: until now it was named only in Leonardo's inbound. |
| `2026-10-29-release-records-home-switch.md` | Thurgood | 15 | The capture record for RS-50's switch PR (OWNERS). It is due at 16.2.0, so it takes no `**Routed**:` line. Its re-rule to `release:16.3.0:phase-1` under DLG is in #588 (merged 2026-11-01). It is named here as this spec's input. |
| `2026-10-25-owed-set-law-text-after-closing-commit-anchor.md` | Thurgood | — (the requirements round assigns it) | Added 2026-11-02. Its script-describing sentences are fixed (L4 by #606, L1 and L3 by #614). Three items stay open, and all three are governance law: (1) **L2**, the 2026-09-19 ballot's § 7.5 counting block, which still describes the retired path-proxy anchor; (2) **L78's "one judgment point" paragraph** in `.kiro/hooks/RELEASE-FLOW.md` § 5a, beyond its first sentence; (3) the **write-scope gap**: my by-file list in `canonical/agents/thurgood.md` does not name `scripts/owed-set.sh` or its test and fixtures, and only a `canonical/agents/**` edit can add them. Peter's questions on (1) and (2) are open and are not answered here: R5 fork 3 (`R5@d34fc77868f649d3c67bd1b1da47bc6f2a805920`) and R11 line 13 (`R11@5f22a8819532a1603b21ae8cde4753b7851597e8`, "L78 … stays asked"). Its Trigger is re-ruled to this spec's `requirements.md` in the same PR (#634). |
| `2026-10-26-release-16-1-standards-implications.md` | Thurgood | — (the requirements round assigns it) | The RS queue (P2 record, re-classed 2026-11-12). Peter answered **spec 131** at the 16.3.0 rule-11 batch (2026-11-12T13:29:02Z, "As recommended", row 2; `.kiro/specs/129-consumer-generation-completeness/evidence/2026-11-12-peter-ruling-16-3-0-lapse-batch.md`, whose Correction section records that the outline did not yet name it). This row names it, so rule 11 carries the answer out; the record's Trigger is `path:.kiro/specs/131-governance-simplification/requirements.md`. It settles no design. RS-44's guard half has shipped (#838); the A-5 residue is owed by `2026-11-09-examples-guard-a5-token-boundary.md`. |

**The rule-11 record carries the working reading B2 for 16.2.0**, in Stacy's corrected wording: "lapses unless a commit after the token's previous firing (or, at its first, after the commit that set it), and an ancestor of the event's commit, closed it or changed its Trigger line with a dated reason and authority; the commit that set the token is not itself a re-rule". **Its deadline** (Lina's, which every seat confirmed): README rule 11 as this spec rewrites it is ratified by 16.3.0's S, or B2 goes to its own ballot then. On Stacy's condition, that deadline is written into the record's Trigger prose in the same PR that re-rules it.

**Capture line 1: the steward-verb carve-out.** Peter, R5 fork 2: "Fix now, but be sure to capture it for 131 if you think it warrants further exploration there, too". `2026-10-24-steward-verb-carve-out-drop-limb-unapplied.md` is fixed before S as EXECUTION of the settle ballot's pre-declared drop (R5 item 2; R8 item 9); routed here only if not on main at S. It is captured here for two reasons. First, the Q5 cut it amends is charter text that row 15 reshapes. Second, its shape (a ratified falsification limb that fired and that nothing applied) is evidence for § 5's "sunsets with falsifiers".

**Capture line 2: CORRECTIONs that no one has standing to author.** Peter, R8 item 3: "Wait and capture (possibly as an inbound)". Here is the class. An owner has no standing write over CORRECTIONs to the docs or charter prose it owns: the path is governance law (Task-Completion-Protocol § "The Merge Rule" lists `governance/**`, `.kiro/steering/**` and agent prompts), an issue grant can never cover one (README rule 8), and so each fix needs a line from Peter naming the files and authors. The sheet counted four instances this week. Nine are counted at this writing (the list is mine, read from the records):
1. #472 (merged 2026-10-25): Kenya's and Data's charter theming bullets. Kenya and Data own them; I authored them on Peter's direct words, not under any standing scope.
2. `canonical/agents/kenya.md` L182 and L206 (`2026-10-12-steward-canonical-claims-theme-output.md`): in Kenya's words, authored by me (R8 item 2).
3. `governance/platform-implementation-guidelines.md` L744–L774 (F1, Lina; R8 item 2).
4. `governance/Component-Development-Guide.md` § "Component Token Files" and its two adjacent sites (F3, Lina; R8 item 2).
5. Stacy's F2 sentences: `canonical/agents/stacy.md` L445 and L449, and `canonical/profiles/consumer/stacy.overlay.md` L112 and L116 (`2026-10-25-owed-set-law-text-after-closing-commit-anchor.md` item L4; R5 fork 3, "CORRECTION").
6. `governance/Test-Development-Standards.md`, the workflow examples at L1556–L1902 (`2026-10-26-tds-workflow-examples-declare-files-that-do-not-exist.md`; mine).
7. `.kiro/steering/Civitas-System-Overview.md` L39 (`2026-10-27-civitas-overview-product-mcp-provenance-false.md`; mine). That record's Trigger prose names a vehicle, "opens with its own grant", that rule 8 forbids for this path.
8. `.kiro/hooks/RELEASE-FLOW.md` § 5a, L66–L78 (the owed-set record's item L1; mine).
9. `canonical/agents/thurgood.md` L543 and L545, my own charter (the owed-set record's item L3).

**Instance count, 2026-11-01** *(Thurgood; Peter's R11 line 5, "Yes, wait stands", `.kiro/issues/archive/2026-10-30-release-16-2-peter-rulings-and-delegation.md` § "R11")*. These are the cases where an owner or the steward needed a one-off authority line from Peter to author a CORRECTION of a doc or charter it owns or maintains, because no seat holds standing write there:
- **2026-10-25**: #472, Kenya's and Data's theming bullets, on Peter's direct words (the precedent).
- **2026-10-29**: #563, the root `package.json` `prepublishOnly` message. An unowned path, granted to Ada (`.kiro/issues/archive/2026-10-29-root-package-json-prepublishonly-grant.md`; also in `inbound-from-2026-10-29-unowned-paths.md` (a)).
- **2026-10-30, R8 item 2**: `canonical/agents/kenya.md` L182/L206 (Thurgood); `governance/platform-implementation-guidelines.md` L744–L774 (F1, Lina, #577); `governance/Component-Development-Guide.md` § "Component Token Files" (F3, Lina, #578).
- **2026-11-01, R11 line 1**: `canonical/profiles/consumer/kenya.overlay.md` L145/L157 (Thurgood).
- **R11 line 2**: `canonical/agents/stacy.md` L445/L449 and `stacy.overlay.md` L112/L116 (Thurgood).
- **R11 line 3**: `governance/platform-implementation-guidelines.md` L730 (Lina).
- **R11 line 4**: `governance/Component-Development-Guide.md` L490, L997–L1001, L1059–L1074, L1810 (Lina, #578).
- **R11 line 10**: `governance/Test-Development-Standards.md` L1556–L1964 (widened from L1902 by line 10's sub-item) and `.kiro/steering/Civitas-System-Overview.md` L39 (Thurgood).
- **R11 line 11**: the 18 governance docs of Ada's token-name sweep, #595, and Ada's two lines in `governance/a-vision-of-the-future.md` (Peter's voice, no charter owner).
- **R11 line 8**: `design-language/design-philosophy.yaml` L53 (Leonardo, on #568's application branch).
- **R11 line 13**: `.kiro/hooks/RELEASE-FLOW.md` § 5a L66, L71, L72, L74, L76 and L78's first sentence, and `canonical/agents/thurgood.md` L543/L545 (Thurgood; F2's L1 and L3).

Line 12 is a record state, not an authorship line.

That is **12 instances in eight days: 12 ruled, 0 pending**. R8 item 2 counts as two, one per author. Every item on this section's list above now has a line. *(Updated 2026-11-01, Thurgood, after R11 line 13. Superseded, kept verbatim: "- **Pending**: line 13 (L1/L3; it is listed when ruled). Line 12 is a record state, not an authorship line. /  / That is 12 instances in eight days: 11 ruled, 1 pending. R8 item 2 counts as two, one per author. Two more on this section's list above have no line yet: `.kiro/hooks/RELEASE-FLOW.md` § 5a and `canonical/agents/thurgood.md` L543/L545, both F2's non-floor surfaces." Line 10's bullet read L1556–L1902 before its sub-item.)* *(Updated 2026-11-01, Thurgood, after R11 lines 8, 10 and 11. Superseded, kept verbatim: "- **Pending when this line was written**: /   - line 8: `design-language/design-philosophy.yaml` L53; /   - line 10: `governance/Test-Development-Standards.md` L1556–L1902 and `.kiro/steering/Civitas-System-Overview.md` L39 (Thurgood); /   - line 11: the 18 governance docs of Ada's token-name sweep, #595. /  / That is 10 instances in eight days: 7 ruled, 3 pending.")* Each instance cost Peter one line.

This is the evidence for row 15 (OWNERS) and for § 4 (d), which exempts CORRECTION edits from the freeze. An exemption helps only if someone can author the CORRECTION. The list is written here rather than in a separate inbound, because R8's "possibly" leaves the form open. The collective's lean, to wait for this spec unless a fifth instance arrived first, was put to Peter when the count was four, and his answer was to wait. The count is now nine. Whether that reopens his answer is his call; this line does not reopen it.

**Inputs from this release's walk** (the requirements round reads them):
- `inbound-from-2026-10-29-unowned-paths.md` (#563, merged): paths governance reaches but no seat holds.
- `inbound-from-2026-10-30-release-flow-as-run.md` (#566, merged 2026-11-01): ten lessons from running the release flow at 16.2.0's phase-1 walk.

**What happens next.** This amendment merges before 16.2.0's S. Each owner then re-rules the records in the table, in a commit that is an ancestor of S, citing `DLG@d34fc77868f649d3c67bd1b1da47bc6f2a805920`. The token is the owner's to choose; `path:.kiro/specs/131-governance-simplification/requirements.md` is the form Ada uses for Spec 129. Records whose Trigger already names that path (the three marked so in the table) are not re-ruled. Each takes a `**Routed**:` line naming this section, and its Trigger stays as it is. The home-switch record is due, so its re-rule is its own (#588). **The rule-11 record is the other exception.** Its deadline is 16.3.0's S, and this spec is paused, so a `path:` on its requirements would not fire in time. Its token is `release:next:phase-1`, with the deadline in prose.

### 2026-11-01 (scope intake, second batch, record only: it names records and settles no design) — Thurgood

**Authority**: Peter's fork D, chat, received before 2026-11-01T15:52:38Z, verbatim: "Route them. We'll evaluate them as part of that effort — perhaps they can better inform the spec, be combined or inform other proposals, etc." It is recorded as R11 line 16 in `.kiro/issues/archive/2026-10-30-release-16-2-peter-rulings-and-delegation.md` (in #605's follow-up on `chore/record-r11-lines-14-17`; cited by SHA once merged). The form is fork B's, route in place (R11 line 14). Also cited: `DLG@d34fc77868f649d3c67bd1b1da47bc6f2a805920` and R10 (`R10@ee5ea2b80`).

**The list, generated, and its count**: 28 records, P3 with a `manual` Trigger, excluding grants and charters. The command is the one at `1e2f82b44`, re-run at `origin/main` `465af3544` with the same output (sha1 `97595272aaa6c87c341b888ba2c0abd12d5b4426`, 28 lines):

```bash
S=465af3544
comm -12 <(git grep -l '^\*\*Class\*\*: P3' $S -- ':(glob).kiro/issues/*.md' | sed "s/^$S://" | sort) \
         <(git grep -l '^\*\*Trigger\*\*: `manual`' $S -- ':(glob).kiro/issues/*.md' | sed "s/^$S://" | sort) \
| while read f; do git show $S:$f | grep -m1 '^\*\*Class\*\*' | grep -qE '·[[:space:]]*(grant|charter)' || echo $f; done
```

**What this batch asks of the requirements round**, in Peter's words: evaluate each record "as part of that effort — perhaps they can better inform the spec, be combined or inform other proposals". Nothing below is a requirement, a verdict, or a drop. Each record keeps its owner. The scope line is each record's own title, quoted.

| Record (`.kiro/issues/`) | Owner | Scope, quoted from the record's title |
|---|---|---|
| `2026-06-10-post-v12-rgba-pipeline-cleanup.md` | Ada | "Post-v12 Cleanup: Remove Legacy RGBA Color Pipeline" |
| `2026-06-24-mcp-semantic-resolvedvalue-ignores-mode-overrides.md` | Ada | "Application MCP `get_token_details` `resolvedValue` Does Not Apply Per-Mode Semantic Overrides" |
| `2026-06-24-oklch-shadow-color-family-not-migrated.md` | Ada | "Shadow Color Family Was Never Migrated to OKLCH" |
| `2026-06-26-token-index-ordering-readdirsync-portability.md` | Ada | "Token-Index Ordering Ties to `readdirSync`/Filesystem Order (Portability)" |
| `2026-07-19-application-mcp-search-tokens-partial-match-signal.md` | Ada | "Application MCP `search_tokens` Returns Partial-Name Matches With No Match-Quality Signal" |
| `2026-09-19-accuracy-pass-residuals.md` | Thurgood (each item keeps its named owner) | "Accuracy-pass second-order residuals (small items, named owners)" |
| `2026-09-26-committed-token-index-stale.md` | Ada | "committed `token-index/semantics.yaml` is stale against `generate` (since #202)" |
| `2026-09-27-borderColor-alias-deprecate-native.md` | Lina, Kenya, Data | "deprecate Container-Base's native `borderColor = "color.border.default"` alias" |
| `2026-09-28-complete-task-no-ci-warning-wording.md` | Thurgood | "`complete-task.sh --no-ci` says "known-red" for every use, including docs-only follow-ups" |
| `2026-10-01-plan-blast-radius-and-carry-tracking.md` | Thurgood | "two standing fixes from Spec 123 Task 16 — (a) the tasks-round sweep for what a plan's changes will touch; (b) a completion-doc carry must name its tracked home" |
| `2026-10-03-ios-theme-environment-key-missing-backslash.md` | Lina (Kenya verifies) | "nine shipped iOS files read the theme environment key without the key-path backslash, so defining the theme surface alone would not make the tree type-check" |
| `2026-10-13-component-gaps-from-settings-ledger.md` | Lina (per-item co-owners) | "Component gaps and tool lessons from the Settings-screen ledger" |
| `2026-10-13-discovery-study-stage1-followups.md` | per row: Lina, Thurgood, Leonardo, Ada | "Discovery study Stage 1 — routed follow-ups (hand-fixes + discoveries) — ROUTING RECORD" |
| `2026-10-24-component-token-usage-forks.md` | Lina (Ada consulted, and owner of the generator items) | "Component Token-Usage Forks Carried Out of the Drift-Pass Findings Record" |
| `2026-10-25-avatar-agent-svg-hardcoded-border-width.md` | Lina | "Avatar-Base Web Hard-Codes the Agent SVG's Border Width and Corner Ratio" |
| `2026-10-25-cli-per-command-help-and-one-parser.md` | Lina | "The CLI's subcommands run when asked for help, and drop flags they do not know" |
| `2026-10-25-consumer-guard-commit-policy-install-etimedout.md` | Lina | "Consumer Guard's fresh-clone test times out on `npm install` of the packed tarball" |
| `2026-10-25-consumer-install-audit-low-advisories.md` | Ada | "Owed act: a consumer's `npm install @3fn/core` prints "3 low severity vulnerabilities", all in DesignerPunk's own declared dependencies" |
| `2026-10-25-consumer-profile-16.1.0-trio-lines.md` | Thurgood | "Consumer profile: three lines the 16.1.0 trio showed are missing (orchestrator law in a seat's answer; the palette caveat in every seat that gives colour advice; Sparky's page-wiring line)" |
| `2026-10-25-cursor-rules-legacy-steering-paths.md` | Thurgood | "`.cursor/rules/*.mdc` address the docs MCP by legacy `.kiro/steering/` paths; two of them resolve to nothing" |
| `2026-10-25-install-doc-16.1.0-trio-gaps.md` | Thurgood | "INSTALL leaves three things from the 16.1.0 trio unsaid: how much `init` writes, what the install's audit line means, and the founder's own component-token file" |
| `2026-10-25-mcp-bundled-packages-manifest.md` | Ada | "The MCP Bundles Ship Without a Manifest of the Libraries Inlined Into Them" |
| `2026-10-25-product-mcp-screen-token-refs-unchecked.md` | Thurgood | "Product MCP: a screen spec's token references are indexed without being checked, so a token that does not exist passes silently" |
| `2026-10-25-real-browser-test-lane-for-form-participation.md` | Thurgood | "Is a real-browser test lane chartered? jsdom cannot prove form submission (E7)" |
| `2026-10-25-src-build-encodes-old-token-selection-order.md` | Ada | "`src/build` comments, a selection type and error text state the old token order ("semantic → primitive → component"), which the Token Selection Matrix no longer says" |
| `2026-10-25-web-page-wiring-stated-in-four-places.md` | Lina | "Which token stylesheets and which module path a web page loads is stated in four places, and each is incomplete in its own way" |
| `2026-10-27-census-corpus-outside-git-question.md` | Stacy, Thurgood | "Does a census corpus outside git count (for example the immutable npmjs version documents of published versions)?" |
| `2026-10-29-charter-date-tags-ship-to-consumers.md` | Thurgood | "Charters carry short provenance tags (a date, a name, no SHA) that ship into consumers' copies; the dated-pointer rule does not reach them" |

**Routing**: each record gains a `**Routed**:` line in this PR (Stacy's state 2a), Trigger unchanged. Its owner then re-rules the Trigger, in place, to `path:.kiro/specs/131-governance-simplification/requirements.md`, citing DLG, R10 and R11 line 16. That re-rule is a separate record-only commit, after this batch merges (the walk record's sequencing: "A `spec` row is re-ruled only after the outline amendment naming it merges"). After the re-rule the record is in state 2. Until then it is in state 2a. None of the 28 is due at 16.2.0's S, so neither step holds S. Routing moves no record out of the root, so the root count does not change (criterion 4: resolution, not relocation).

**Spec outcome (2026-11-04, Thurgood)**: park — re-ask: `path:.kiro/specs/129-consumer-generation-completeness/requirements.md`; paused at requirements and sequenced after 129 (Peter, 2026-10-24, chat, as the priorities record carries it, UNVERIFIED) — Peter, 2026-11-04T13:23:25Z, "A yes, B yes, approve the list, one PR"; ballot 2026-11-04-waiting-spec-row, Appendix B row 19, Thurgood's confirmation (own act)

**Spec outcome (2026-11-05, Thurgood)**: park — re-ask: `path:.kiro/specs/132-*/completion/first-family-measured-cost.md`; when 129's `requirements.md` merges, the answer is "not yet, after 132's first family", and this park's event moves from that merge to the measured-cost record that Spec 132's first family leaves, which Peter reads to re-place the remaining families against 131 (order (x′), `.kiro/issues/2026-10-18-spec-priorities-by-outcome.md`, walk log, 2026-11-05; Spec 132's tasks round declares the record, and the obligation is filed in that walk line) — Peter, 2026-11-05T04:05:02Z, "Licence accepted; keep 129 first"; 2026-11-05T04:06:22Z, "Let's go (x′)"; 2026-11-05T04:07:43Z, "A yes, B (a), C yes; (x′) as defined" (`.kiro/specs/129-consumer-generation-completeness/evidence/2026-11-05-native-plan/peter-2026-11-05.md`; the park wording is what he read before the last of these)

**Two rows have left this batch** (a third on 2026-11-05, the last item below) *(2026-11-04, Thurgood. Authority: Peter, in chat, received before 2026-11-04T03:19:41Z, "Proceed as the team recommends", answering whether these two fork-D routings could be undone.)*
- `2026-06-24-oklch-shadow-color-family-not-migrated.md` left this spec's routing. Ada re-ruled its Trigger to Spec 129's `requirements.md` in #639 (`8bb45ea27`), because it is the root of a Spec 129 P1. Spec 129's outline names it (§ 3, row 11).
- `2026-10-03-ios-theme-environment-key-missing-backslash.md` closes by fix, not through this spec: the fix is #641 (merged 2026-11-04); the record is archived.
- *(2026-11-05, Thurgood)* `2026-06-10-post-v12-rgba-pipeline-cleanup.md` has also left this spec's routing. Ada re-ruled its Trigger to `path:.kiro/specs/133-color-track/requirements.md` in #671 (`10ec4af5b`), fixing a split routing: fork D sent it here, while Peter's 2026-10-20 ranking lists it as the colour-track spec's intake. Authority: Peter, received 2026-11-05T13:05:54Z, verbatim: "yes, 4 (a), 7 (a)", whose "yes" answers "Colour-track: yes to (iv)?". Its row in the table above stays as the record of what was routed.

### 2026-11-07 (scope intake, one inbound, record only: it names an input and settles no design) — Thurgood

**Authority**: Peter, verbatim, recorded with `date -u` at receipt (orchestrator relay; **UNVERIFIED** beyond the relay): 2026-11-07T17:36:23Z, "Let's defer it, but I want to capture it. This feels governance related, but I could be wrong. Would it be something to address for spec 131?"; and 2026-11-07T17:41:21Z, "Let's update 131 or provide an inbound, but consult with relevant agents to sure-up the proposal."

**Input**: `inbound-from-thurgood-2026-11-07-agent-identity.md`, "agents act through Peter's credential, so no check can verify that words are his". Its § 4 names the events that would make it urgent before this spec resumes. The incident behind it is ledger L-10 (`inbound-governance-cost-ledger.md`). Nothing here is a requirement or a ruling. The requirements round takes the inbound in, or rules it out with a reason.

### 2026-11-08 (scope intake, one inbound, record only: it names an input and settles no design) — Thurgood

**Authority**: Peter, verbatim, recorded with `date -u` at receipt (orchestrator relay; **UNVERIFIED** beyond the relay): 2026-11-08T04:01:15Z, "Yes, go ahead with the three inbounds".

**Input**: `inbound-from-thurgood-2026-11-08-three-orchestration-gaps.md`: the head-H hold that nothing checks (#739/#741, #763/#765), Primary Artifacts that miss files a pinned test forces a unit to edit (U9, #761 and #763), and briefs that restate a governed procedure and drift from it (#758, #763). The incident behind it is ledger L-11 (`inbound-governance-cost-ledger.md`). Stacy's read on classes 1 and 3 is owed. Nothing here is a requirement or a ruling. The requirements round takes the inbound in, or rules it out with a reason.

### 2026-11-08 (scope intake, a second inbound, record only: it names an input and settles no design) — Thurgood

**Authority**: Peter, verbatim, recorded with `date -u` at receipt (orchestrator relay; **UNVERIFIED** beyond the relay): 2026-11-08T18:56:04Z, "Re: Bucket 4, I'm fine with them not being part of 131; but I feel the subject matters are compatible: I've been thinking that one of the ways we can reduce governance and maintain alignment is moving to more mechanical mechanisms and less review — maybe even translating some documentation and ballots to CI or similar. Honest thoughts?"; and 2026-11-08T19:02:15Z, "Yes, please".

**Input**: `inbound-from-peter-2026-11-08-mechanical-over-review.md`: more mechanical mechanisms and less review, with the orchestrator's assessment and its four caveats as input. 125-B's U3 stays out of this spec, per Peter. No ledger entry: the inbound is a direction, not a measured instance. Nothing here is a requirement or a ruling. The requirements round takes the inbound in, or rules it out with a reason.
