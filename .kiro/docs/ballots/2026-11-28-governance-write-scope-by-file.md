# Ballot Measure: each seat's owned governance docs, listed by file in its write scope, and the Ballot Measure Model text that matches

**Date**: 2026-11-28 (drafted from 2026-11-28T13:12:58Z, `date -u`)
**Drafted by**: Thurgood (Civitas steward; author of the edit-kinds ballot `2026-10-18-governance-edit-kinds`, whose CORRECTION row this ballot makes decidable, and of the six-roots ballot whose by-file form it reuses).
**Status**: **DRAFT**. Nothing here is applied. A merge of this file's PR ratifies nothing; only Peter's dated words in this Status line do (`.kiro/docs/ballots/README.md` § "The Ratification Protocol").
**Read at**: `origin/main` `31e2fe535`. Every line number below is at that commit.
**Owner**: Thurgood.
**Required reviewer**: **Stacy**, mandate: **attack the width**. She audits the governance-edit-kind read after merge, she is the census reader, and she confirms and signs every unit of the author's own charter (§ 6).
**Consulted seats**: all eight (§ 7). The consult is run by the orchestrator once this draft exists; the author messages no seat.
**Unit**: a standalone record-first ballot. Application edits `canonical/agents/**` and `.kiro/docs/ballots/README.md`, so **Peter merges both PRs** under the governance carve-out.
**Amends**: the `writeScope` frontmatter of `canonical/agents/{ada,lina,thurgood,leonardo}.md`; the § "What This Means in Practice" unit of `canonical/agents/{ada,lina,thurgood}.md`; `canonical/agents/leonardo.md` § "In Scope" (only if a file is listed to him); `.kiro/docs/ballots/README.md` § "When a governance edit needs a ballot — three kinds" (only under F-10).

> ## Conflict of interest, stated first
>
> **The author's own charter is in range, and he gains the third-largest list (15 to 19 files), including the register Stacy reads (`classification-map.md`, under F-5).** The six-roots conditions apply: this disclosure; every file enumerated, with a source; every entry the author grades *inferred* is open for its seat to strike; Stacy attacks the width. **The author does not confirm or sign his own units**: their C1 confirmer and signer is Stacy (`canonical/operative-sets/thurgood.yaml` `confirmer: stacy`; all 119 signatures in `thurgood.dispositions.yaml` are hers). How F12′ is met is § 6.

---

## 1. Authority to draft (Peter's words, verbatim)

Received 2026-11-28T13:03:42Z (the orchestrator's `date -u` at receipt), in answer to "The class fix: (A) or (B)? And should Thurgood draft the ballot now, or after 133's outline round?":

> "Yes to 1; (A), draft it now."

(A), as presented to him (the orchestrator's text, not Peter's): "list each seat's owned governance docs file by file in its `writeScope`. One ballot, which also amends each charter's Ballot Measure Model text to match (on a listed file, the seat authors EXECUTION and CORRECTION edits; LAW still needs a ballot). Thurgood first builds the owner map, and contested files go to Peter as forks."

His exploratory question that opened it, received 2026-11-28T12:50:45Z: "Re: #872, can we scope Ada's write permission to specific files rather than the entire directory? Do we have the same issue for Lina?"

The consult answers this draft rests on are in the orchestrator's folder `consults-2026-11-27/answers-865-866/`: `thurgood-governance-write-scope.md`, `ada-governance-write-scope.md`, `lina-governance-write-scope.md`. They are not committed. Where this ballot departs from them, § 2.6 says so.

## 2. The gap

### 2.1 Two ratified texts disagree on who writes a CORRECTION

- **The edit-kinds table** (`.kiro/docs/ballots/README.md` L48, ratified 2026-10-18): a CORRECTION is "no ballot; **the owner's fix PR**". It assumes the owner writes it.
- **Every system seat's charter** (from the 2026-07-11 cutover, never amended):
  - `ada.md` L390: "You do NOT write to `.kiro/steering/` or `governance/` files"; L391: "You do NOT directly edit Token-Family docs, Token-Governance, or any shared knowledge doc".
  - `lina.md` L556: "You do NOT write to … `governance/` files unilaterally (… The one exception in your write scope, the component-meta authoring guide, still goes through this process for content changes.)"; L557 names Component-Family docs and Component-Development-Standards.
  - `thurgood.md` L654–655, L658: the same, naming Process-Spec-Planning, Test-Development-Standards and Test-Failure-Audit-Methodology.
- **No seat's `writeScope` lists `governance/**`.** The only `governance/` path in any charter is Lina's `governance/component-meta-authoring-guide.md` (`lina.md` L293). Six-roots put these paths out of scope on purpose (`2026-10-17-standing-write-scope-six-roots` § 5, "All stay Peter-merged or ballot-only").
- **"Owner" is undefined.** None of the 84 `governance/*.md` files carries an owner line (Lina checked the first 25 lines of each; the author's grep for `**Owner**:` found none).

### 2.2 What practice did meanwhile

Since 2026-10-18, owners filed CORRECTIONs from their own seats and Peter merged them: Ada #517, #550, #595; Lina #846, #603, #578, #577, #539, #513, #504, #505, #500. No claims pass flagged one as out of scope. That absence is weak evidence: the 16.2.0 pass did not read 30 of those PR bodies. #872 (Ada's CORRECTION to Token-Governance and Token-Quick-Reference) is the PR whose hold surfaced the gap.

### 2.3 Why it is LAW

"An edit to a seat's write scope or role is always LAW" (README L42). A seat's write scope moves only by a `canonical/agents/**` edit, Peter-merged, with every affected seat consulted (six-roots § 3 item 1).

## 3. The owner map

### 3.1 The grading rule

- **Firm**: a committed record names the file, or names a class whose name the filename carries (for example "Token-Family docs" for `Token-Family-*.md`). The records counted: a charter's In Scope, Ballot Measure Model or Out of Scope text; a `governanceAsLaw` entry's `owner:` (the "substance adjudicator", `tools/agent-generator/schema.ts` L51); the Agent Directory; the Civitas overview.
- **Inferred**: no record names the file; the seat's domain covers its subject. **An inferred entry is listed only if its seat confirms it in the consult round.** A struck entry joins § 3.4's unlisted set.
- **Fork**: two seats claim it, a second seat holds a lock or owns named sections, or no seat is named. Each is in § 5, with a recommendation. Commit history is not a source: the recent `Agent:` trailers on these files are mostly cross-corpus sweeps (#595 touched 30 of them) and say nothing about ownership.

### 3.2 Counts

| | Firm | Inferred | Fork (§ 5) | Total |
|---|---|---|---|---|
| Files | 43 (one already listed) | 22 | 19, in F-1 to F-9 (F-10 is a rule, not a file) | **84** |

Firm by seat: Ada 17, Lina 16 (15 new), Thurgood 10. Inferred by seat: Ada 6, Lina 10, Thurgood 5, Leonardo 1. **Stacy, Kenya, Data and Sparky own no `governance/*.md` file** by any record (their charters' Owns lines are screens, claims passes and harness lanes; Stacy's Out of Scope gives "Standards authorship" to Thurgood). They appear in § 5 as consulted seats.

### 3.3 The map

**Ada** — 17 firm, 6 inferred.

| File | Grade | Source |
|---|---|---|
| `Token-Governance.md` | firm | `ada.md` L18–19, `governanceAsLaw` `owner: ada`; `ada.md` L391 |
| `Token-Family-Color.md` | firm | Civitas overview § "Relationship to Rosetta and Stemma" (names it); `ada.md` L315 |
| `Token-Family-{Accessibility,Blend,Blur,Border,Glow,Layering,Motion,Opacity,Radius,Responsive,Shadow,Sizing,Spacing,Typography}.md` (14) | firm | `ada.md` L315 "Token documentation (Token-Family docs, …)"; L391; Agent Directory § "Ada" "token family documentation" |
| `Rosetta-System-Architecture.md` | firm | `ada.md` L315 "Rosetta architecture" |
| `rosetta-system-principles.md` | inferred | Civitas overview, "Rosetta content" is Ada's; no record names the file |
| `Token-Quick-Reference.md`, `Token-Resolution-Patterns.md`, `Token-Semantic-Structure.md` | inferred | token documentation; no record names them |
| `DTCG-Integration-Guide.md` | inferred | Agent Directory § "Ada", "DTCG/Figma export" (the topic, not the file) |
| `Transformer-Development-Guide.md` | inferred | the DTCG pipeline; Ada calls it her weakest claim |

Ada's charter has no route to Token-Family-Blur or -Sizing. That is a routing gap, not an ownership doubt (Ada's consult); it is out of this ballot.

**Lina** — 16 firm (one already listed), 10 inferred.

| File | Grade | Source |
|---|---|---|
| `Component-Family-{Avatar,Badge,Button,Chip,Container,Data-Display,Divider,Form-Inputs,Icon,Loading,Modal,Navigation,Progress}.md` (13) | firm | `lina.md` L375 "Component documentation (READMEs, Component-Family docs)"; L557; Civitas overview (Button); Agent Directory § "Lina" |
| `Contract-System-Reference.md` | firm | `lina.md` L20–21 and `sparky.md` L38–39, `governanceAsLaw` `owner: lina` |
| `Component-Development-Standards.md` | firm | `lina.md` L557 names it |
| `component-meta-authoring-guide.md` | firm, **already listed** | `lina.md` L293; only its Ballot Measure Model sentence changes |
| `stemma-system-principles.md`, `Component-Inheritance-Structures.md`, `Component-Primitive-vs-Semantic-Philosophy.md`, `Component-Quick-Reference.md`, `Component-Readiness-Status.md` | inferred | Agent Directory § "Lina" Owns "inheritance structures, composition patterns, component schemas" and the Civitas Stemma line (topics, not files); Lina's routes |
| `Component-Schema-Format.md`, `Component-Templates.md`, `Component-MCP-Document-Template.md`, `Component-Meta-Data-Shapes-Governance.md` | inferred | Lina's routes and scaffolding Step 1 only |
| `component-metadata-schema-reference.md` | inferred | it documents `application-mcp-server/**` output, which is in Lina's `writeScope` |

**Thurgood** — 10 firm, 5 inferred.

| File | Grade | Source |
|---|---|---|
| `Process-Spec-Planning.md` | firm | `thurgood.md` L655; Civitas overview § "Relationship to Rosetta and Stemma" |
| `Test-Development-Standards.md` | firm | `thurgood.md` L23–24 and `stacy.md` L29–30, `governanceAsLaw` `owner: thurgood`; `thurgood.md` L655 |
| `Test-Failure-Audit-Methodology.md` | firm | `thurgood.md` L655 |
| `Process-Development-Workflow.md` | firm | `thurgood.md` L34–35, `governanceAsLaw` `owner: thurgood` |
| `MCP-Relationship-Model.md`, `MCP-Evolution-Roadmap.md`, `Platform-Resource-Map.md`, `Process-Integration-Methodology.md`, `BUILD-SYSTEM-SETUP.md` | firm | `thurgood.md` L375, "'Shared' doc maintenance"; Lina disclaims Platform-Resource-Map, Ada disclaims BUILD-SYSTEM-SETUP (she owns the tools it describes, not the doc) |
| `completion-documentation-guide.md` | firm | Agent Directory § "Cross-Domain Routing", "Completion-doc standards — what must a completion doc contain? → Thurgood"; the Q5 cut |
| `Process-Task-Type-Definitions.md` | inferred | `thurgood.md` In Scope "Task type classification and validation tier guidance" (the topic) |
| `Steering-Addressing-Conventions.md` | inferred | `thurgood.md` § "Steering Doc Lifecycle", "Creation" (the topic) |
| `Process-Cross-Reference-Standards.md`, `Process-File-Organization.md`, `Process-Hook-Operations.md` | inferred | Civitas overview, governance-layer docs are "Civitas's own artifacts" ("Process-Spec-Planning, Agent-Directory, MCP-Relationship-Model, etc."); In Scope "Cross-reference maintenance" |

**Leonardo** — 1 inferred.

| File | Grade | Source |
|---|---|---|
| `Layout-Specification-Vocabulary.md` | inferred | `leonardo.md` In Scope "Layout decisions"; L49–52, his route for "the REQUIRED Layout section of a screen spec"; written in Spec 069 Task 2 |

### 3.4 The unlisted set

A file no seat's `writeScope` lists after application is **unlisted**: the five files of F-6 and F-9 under the recommendations, plus any inferred entry its seat strikes and any fork Peter leaves unplaced. The applied ballot records the set by name in § 9's rulings, so the walk in § 8 can tell an unlisted file from an unclaimed one.

## 4. The items

### Item 1 — each listed file joins its seat's `writeScope`, by file

- Each firm entry, each confirmed inferred entry, and each fork Peter places, is added as an exact path (`governance/<File>.md`), never a glob. `governance/**` is listed to no seat.
- Each new entry carries a consumer dispositions row, `writeScope[governance/<File>.md]`, `no-consumer-counterpart`, like `lina.dispositions.yaml` L125. A consumer repo has no DesignerPunk `governance/`. The C1 seat chooses the row's `cites`.
- **The consults a listed file owes** (§ 5, F-1 and the other forks' "consulted" clauses) are recorded **in this ballot's applied § 3 and § 9, not in the charter**. The charter sentence points here (Item 2). A CORRECTION already owes a `**Consulted**:` line naming the referent's owner when that is not the author (README L48); this ballot adds only the lock-holder and section-owner consults F-1 names.

### Item 2 — the Ballot Measure Model text, amended to match

Lina's L556 sentence is the model **in form**: one sentence, inside the practice bullets, about the files the write scope lists. **Its content is replaced, not copied**: it says the listed file "still goes through this process for content changes", which is the opposite of (A). *(The author's consult said Lina's sentence was the model for both form and content; that was wrong.)* The new text, one shape for all three seats:

- on a listed file, the seat authors EXECUTION and CORRECTION edits, each named by its `**Edit kind**:` line and carrying the consults this ballot names for the file;
- a LAW edit, a change to what governance requires, still needs a ratified ballot, on every file;
- every PR on these paths stays Peter-merged;
- `.kiro/steering/` and any unlisted `governance/` file stay outside the seat's write scope;
- "this applies to ALL documentation changes, no matter how small" becomes "this applies to every documentation change that is not one of those two edits".

**Not amended**: each § "The Process" unit (Propose → Present → Vote → Apply). A CORRECTION PR already passes through it: the PR is the proposal, its body the presentation, Peter's merge the vote. Each "You do NOT modify this layer unilaterally" preamble also stays: no PR on these paths merges without Peter. **Reviewer question for Stacy (bound 1)**: is "the PR is the proposal" decidable from the text as written, or does § "The Process" need the same amendment? If it does, three more units are re-hashed (§ 6).

### Item 3 — Leonardo, if a file is listed to him

Leonardo's charter has no Ballot Measure Model section. If `Layout-Specification-Vocabulary.md` (inferred) or `Product-Handoff-Protocol.md` (F-1) is listed to him, his § "In Scope" gains one bullet with Item 2's content (edit site 8). If neither is listed, his charter is not edited.

### Item 4 — [author's addition — Peter rules, F-10] "owner" defined for `governance/*.md`

One sentence after the edit-kinds table makes the CORRECTION row's "the owner" decidable: the owner of a `governance/*.md` file is the seat whose charter `writeScope` lists it; an unlisted file has no owner, takes LAW edits only, and a falsehood found in it is filed under `.kiro/issues/README.md` rule 10 for Peter to place.

## 5. Forks for Peter

Each fork has the author's recommendation and the counter-argument that survives it. "Consulted on X" means the PR touching X carries that seat on its `**Consulted**:` line.

**F-1. Six files with a firm or near-firm owner and a second seat on named sections or holding a lock.**

| File | Recommended owner | Consulted on | Why the second seat |
|---|---|---|---|
| `Product-Token-Governance.md` | Ada (firm: `data.md` L44–45, `kenya.md` L30–31, `sparky.md` L24–25, `owner: ada`, "Ada's ruling 2026-07-11") | Leonardo on § "Authoring Workflow"; Lina on the component-token sentence (L41, "governed by Ada + Lina") | Leonardo plans product tokens at screen specification (Core Goals) |
| `platform-implementation-guidelines.md` | Lina (firm: Agent Directory § "Lina" Owns; `lina.md` L386; `data.md` L33–34) | Data (holds its lock); Kenya, Data, Sparky on their platform's facts | the lock and the platform facts |
| `cross-platform-vs-platform-specific-decision-framework.md` | Lina (firm: Agent Directory; `lina.md` L386; `leonardo.md` L24, `owner: lina`, Peter-confirmed 2026-07-11) | Leonardo (holds its lock) | the lock |
| `Web-Authoring-Standards.md` | Lina (firm: `sparky.md` L31–32, `owner: lina`) | Sparky (holds its lock; consulted in #539) | the lock |
| `Component-Development-Guide.md` | Lina (inferred: her route) | Ada on its token-selection content (ballot `2026-10-25-token-selection-order-one-rule`) | a ruled section |
| `Product-Handoff-Protocol.md` | Leonardo (inferred: `leonardo.md` L106–108, his route; written in Spec 070 Task 4, `997e9ac4a`, alongside his agent definition) | Stacy on § "Lessons Synthesis Review" and § "Stacy's Role in the Protocol" (her review; `thurgood.md` § "Trigger Types" names it hers) | a seat's own duty is defined there |

- **Recommendation**: list each to its owner, with the consults recorded here. **Option B**: leave all six unlisted.
- **Surviving counter-argument**: the consults live in a ballot, not the charter, so a seat reads them only if it opens this file. A seat that forgets one is caught only at Stacy's post-merge read. Putting them in the charter would make each sentence longer and re-hash more units.

**F-2. `Test-Behavioral-Contract-Validation.md`** — both Lina's and Thurgood's charters route to it; Lina has "no strong lean".
- **Recommendation**: Thurgood, with Lina consulted on § "Contract Type Validation Checklists". It is a validation framework (`Test-*` is the test-governance family), and the author audits against it.
- **Surviving counter-argument**: its longest section (L169–449) is contract substance, which Lina knows better. And it widens the author's list.

**F-3. `Figma-Workflow-Guide.md` and `browser-distribution-guide.md`** — Ada and Lina each concede part of each.
- **Recommendation**: Figma to Ada, Lina consulted on the design-extraction half. Browser distribution to Lina (its subject is loading and using the web components; demo pages are hers by the Agent Directory), Ada consulted on § "Token Loading" and § "Bundle Files Reference".
- **Surviving counter-argument**: Ada said she owns `build-browser-bundles.js` but not the doc; Lina said Ada has the stronger claim to the build parts. Neither seat asked for browser distribution, and an owner who did not ask may not tend it.

**F-4. `MCP-Integration-Guide.md` and `component-mcp-query-guide.md`** — each spans several servers or domains.
- **Recommendation**: MCP-Integration-Guide to Ada (its purpose is loading and querying DTCG tokens), Thurgood consulted on § "MCP Tool Contracts (Spec 121 additions)" (the docs MCP's tools). component-mcp-query-guide to Lina (most of it is the Application MCP), Thurgood consulted on the Docs MCP sections. *Unverified*: who owns the Product MCP's code, and so its section; the consult round asks.
- **Surviving counter-argument**: a guide split across three servers is the case where a single owner is least natural. Option B, unlisted, is defensible.

**F-5. `classification-map.md`** — the register's rows have different owners (four are Ada's: `no-autonomous-token-creation`, `never-hand-edit-generated-token-outputs`, `no-hardcoded-color`, `hermetic-publish-path`).
- **Recommendation**: Thurgood, the register's steward, with each row's `owner` consulted on any edit to that row. Most edits to it are LAW anyway (a `check_state` move, a new row), so the listing changes little but CORRECTIONs to history and education lines.
- **Surviving counter-argument**: concentration. The register is what Stacy reads to audit the author's instruments, and the author already owns most of those instruments. A path cannot tell a row edit from another.

**F-6. `release-management-system.md`** — Ada, Stacy and Peter each own steps it describes.
- **Recommendation**: unlisted. It describes release law (`RELEASE-FLOW.md`), which is Peter-merged with no seat scope.
- **Surviving counter-argument**: under F-10, a falsehood in it waits for Peter's placement instead of the steward's fix.

**F-7. `signing-seat-brief.md`** — the author drafted it (#447, a CORRECTION restating ratified clauses), and it describes every signing seat's acts.
- **Recommendation**: Thurgood, with any seat whose act a changed hunk describes consulted.
- **Surviving counter-argument**: the signer of the most acts (Stacy) is not its owner, and the author is a party to the chain it explains.

**F-8. `DesignerPunk-Integration-Guide.md`** — the author edited it five times in Spec 123; Ada's token sections; Leonardo's onboarding route; `scripts/derive-install-doc.ts` (Thurgood's, Ada consulted) derives `docs/consumer/INSTALL.md` from its install region.
- **Recommendation**: Thurgood, with Ada consulted on the install region and the token sections, and Leonardo on § "7. Joining an existing design system".
- **Surviving counter-argument**: it is the consumer's front door, and its substance is mostly Ada's pipeline. A Thurgood listing puts the doc and its deriving script in one seat, which is convenient but also concentration.

**F-9. The four files no record places** — `AI-Collaboration-Framework.md`, `Process-Orchestration-Model-Selection.md`, `technology-stack.md`, `a-vision-of-the-future.md`. These are Peter's to place.
- **Recommendation**: all four unlisted. AI-Collaboration-Framework is every seat's, and the values ballot drafted alongside this one edits it by LAW. Process-Orchestration-Model-Selection governs the orchestrator, who is not a seat. technology-stack states Peter's technology choices. a-vision-of-the-future is Peter's philosophy.
- **Alternative for Process-Orchestration-Model-Selection**: Thurgood, as a process-standard Civitas doc.
- **Surviving counter-argument**: four unlisted files means four files where an observed falsehood waits (F-10). technology-stack is read by four seats' routes and is the most likely to go stale.

**F-10. Item 4, the "owner" sentence in the ballots README.**
- **Recommendation**: adopt it. Without it, "the owner's fix PR" stays undefined for exactly the files no seat lists.
- **Option B**: no sentence; an unlisted file's CORRECTION stays as ambiguous as today.
- **Surviving counter-argument**: it adds a requirement (file a record instead of fixing), so it is LAW in its own right, and it slows a P0 fix in an unlisted file to Peter's next sitting.

## 6. Signing, and F12′

`verify-signing-chain` F12′ (`tools/agent-generator/regrounding/verify-signing-chain.ts` L909–910, L1073–1082): a seat that signs in a range must not, in any commit of the range, edit `canonical/agents/<seat>.md` or `.claude/agents/<seat>.md` under its own single `Agent:` trailer.

**How this ballot meets it**:
- **Thurgood authors every charter hunk**, his own and Ada's, Lina's and Leonardo's, and every regeneration commit (`.claude/agents/**` included).
- **Thurgood signs nothing in the range.** His own units are confirmed and signed by Stacy. Stacy's charter is not edited.
- **Ada, Lina and Leonardo sign in the range and author none of their charter text.** A seat that wants different words drafts them in scratch; Thurgood commits them with credit by SHA. A seat fixes a mistaken act by redoing it in one fresh commit, never by a follow-up edit to a sheet section.
- Before the application PR opens, the author runs `verify-signing-chain --ci --base $(git merge-base origin/main HEAD) --head HEAD`.

## 7. Who is affected, and what each consult is asked

| Seat | Why affected | Asked |
|---|---|---|
| **Ada** | gains 23 to 26 files; L388–396 amended | confirm or strike each inferred entry; F-1 (PTG), F-3, F-4, F-8 consult positions; read Item 2's text for her unit |
| **Lina** | gains 25 to 31 files; L554–559 amended | confirm or strike each inferred entry; F-1, F-2, F-3, F-4; the Product MCP owner (F-4) |
| **Thurgood** | author; gains 15 to 19 files; L652–658 amended | (author) |
| **Leonardo** | may gain 1 to 2 files and an In Scope bullet; holds the cross-platform framework's lock | confirm or strike Layout-Specification-Vocabulary; F-1 (PHP, PTG § "Authoring Workflow", the framework's lock); F-8 |
| **Stacy** | required reviewer; confirms and signs the author's units; consulted on PHP | attack the width; census reader (§ 10); Item 2's reviewer question; F-1 (PHP), F-5, F-7 |
| **Data** | holds the platform-implementation-guidelines lock | F-1 (that lock and Android facts); confirm he claims no governance doc |
| **Kenya** | platform facts | F-1 (iOS facts); confirm she claims no governance doc |
| **Sparky** | holds the Web-Authoring-Standards lock | F-1 (that lock and web facts); F-3 (browser distribution is a web consumption guide); confirm he claims no governance doc |

**Consulted**: _pending — the orchestrator fills one `<Seat> — <one-line read>` pair per seat: Ada; Lina; Leonardo; Stacy; Data; Kenya; Sparky._

## 8. What this does not fix

- **A path cannot tell edit kinds apart.** Kiro's `allowedPaths` will allow a LAW-shaped edit to a listed file as readily as a CORRECTION. Edit-kind lines, `law-ratified`, `**Consulted**:` lines and Peter's merge all stay, and Stacy's post-merge governance-edit-kind read stays the only detector of a LAW change dressed as a CORRECTION.
- **`.kiro/steering/**` is not covered.** Identity docs keep their profile-author and confirmer model.
- **A new governance doc must name its owner in the PR that adds it.** Nothing mechanical enforces that. The author adds a walk read at application (§ 9, site 11): a `governance/*.md` file that is neither listed nor in § 3.4's unlisted set is a walk finding.
- **`.kiro/docs/ballots/**` is in no seat's write scope either**, though every drafting seat writes there. That is the same class of gap, outside this ballot's brief; the author files it at application.
- **No count of `writeScope` entries is pinned** (resolved; the author's consult had marked it unverified). `tools/agent-generator/__tests__/entry-tree.test.ts` L22–35 derives Lina's members from her frontmatter and anchors three existing members, `governance/component-meta-authoring-guide.md` among them, which stays. The render-fidelity sweep (`classification-map.md` row `charter-write-scope-render-fidelity`) is `proposed` with `checks: []`, unbuilt. No sweep under `tools/agent-generator/sweeps/` reads `writeScope`. What does bind each new entry is `consumer-profile.real.test.ts` L153–183: every `no-consumer-counterpart` row must carry a C1-correct signature.
- **#872 does not wait for this ballot** (all three consults agree). Its hold question to Peter is answered on its own PR.

## 9. Edit sites (applied after ratification, exactly as ruled)

Each site's file list follows the rulings: an inferred entry struck in the consult round, or a fork left unlisted, is dropped from it.

**Site 1 — `canonical/agents/ada.md` frontmatter `writeScope`.** After L277 (`  - "harness/pins.yaml"`), insert:

```yaml
  # Standing scope added by ballot 2026-11-28-governance-write-scope-by-file (RATIFIED Peter <date>): the
  # governance docs you maintain, by file; EXECUTION and CORRECTION only — LAW still needs a ballot (§ "What This Means in Practice")
  - "governance/Token-Governance.md"
  - "governance/Token-Family-Accessibility.md"
  # … one line per file of § 3.3's Ada table and the forks ruled to Ada, in § 3.3's order
```

**Site 2 — `canonical/agents/ada.md` § "What This Means in Practice"** (L388–396).
- **Before** (L390–393):
  > - You do NOT write to `.kiro/steering/` or `governance/` files (a behavioral rule — write-path enforcement varies by runtime; see your write scope)
  > - You do NOT directly edit Token-Family docs, Token-Governance, or any shared knowledge doc
  > - You draft proposals in the conversation, Peter decides
  > - This applies to ALL documentation changes, no matter how small
- **After**:
  > - The `governance/` files your write scope lists are yours to maintain (ballot 2026-11-28-governance-write-scope-by-file). On a listed file you author EXECUTION edits (a merged clause or a ratified ballot names the edit) and CORRECTION edits (an observed falsehood or omission, with its referent), each named by its `**Edit kind**:` line and carrying the consults that ballot names for the file. A LAW edit, a change to what governance requires, still needs a ratified ballot, on every file. Every PR on these paths stays Peter-merged.
  > - You do NOT write to `.kiro/steering/` or to a `governance/` file your write scope does not list (a behavioral rule — write-path enforcement varies by runtime; see your write scope)
  > - For a LAW change, and for any doc you do not maintain, you draft proposals in the conversation, Peter decides
  > - This applies to every documentation change that is not an EXECUTION or CORRECTION edit to a file you maintain, no matter how small
- The ambient-law paragraph (L395) is unchanged.

**Site 3 — `canonical/agents/lina.md` frontmatter `writeScope`.** After L336 (`  - ".kiro/issues/**"`), the same comment and one line per file of § 3.3's Lina table and the forks ruled to her. L293 (`governance/component-meta-authoring-guide.md`) stays where it is.

**Site 4 — `canonical/agents/lina.md` § "What This Means in Practice"** (L554–559).
- **Before** (L556–559): L556 as quoted in § 2.1; L557 "You do NOT directly edit Component-Family docs, Component-Development-Standards, or any shared knowledge doc"; L558 "You draft proposals in the conversation, Peter decides"; L559 "This applies to ALL documentation changes, no matter how small — including the two steering docs whose content you maintain".
- **After**: site 2's four bullets, word for word (the component-meta authoring guide is one of the listed files, so no exception sentence is needed).

**Site 5 — `canonical/agents/thurgood.md` frontmatter `writeScope`.** After L326 (`  - "tools/agent-generator/__fixtures__/stale-unit/**"`), the same comment and one line per file of § 3.3's Thurgood table and the forks ruled to him.

**Site 6 — `canonical/agents/thurgood.md` § "What This Means in Practice"** (L652–658).
- **Before** (L654–658): L654 and L655 as quoted in § 2.1; L656 "You draft proposals in the conversation, Peter decides"; L657 "This applies to ALL documentation changes, no matter how small"; L658 "Even though Thurgood is the governance specialist, governance docs are still shared knowledge — the ballot measure model applies".
- **After**: site 2's four bullets, then:
  > - Even though you are the governance specialist, governance docs are still shared knowledge: the ballot measure model applies to every LAW change, and stewardship never makes you the author of a file another seat's write scope lists

**Site 7 — `canonical/agents/leonardo.md` frontmatter `writeScope`** (only if a file is listed to him). After L279 (`  - ".kiro/issues/**"`), the same comment and his files.

**Site 8 — `canonical/agents/leonardo.md` § "In Scope"** (only if site 7 applies). After L318 (the Delegate signing audit bullet), insert:
  > - **Governance docs you maintain** (ballot 2026-11-28-governance-write-scope-by-file): the `governance/` files your write scope lists. On a listed file you author EXECUTION and CORRECTION edits, each named by its `**Edit kind**:` line and carrying the consults that ballot names for the file. A LAW edit still needs a ratified ballot, and every PR on these paths stays Peter-merged. You do not write to `.kiro/steering/` or to a `governance/` file your write scope does not list.

**Site 9 — `.kiro/docs/ballots/README.md`** (only under F-10). After the table (L48), insert:
  > **Who "the owner" is** *(ballot 2026-11-28-governance-write-scope-by-file)*: the owner of a `governance/*.md` file is the seat whose charter `writeScope` lists it. A file no seat lists has no owner: it takes LAW edits only, and a falsehood found in it is filed under `.kiro/issues/README.md` rule 10 for Peter to place. A PR that adds a `governance/*.md` file names its owner in its body, and the same PR lists it in that seat's `writeScope`, or names it unlisted.

**Site 10 — the consumer profile and operative sets, re-confirmed and re-signed** (the six-roots Errata (a) and (f) precedent).
- Each new `writeScope` entry: one dispositions row (Item 1) and one **first signature** by the seat's C1 signer.
- Each amended unit (`ada`, `lina`, `thurgood` `#what-this-means-in-practice`; `leonardo` `#in-scope` if site 8 applies):
  - the operative-set record's items are re-drafted by the author as verbatim substrings of the new unit, and **re-confirmed** by its confirmer (Ada, Lina, Stacy, Leonardo);
  - the dispositions row's removal texts are rewritten to the new text. Each row is `re-pointed`, and its removals quote the old bullets byte for byte (for example `ada.dispositions.yaml` L19, "`.kiro/steering/` or `governance/` files"). Nothing mechanical checks that text, so it is named here;
  - the overlay unit's pin (`## @unit … @ sha256:…`) moves to the new hash; **its consumer prose does not change**, because a consumer seat's governance is its own team's docs;
  - the row is **re-signed** by its C1 signer.

**Site 11 — regeneration, lock and records.**
- Regenerate `.claude/agents/{ada,lina,thurgood,leonardo}.md` and `.kiro/agents/{…}.json` (Kiro `allowedPaths` gains the files); `122-diff-guard` read green.
- `canonical/generated.lock`: the `outputs` hash moves; the PR body states the before and after hashes (six-roots § 3.3). The application PR takes a slot in the one-lock-PR-at-a-time order.
- Records: a `.kiro/issues/` record owned by Thurgood for § 8's walk read (trigger: the application PR's merge), and one for the `.kiro/docs/ballots/**` gap; the README § "Ballots on record" entry at ratification.

## 10. Census

Ballots README § "Conventions", "Instrument census". Every edit site is an ordinary input of the instruments below. No instrument's code, rule, pattern or grammar changes, so no item runs a census mode and there is no appendix.

- `**Census**: not in scope — 122-diff-guard (tools/agent-generator/diff-guard.ts, with workflow-rules-guard.ts) — the edited canonical units and frontmatter (sites 1–8, site 10's dispositions) are its ordinary inputs, regenerated and lock-refreshed at application, where its verdict is read`
- `**Census**: not in scope — 122-canonical-vs-truth and 122-sweep-1..8 (tools/agent-generator/canonical-vs-truth.ts, tools/agent-generator/sweeps/**) — they load canonical/** as ordinary inputs; no sweep reads a writeScope count; no rule they implement changes; read green at application`
- `**Census**: not in scope — verify-signing-chain (tools/agent-generator/regrounding/verify-signing-chain.ts, with C1 and signatures.ts) — site 10's first signatures, re-confirms and re-signs are its ordinary inputs, read by --ci at application; F12′ is met by § 6`
- `**Census**: not in scope — lane-functional-root (npm run test:agent-generator: consumer-profile.real.test.ts, entry-tree.test.ts) — each new row is in the signed population and is signed at site 10; entry-tree derives members from the frontmatter and its three anchors are unchanged`
- `**Census**: not in scope — law-ratified (scripts/completion-claims/merge-hold.ts --job law-ratified) — this ballot and the application PR's governance files are its ordinary inputs; the application PR's LAW lines cite this ballot, which must read RATIFIED at that head`
- `**Census**: not in scope — check-section-citations (scripts/check-section-citations.ts) — the new text adds no MCP section citation`
- `**Census**: not in scope — charter-write-scope-render-fidelity — proposed, checks: [], no instrument exists at 31e2fe535`

## 11. Counter-arguments (fold-back applied)

- **Folded in**:
  - "A list grants LAW edits too, so it is wider than CORRECTION needs" (Lina's residual). The list cannot be narrowed by path, but the charter sentence now says EXECUTION and CORRECTION only, and § 8 says plainly that a path cannot enforce that.
  - "Inferred entries widen scope on the author's reading": each is listed only on its seat's confirmation.
  - "Shared files force a pick": they are F-1, with the second seat consulted and recorded.
  - "The author grades his own entries": two of the author's consult-round firm entries are re-graded inferred here under § 3.1's rule (Process-Task-Type-Definitions, Steering-Addressing-Conventions), and one inferred entry is re-graded firm (Process-Development-Workflow, `owner: thurgood` at `thurgood.md` L35).
- **Surviving**:
  1. **Cost for a question practice settled.** Twelve owner CORRECTIONs merged without this ballot. It buys decidability and Kiro enforcement at the price of 64 to 78 first signatures, four re-confirms and re-signs, and a lock slot. The fork is the cheaper option: one owner table every charter cites, not enforced, with the generated "treat paths outside this set as read-only" sentence left false.
  2. **Behavioral scope stays behavioral on Claude Code.** Write scope there is a sentence, not a gate. Kiro enforces the list; CC does not.
  3. **Concentration.** Under every recommendation the author gains the register (F-5), the signing brief (F-7) and the Integration Guide (F-8). Each is defensible alone; together they put most of the Civitas text Stacy audits against in one seat.

## 12. Review round record

_(empty — the consult round runs after this draft is committed)_

## 13. Rulings (Peter)

_(empty)_
