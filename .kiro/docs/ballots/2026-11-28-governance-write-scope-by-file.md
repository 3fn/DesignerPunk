# Ballot Measure: each seat's owned governance docs, listed by file in its write scope, and the Ballot Measure Model text that matches

**Date**: 2026-11-28 (drafted from 2026-11-28T13:12:58Z, `date -u`; R1 folded at `[THURGOOD R2]`, 2026-11-28T13:25:04Z; Stacy R2 and the Data/Kenya cross-read folded at `[THURGOOD R3]`, 2026-11-28T13:37:34Z; Peter's twelve rulings recorded in § 13 and Items 7 and 8 drafted at `[THURGOOD R4]`, 2026-11-28T21:33:54Z; the R5 review of Items 7 and 8 folded at `[THURGOOD R5]`, 2026-11-28T21:56:06Z; Peter's rulings on F-14, F-16, F-17, the transition stub and site 14 (g2) recorded in § 13 and the R6 entries folded at `[THURGOOD R6]`, 2026-11-29T15:25:00Z; Ada's confirmation of the retitle's words folded at `[THURGOOD R7]`; ratified by Peter 2026-11-29T15:41:43Z at `e900049b4`)
**Drafted by**: Thurgood (Civitas steward; author of the edit-kinds ballot `2026-10-18-governance-edit-kinds`, whose CORRECTION row this ballot makes decidable, and of the six-roots ballot whose by-file form it reuses).
**Status**: **RATIFIED (Peter, 2026-11-29T15:41:43Z)**. Peter, received 2026-11-29T15:41:43Z (the orchestrator's clock, at receipt), verbatim: **"Ratified"**, to "ratify #895 as it stands at `e900049b4`, or change something first?" The text ratified is this ballot at **`e900049b4`** (#895), the R7 fold commit. It rests on his earlier rulings, each quoted verbatim with its receipt time in § 13: F-1 to F-12 on 2026-11-28 and F-14, F-16, F-17, the transition stub and site 14 (g2) on 2026-11-29. So: the by-file write scopes of § 3 and the items of § 4, applied at the sites of § 9 in the order it gives, with Items 7 and 8 each in a Peter-merged PR of their own before the application PR opens. **Record-first**: this commit is the record, made before any edit site is applied. A merge of this PR applies nothing. *(Superseded status, kept verbatim: "**DRAFT**. Nothing here is applied. A merge of this file's PR ratifies nothing; only Peter's dated words in this Status line do (`.kiro/docs/ballots/README.md` § 'The Ratification Protocol'). Peter has ruled every fork (§ 13): F-1 to F-12 on 2026-11-28, and F-14, F-16, F-17, the transition stub and site 14 (g2) on 2026-11-29. He approved Items 7 and 8 in principle. He has not yet read the folded text or ratified the ballot as a whole. At R5 all seven reviewed seats said they can ratify, as drafted or with fixes, and the fixes are folded in (§ 12 Round 4); the R6 owner reads on the new forks are folded at `[THURGOOD R6]` (§ 12 Round 5), and Ada's confirmation of the retitle's words at `[THURGOOD R7]` (§ 12 Round 6).")*
**Read at**: `origin/main` `31e2fe535` for every line number in §§ 1–12 except Items 7 and 8. The branch was re-read at `e91332d94` after #872, #893 and #894 merged; none of them touches a charter or a cited line. Items 7 and 8, their edit sites (sites 13–21) and their census lines were read at `origin/main` `ff0d3ff67`, merged into this branch at `9bfb6e92d`; the governance files they cite are the same at both.
**Owner**: Thurgood.
**Required reviewer**: **Stacy**, mandate: **attack the width**. She audits the governance-edit-kind read after merge, she is the census reader, and she confirms and signs every unit of the author's own charter (§ 6).
**Consulted**: Ada — confirms all six inferred entries, F-3 as recommended, adds Lina and herself as F-4 consults, F-8 to her (can live with Thurgood), and names the regenerated outputs no listing covers; Lina — confirms all eleven inferred entries, F-2 to Thurgood because the standard her tests are audited against must not sit with her pen, Product MCP code in no write scope, L386 still says "steering docs"; Leonardo — confirms Layout-Specification-Vocabulary with section consults, PHP to him though Thurgood wrote `997e9ac4a`, F-8 consult on his screen-spec sections, not § 7; Stacy — width acceptable on two conditions (register count wrong, name a reader for author-vs-list), the Process unit not decidable as written, census gains fired-records and drops render-fidelity, F-5 and F-7 to Thurgood with conditions; Data — claims no governance doc, PIG to Lina with his consult on two Android sections and the type table only, asks platform seats on PTG's two sections; Kenya — claims no governance doc, PIG consult on iOS Implementation Patterns only, needs no PTG consult, F-10 with a time bound; Sparky — claims no governance doc, loads three docs as ambient law and holds no lock, consult him on WAS's two Sparky sections, not the file. **Items 7 and 8** (consults run after R2, at Peter's request on F-4 and F-8; answers in the orchestrator's folder, quoted in § 12 Round 3): Ada — accepts MCP-Integration-Guide without the tool-contracts section, on two conditions (MCP-Integration-Guide's unique lines go to MCP-Relationship-Model, the rgba example does not travel), retitle a fork for Peter, and for the Integration Guide the narrow split with Product Tokens in Leonardo's doc, she consulted on its generate and validate lines; Lina — dedupe into MCP-Relationship-Model, her query guide's stale entries a separate CORRECTION of hers, and the narrow split with the MCP query reference kept until its rows have homes; Leonardo — the narrow split, his block and the Product MCP table into a new doc of his with a new id, Product Tokens in it, Thurgood authoring the consumer overlay hunk; Thurgood (as consulted seat, before drafting) — MCP-Relationship-Model as the destination, LAW as the kind, no file rename, and the narrow split as Item 8. **R5 on Items 7 and 8** (§ 12 Round 4): Stacy, Ada, Lina and Leonardo can ratify with named fixes, all folded; Kenya, Data and Sparky confirm their § "Platforms" consults and can ratify as drafted; Ada and Lina ask for consult additions (F-16, F-17). **R6** (§ 12 Round 5): Kenya scopes F-17 (c) to the three "iOS:" bullets and the Swift half of the "build Swift and Kotlin" bullet; Ada withdraws `tag:v17.0.0` for `release:17.0.0:phase-1` (moot under F-14 (b)) and keeps the author's L758 assignment, offering its wording; Leonardo accepts F-16 except that on the MCP-query line Ada is consulted only on "resolved system token values", and F-17 (a) limited to what the gap check reads and returns; Ada accepts F-17 (b), and (c) with no veto over the Android bullets, the planned-work list or Data's lines
**Unit**: a standalone record-first ballot. Application edits `canonical/agents/**` and `.kiro/docs/ballots/README.md`, so **Peter merges both PRs** under the governance carve-out. Items 7 and 8 each land in a PR of their own (or one PR carrying both), after ratification and before the application PR opens (§ 9, "Order"); each touches `governance/**` and is Peter-merged.
**Amends**: the `writeScope` frontmatter of `canonical/agents/{ada,lina,thurgood,leonardo}.md`; in `canonical/agents/{ada,lina,thurgood}.md`, § "The Process" and § "What This Means in Practice"; `canonical/agents/lina.md` § "In Scope" L386; `canonical/agents/thurgood.md` § "Trigger Types" (F-12 (a)); `canonical/agents/leonardo.md` § "In Scope" (F-1 and Item 8 list files to him); `.kiro/docs/ballots/README.md` § "When a governance edit needs a ballot — three kinds" (F-10 (A)). **Item 7**: `governance/MCP-Integration-Guide.md` (its tool-contracts section, and its retitle under F-14 (b)), `governance/MCP-Relationship-Model.md`, `governance/component-mcp-query-guide.md` (one Related Documentation bullet), and the reference sweep of F-14 (b): one link text each in `governance/DTCG-Integration-Guide.md`, `governance/Rosetta-System-Architecture.md`, `governance/Token-Quick-Reference.md` and `governance/Transformer-Development-Guide.md`, and `governance/MCP-Evolution-Roadmap.md` L171. **Item 8**: `governance/DesignerPunk-Integration-Guide.md`, the new `governance/product-screen-spec-guide.md`, `governance/Product-Token-Governance.md` L60, `canonical/profiles/consumer/leonardo.overlay.md` L54, `scripts/__tests__/install-doc.test.ts`; PR-1 of Spec 123 (`tasks.md` L983) is re-ruled.

> ## Conflict of interest, stated first
>
> **The author's own charter is in range, and he gains the third-largest list (19 files as ruled), including the register Stacy reads (`classification-map.md`, F-5) and Process-Orchestration-Model-Selection (F-9 as revised).** Under F-12 (a) he also gains the walk read that checks every seat's CORRECTIONs, his own included. Item 7 moves text into a doc of his own (MCP-Relationship-Model), and he authors that PR. The six-roots conditions apply: this disclosure; every file enumerated, with a source; every inferred entry confirmed by its seat (all were, at R1); Stacy attacks the width. **The author does not confirm or sign his own units**: their C1 confirmer and signer is Stacy (`canonical/operative-sets/thurgood.yaml` `confirmer: stacy`; all 119 signatures in `thurgood.dispositions.yaml` are hers). How F12′ is met is § 6.

---

## 1. Authority to draft (Peter's words, verbatim)

Received 2026-11-28T13:03:42Z (the orchestrator's `date -u` at receipt), in answer to "The class fix: (A) or (B)? And should Thurgood draft the ballot now, or after 133's outline round?":

> "Yes to 1; (A), draft it now."

(A), as presented to him (the orchestrator's text, not Peter's): "list each seat's owned governance docs file by file in its `writeScope`. One ballot, which also amends each charter's Ballot Measure Model text to match (on a listed file, the seat authors EXECUTION and CORRECTION edits; LAW still needs a ballot). Thurgood first builds the owner map, and contested files go to Peter as forks."

His exploratory question that opened it, received 2026-11-28T12:50:45Z: "Re: #872, can we scope Ada's write permission to specific files rather than the entire directory? Do we have the same issue for Lina?"

The consult answers this draft rests on are in the orchestrator's folder `consults-2026-11-27/answers-865-866/`: `thurgood-governance-write-scope.md`, `ada-governance-write-scope.md`, `lina-governance-write-scope.md`. They are not committed. The R1 entries on this draft are spliced into § 12 byte for byte. Where this ballot departs from the consult answers, § 11 says so.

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

Since 2026-10-18, owners filed CORRECTIONs from their own seats and Peter merged them: Ada #517, #550, #595 and, on 2026-11-28, #872 (`fe85410e2`); Lina #846, #603, #578, #577, #539, #513, #504, #505, #500. No claims pass flagged one as out of scope. That absence is weak evidence: the 16.2.0 pass did not read 30 of those PR bodies. #872 is the PR whose hold surfaced the gap. It also shows a second gap: besides the two governance files, it changed `.claude/agents/ada.md`, `canonical/_consumer-output/cc/.claude/agents/ada.md`, `canonical/_fixture-output/cc/.claude/agents/_fixture.md` and `canonical/generated.lock`, because Token-Governance is embedded in Ada's charter as ambient law (Ada R1). No listing covers those outputs (Item 5).

### 2.3 Why it is LAW

"An edit to a seat's write scope or role is always LAW" (README L42). A seat's write scope moves only by a `canonical/agents/**` edit, Peter-merged, with every affected seat consulted (six-roots § 3 item 1).

## 3. The owner map

### 3.1 The grading rule

- **Firm**: a committed record names the file, or names a class whose name the filename carries (for example "Token-Family docs" for `Token-Family-*.md`). The records counted: a charter's In Scope, Ballot Measure Model or Out of Scope text; a `governanceAsLaw` entry's `owner:` (the "substance adjudicator", `tools/agent-generator/schema.ts` L51); the Agent Directory; the Civitas overview.
- **Inferred**: no record names the file; the seat's domain covers its subject. **An inferred entry is listed only if its seat confirms it.** At R1 every seat confirmed every inferred entry it was given (Ada 6, Lina 10 and Component-Development-Guide, Leonardo 1); the author's 5 are his own grading, open to Stacy's width read.
- **Fork**: two seats claim it, a second seat owns named sections, or no seat is named. Each is in § 5, with a recommendation. Commit history is not a source of ownership: the recent `Agent:` trailers on these files are mostly cross-corpus sweeps (#595 touched 30 of them).
- **Ambient load is not ownership.** A `governanceAsLaw` entry loads its doc into the seat's context always; its `owner:` names the substance owner. A seat that loads a doc it does not own is a reader, consulted on the sections written for it (Sparky R1, Data R1). The draft's word "lock" for this is withdrawn.

### 3.2 Counts

| | Firm | Inferred | Fork (§ 5) | Total |
|---|---|---|---|---|
| Files | 43 (one already listed) | 22 | 19, in F-1 to F-9 (F-10 to F-12 are rules, not files) | **84** |

Firm by seat: Ada 17, Lina 16 (15 new), Thurgood 10. Inferred by seat: Ada 6, Lina 10, Thurgood 5, Leonardo 1. **Stacy, Kenya, Data and Sparky own no `governance/*.md` file**, and each confirmed it at R1. They appear in § 3.5 and § 5 as consulted seats.

**As ruled** (§ 13, with Item 8's new file, 85 files):

| Seat | Firm + inferred | Forks ruled to it | Item 8 | Listed | New `writeScope` entries |
|---|---|---|---|---|---|
| Ada | 23 | 4: Product-Token-Governance (F-1), Figma-Workflow-Guide (F-3), MCP-Integration-Guide (F-4, after Item 7), DesignerPunk-Integration-Guide (F-8, after Item 8) | — | 27 | 27 |
| Lina | 26 | 6: platform-implementation-guidelines, cross-platform-vs-platform-specific-decision-framework, Web-Authoring-Standards, Component-Development-Guide (F-1), browser-distribution-guide (F-3), component-mcp-query-guide (F-4) | — | 32 | 31 (component-meta-authoring-guide is already listed) |
| Thurgood | 15 | 4: Test-Behavioral-Contract-Validation (F-2), classification-map (F-5), signing-seat-brief (F-7), Process-Orchestration-Model-Selection (F-9 as revised) | — | 19 | 19 |
| Leonardo | 1 | 1: Product-Handoff-Protocol (F-1) | `product-screen-spec-guide.md` | 3 | 3 |
| Unlisted | — | 4: release-management-system (F-6); AI-Collaboration-Framework, technology-stack, a-vision-of-the-future (F-9) | — | — | — |
| **Total** | 65 | 19 | 1 | **81 listed + 4 unlisted = 85** | **80** |

### 3.3 The map

**Ada** — 17 firm, 6 inferred.

| File | Grade | Source |
|---|---|---|
| `Token-Governance.md` | firm | `ada.md` L18–19, `governanceAsLaw` `owner: ada`; `ada.md` L391 |
| `Token-Family-Color.md` | firm | Civitas overview § "Relationship to Rosetta and Stemma" (names it); `ada.md` L315 |
| `Token-Family-{Accessibility,Blend,Blur,Border,Glow,Layering,Motion,Opacity,Radius,Responsive,Shadow,Sizing,Spacing,Typography}.md` (14) | firm | `ada.md` L315 "Token documentation (Token-Family docs, …)"; L391; Agent Directory § "Ada" "token family documentation" |
| `Rosetta-System-Architecture.md` | firm | `ada.md` L315 "Rosetta architecture" |
| `rosetta-system-principles.md` | inferred, confirmed | Ada's routes (`ada.md` L36–80); Civitas overview, "Rosetta content" is Ada's |
| `Token-Quick-Reference.md`, `Token-Resolution-Patterns.md`, `Token-Semantic-Structure.md` | inferred, confirmed | Ada's routes (`ada.md` L36–80); token documentation |
| `DTCG-Integration-Guide.md` | inferred, confirmed | it documents `src/generators/DTCGFormatGenerator.ts`, in Ada's `writeScope` |
| `Transformer-Development-Guide.md` | inferred, confirmed | it documents `src/generators/transformers/**`, in Ada's `writeScope` (Ada R1 withdraws "weakest claim") |

Ada's charter has no route to Token-Family-Blur or -Sizing. That is a routing gap, not an ownership doubt; it is out of this ballot.

**Lina** — 16 firm (one already listed), 10 inferred.

| File | Grade | Source |
|---|---|---|
| `Component-Family-{Avatar,Badge,Button,Chip,Container,Data-Display,Divider,Form-Inputs,Icon,Loading,Modal,Navigation,Progress}.md` (13) | firm | `lina.md` L375 "Component documentation (READMEs, Component-Family docs)"; L557; Civitas overview (Button); Agent Directory § "Lina" |
| `Contract-System-Reference.md` | firm | `lina.md` L20–21 and `sparky.md` L38–39, `governanceAsLaw` `owner: lina` |
| `Component-Development-Standards.md` | firm | `lina.md` L557 names it |
| `component-meta-authoring-guide.md` | firm, **already listed** | `lina.md` L293; only its Ballot Measure Model sentence changes |
| `stemma-system-principles.md` | inferred, confirmed | route `lina.md` L135 |
| `Component-Inheritance-Structures.md` | inferred, confirmed | route L151; In Scope L380 |
| `Component-Primitive-vs-Semantic-Philosophy.md` | inferred, confirmed | In Scope L380, "family architecture" (its subject). **No route names it** (Lina R1 corrects the draft) |
| `Component-Quick-Reference.md`, `Component-Readiness-Status.md` | inferred, confirmed | routes L143, L147 |
| `Component-Schema-Format.md` | inferred, confirmed | routes L49, L175; In Scope L378 |
| `Component-Templates.md`, `Component-MCP-Document-Template.md`, `Component-Meta-Data-Shapes-Governance.md` | inferred, confirmed | routes L67; L233 and L422; L53 |
| `component-metadata-schema-reference.md` | inferred, confirmed | it documents `application-mcp-server/**` output (`lina.md` L292, in her `writeScope`) |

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
| `Layout-Specification-Vocabulary.md` | inferred, confirmed | `leonardo.md` In Scope "Layout decisions"; L49–52, his `layout-vocabulary` route. Co-authored: Spec 069 `task-2-completion.md` § "Process" records that he rewrote Thurgood's draft (Leonardo R1). Its consults are in § 3.5 |

### 3.4 The unlisted set

A file no seat's `writeScope` lists after application is **unlisted**. As ruled (§ 13: F-6 (A), F-9 as revised), the set is exactly four files: `governance/release-management-system.md`, `governance/AI-Collaboration-Framework.md`, `governance/technology-stack.md` and `governance/a-vision-of-the-future.md`. Process-Orchestration-Model-Selection is listed to Thurgood, not unlisted. The walk read (F-12 (a), site 12) reads this set by name, so it can tell an unlisted file from an unclaimed one.

### 3.5 The consults each listed file owes

A consult below is owed **by the PR's author**, and the PR's `**Consulted**:` line is its only record. A consulted seat is not expected to watch for hunks or to open this ballot; the author brings the hunk to it (Kenya R1, Data R1). Where a consult names sections, a hunk outside them owes none. A CORRECTION also owes, as today, the referent's owner when that is not the author (README L48).

| File | Owner | Consulted on |
|---|---|---|
| `Product-Token-Governance.md` | Ada | Leonardo and Data on § "Authoring Workflow"; Data on § "System-First Value Selection"; Lina on the component-token sentence (L41, "governed by Ada + Lina") |
| `platform-implementation-guidelines.md` | Lina | Data on § "Android Implementation Patterns" (the per-family Kotlin type table at L734–742 included) and § "3. Token Usage Consistency"; Kenya on § "iOS Implementation Patterns"; Sparky on § "Web Implementation Patterns" |
| `cross-platform-vs-platform-specific-decision-framework.md` | Lina | Leonardo on § "Decision Framework" (his `governanceAsLaw` assert pins it, `leonardo.md` L22–29) and § "Decision Criteria" (his route) |
| `Web-Authoring-Standards.md` | Lina | Sparky on § "Product Token Authoring (Sparky)" (L235) and § "Screen-Specific Guidance (Sparky)" (L324) |
| `Component-Development-Guide.md` | Lina | Ada on § "Token Selection Decision Framework" (L142; ballot `2026-10-25-token-selection-order-one-rule`) |
| `Product-Handoff-Protocol.md` | Leonardo | Stacy on § "Lessons Synthesis Review" and § "Stacy's Role in the Protocol"; Thurgood on § "Tier 3: System Escalation Requests" (his triage intake). Any change to Stacy's role stays LAW (README L42), so her consult covers EXECUTION and CORRECTION only |
| `Layout-Specification-Vocabulary.md` | Leonardo | Ada on § "Section 1: Token Source Map" and § "Section 2: Grid System Mental Model"; Lina on § "Section 8: Template Authoring Guidance"; in § "Section 7: Platform Translation Patterns", Sparky on § "Web (Kenya / Sparky)", Kenya on § "iOS (Kenya)", Data on § "Android (Data)" |
| `Test-Behavioral-Contract-Validation.md` (F-2) | Thurgood | Lina on § "Contract Type Validation Checklists" |
| `Figma-Workflow-Guide.md` (F-3) | Ada | Lina on § "Design Extraction Workflow (Specs 054b/054d)" |
| `browser-distribution-guide.md` (F-3) | Lina | Ada on § "Token Loading" and § "Bundle Files Reference"; Sparky on § "Quick Start", § "ESM Loading Pattern" and § "UMD Loading Pattern" |
| `MCP-Integration-Guide.md` (F-4, listed after Item 7 merges) | Ada | none by section. The R1 consults (Thurgood and Lina on § "MCP Tool Contracts (Spec 121 additions)") named the section Item 7 removes, so none survives it (the F-4 proposal, item 2: "lists MCP-Integration-Guide to Ada with no consults") |
| `component-mcp-query-guide.md` (F-4) | Lina | Ada on § "Token Query Tools (Application MCP)" (L287–328); Leonardo on the "Product MCP" part (L329–482); Thurgood on the "Docs MCP" part (L483–) |
| `classification-map.md` (F-5) | Thurgood | each row's `owner`, on any hunk in that row; the row's history line says "on the owner's word" (as L904 and L956 do) |
| `signing-seat-brief.md` (F-7) | Thurgood | Stacy on any hunk describing a C1 confirm or sign act; any other seat whose act a hunk describes |
| `DesignerPunk-Integration-Guide.md` (F-8, listed after Item 8 merges) | Ada | Thurgood on the install region (`<!-- designerpunk:install-region:begin -->` to its end marker; `scripts/derive-install-doc.ts` derives `docs/consumer/INSTALL.md` from it), § "6. Your agent layer" included, and on § "Starting the MCP servers by hand", § "Configure Agent Connections" and § "Docs MCP (steering doc queries)"; Leonardo on § "Walkthrough: Specify your first screen" and on Item 8's stub § "Product Data Directory" while it stands; Lina on § "Verify — Explore the Component Catalog", § "Running Component Tests", § "Available Imports" and § "Application MCP (component and token queries)", and on what § "Configure Agent Connections" and § "Knowledge Base Setup (Kiro CLI)" say the generator emits; Sparky on § "Web", Kenya on § "iOS" and Data on § "Android", each under § "Platforms". The section names are those Ada and Thurgood gave in the Item 8 consult (§ 12 Round 3); Kenya, Data and Sparky were not in that consult and each confirmed at R5 (§ 12 Round 4). As ruled under F-17 (§ 13): Lina also on § "Walkthrough: See DesignerPunk working" (F-17 (b); Ada accepts); and Kenya also on the Native status note (L194 onward, under § "Android"), on its three "iOS:" bullets and the Swift half of the "build Swift and Kotlin" bullet only, with no say over the Android bullets, the planned-work list or Data's lines (F-17 (c), Ada's limit; Kenya R6 scopes it the same way) |
| `product-screen-spec-guide.md` (Item 8, new) | Leonardo | Ada on the whole of § "Product Tokens" except the YAML example's fields (F-16 (a), widening F-8 point 3's `generate` and `validate` lines), with Leonardo's limit: on the **MCP query** line she is consulted only on its clause "resolved system token values"; Lina on § "Specifying screens (Product MCP)"' **Component gap detection** paragraph and on § "One-off Component Metadata", and on the `_componentGaps` paragraph of § "Writing Screen Specs" with Leonardo's limit: on what the paragraph says the gap check matches and returns (`component-meta.yaml` plus product one-offs, the `not-found` issue type and the UI tree path), not on what to do with a gap (F-17 (a)); Ada, Lina and Stacy on § "Governance Gradient" (Ada and Lina asked for it, Leonardo named Stacy; § 12 Round 3). The Product MCP table's code, `product-mcp-server/**`, is in no seat's write scope (`.kiro/issues/2026-11-28-product-mcp-server-in-no-write-scope.md`) |

**Routed, not fixed here**: Leonardo R1 found a falsehood in `Layout-Specification-Vocabulary.md` § 7: L402 heads the web subsection "Web (Kenya / Sparky)" and L406 says "Kenya can use generator output", but Kenya is the iOS seat. It is Leonardo's CORRECTION, in his own PR, on today's footing (§ 2.2).

## 4. The items

### Item 1 — each listed file joins its seat's `writeScope`, by file

- Each firm entry, each confirmed inferred entry, and each fork Peter places, is added as an exact path (`governance/<File>.md`), never a glob. `governance/**` is listed to no seat.
- Each new entry carries a consumer dispositions row, `writeScope[governance/<File>.md]`, `no-consumer-counterpart`, like `lina.dispositions.yaml` L125. A consumer repo has no DesignerPunk `governance/`. The C1 seat chooses the row's `cites`.
- The consults each listed file owes are § 3.5, recorded in this ballot, not in the charter. The charter sentence points here (Item 2).

### Item 2 — the Ballot Measure Model text, amended to match

Lina's L556 sentence is the model **in form**: one sentence, inside the practice bullets, about the files the write scope lists. **Its content is replaced, not copied**: it says the listed file "still goes through this process for content changes", which is the opposite of (A).

**§ "What This Means in Practice"**, one shape for all three seats:
- on a listed file, the seat authors EXECUTION and CORRECTION edits, each named by its `**Edit kind**:` line and carrying the consults this ballot names for the file, with the regenerated outputs Item 5 allows;
- a LAW edit, a change to what governance requires, still needs a ratified ballot, on every file;
- every PR on these paths stays Peter-merged;
- `.kiro/steering/` and any unlisted `governance/` file stay outside the seat's write scope;
- "this applies to ALL documentation changes, no matter how small" becomes "this applies to every documentation change that is not one of those two edits".

**§ "The Process"** (added at R2; Stacy R1, bound 1). The draft left it unamended, reading a CORRECTION PR as the proposal and Peter's merge as the vote. Stacy showed that reading is not decidable: step 1 fires on any doc that "needs updating", step 2 owes a surviving counter-argument and an impact that a CORRECTION body does not owe, and step 4 applies after the vote while a PR applies before it. So § "The Process" gains one sentence before step 1 that scopes it: it is the path for a LAW change, and for any change to a doc the write scope does not list; an EXECUTION or CORRECTION edit to a listed file does not take it. The four steps are unchanged.

Each "You do NOT modify this layer unilaterally" preamble stays: no PR on these paths merges without Peter.

### Item 3 — Leonardo, if a file is listed to him

Leonardo's charter has no Ballot Measure Model section. If `Layout-Specification-Vocabulary.md` or `Product-Handoff-Protocol.md` (F-1) is listed to him, his § "In Scope" gains one bullet with Item 2's content (site 8), which its consumer disposition removes, because a consumer Leonardo has no `governance/` (Leonardo R1). If neither is listed, his charter is not edited. **As ruled, this item applies**: F-1 (A) lists Product-Handoff-Protocol to him, beside Layout-Specification-Vocabulary, and Item 8 adds `product-screen-spec-guide.md`.

### Item 4 — [author's addition — ruled F-10 (A), § 13] "owner" defined for `governance/*.md`

One sentence after the edit-kinds table makes the CORRECTION row's "the owner" decidable: the owner of a `governance/*.md` file is the seat whose charter `writeScope` lists it. An unlisted file has no owner and takes LAW edits only. A falsehood found in it is filed under `.kiro/issues/README.md` rule 10, with the trigger `release:next:phase-1`, or `**Class**: P0` where it meets that definition, so the next release's walk reads it as a floor-class row (the time bound is Kenya R1's; the form is README § "A CORRECTION's sweep").

### Item 5 — [added at R2 — ruled F-11 (A), read as (a), § 13] regenerated outputs follow their source

A CORRECTION or EXECUTION edit to a listed file that is embedded in a charter (every `governanceAsLaw` doc, and the always-set docs) changes generated outputs: `.claude/agents/**`, `.kiro/agents/**`, `canonical/_consumer-output/**`, `canonical/_fixture-output/**` and `canonical/generated.lock`, as #872 did (Ada R1). Without a rule, Item 2 grants an edit the seat cannot complete. The rule: **the same PR may carry the outputs the regeneration command produces from that edit, none edited by hand**. `122-diff-guard` decides that they equal what the generator renders from the PR's sources, and the PR body states the lock's `outputs` hash before and after (six-roots § 3.3). The outputs are not added to any `writeScope`, because a glob would also allow a hand edit.

**A listed file that is an operative-set source** (added at R3; Stacy R2). One governance file is the `source` of an operative-set record: `governance/Component-Family-Navigation.md`, record `canonical/operative-sets/component-family-navigation.yaml`, confirmer Lina, units `#purpose`, `#key-characteristics` and `#family-overview:preamble` (verified at `e91332d94`: it is the only `governance/` source among the 17 records). A CORRECTION or EXECUTION in one of those units moves its `canonicalHash`, and the freshness sweep reds `122-diff-guard` until the confirmer re-confirms. Nothing regenerates that, and no list covers it. **The same PR carries the confirmer's re-confirmation of each moved unit**, in the confirmer's own commit, separate from the edit. That is a signing act, and signing acts need no grant (ballot `2026-10-01-signing-act-chain` M1), so this widens no scope. Lina is both the file's owner and its confirmer, so her CORRECTION there takes two commits: the edit, then her confirmation. F12′ is not in play: the doc reaches Lina's charter as a route (`lina.md` L126–129), not an embed, so the edit regenerates no `.claude/agents/lina.md`. A file added later as an operative-set source takes the same rule.

### Item 6 — [added at R2 — ruled F-12 (A), read as (a), § 13] a reader for "the author is the listing seat"

The ballot makes one new fact decidable: whether a PR's EXECUTION or CORRECTION line on a `governance/*.md` file was authored by the seat whose `writeScope` lists it. At draft it named no reader (Stacy R1, W-2). Stacy's governance-edit-kind read does not compare author with list, and on Claude Code nothing enforces scope. Under F-12 (a), Thurgood's monthly walk gains one read, in § "Trigger Types" (site 12): for every PR merged since the last walk that carries an EXECUTION or CORRECTION `**Edit kind**:` line on a `governance/*.md` file, compare the body's `Agent:` field with the `writeScope` that lists the file at the merge commit; and list every `governance/*.md` file that no `writeScope` lists and § 3.4's set does not name. A mismatch, or an unclaimed file, is a walk finding on the authoring seat. It reads records, never verdicts. Stacy's charter is not edited.

### Item 7 — [added at R4 — approved in principle by Peter, § 13; its text awaits his reading] the MCP tool contracts leave MCP-Integration-Guide

**Why.** On F-4, Peter questioned listing `MCP-Integration-Guide.md` (MIG) to Ada (§ 13). Two-thirds of it, L158–515, is about reading the DTCG export file directly, which is Ada's export pipeline; its id, aliases and all four inbound links treat it as that guide. L31–157, § "MCP Tool Contracts (Spec 121 additions)", describes three servers' tools. Spec 121 Req 7.1–7.2 (`requirements.md` L175–176) required both MIG and `MCP-Relationship-Model.md` (MRM) to document those tools, and MRM still does: `find_docs` and the docs `aliases:` field (L52–56), keyworded `find_components` (L80–84), the `get_token_details` triple (L86–108) and § "Discovery Confidence Model" (L233–274). So the move is a dedupe: MIG's copy is deleted, and the few lines only MIG has are carried into MRM, the section's Spec 121 Req 7 home. Peter ruled F-4 on that condition: MIG goes to Ada "provided the split happens first" (§ 13). All three consulted seats reached MRM as the destination at the cross-read (§ 12 Round 3).

**Why LAW.** The edit-kinds table (README § "When a governance edit needs a ballot — three kinds") has no kind for moving text. EXECUTION needs a clause that names the edit, and the only one, Spec 121 Req 7, put the text in MIG. CORRECTION needs a falsehood or omission, and the section is true. "When in doubt, LAW." Once this ballot is applied, text moving between files listed to different seats also moves who may correct it. That answers Peter's "So why use the ballot?" (§ 13): there is no relocation kind, and inside #895 the move is one more item he is already ruling on.

**What is carried.** Only the lines MRM lacks, each checked against code at `ff0d3ff67` (site 14 gives the text):
1. `find_docs` entries carry `matchConfidence` and `viability: { placeholder, deprecated }` (`mcp-server/src/query/QueryEngine.ts` L37–45).
2. List mode is unranked: its entries carry no `matchConfidence`, and the page carries `nextCursor` when more remain (`QueryEngine.ts` L883–906).
3. A path from `find_docs` resolves through `get_section` or `get_document_summary` in one call.
4. `platform` is among `find_components`'s unchanged exact-match filters (`application-mcp-server/src/query/QueryEngine.ts` L279, L299).
5. `find_components` covers components only; experience patterns are in a separate index it does not read (it filters the component index, L289).
6. A name from `find_components` resolves through `get_component_summary` in one call.
7. A theme-varying bundle's modes each carry a `base` and a `wcag` value, both colours, not contrast ratios (`application-mcp-server/src/__tests__/tool-boundary.contract.test.ts` L272, L526; `src/tokens/ColorTokens.ts`), and the bundle follows the Product MCP's `TokenRefResolver` (`product-mcp-server/src/indexer/TokenRefResolver.ts`). *(Corrected at R5: MIG's "(higher-contrast, accessibility-compliant)" is not carried. Ada R5: in `ColorTokens.ts` most primitives have `wcag` equal to `base`, and where they differ `wcag` is lighter in both modes; the cited test has `base` equal to `wcag` (Stacy R5).)*

**Not carried**:
- MIG's 119 Decision 4a sentence says the protocol is "captured in `.kiro/specs/119-agent-experience-architecture/design-outline.md` under Decision 4a". That outline has no Decision 4a at `ff0d3ff67` (`grep -c "Decision 4a"`: 0), so the line is false and is deleted with the section. MRM L268 keeps its own wording, which cites no path.
- The concrete rgba bundle example (MIG L124). At R4 this was F-13; at R5 it is a recommendation, not a fork (F-13).
- MIG L124's "(higher-contrast, accessibility-compliant)": the code does not bear it out (carried line 7).
- Every other line of the section: MRM already says it.

The Item 7 PR re-checks each carried line against code at its own base. A line the code does not bear out is not carried, and the PR body names it.

**Cross-links** (Peter: "Provide cross-linking if you think that'd be appropriate", § 13). The author judges that three help a reader, and adds no others:
- MIG, where the section stood: what the guide does not cover and where it is (MRM for the tools that serve token data, the discovery tools and the confidence model; component-mcp-query-guide for each tool's parameters), and one Related Documentation bullet for MRM.
- MRM, after its § "Purpose" paragraph: where each tool's parameters are (component-mcp-query-guide), and where reading the DTCG file directly is (MIG).
- component-mcp-query-guide, § "Related Documentation": one bullet for MRM. Lina is consulted on it.
- Not added: links from the query guide's per-tool entries to MRM. Those entries are stale (below), and a link would send a reader from a wrong contract to a right one without saying which is which.

**Not in this item**:
- **component-mcp-query-guide's stale entries.** Its `find_components` entry (L130–152) has no `keyword`, `context` or `limit` parameter, gives `ComponentCatalogEntry[]` where the code returns `ApplicationSummary`, and claims a purpose ranking the filter does not do; its `get_token_details` entry (L301–309) has no triple. Its L283 cites `.kiro/steering/DesignerPunk-Integration-Guide.md`, a dead path, and after Item 8 its "Product MCP setup" is false too. The referent is `application-mcp-server/src/index.ts`. These are Lina's CORRECTION, owed under either destination, in her seat, with no ballot (Lina's and Ada's cross-reads; Lina R5). **Sequence** (Lina R5): she opens it before Item 7's PR merges, so sites 13 (a) and 14 (a), which send readers to her guide for each tool's parameters, do not land on a stale contract.
- **One per-tool reference.** Making component-mcp-query-guide the single per-tool reference and cutting MRM's per-tool blocks to pointers is the class option (fork (b) in the consult). Every consulted seat can live with it. It is not drafted here.
- **No rename** of MIG's filename or id: all three seats agree. The retitle is in the item, below.

**The retitle and the reference sweep** (F-14 (b), § 13). In Item 7's PR, as LAW under this ballot, MIG's `name:`, H1 and the start of its `description:` are retitled, and its filename and id are kept (site 13 (d)). Ada authors that hunk. Peter added: "we'll also want to check references, cross-links, and such to the document's name". So the same PR sweeps every reference to the doc's name, on the orchestrator's census at `main` `35456bdbc`, re-read by the author at `ff0d3ff67` (every line below is the same at both). Historical records stay as written (Peter, 15:09:51Z, "Yes"). The sweep:
- **Changes**: the four link texts that name the title, `governance/DTCG-Integration-Guide.md` L600, `governance/Rosetta-System-Architecture.md` L631, `governance/Token-Quick-Reference.md` L403 and `governance/Transformer-Development-Guide.md` L490. All four files are Ada's (§ 3.3, verified: each is in her table), so she authors them, with the retitle. Site 14 (a)'s new link text in MRM also names the title, so it uses the new one. And `governance/MCP-Evolution-Roadmap.md` L171, which says "The MCP governance docs (MCP-Integration-Guide, MCP-Relationship-Model) document the runtime reality accurately". After Item 7 only MRM documents the bundle, so the parenthesis loses MIG. That is the author's reading of the census's "prose to read": the line names the doc and the move makes it false. The file is the author's (§ 3.3). These are site 13 (e) and (f) and site 14 (a), and site 13 (g)'s straggler grep catches any hit the census missed.
- **Read, and stays**: `governance/classification-map.md` L284 and L559 name `MCP-Integration-Guide` (L559 with `:381-404`) inside dated sweep dispositions (wave 2, recorded 2026-08-25; wave 3, 2026-09-13). They name the file by its filename, which does not change, as a record of what a sweep found on its date, so nothing in them becomes false by the retitle. L559's line numbers were true at its date and are not re-pointed.
- **Keyed by filename or id, unaffected**: `scripts/__fixtures__/discovery-oracle.ts` L155 (by id); `scripts/governance-examples/check.ts` L104 (a comment naming `MCP-Integration-Guide.md L237` "known at version 1"; the census put it at L102 at `35456bdbc`); `.kiro/sync-manifest.json`; the release-1 cohort fixtures.
- **Historical, stays as written** (Peter, "Re: 1, Yes."): the 13.0.0 release notes (`docs/releases/release-13.0.0.md` and its `.internal.md` and `.json`), `docs/specs/**` summaries, and Ada's record `.kiro/issues/2026-10-25-token-docs-unvetted-name-hits.md` (rule 9).
- **Checked**: MIG's `aliases:` line (three DTCG terms; none names the old title or contains "mcp") stays. Convention 4 adds aliases "reactively only", and the old title still reaches the doc through its id and its basename. After the retitle and `rebuild_index`, the PR runs `find_docs` for "mcp" and pastes MIG's rank before and after (site 13 (h)).

**What it touches** (each checked at `ff0d3ff67`):
- **Docs MCP index**: MIG loses one H2, three H3s and two H4s; H2s are high-signal in `find_docs` (`QueryEngine.ts` L599), so MCP-tool queries re-rank. No test pins a MIG result. Run `rebuild_index` after the merge.
- **`check-section-citations`**: no `get_*` block in `governance/`, `.kiro/steering/` or `canonical/` cites MIG or the moved headings (run at `9bfb6e92d`: PASS, 192 citations).
- **Discovery oracle** (`scripts/__fixtures__/discovery-oracle.ts` L155): it reaches MIG through MIG's aliases, which do not change. The fixture is frozen and is not edited.
- **Aliases**: none change on either doc.
- **Retitle** (F-14 (b)): the title (`name:` or H1) is a high-signal field in `find_docs`. The live index, served from Peter's main checkout and read 2026-11-29, ranks MIG third for "mcp" (`matchedOn: title:mcp`). After the retitle its title no longer matches "mcp", but its `description:` keeps "MCP server resources", which is still true, and its basename keeps "MCP". So the rank will fall, but the author does not know how far, which is why site 13 (h) measures it. `check:id-uniqueness` still passes: the explicit `id:` is unchanged, and Convention 1 says "A title edit does not change the `id`".
- **Audience banner**: MIG has none. Every pointer the item adds to MIG is a `*(amended …)*` span, which the predicate strips (`scripts/audience-banner/predicate.ts` L120), and the cross-link sentence does not contain the word "ballot". MRM already carries a banner.
- **Consumers**: `governance/` ships whole (`package.json` `files`), so consumers get two updated files at upgrade. `.kiro/sync-manifest.json` is a stale 12.0.2 record and is not edited. The release-1 cohort fixture is frozen.
- **Lock**: `canonical/generated.lock`'s input closure covers `governance/` (`tools/agent-generator/diff-guard.ts` L61–69), so the lock is refreshed. Neither doc is embedded in a charter, so no output changes.
- **Prompts**: none routes MCP-tool questions to MIG.
- **Spec 121 Req 7** stays as written: it is a closed spec's record.

**Who, and when.** Thurgood authors the PR: the receiving doc is his, and the carried lines are docs-MCP facts he checks against code. Ada is consulted on the MIG hunk and the carried token lines (item 7 above); Lina on the `find_components` lines and the query-guide bullet. Under F-14 (b), **Ada authors** the retitle (site 13 (d)) and the four link texts in her docs (site 13 (e)), in her own commit in the same PR. **Thurgood authors** site 14 (a)'s link text and site 13 (f), MCP-Evolution-Roadmap L171, both in his own docs. Ada is consulted on site 14 (a)'s link text, because it carries her title. No consult is owed on site 13 (f): it removes a claim about her doc that the move makes false, and the claim concerns which doc holds the text, not any fact of hers. No signing act enters the range: none of the eight docs is an operative-set source or embedded in a charter (`governanceAsLaw` names none of them, verified). The PR's `**Edit kind**:` lines are LAW and cite this ballot, which must read RATIFIED at that head. It merges after ratification and before the application PR (§ 9, "Order").

**Coupling to F-4.** Site 1 lists MIG to Ada only once Item 7's PR has merged. If Item 7 is struck at ratification, the condition Peter set ("provided the split happens first") is not met, and MIG's placement goes back to him.

**Release.** The next 16.x release. Ids, aliases and the files consumers read stay; only a consumer's own `get_section` on § "MCP Tool Contracts (Spec 121 additions)" by MIG's id stops resolving. The release note says where it went, and that MIG has a new title with its id and filename kept.

### Item 8 — [added at R4 — ruled F-8 "As recommended", § 13; its text awaits Peter's reading] the narrow Integration Guide split

**PR-1, re-ruled.** Spec 123's PR-1 (Peter, 2026-10-03; `tasks.md` L983) made the guide "one document, with a marked install region", and the rewrite charter (`.kiro/issues/archive/2026-10-03-integration-guide-designer-friendly-rewrite-charter.md` L35) says "PR-1's "one document" stands until Peter re-rules." F-8's first point re-rules it (§ 13). As re-ruled: **the guide stays one document at its path and id, with its marked install region, `## Walkthroughs` and `## Reference`, in that order; its product and screen-specification reference moves to a document of its own.** The rest of PR-1, and its 2026-10-22 annotation on order, stand.

**What moves** (F-8's second point, the narrow split):
- L673–982: § "Specifying screens (Product MCP)" through § "Governance Gradient". That takes in § "Product Data Directory", § "Product Tokens" (F-8's third point: it goes in Leonardo's doc), § "Writing Screen Specs", § "UI Tree Convention (Draft)", § "One-off Component Metadata", § "Principles with YAML Frontmatter" and § "Product MCP Example Queries".
- L1056–1073: § "Product MCP (product architecture queries)", the Product MCP table.
- **They move to `governance/product-screen-spec-guide.md`, id `product-screen-spec-guide`, owned by Leonardo** (site 16). The filename is the one Leonardo offered as an example; he confirms or replaces it in review.
- **What stays, under Ada**: everything else, the install region, every walkthrough (§ "Walkthrough: Specify your first screen" included, Leonardo consulted) and the rest of `## Reference`. **§ "MCP Query Reference" stays**, with its Application MCP and Docs MCP tables, until every tool it lists has a home in an owner's doc: `get_layout_template`, `list_layout_templates` and the four design-language tools appear in neither component-mcp-query-guide nor MRM (Thurgood's and Lina's cross-reads, by grep). Section consults are § 3.5.

The text moves byte for byte. The only change inside it is that each Markdown heading outside a fenced code block rises one level (`###` to `##`, `####` to `###`), because the new doc has no `## Reference` above it.

**What the move needs** (sites 16–21; each checked at `ff0d3ff67`):
- **Pointers into the moved text.** Five lines of the guide quote moved headings by name: three in the walkthrough (L343, L349, L350) and two in `## Reference` (L445, `see "Product Tokens"`; L487, `see "Specifying screens (Product MCP)" below`), found at R5 by Stacy and Ada. `Product-Token-Governance.md` L60 cites § "Writing Screen Specs". Each is rewritten to name the new doc's id (sites 17 and 18). Site 20's guard reads only the walkthrough span, so L445 and L487 rest on site 17 (i) alone.
- **One pointer inside the moved text.** L758, in § "Product Tokens"' **Generation** paragraph, says `(§ Platforms)`, a heading that stays in the guide. It is the one named exception to byte for byte (site 16); Leonardo's scripted grep of the moved text for every heading that stays found no other (Leonardo R5).
- **The walkthrough-pointer guard.** `walkthroughPointerViolations` (`scripts/__tests__/install-doc.test.ts` L703–719) resolves a quoted pointer only against the guide's own headings, so after the move a rewritten pointer would either fail or go unchecked. It learns one form, `<doc-id> § "<heading>"`, resolved against that doc, with two bite tests (site 20). The test is Thurgood's, as the test of his `scripts/derive-install-doc.ts`; Ada is consulted.
- **What is unchanged**: the install region, so `docs/consumer/INSTALL.md` stays byte-identical and `derive-install-doc.ts` does not change; § "CLI Commands" stays in the guide, so `cliTableDrift` (test L632) still has its rows; the guide's zero-aliases pin (test L520–521) holds; the CLI strings that point into the region (`src/cli/init.ts` L675, `src/cli/shared/errorCatalog.ts` L229, `src/cli/sync/NameContract.ts` L69) still resolve.
- **The consumer Leonardo overlay.** `canonical/profiles/consumer/leonardo.overlay.md` L54, in unit `#step-3-specify-the-screen:preamble`, sends a consumer's Leonardo to the guide's § "Product Data Directory". It is re-pointed (site 19). The overlay pin equals the canonical unit's `canonicalHash`, which this edit does not move; only `renderedHash` moves. So no re-confirmation is owed, and Leonardo **re-signs** the unit, on the "only `renderedHash` moved" precedent of his signature sheet (`signatures/leonardo.md` L97). *(Corrected at R5, Leonardo R5: R4 said the pin moves and he re-confirms.)* His sheet's L188 ("resolves") is a ledger and keeps its text beside the new entry. Thurgood authors the hunk, because Leonardo signs in the same range (F12′, § 6; Leonardo's consult answer). The consumer outputs regenerate.
- **A transition stub** — *[addition beyond F-8's four points; **ruled (a)**, § 13: Peter, 2026-11-29T15:14:27Z, "Re: 1, (a)"]* (Leonardo's proposal; no seat objected). Between a consumer's `npm update` (the new docs) and its `sync` (the new overlay), the old overlay still calls `get_section` on the guide's § "Product Data Directory". The guide keeps a one-paragraph stub under that heading, pointing to the new doc, until 17.0.0. A record that Leonardo owns and authors carries its removal; at 17.0.0 Ada, the guide's owner by then, deletes the stub as an EXECUTION this item names, with Leonardo consulted (site 21). The stub, the record and the deletion are one addition, and Peter ruled it as written at site 17 (f) and site 21.
- **Shipping.** A new `governance/*.md` file ships through `package.json` `files: "governance/"`; `pack-assert.ts` L466–468 compares the packed and tree counts of `governance/`, which both rise by one. Sync does not manage `governance/` (`src/cli/sync/Manifest.ts` L66–83), so there is no consumer file migration. `.kiro/sync-manifest.json` is not the shipping path (it is the stale 12.0.2 record) and is not edited.
- **Discovery.** Five frozen study fixtures expect the guide's id (`scripts/__fixtures__/discovery-q2-seats.ts`, `discovery-fresh-set.ts`), all for native or `generate` queries whose content stays. Nothing in CI runs them, and they are not edited. Run `rebuild_index` after the merge.
- **Guards.** The moved text holds one `<!-- example: consumer -->` block (the § "Product Tokens" YAML, L725), which moves with it; `scripts/governance-examples/pending.json` has no entry for the guide. The moved text matches the audience-banner predicate nowhere outside dated-pointer spans (perl run at `9bfb6e92d`), so the new doc needs no banner. No `get_*` citation names a moved heading.
- **Corrections to the author's consult** (`thurgood-ig-split.md`): it said Spec 133's outline L38 cites § "Governance Gradient". At `ff0d3ff67` the outline does not (`git grep -i gradient .kiro/specs/133-color-track`: 0 hits), so there is nothing to re-point there.

**Who, and when.** Thurgood authors the PR, site 19's overlay hunk included. Leonardo's wording of his doc's opening paragraph and `**Purpose**:` line is in site 16 (Leonardo R5), committed by Thurgood with credit. In his own commits, Leonardo re-signs the overlay unit (no re-confirmation is owed) and authors the stub's removal record. Ada is consulted on the guide's hunks, on site 16's L758 exception (her Generation paragraph), on site 18 (her Product-Token-Governance, under F-1) and on site 20; Lina on the moved component-gap and one-off lines. The PR's `**Edit kind**:` lines are LAW and cite this ballot. It merges after ratification and before the application PR (§ 9, "Order"), so neither file is ever listed to the wrong seat.

**If Item 8 is struck at ratification**, F-8 has no ruled fallback, because Peter ruled it as this split ("As recommended", § 13). The guide's placement then goes back to him.

**Release.** The next 16.x release. The guide's id, region, `INSTALL.md` and CLI strings are unchanged, so it is not a breaking change under the 16.x rule (`.kiro/issues/2026-11-28-main-releasable-as-16x-until-17-0-0.md`); the release walk makes the final call. Only a consumer's own `get_section` on a moved heading by the guide's id stops resolving, apart from the stubbed § "Product Data Directory". The release note names the new id, the moved headings, `sync` after updating, and the stub's removal at 17.0.0.

## 5. Forks for Peter

Each fork has the author's recommendation, the seats' positions at R1, and the counter-argument that survives. "Consulted on X" is § 3.5.

**F-1 to F-12 are ruled** (§ 13); each carries a **Ruled** line pointing there, and the text below it is the question as it was put. **F-13 to F-15 are new at R4**, from the Item 7 and Item 8 consults; at R5 F-13 and F-15 are closed (a recommendation, and not a fork), and F-14 stayed open. **F-16 and F-17 are new at R5.** **F-14, F-16 and F-17 are ruled** (§ 13, 2026-11-29), each with a **Ruled** line, as are the transition stub (Item 8) and site 14 (g2). No fork is open.

**F-1. Six files with an owner and a second seat on named sections.** Product-Token-Governance → Ada; platform-implementation-guidelines, cross-platform-vs-platform-specific-decision-framework, Web-Authoring-Standards, Component-Development-Guide → Lina; Product-Handoff-Protocol → Leonardo. Consults as § 3.5.
- **Ruled** (§ 13): (A), "keep consults in the ballot". Each of the six is listed to its owner with § 3.5's section consults. The consults stay in this ballot, so Sparky's request to put his section names in the owner's charter is not adopted, and Product-Token-Governance keeps Data's consult and not Kenya's, as § 3.5 has it.
- **Recommendation**: list each to its owner, with § 3.5's section consults. **Option B**: leave all six unlisted.
- **R1**: every seat named agrees with the owner of each file. On PTG, Data asks that Data, Kenya and Sparky be consulted on § "Authoring Workflow" and § "System-First Value Selection"; **Kenya declines her consult** ("I do not need a consult on edits to them"), and Sparky raises no objection and asks for none. The author adds Data, as he asked for himself, and neither Kenya nor Sparky. **Cross-read** (§ 12, `[THURGOOD R3]`): Data keeps his consult, Kenya declines hers, and each can live with the other's position; Kenya accepts the line if Peter wants all three named. PHP's source is corrected: Thurgood authored `997e9ac4a` (`070-agent-architecture/completion/task-4-completion.md` L7); it stays Leonardo's on his route and its substance.
- **Surviving counter-argument**: a consult recorded in a ballot reaches a seat only through the PR body (Data R1, Sparky R1). Sparky would put his section names in the owner's charter instead; that makes each charter sentence longer and re-hashes more units, and the author does not recommend it.

**F-2. `Test-Behavioral-Contract-Validation.md`** — both Lina's and Thurgood's charters route to it.
- **Ruled** (§ 13): (A). Thurgood, with Lina consulted on § "Contract Type Validation Checklists".
- **Recommendation**: Thurgood, with Lina consulted on § "Contract Type Validation Checklists". The decisive reason is Lina's (R1), and it replaces the author's: it is the standard her contract tests are audited against, so if their author held the correction pen, a CORRECTION that bends a checklist to fit the tests would be the LAW change § 8 cannot detect.
- **R1**: Lina agrees.
- **Surviving counter-argument**: its longest section (L169–449) is contract substance, which Lina knows better, and it widens the author's list.

**F-3. `Figma-Workflow-Guide.md` and `browser-distribution-guide.md`**.
- **Ruled** (§ 13): (A). Figma-Workflow-Guide to Ada and browser-distribution-guide to Lina, with § 3.5's consults.
- **Recommendation**: Figma to Ada (token push and the transformer), Lina consulted on § "Design Extraction Workflow" (`figma-component-generator.ts` is hers). Browser distribution to Lina (§ "Component Reference", § "Demo Pages" and custom-element troubleshooting are component surface, #488), Ada consulted on § "Token Loading" and § "Bundle Files Reference", Sparky on the loading sections.
- **R1**: Ada, Lina and Sparky agree.
- **Surviving counter-argument**: the build half of browser distribution describes Ada's `build-browser-bundles.js`; a build change and its doc fix land in two seats.

**F-4. `MCP-Integration-Guide.md` and `component-mcp-query-guide.md`**.
- **Ruled** (§ 13), on the orchestrator's proposal quoted there: component-mcp-query-guide to Lina, with § 3.5's consults; MCP-Integration-Guide to Ada, provided the split happens first. The split is Item 7, which Peter approved in principle ("Yes to Item 7"). The R1 consults on MCP-Integration-Guide's § "MCP Tool Contracts" lapse with the section (§ 3.5). If Item 7 is struck, MCP-Integration-Guide's placement goes back to Peter (Item 7, "Coupling to F-4").
- **Recommendation**: MCP-Integration-Guide to Ada (loading and querying DTCG tokens), Thurgood and Lina consulted on § "MCP Tool Contracts". component-mcp-query-guide to Lina (mostly the Application MCP), Ada on its token tools, Leonardo on its Product MCP part, Thurgood on its Docs MCP part.
- **R1**: Ada and Lina agree, each adding the other's consult (folded in).
- **New gap**: `product-mcp-server/**` is in no seat's `writeScope` (Lina R1; the author's `grep` of the eight charters agrees). Its code owner is unnamed, so its doc section's consult goes to Leonardo, whose routes carry its tools (`leonardo.md` L172–184). The gap is filed in a separate records PR (§ 8).
- **Surviving counter-argument**: a guide split across three servers is where a single owner is least natural; Option B, unlisted, stays defensible.

**F-5. `classification-map.md`** — its 46 `owner:` fields are Thurgood 25, Stacy 12, Lina 5, Ada 4 (Stacy R1, W-1, verified by `grep`; the draft's "four are Ada's" left out 17 second-seat rows).
- **Ruled** (§ 13): (A) with Stacy's condition, "Approved". Thurgood; a hunk on a row whose `owner` is not Thurgood names that owner on `**Consulted**:`, and the row's history line says "on the owner's word".
- **Recommendation**: Thurgood, the register's steward, on Stacy's condition: a hunk on a row whose `owner` is not Thurgood names that owner on `**Consulted**:`, and the row's history line says "on the owner's word". That makes the row-owner consult decidable from git, which no path can do. Most edits to the register are LAW anyway (a `check_state` move, a new row).
- **R1**: Stacy agrees, on that condition; unlisting it would stall owed census-field EXECUTION behind F-10.
- **Surviving counter-argument**: concentration. The register is what Stacy reads to audit the author's instruments, and the author already owns most of those instruments.

**F-6. `release-management-system.md`** — Ada, Stacy and Peter each own steps it describes.
- **Ruled** (§ 13): (A). Unlisted; it is in § 3.4's set.
- **Recommendation**: unlisted. It describes release law (`RELEASE-FLOW.md`), which is Peter-merged with no seat scope.
- **R1**: no seat commented.
- **Surviving counter-argument**: under F-10, a falsehood in it waits for the next release's walk instead of the steward's fix.

**F-7. `signing-seat-brief.md`**.
- **Ruled** (§ 13): (A) with Stacy's consult, "Agreed." Thurgood, with Stacy consulted on any hunk describing a C1 confirm or sign act.
- **Recommendation**: Thurgood, with Stacy consulted on any hunk describing a C1 confirm or sign act. Stacy's decisive reason: the brief restates ratified clauses, and `verify-signing-chain` decides each act, so its author moves no verdict.
- **R1**: Stacy agrees, on that condition.
- **Surviving counter-argument**: the author is a party to the chain it explains.

**F-8. `DesignerPunk-Integration-Guide.md`**.
- **Ruled** (§ 13): "As recommended", on the orchestrator's four-point recommendation quoted there. PR-1 is re-ruled, the narrow split ships as Item 8, Product Tokens goes in Leonardo's new doc with Ada consulted on its generate and validate lines, and "Once the split is ruled, Ada owns the guide", with consults by section (§ 3.5). Her listing lands in the application PR, which § 9 "Order" puts after Item 8's PR. The R2 recommendation below was the question Peter's ruling answers; its consult list is replaced by § 3.5's.
- **Recommendation, changed at R2**: **Ada**, with Thurgood consulted on the install region and § "6. Your agent layer", and Leonardo on his screen-spec sections (§ 3.5). The draft said Thurgood. Ada's argument (R1) decides it: most of the guide describes `init`, `generate`, `sync` and platform output, under `src/cli/**` and her pipeline, so a CLI change and its doc fix land in one seat. It also eases the concentration residual (§ 11, 3).
- **R1**: Ada's final position is Ada, and she can live with Thurgood. Leonardo said Thurgood as owner is fine, and corrected his consult sections. **These two differ only on the draft's recommendation; neither objects to the other's.**
- **Surviving counter-argument**: `scripts/derive-install-doc.ts` is Thurgood's and derives from the install region, so the region's owner and its deriving script are in two seats. The consult covers it, and a change to either still needs the other.

**F-9. The four files no record places** — `AI-Collaboration-Framework.md`, `Process-Orchestration-Model-Selection.md`, `technology-stack.md`, `a-vision-of-the-future.md`. These are Peter's to place.
- **Ruled** (§ 13): Peter's revised answer, which supersedes his first ("(A) for all four"): "(A) but Process-Orchestration-Model-Selection to Thurgood". AI-Collaboration-Framework, technology-stack and a-vision-of-the-future are unlisted (§ 3.4); Process-Orchestration-Model-Selection is listed to Thurgood, with no section consults, because neither the ruling nor any seat named one.
- **Recommendation**: all four unlisted. AI-Collaboration-Framework is every seat's, and the values ballot drafted alongside this one edits it by LAW. Process-Orchestration-Model-Selection governs the orchestrator, who is not a seat. technology-stack states Peter's technology choices. a-vision-of-the-future is Peter's philosophy.
- **Alternative for Process-Orchestration-Model-Selection**: Thurgood, as a process-standard Civitas doc.
- **R1**: no seat commented.
- **Surviving counter-argument**: four files where an observed falsehood waits for the next release's walk (F-10). technology-stack is read by four seats' routes and is the most likely to go stale.

**F-10. Item 4, the "owner" sentence in the ballots README.**
- **Ruled** (§ 13): (A). Item 4 is adopted with Kenya's time bound; site 9 is inserted whole.
- **Recommendation**: adopt it, with Kenya's time bound folded in (the filing takes `release:next:phase-1`, or P0).
- **Option B**: no sentence; an unlisted file's CORRECTION stays as ambiguous as today.
- **R1**: Kenya adopts it on the time bound (a preference, not a blocker); no seat objects.
- **Surviving counter-argument**: it adds a requirement (file a record instead of fixing), so it is LAW in its own right, and a falsehood in an unlisted file can mislead a reader until the next release.

**F-11. Item 5, regenerated outputs follow their source.** *(new at R2)*
- **Ruled** (§ 13): (A), read as (a), the recommendation. Item 5 stands as written.
- **Recommendation**: (a), the rule, with `122-diff-guard` as its decider.
- **Option (b)**: list the outputs in every seat's `writeScope`. That would allow hand edits to every seat's generated charter, so the author does not recommend it.
- **Option (c)**: no rule; practice continues as in #550 and #872.
- **R1**: Ada raised the gap and offered (a) or (b). **R2**: Stacy accepts (a) and not (b), because (b) allows hand edits of generated charters; she verified Item 5's decider (`guardedRoots()`, `generate.ts` L793–829, covers every output it names).
- **Surviving counter-argument**: `.claude/agents/<seat>.md` is on F12′'s own-charter list. A seat that later signs in a range that also carries its own CORRECTION's regeneration reds the chain. That is a sequencing hazard for lock-carrying PRs, not a defect in the rule.

**F-12. Item 6, who reads author-vs-list.** *(new at R2)*
- **Ruled** (§ 13): (A), read as (a), the recommendation. Site 12 applies, and site 11's F-12 (b) record is dropped.
- **Recommendation**: (a), Thurgood's monthly walk reads it (site 12).
- **Option (b)**: § 8 says the fact goes unread until a mechanical check exists, and a record charters that check.
- **Option (c)**: a limb in `law-ratified`, which is a required check. That changes an instrument's rule, so it needs its own census and ballot.
- **R1**: Stacy asks for a named reader or a plain statement, and asks that her charter not be edited. Both (a) and (b) meet that. **R2**: she accepts (a) or (b).
- **Surviving counter-argument**: under (a) the author reads the scope of every seat's CORRECTIONs, his own included, once a month, after merge. The read needs a credentialed `gh pr view`, as Stacy's does.

**F-13. Item 7: does MCP-Integration-Guide's concrete rgba bundle example (L124) travel to MCP-Relationship-Model?** *(new at R4; **closed at R5 as a recommendation, not a fork**)*
- **Recommendation**: no. MRM L104 already gives the bundle's shape, `{ light: { base, wcag }, dark: { base, wcag } }`.
- **The seats**: Ada makes "the rgba example does not travel" a condition of accepting MIG without the section: concrete colour values drift, and no guard checks them. At R5 she adds that a concrete value has already drifted: the live application MCP serves `oklch(…)` for `gray300` while `ColorTokens.ts` holds `rgba` (cause unverified). The author's consult listed "the theme-bundle example" among the lines to carry, marked unverified against code; the author withdrew that at R4, on Ada's reason. Lina did not speak to it.
- **Why it is not a fork** (the drafter's call, on Stacy R5): no seat holds the other option. Taking it would also break the condition on which Ada accepted MIG without the section, and so reopen F-4's placement. Peter can still overrule it when he reads the text he ratifies.
- **Surviving counter-argument**: a concrete example shows a reader faster than a shape does that both members of a mode are colours, not ratios. Item 7's carried line 7 says that in words instead.

**F-14. Item 7: retitle MCP-Integration-Guide now?** *(new at R4; **ruled at R6**)* That means its `name:`, H1 and the start of its `description:`, with its filename and id kept.
- **Ruled** (§ 13): (b). Peter, 2026-11-29T15:06:59Z: "(b), but we'll also want to check references, cross-links, and such to the document's name". The retitle is LAW under this ballot, in Item 7's PR, and Ada authors the hunk (site 13 (d)). There is no `release:17.0.0:phase-1` retitle record. Ada's R6 point (1), which moved that record's trigger from `tag:v17.0.0` to `release:17.0.0:phase-1`, is moot, and is carried in § 12 only as her position. **Peter's addition**: Item 7's PR sweeps references to the doc's name (Item 7, "The retitle and the reference sweep"; site 13 (e)–(h); site 14 (a)). Historical records stay as written (Peter, 2026-11-29T15:09:51Z, "Re: 1, Yes."). The stub's removal record (site 21) is Leonardo's and is unaffected.
- **This is LAW and Peter's to rule** (Stacy R5, Ada R5). No clause names a retitle and it corrects no falsehood (the description is already DTCG-only). R4's "her call" was wrong and is withdrawn.
- **Recommendation**: (a), not now, and not left open-ended: Ada authors a record she owns (`.kiro/issues/README.md` rule 9), so the retitle cannot linger. Ada offers `**Trigger**: tag:v17.0.0` (Ada R5). Leonardo's R5 point about his own record applies to this one too: a `tag:` token fires only after the release ships, and `release:17.0.0:phase-1` is read at that release's walk. The trigger is the owner's to choose, so the author carries both readings rather than picking.
- **The seats**: Ada would rename later, at a release boundary, and says it is Peter's call because his F-4 proposal (item 3) held renames. The author's consult would have taken the retitle with the split. Lina did not speak to it.
- **Option (b)**: retitle in Item 7's PR, as LAW under this ballot, with Ada authoring the hunk. The cost is three lines in MIG and four link texts in Ada's docs.
- **Surviving counter-argument**: the title is a high-signal field in `find_docs`. Until the retitle, "mcp" queries keep ranking a DTCG guide, and the doc keeps inviting MCP-tool questions to Ada (her stated residual).

**F-15. Item 8: does the new doc get `aliases:`?** *(new at R4; **closed at R5: not a fork**)*
- **Outcome**: no `aliases:` at creation. Steering-Addressing-Conventions § "Convention 4: `aliases` Seeding Guidance" says aliases are added "reactively only", when "a real query term diverges from auto-derived content", and "do not pre-populate speculatively". Both proposed terms are already in the new doc's title or headings.
- **Why it is not a fork** (the drafter's call, on Stacy R5): the convention binds the seed author too, so "his call" was no option outside it. Leonardo accepts at R5 ("the convention binds me too").
- **What triggers an alias**: an observed `find_docs` miss, a real query term that does not reach the new doc. Leonardo then adds the alias reactively, in his own seat, as the convention says.

**F-16. Item 8: does Ada's consult on § "Product Tokens" widen to the whole section, except the YAML example's fields?** *(new at R5; **ruled at R6**; goes beyond Peter's "generate and validate lines")*
- **Ruled** (§ 13): (a). Peter, 2026-11-29T15:09:51Z, "Re: 2, (a)". The option he was asked carried Leonardo's limit (`leonardo-895-f16.md`): Ada is consulted on the whole of § "Product Tokens" except the YAML example's fields, and on the **MCP query** line only on its clause "resolved system token values". § 3.5 says so.
- **What Ada asks** (Ada R5): the opening definition (it restates Token Governance's definition of a system token), **Configuration** (`productTokens` sits in `defineConfig`, in her scope), **Generation** and **Validation**, and the MCP-query line (its "resolved system token values" is the same resolver claim as site 14 (g)).
- **As ruled before F-16** (§ 13, F-8 point 3, the line Peter saw): Ada is consulted on the `generate` and `validate` lines only.
- **The seats**: Ada asks for it and names her own surviving counter-argument. Leonardo, who owns the doc, was not asked and did not speak to it at R5. At R6 he accepts in part, limiting the MCP-query line to its resolver clause (§ 12 Round 5). No other seat spoke to it.
- **The author's lean**: (a), widen. Each part Ada names states a fact whose referent is hers (Token Governance, `defineConfig`, the resolver), so a CORRECTION there already owes her as the referent's owner (README L48); the widening makes that visible before the hunk rather than after.
- **Surviving counter-argument** (Ada's): every edit Leonardo makes to that section becomes a two-seat change. The section is 45 lines and rarely edited.

**F-17. Three consult additions the R5 entries ask for.** *(new at R5; **ruled at R6**; each goes beyond § 3.5 as F-1 and F-8 ruled it)*
- **Ruled** (§ 13): all three, each with its owner's limit. Peter, 2026-11-29T15:14:27Z, "Re: 2, All three with the limits". § 3.5 says so:
  - (a) Lina is consulted on what the `_componentGaps` paragraph says the check matches and returns, not on what to do with a gap (Leonardo's limit, `leonardo-895-f17-owner.md`).
  - (b) Lina is consulted on § "Walkthrough: See DesignerPunk working" (Ada accepts, `ada-895-f17-owner.md`).
  - (c) Kenya is consulted on the three "iOS:" bullets of the Native status note and the Swift half of its "build Swift and Kotlin" bullet only, with no say over the Android bullets, the planned-work list or Data's lines (Ada's limit; Kenya R6 scopes it the same way).
- **(a)** Lina on the `_componentGaps` paragraph of the new doc's § "Writing Screen Specs" (guide L815). It restates the gap-detection fact (L684) she is already consulted on, and a hunk to one alone could make them disagree (Lina R5).
- **(b)** Lina on the Integration Guide's § "Walkthrough: See DesignerPunk working", its "What the agent does" and "How you know it worked" bullets. They give `find_components({ context: "forms" })` and name `Input-Text-Base` and `Button-CTA` as results, and no seat is consulted on them (Lina R5).
- **(c)** Kenya on the iOS lines of the Native status note, which sits under § "Android" (L194), beside her § "iOS". Kenya's R5 confirmation scopes her consult to both; § 3.5 names only § "iOS". Data's § "Android" consult already covers the note, so a hunk there would owe both seats.
- **The seats**: Lina asks for (a) and (b) and says "Peter decides"; Kenya's R5 reads (c) as part of her consult. The owners, Leonardo for (a) and Ada for (b) and (c), were not asked at R5. At R6 Leonardo accepts (a) with a limit, Ada accepts (b), and Ada accepts (c) with a limit (§ 12 Round 5).
- **The author's lean**: take all three. Each names a fact that only the consulted seat can falsify, and no current consult covers it.
- **Surviving counter-argument**: each makes more hunks two-seat changes, on two docs that already carry many section consults (§ 11, residual 5).

## 6. Signing, and F12′

`verify-signing-chain` F12′ (`tools/agent-generator/regrounding/verify-signing-chain.ts` L909–910, L1073–1082): a seat that signs in a range must not, in any commit of the range, edit `canonical/agents/<seat>.md` or `.claude/agents/<seat>.md` under its own single `Agent:` trailer.

**How this ballot meets it**:
- **Thurgood authors every charter hunk**, his own and Ada's, Lina's and Leonardo's, and every regeneration commit (`.claude/agents/**` included).
- **Thurgood signs nothing in the range.** His own units are confirmed and signed by Stacy. Stacy's charter is not edited.
- **Ada, Lina and Leonardo sign in the range and author none of their charter text.** A seat that wants different words drafts them in scratch; Thurgood commits them with credit by SHA. A seat fixes a mistaken act by redoing it in one fresh commit, never by a follow-up edit to a sheet section.
- Before the application PR opens, the author runs `verify-signing-chain --ci --base $(git merge-base origin/main HEAD) --head HEAD`.
- **Item 8's PR** has one signing act in its range: Leonardo's re-signature of the consumer overlay unit `#step-3-specify-the-screen:preamble` (site 19), in his own commit. The pin does not move, so no re-confirmation is owed (Leonardo R5). Thurgood authors the overlay hunk and every regeneration commit in that range, so Leonardo authors nothing F12′ reads there. Item 7's PR has no signing act: neither of its docs is an operative-set source or embedded in a charter. Each runs the same `--ci` read before it opens.

## 7. Who is affected, and what each consult was asked

| Seat | Why affected | Asked | R1 |
|---|---|---|---|
| **Ada** | gains 27 files as ruled; § "The Process" and § "What This Means in Practice" amended; consulted on Items 7 and 8; authors Item 7's retitle of MIG and the four link texts in her docs (F-14 (b), site 13 (d) and (e)) | inferred entries; F-1 (PTG), F-3, F-4, F-8; Item 2's text | all confirmed; F-4 consults added; F-8 to her; Item 5's gap |
| **Lina** | gains 31 files as ruled; two practice units and In Scope L386 amended; consulted on Items 7 and 8 | inferred entries; F-1 to F-4; the Product MCP owner | all confirmed; F-2 reasoning; Product MCP unowned; L386 |
| **Thurgood** | author; gains 19 files as ruled; two practice units and § "Trigger Types" amended; authors the Item 7 and Item 8 PRs | (author) | — |
| **Leonardo** | gains 3 files as ruled (Item 8's new doc among them) and an In Scope bullet; re-signs one consumer overlay unit under Item 8 and authors the stub's removal record; loads the cross-platform framework as ambient law | Layout-Specification-Vocabulary; F-1; F-8 | Layout confirmed with consults; PHP source; F-8 sections |
| **Stacy** | required reviewer; confirms and signs the author's units | width; census; Item 2; F-1 (PHP), F-5, F-7 | width acceptable on W-1 and W-2; Process undecidable; census C-1 and C-2 |
| **Data** | loads platform-implementation-guidelines and PTG as ambient law | F-1; claims nothing | claims nothing; section consults; PTG consults |
| **Kenya** | platform facts | F-1; claims nothing | claims nothing; iOS section only; no PTG consult; F-10 time bound |
| **Sparky** | loads WAS, PTG and Contract-System-Reference as ambient law | F-1, F-3; claims nothing | claims nothing; ambient, not a lock; two WAS sections |

After Item 8, Kenya, Data and Sparky are each named as a section consult on the Integration Guide's § "Platforms" (§ 3.5), on Ada's and Thurgood's naming in the Item 8 consult. None of the three was asked in that consult; **all three confirmed at R5** (§ 12 Round 4), so the consults stand inside F-1 (A) and F-8's "consults by section" (Stacy R5). Kenya scoped hers to § "iOS" and the iOS lines of the Native status note, which sits under § "Android" (L194). That part went beyond § 3.5, so it became F-17 (c), which is ruled with Ada's limit (§ 13): the three "iOS:" bullets and the Swift half of the "build Swift and Kotlin" bullet only.

## 8. What this does not fix

- **A path cannot tell edit kinds apart.** Kiro's `allowedPaths` will allow a LAW-shaped edit to a listed file as readily as a CORRECTION. Edit-kind lines, `law-ratified`, `**Consulted**:` lines and Peter's merge all stay, and Stacy's post-merge governance-edit-kind read stays the only detector of a LAW change dressed as a CORRECTION. That read needs a credentialed `gh pr view`, and at 16.2.0 it left 30 bodies unread (Stacy R1).
- **Scope stays behavioral on Claude Code.** Kiro enforces the lists; CC does not. Under F-12 (a), an out-of-list CORRECTION is found at the monthly walk, after merge, not before.
- **`.kiro/steering/**` is not covered.** Identity docs keep their profile-author and confirmer model.
- **A new governance doc must name its owner in the PR that adds it** (site 9, under F-10). Nothing mechanical enforces that; under F-12 (a) the walk lists any file nobody lists or names unlisted.
- **Two gaps of the same class, outside this ballot**, are filed (`.kiro/issues/2026-11-28-ballots-dir-in-no-write-scope.md`, `.kiro/issues/2026-11-28-product-mcp-server-in-no-write-scope.md`, both on `main`): `.kiro/docs/ballots/**` is in no seat's write scope, though every drafting seat writes there; and `product-mcp-server/**` is in none either (Lina R1).
- **No count of `writeScope` entries is pinned** (resolved). `tools/agent-generator/__tests__/entry-tree.test.ts` L22–35 derives Lina's members from her frontmatter and anchors three existing members, `governance/component-meta-authoring-guide.md` among them, which stays. No sweep under `tools/agent-generator/sweeps/` reads `writeScope`. What binds each new entry is `consumer-profile.real.test.ts` L153–183: every `no-consumer-counterpart` row must carry a C1-correct signature.
- **#872 did not wait for this ballot.** It merged on 2026-11-28 (`fe85410e2`) as Ada's CORRECTION, on § 2.2's footing.
- **CORRECTIONs the Item 7 and 8 consults found, owed whatever this ballot rules.** None is fixed by Items 7 or 8, and none needs a ballot; each is its owner's, in its owner's PR:
  - component-mcp-query-guide: `find_components` (L130–152) has no `keyword`, `context` or `limit` parameter, the wrong return type and a ranking the filter does not do; `get_token_details` (L301–309) has no triple; L283 cites a dead `.kiro/steering/` path, and after Item 8 its "Product MCP setup" is false. Lina's; referent `application-mcp-server/src/index.ts`. She opens it before Item 7's PR merges (Lina R5).
  - DesignerPunk-Integration-Guide: L177 and L189 say a registered theme adds no native instance, and L445 says `generate` does not apply `themes` yet; L1033 gives `get_token_consumers({ token })` where the parameter is `name`; and L1022 gives `find_components({ context, purpose, platform })`, with no `keyword` (Lina's cross-read and R5, which cite it as L1021; it is L1022 at `ff0d3ff67`). Ada's, with Lina consulted on the L1022 row; referents `application-mcp-server/src/index.ts` L111 and L247. L177 and L189 are in the install region, so the fix re-derives `docs/consumer/INSTALL.md` (Thurgood consulted). No record files them yet, and Spec 133 edits the same lines; Ada files it when briefed (Ada R5).
  - The moved L758 (Item 8's new doc after the move): "a theme type `generate` does not emit" is false. The guide's § "Platforms" says `generate` writes `DesignerPunkTheme` and `LocalDPTheme`, and `src/build/product/emitters/SwiftEmitter.ts` L58 extends `DesignerPunkTheme` (Ada R5). After Item 8 the line is in Leonardo's doc, so it is his CORRECTION, with Ada consulted as the referent's owner. Ada keeps this assignment at R6: a fix before Item 8 merges would change the bytes site 16 moves "byte for byte with two exceptions". Her record carries the line until the move (Ada R6). **The CORRECTION's text**, which Leonardo carries as author, is Ada's R6 wording. In the moved sentence, "and, for a theme-varying `ref`, a theme type `generate` does not emit." becomes "and, for a theme-varying `ref`, the generated theme (`DesignerPunkTheme` on iOS, `LocalDPTheme` on Android)." **Referents** (Ada R6, verified; the author re-read them at `32cbfaf26`): `src/build/product/emitters/SwiftEmitter.ts` L57, `public extension ${themeName} {`, where L18 sets `themeName` to `DesignerPunkTheme`; and `src/build/product/emitters/KotlinEmitter.ts` L18, `const localTheme = 'LocalDPTheme'`. Ada R5 cited the Swift line as L58, and Ada R6 cites it as L57, which is the line at `32cbfaf26`.
  - `canonical/agents/leonardo.md` L529–530 tells the agent to use `get_document_full` on the guide, against its own route's summary-first rule. A charter text, so Thurgood authors it under F12′ when Leonardo signs in that range.

## 9. Edit sites (applied after ratification, exactly as ruled)

Each site's file list follows the rulings: a fork left unlisted is dropped from it. **As ruled** (§ 13), every conditional below is settled: sites 4 (c), 7, 8, 9 (whole) and 12 apply; site 11's F-12 (b) record is dropped. The file lists are § 3.2's "As ruled" table. Sites 13–21 apply Items 7 and 8, and § "Order" at the end of this section says which PR carries which site.

**Site 1 — `canonical/agents/ada.md` frontmatter `writeScope`.** After L277 (`  - "harness/pins.yaml"`), insert:

```yaml
  # Standing scope added by ballot 2026-11-28-governance-write-scope-by-file (RATIFIED Peter <date>): the
  # governance docs you maintain, by file; EXECUTION and CORRECTION only — LAW still needs a ballot (§ "What This Means in Practice")
  - "governance/Token-Governance.md"
  - "governance/Token-Family-Accessibility.md"
  # … one line per file of § 3.3's Ada table and the forks ruled to Ada, in § 3.3's order
```

**Site 2 — `canonical/agents/ada.md`, two units.**
- **(a) § "The Process"** (L381–386). Before step 1 (L383), insert:
  > This process is for a LAW change (a change to what governance requires), and for any change to a doc your write scope does not list. An EXECUTION or CORRECTION edit to a `governance/` file your write scope lists does not take it: it is its own PR, named by its `**Edit kind**:` line, and Peter's merge accepts it.
- **(b) § "What This Means in Practice"** (L388–396).
  - **Before** (L390–393):
    > - You do NOT write to `.kiro/steering/` or `governance/` files (a behavioral rule — write-path enforcement varies by runtime; see your write scope)
    > - You do NOT directly edit Token-Family docs, Token-Governance, or any shared knowledge doc
    > - You draft proposals in the conversation, Peter decides
    > - This applies to ALL documentation changes, no matter how small
  - **After**:
    > - The `governance/` files your write scope lists are yours to maintain (ballot 2026-11-28-governance-write-scope-by-file). On a listed file you author EXECUTION edits (a merged clause or a ratified ballot names the edit) and CORRECTION edits (an observed falsehood or omission, with its referent), each named by its `**Edit kind**:` line and carrying the consults that ballot names for the file; the same PR may carry the outputs its regeneration produces, none edited by hand. A LAW edit, a change to what governance requires, still needs a ratified ballot, on every file. Every PR on these paths stays Peter-merged.
    > - You do NOT write to `.kiro/steering/` or to a `governance/` file your write scope does not list (a behavioral rule — write-path enforcement varies by runtime; see your write scope)
    > - For a LAW change, and for any doc you do not maintain, you draft proposals in the conversation, Peter decides
    > - This applies to every documentation change that is not an EXECUTION or CORRECTION edit to a file you maintain, no matter how small
  - The ambient-law paragraph (L395) is unchanged.

**Site 3 — `canonical/agents/lina.md` frontmatter `writeScope`.** After L336 (`  - ".kiro/issues/**"`), the same comment and one line per file of § 3.3's Lina table and the forks ruled to her. L293 (`governance/component-meta-authoring-guide.md`) stays where it is.

**Site 4 — `canonical/agents/lina.md`, three units.**
- **(a) § "The Process"** (L547–552): site 2 (a)'s sentence, before step 1.
- **(b) § "What This Means in Practice"** (L554–559).
  - **Before** (L556–559): L556 as quoted in § 2.1; L557 "You do NOT directly edit Component-Family docs, Component-Development-Standards, or any shared knowledge doc"; L558 "You draft proposals in the conversation, Peter decides"; L559 "This applies to ALL documentation changes, no matter how small — including the two steering docs whose content you maintain".
  - **After**: site 2 (b)'s four bullets, word for word. The component-meta authoring guide is one of the listed files, so no exception sentence is needed.
- **(c) § "In Scope", L386** (added at R2; Lina R1). Next to site 4 (b)'s "You do NOT write to `.kiro/steering/`", the label "steering docs" reads as a contradiction.
  - **Before**: `- **Maintained steering docs** (content correctness and updates when component architecture or platform implementation patterns change): `platform-implementation-guidelines.md`; `Cross-Platform vs Platform-Specific Decision Framework.md``
  - **After**: `- **Maintained governance docs** (content correctness and updates when component architecture or platform implementation patterns change): `platform-implementation-guidelines.md`; `cross-platform-vs-platform-specific-decision-framework.md``
  - The second filename is also corrected to the file's real name. If F-1 leaves both files unlisted, this site is dropped. *(Ruled: F-1 (A) lists both, so it applies.)*

**Site 5 — `canonical/agents/thurgood.md` frontmatter `writeScope`.** After L326 (`  - "tools/agent-generator/__fixtures__/stale-unit/**"`), the same comment and one line per file of § 3.3's Thurgood table and the forks ruled to him.

**Site 6 — `canonical/agents/thurgood.md`, two units.**
- **(a) § "The Process"** (L645–650): site 2 (a)'s sentence, before step 1.
- **(b) § "What This Means in Practice"** (L652–658).
  - **Before** (L654–658): L654 and L655 as quoted in § 2.1; L656 "You draft proposals in the conversation, Peter decides"; L657 "This applies to ALL documentation changes, no matter how small"; L658 "Even though Thurgood is the governance specialist, governance docs are still shared knowledge — the ballot measure model applies".
  - **After**: site 2 (b)'s four bullets, then:
    > - Even though you are the governance specialist, governance docs are still shared knowledge: the ballot measure model applies to every LAW change, and stewardship never makes you the author of a file another seat's write scope lists

**Site 7 — `canonical/agents/leonardo.md` frontmatter `writeScope`** (only if a file is listed to him; ruled: it applies, with `Layout-Specification-Vocabulary.md`, `Product-Handoff-Protocol.md` and `product-screen-spec-guide.md`). After L279 (`  - ".kiro/issues/**"`), the same comment and his files.

**Site 8 — `canonical/agents/leonardo.md` § "In Scope"** (only if site 7 applies; ruled: it applies). After L318 (the Delegate signing audit bullet), insert:
  > - **Governance docs you maintain** (ballot 2026-11-28-governance-write-scope-by-file): the `governance/` files your write scope lists. On a listed file you author EXECUTION and CORRECTION edits, each named by its `**Edit kind**:` line and carrying the consults that ballot names for the file; the same PR may carry the outputs its regeneration produces, none edited by hand. A LAW edit still needs a ratified ballot, and every PR on these paths stays Peter-merged. You do not write to `.kiro/steering/` or to a `governance/` file your write scope does not list.

**Site 9 — `.kiro/docs/ballots/README.md`** (only under F-10; ruled F-10 (A): inserted whole). After the table (L48), insert:
  > **Who "the owner" is** *(ballot 2026-11-28-governance-write-scope-by-file)*: the owner of a `governance/*.md` file is the seat whose charter `writeScope` lists it. A file no seat lists has no owner and takes LAW edits only; a falsehood found in it is filed under `.kiro/issues/README.md` rule 10 with the trigger `release:next:phase-1`, or `**Class**: P0` where it meets that definition. A PR that adds a `governance/*.md` file names its owner in its body and, in the same PR, lists it in that seat's `writeScope` or names it unlisted. A CORRECTION or EXECUTION PR on a listed file may carry the outputs its regeneration produces, none edited by hand; `122-diff-guard` decides them, and the body states the lock's `outputs` hash before and after.
  - Under F-10 (b) with F-11 (a), only its last sentence is inserted.

**Site 10 — the consumer profile and operative sets, re-confirmed and re-signed** (the six-roots Errata (a) and (f) precedent).
- Each new `writeScope` entry: one dispositions row (Item 1) and one **first signature** by the seat's C1 signer. **The application PR states the row count per seat** (80 in all as ruled: Ada 27, Lina 31, Thurgood 19, Leonardo 3; § 9 of the PR body), for Stacy's population reconciliation: Thurgood's rows are signed by her, so they enter Peter's sample and the delegate audit (Stacy R1).
- The application PR pastes `verify-signing-chain --census-routed` before and after: routed rises by exactly the new rows, and unsigned-routed stays 0 (Stacy R1).
- Each amended unit:

  | Seat | Units | Confirmer and signer |
  |---|---|---|
  | Ada | `#the-process`, `#what-this-means-in-practice` | Ada |
  | Lina | `#the-process`, `#what-this-means-in-practice`, `#in-scope` | Lina |
  | Thurgood | `#the-process`, `#what-this-means-in-practice`, `#trigger-types` (F-12 (a)) | Stacy |
  | Leonardo | `#in-scope` (site 8 applies, as ruled) | Leonardo |

  For each unit:
  - the author re-drafts the operative-set record's items as verbatim substrings of the new unit, and its confirmer **re-confirms** it;
  - the dispositions row's removal texts are rewritten to the new text. Each row is `re-pointed`, and its removals quote the old text byte for byte (for example `ada.dispositions.yaml` L19, "`.kiro/steering/` or `governance/` files"; Lina's `#in-scope` removal quotes L386 whole). Nothing mechanical checks that text, so it is named here. Leonardo's `#in-scope` row gains a removal for site 8's bullet. Thurgood's `#trigger-types` row gains a removal for site 12's bullet;
  - the overlay unit's pin (`## @unit … @ sha256:…`) moves to the new hash; **its consumer prose does not change**, because a consumer seat's governance is its own team's docs;
  - the row is **re-signed** by its C1 signer.

**Site 11 — regeneration, lock and records.**
- Regenerate `.claude/agents/{ada,lina,thurgood,leonardo}.md` and `.kiro/agents/{…}.json` (Kiro `allowedPaths` gains the files); `122-diff-guard` read green.
- `canonical/generated.lock`: the `outputs` hash moves; the PR body states the before and after hashes (six-roots § 3.3). The application PR takes a slot in the one-lock-PR-at-a-time order.
- Records: the README § "Ballots on record" entry at ratification. (Under F-12 (b), a record chartering the author-vs-list check would have been owed here; F-12 is ruled (a), so it is not.)

**Site 12 — `canonical/agents/thurgood.md` § "Trigger Types"** (only under F-12 (a); ruled: it applies). After L563 (the proposed-row register read), insert:
  > - **The governance write-scope read** (ballot 2026-11-28-governance-write-scope-by-file, Item 6): for every PR merged since the last walk that carries an EXECUTION or CORRECTION `**Edit kind**:` line on a `governance/*.md` file, compare the body's `Agent:` field with the `writeScope` that lists the file at the merge commit; then list every `governance/*.md` file that no `writeScope` lists and that ballot's unlisted set does not name. A mismatch or an unclaimed file is a walk finding on the authoring seat. Read for records, never for verdicts; the read needs a credentialed `gh pr view`, and an unread body is reported as unread.

**Sites 13–21 apply Items 7 and 8.** Line numbers are at `ff0d3ff67`. `<date>` is the application date, `<base>` the applying PR's merge base, and `<ballot>` this ballot's name, `2026-11-28-governance-write-scope-by-file`. Every pointer is one line, in the form README § "Conventions" gives, and starts `*(added `, `*(amended ` or `*(moved `, so the audience-banner predicate strips it. No sentence outside a pointer contains the word "ballot".

**Site 13 — `governance/MCP-Integration-Guide.md`** (Item 7).
- **(a)** After L27 (`**When to use this guide**: …`), insert a blank line and:
  > **Not in this guide**: the MCP tools that serve token data (`get_token_details` and its resolved-value triple), the discovery tools (`find_docs`, `find_components`) and the discovery confidence model are described in [MCP Relationship Model](mcp-relationship-model), and each tool's parameters are in [MCP Query Guide](component-mcp-query-guide). This guide covers reading the DTCG file directly. *(amended <date> by ballot <ballot> Item 7; prior text at `<base>`)*
- **(b)** Delete L31–157: from `## MCP Tool Contracts (Spec 121 additions)` through the blank line after the `---` that precedes `## Loading and Parsing DTCG Tokens`. L29's `---` and L30's blank line stay.
- **(c)** In § "Related Documentation", after L514 (the Transformer Development Guide bullet), insert:
  > - [MCP Relationship Model](mcp-relationship-model) — the MCP tools that serve token data, the discovery tools and the discovery confidence model
- **(d)** **The retitle** (F-14 (b); **Ada authors**, in her own commit). `id:`, `aliases:` and the filename do not change.
  - L4 `name: MCP-Integration-Guide` becomes `name: DTCG-Token-Consumption-Guide`.
  - In L6, the opening `description: MCP integration guide —` becomes `description: DTCG token consumption guide —`. The rest of the line is unchanged, "MCP server resources" included.
  - L9 `# MCP Integration Guide` becomes `# DTCG Token Consumption Guide`. Then insert a blank line and `` *(amended <date> by ballot <ballot> Item 7: retitled from "MCP Integration Guide", with `name:` and the start of `description:`; prior text at `<base>`)* ``.
  - `**Last Reviewed**:` becomes `<date>`.
  - **The words** (Peter ruled the retitle but not its words). The author drafted them, and Ada confirmed them. They come from the doc's own `aliases:` ("programmatic dtcg token consumption") and its `**Purpose**:` line, and keeps "DTCG" first so the title cannot be confused with DTCG-Integration-Guide, which covers the export. Ada authors the hunk, and she **confirmed these words** at `[ADA R7]` (§ 12 Round 6): "it names the doc's real job (reading the DTCG file), leads with "DTCG" like the aliases, and "Token Consumption" separates it from "DTCG Integration Guide" (export and format) by its second words, not only its first." Her residual: both titles are "DTCG … Guide", so a `find_docs` query for "dtcg" ranks both. (e) and site 14 (a) use the same words.
- **(e)** **The four link texts** (F-14 (b), Peter's addition; **Ada authors**, in the commit that carries (d); all four files are hers, § 3.3). In each, `[MCP Integration Guide](mcp-integration-guide)` becomes `[DTCG Token Consumption Guide](mcp-integration-guide)`. The link target and the rest of the line do not change. After the line, append a space and `` *(amended <date> by ballot <ballot> Item 7; prior text at `<base>`)* ``:
  - `governance/DTCG-Integration-Guide.md` L600
  - `governance/Rosetta-System-Architecture.md` L631
  - `governance/Token-Quick-Reference.md` L403
  - `governance/Transformer-Development-Guide.md` L490
- **(f)** **`governance/MCP-Evolution-Roadmap.md` L171** (Peter's addition; **Thurgood authors**, his doc; no consult owed, Item 7 "Who, and when"). `The MCP governance docs (MCP-Integration-Guide, MCP-Relationship-Model) document the runtime reality accurately;` becomes `The MCP governance docs (MCP-Relationship-Model) document the runtime reality accurately;`. Append a space and `` *(amended <date> by ballot <ballot> Item 7; prior text at `<base>`)* ``.
- **(g)** **The sweep's straggler grep** (README § "Conventions", "Edit discipline"). Before the PR opens, `git grep -n -i -E 'MCP Integration Guide|MCP-Integration-Guide|mcp-integration-guide'` over the tree. The PR body sorts every hit outside this ballot into one of Item 7's four classes (changes, read and stays, keyed by filename or id, historical). A hit that fits none of them is named in the body and goes to Peter before merge.
- **(h)** **The `find_docs` ranking check** (F-14 (b)). After `rebuild_index`, the PR body pastes `find_docs({ concept: "mcp" })`'s top ten (path, `rank`, `matchedOn`, `matchConfidence`) at the merge base and at the head. Before the retitle, MIG ranked third (`title:mcp`) in the live index read 2026-11-29. The body says where MIG lands after it. The body also pastes `find_docs({ concept: "dtcg" })`'s top ten at the head, and says whether MIG and DTCG-Integration-Guide both rank, because both titles read "DTCG … Guide" (Ada's residual, `[ADA R7]`); that is reported as found, and "mcp" queries stay served by the retained "MCP server resources" in the `description:`. A rank that is still in the top five is reported, not fixed: any change to the doc's `description:` or `aliases:` is a new proposal, and Convention 4 adds aliases only reactively.

**Site 14 — `governance/MCP-Relationship-Model.md`** (Item 7; F-13 as recommended).
- **(a)** After L25 (the § "Purpose" paragraph), insert a blank line and:
  > Each tool's parameters and usage patterns are in [MCP Query Guide](component-mcp-query-guide). Reading the DTCG token file directly, without a server, is covered by [DTCG Token Consumption Guide](mcp-integration-guide). *(added <date> by ballot <ballot> Item 7)*

  The link text is MIG's title after site 13 (d) (F-14 (b)); Ada is consulted on it, and she confirmed the words at `[ADA R7]`, so this link text uses them.
- **(b)** In L53, `` (`{ path, summary, owner, matchedOn, rank }`) with `matchConfidence` tiers. `` becomes `` (`{ path, summary, owner, matchedOn, rank, matchConfidence, viability }`, where `matchConfidence` is a tier and `viability` is `{ placeholder, deprecated }`). ``
- **(c)** At the end of L54, append a space and: `` List mode is unranked: its entries carry no `matchConfidence`, and the page carries `nextCursor` when more pages remain. ``
- **(d)** After L56 (the docs `aliases:` paragraph), insert a blank line and:
  > Discovery and retrieval compose without an intermediate step: a path returned by `find_docs` resolves via `get_section` or `get_document_summary` in one call. *(moved <date> from mcp-integration-guide by ballot <ballot> Item 7, with the additions to the two `find_docs` bullets above; prior home governance/MCP-Integration-Guide.md L31–157 at `<base>`)*
- **(e)** In L83, `` `context`/`concept`/`category` `` becomes `` `context`/`concept`/`category`/`platform` ``.
- **(f)** After L84, insert:
  > - Covers components only: experience patterns are in a separate index and are not reachable via `find_components`.
  > - Discovery and retrieval compose: a component name returned by `find_components` resolves via `get_component_summary` in one call. *(moved <date> from mcp-integration-guide by ballot <ballot> Item 7, with the bullet above it, and `platform` in the `ApplicationSummary` bullet; prior home governance/MCP-Integration-Guide.md L31–157 at `<base>`)*
- **(g)** At the end of L104 (the theme-varying caveat), append a space and: `` Each mode carries a `base` and a `wcag` value, both colors, not contrast ratios. The bundle is faithful to the product MCP's `TokenRefResolver` contract. *(moved <date> from mcp-integration-guide by ballot <ballot> Item 7; prior home governance/MCP-Integration-Guide.md L124 at `<base>`)* ``. The first sentence is Ada's R5 wording, spelled "colors" to match the doc. *(Fixed at R5: R4 carried MIG's "(higher-contrast, accessibility-compliant)", which the code does not bear out (Ada R5, Stacy R5); and R4's (f) pointer named the wrong bullet (Lina R5, Stacy R5).)*
- **(g2)** *(Ada's R5 offer; **ruled (a), taken**: Peter, 2026-11-29T15:18:56Z, "(a)", § 13)*. In L104, "for theme-varying tokens" becomes "for a color token". The resolver bundles any token that chases to a colour primitive, and the live server returns the bundle for `gray300` (Ada R5, her referent). It changes existing words, which (g)'s `moved` pointer does not cover. So after that pointer, on the same line, append a space and `` *(amended <date> by ballot <ballot> Item 7: "for theme-varying tokens" became "for a color token"; prior text at `<base>`)* ``. Ada is consulted, because the referent is hers.
- **(h)** `**Last Reviewed**:` becomes `<date>`.

**Site 15 — `governance/component-mcp-query-guide.md` § "Related Documentation"** (Item 7). After L283, insert:
  > - [MCP Relationship Model](mcp-relationship-model) — the three servers' boundaries, the discovery tools' contracts and the discovery confidence model (`matchConfidence`) *(added <date> by ballot <ballot> Item 7)*

  L281–283's stale `.kiro/steering/` paths are Lina's CORRECTION (§ 8) and are not touched here.

**Site 16 — new file `governance/product-screen-spec-guide.md`** (Item 8). Its whole text is the block below, then the guide's L673–982, then L1056–1073, each byte for byte with two exceptions: every Markdown heading outside a fenced code block rises one level (`###` to `##`, `####` to `###`); and in L758, `(§ Platforms)` becomes `(designerpunk-integration-guide § "Platforms")`, because that heading stays in the guide (Stacy, Ada and Leonardo R5; Ada consulted, the paragraph is hers). No `aliases:` (Steering-Addressing-Conventions Convention 4; § 5, F-15).

  ```
  ---
  id: product-screen-spec-guide
  inclusion: manual
  name: product-screen-spec-guide
  description: Product screen specification guide — the Product MCP, the product data directory, product tokens, the screen spec format, the UI tree convention, one-off component metadata, principles and the governance gradient. Load when specifying a product screen or querying the Product MCP.
  ---

  # Product Screen Spec Guide

  **Date**: <date>
  **Last Reviewed**: <date>
  **Purpose**: How to specify product screens the Product MCP reads: the product data directory, product tokens, the screen spec format and UI tree convention, one-off components and principles, the Product MCP's tools and the governance gradient
  **Organization**: process-standard
  **Scope**: cross-project
  **Layer**: 2
  **Relevant Tasks**: product-development, screen-specification

  ---

  This guide is the screen-specification reference for a product repo: the format the Product MCP reads, and the tools that read it. Setting up the repo is the install region of [DesignerPunk Integration Guide](designerpunk-integration-guide), and a first screen is its § "Walkthrough: Specify your first screen". *(moved <date> from designerpunk-integration-guide by ballot <ballot> Item 8; prior home governance/DesignerPunk-Integration-Guide.md L673–982 and L1056–1073 at `<base>`)*

  ---

  ```

  The opening paragraph and the `**Purpose**:` line are Leonardo's R5 wording. He confirmed the filename, the id and the metadata form at R5 (Conventions 1 and 3).

**Site 17 — `governance/DesignerPunk-Integration-Guide.md`** (Item 8).
- **(a)** In L343, `in the format in "Writing Screen Specs" and "UI Tree Convention (Draft)".` becomes `in the format in product-screen-spec-guide § "Writing Screen Specs" and product-screen-spec-guide § "UI Tree Convention (Draft)".`
- **(b)** In L349, `(the layout is in "Product Data Directory")` becomes `(the layout is in product-screen-spec-guide § "Product Data Directory")`.
- **(c)** In L350, `A component only this product needs is a one-off ("One-off Component Metadata").` becomes `A component only this product needs is a one-off (product-screen-spec-guide § "One-off Component Metadata").`
- **(d)** After L351 (the walkthrough's last "If not" bullet), insert a blank line and `` *(amended <date> by ballot <ballot> Item 8; prior text at `<base>`)* ``.
- **(e)** At the end of L421 (the `## Reference` intro), append a space and: `` Specifying product screens (the Product MCP, the product data directory, product tokens, screen specs, the UI tree convention, one-off components, principles and the governance gradient) is in its own guide, [Product Screen Spec Guide](product-screen-spec-guide). *(amended <date> by ballot <ballot> Item 8; prior text at `<base>`)* ``
- **(f)** *(The transition stub: an addition beyond F-8's four points, **ruled (a)**, § 13.)* Replace L673–982 with this stub, then a blank line, `---` and a blank line, so § "CLI Commands" follows as before:
  > ### Product Data Directory
  >
  > This section moved, with the rest of the screen-specification reference, to [Product Screen Spec Guide](product-screen-spec-guide) § "Product Data Directory". This heading stays until the 17.0.0 release, so an agent that still asks this guide for it is sent on. *(amended <date> by ballot <ballot> Item 8; prior text at `<base>`)*
- **(g)** Delete L1056–1074 (§ "Product MCP (product architecture queries)", its table and the blank line after it). After L1016 (the blank line under `### MCP Query Reference`), insert:
  > The Product MCP's tools are listed in [Product Screen Spec Guide](product-screen-spec-guide) § "Product MCP (product architecture queries)". *(amended <date> by ballot <ballot> Item 8; prior text at `<base>`)*

  and a blank line.
- **(h)** `**Last Reviewed**:` becomes `<date>`. The install region, its markers, `path-steps` and `description:` do not change.
- **(i)** *(added at R5; Stacy and Ada R5)* In L445, `(see "Product Tokens")` becomes `(see product-screen-spec-guide § "Product Tokens")`. In L487, `(see "Specifying screens (Product MCP)" below)` becomes `(see product-screen-spec-guide § "Specifying screens (Product MCP)")`, because "below" becomes false. After each paragraph, append a space and `` *(amended <date> by ballot <ballot> Item 8; prior text at `<base>`)* ``. Neither line is in the walkthrough span, so site 20's guard does not check them; the Item 8 PR re-greps `## Reference` for every moved heading and names any further hit in its body.

**Site 18 — `governance/Product-Token-Governance.md` L60** (Item 8; Ada consulted). `(Integration Guide § "Writing Screen Specs")` becomes `(Product Screen Spec Guide § "Writing Screen Specs")`, and after the paragraph's existing pointer, append a space and `` *(amended <date> by ballot <ballot> Item 8; prior text at `<base>`)* ``.

**Site 19 — `canonical/profiles/consumer/leonardo.overlay.md` L54** (Item 8; authored by Thurgood, F12′). `the Integration Guide § "Product Data Directory" (`designerpunk-integration-guide`)` becomes `the Product Screen Spec Guide § "Product Data Directory" (`product-screen-spec-guide`)`. No pointer (README § "Conventions": no other path owes one).
- The unit `#step-3-specify-the-screen:preamble`'s pin does not move: it equals the canonical unit's `canonicalHash` (`confirmations/leonardo.md` L129, `signatures/leonardo.md` L178; `tools/agent-generator/derive.ts` checks each pin against its canonical unit), and the edit moves only `renderedHash`. No re-confirmation is owed. Leonardo **re-signs** the unit in `signatures/leonardo.md`, in his own commit, on that sheet's "only `renderedHash` moved" precedent (L97). His sheet's L188 keeps its text. *(Corrected at R5, Leonardo R5.)*
- The consumer outputs regenerate (`canonical/_consumer-output/**`), none edited by hand.

**Site 20 — `scripts/__tests__/install-doc.test.ts`** (Item 8; Thurgood's, Ada consulted).
- `walkthroughPointerViolations` gains one form, checked before today's: a pointer written `<doc-id> § "<heading>"`, where `<doc-id>` is a run of lowercase letters, digits and hyphens. It resolves when a `governance/*.md` file's frontmatter `id:` equals `<doc-id>` and `<heading>` equals one of that file's H2 or H3 headings. A pointer in any other form keeps today's rule. Its doc comment says so.
- Two bite tests: renaming `## Writing Screen Specs` in the new doc flags `Writing Screen Specs`; and an unknown `<doc-id>` is flagged.
- `cliTableDrift`, the shape check, the zero-aliases pin and `deriveInstallDoc` are not touched.

**Site 21 — records, regeneration and lock** (Items 7 and 8).
- Each PR refreshes `canonical/generated.lock` (its input closure covers `governance/` and `canonical/`) and states the `outputs` hash before and after. Item 7's outputs do not change. Item 8's change only in Leonardo's consumer outputs. `122-diff-guard` is read green.
- After each merge, `rebuild_index` on the docs MCP.
- *[Addition beyond F-8's four points; **ruled (a)**: Peter, 2026-11-29T15:14:27Z, "Re: 1, (a)", § 13.]* In Item 8's PR, **Leonardo authors** `.kiro/issues/<date>-integration-guide-product-data-directory-stub.md` in his own commit (`.kiro/issues/README.md` rule 9: only a record's owner writes its body; Stacy R5). He owns it; its trigger is `**Trigger**: release:17.0.0:phase-1`, read at that release's walk (a `tag:` token fires only after the release ships; Leonardo R5); Ada is named as consulted. At that release **Ada**, the guide's owner by then, deletes the stub of site 17 (f): a PRE-DECLARED EXECUTION, since this item names the edit, with Leonardo consulted; the deleting PR closes the record. *(Corrected at R5: R4 had Thurgood filing it, a `tag:v17.0.0` trigger, and the deletion as LAW.)*
- The next release note carries one line for each item: Item 7, where § "MCP Tool Contracts (Spec 121 additions)" went, and MIG's new title with its id and filename kept; Item 8, the new id, the moved headings, `sync` after updating, and the stub's removal at 17.0.0.

**Order.**
1. The ratification commit (record-first).
2. Item 7's PR (sites 13–15, 21; site 13 (d)–(h) carry F-14 (b)'s retitle and reference sweep, over eight governance files) and Item 8's PR (sites 16–21), or one PR carrying both. Each carries the lock, so they take turns in the one-lock-PR-at-a-time order. Each body has `**Edit kind**: … — LAW (.kiro/docs/ballots/2026-11-28-governance-write-scope-by-file.md)` for every governance file it changes.
3. The application PR (sites 1–12), branched from `main` after both merge. Site 1 lists `MCP-Integration-Guide.md` and `DesignerPunk-Integration-Guide.md` to Ada, and site 7 lists `product-screen-spec-guide.md` to Leonardo, only because those PRs have merged. If Item 7 or Item 8 is struck, its file's line is left out of site 1 and its placement goes back to Peter.

## 10. Census

Ballots README § "Conventions", "Instrument census". Every edit site is an ordinary input of the instruments below. No registered instrument's code, rule, pattern or grammar changes, so no item runs a census mode and there is no appendix.

- `**Census**: not in scope — 122-diff-guard (tools/agent-generator/diff-guard.ts, with workflow-rules-guard.ts) — the edited canonical units and frontmatter (sites 1–8, 12, and site 10's dispositions) are its ordinary inputs, regenerated and lock-refreshed at application, where its verdict is read; Item 5 names it as the decider of regenerated outputs, a use of its existing verdict, not a change to its rule`
- `**Census**: not in scope — 122-canonical-vs-truth and 122-sweep-1..8 (tools/agent-generator/canonical-vs-truth.ts, tools/agent-generator/sweeps/**) — they load canonical/** as ordinary inputs; no sweep reads a writeScope count; no rule they implement changes; read green at application`
- `**Census**: not in scope — verify-signing-chain (tools/agent-generator/regrounding/verify-signing-chain.ts, with C1 and signatures.ts) — site 10's first signatures, re-confirms and re-signs are its ordinary inputs, read by --ci at application; F12′ is met by § 6`
- `**Census**: not in scope — lane-functional-root (npm run test:agent-generator: consumer-profile.real.test.ts, entry-tree.test.ts) — each new row is in the signed population and is signed at site 10; entry-tree derives members from the frontmatter and its three anchors are unchanged`
- `**Census**: not in scope — law-ratified (scripts/completion-claims/merge-hold.ts --job law-ratified) — this ballot and the governance files of the application PR and of the Item 7 and Item 8 PRs (the new governance/product-screen-spec-guide.md's added-file line among them) are its ordinary inputs; each of those PRs' LAW lines cites this ballot, which must read RATIFIED at that head; F-12 (c), a limb in it, is not recommended and would need its own census` *(widened at R5; Stacy R5)*
- `**Census**: not in scope — fired-records (row issues-obligation-lapse, classification-map.md L1216; bash scripts/issues-owned.sh --pr, warn-only, non-required) — site 11's record under F-12 (b) and the ballots-on-record entry are its ordinary inputs; no rule it implements changes` *(added at R2; Stacy R1, C-1)*
- `**Census**: not in scope — check-section-citations (scripts/check-section-citations.ts) — the new text adds no MCP section citation`

The draft's line for `charter-write-scope-render-fidelity` is dropped: that row has `checks: []`, so it names no registered instrument (Stacy R1, C-2).

**Items 7 and 8** (added at R4; read at `9bfb6e92d`, which carries `ff0d3ff67`). Neither item changes an instrument's code, rule, pattern or grammar; site 20's test change is not a registered instrument (the last line below).
- `**Census**: not in scope — governance-examples (scripts/governance-examples/__tests__/governance-examples.test.ts; census mode npx tsx scripts/governance-examples/check.ts --census) — Items 7 and 8's governance files, the new one included (it is in SCOPE as a governance/*.md file), are its ordinary inputs; no rule changes; moved text keeps its verdicts, because, on the author's reading of check.ts, the halves resolve a string against the committed token index, tracked paths, the build's import surface and registered tags, not against the doc that holds it; baseline per doc at 9bfb6e92d (candidates:failing:opted out): MCP-Integration-Guide 19:0:0, MCP-Relationship-Model 4:0:0, component-mcp-query-guide 3:0:0, DesignerPunk-Integration-Guide 35:0:1, Product-Token-Governance 10:0:0; selected 1968 over 91 docs, census output sha256 0e3af16393b51c38e26e914b3962f312aebd1cbcc1dd0b5c66583f7b873373a7; after either PR the per-doc lines move with the text, every touched doc stays at 0 failing, the guide's one opted-out block moves to the new doc, and each PR pastes its --census lines for the touched docs`
- `**Census**: not in scope — check-section-citations (row section-citation-resolution; npx tsx scripts/check-section-citations.ts) — Items 7 and 8 add [text](id) links and § "<heading>" prose, not get_section or get_document_* blocks, and no existing block names a moved heading (run at 9bfb6e92d: PASS, 192 citations checked); each PR re-runs it`
- `**Census**: not in scope — 122-diff-guard (tools/agent-generator/diff-guard.ts) — the governance files and the consumer overlay are ordinary inputs of its input closure; each PR refreshes the lock and reads it green (site 21); Item 8's regenerated consumer outputs are what Item 5 already allows`
- `**Census**: not in scope — verify-signing-chain (tools/agent-generator/regrounding/verify-signing-chain.ts) — Item 8's overlay re-signature (site 19; no re-confirmation is owed, Leonardo R5) is its ordinary input, read by --ci before the PR opens; Item 7 carries no signing act`
- `**Census**: not in scope — hermetic-publish-path's pack-assert (scripts/pack-assert.ts L466–468) — the new governance file is an ordinary input; its governance/ check compares the packed count with the tree count, which rise together`
- **F-14 (b)'s retitle and sweep** (added at R6; read at `32cbfaf26`). Site 13 (d)–(f) and site 14 (a) add five governance files to Item 7's PR: `DTCG-Integration-Guide.md`, `Rosetta-System-Architecture.md`, `Token-Quick-Reference.md`, `Transformer-Development-Guide.md` and `MCP-Evolution-Roadmap.md`. Each is an ordinary input of the instruments above, so no new census line is owed, and none of the existing lines changes form. governance-examples baseline per doc (candidates:failing:opted out): DTCG-Integration-Guide 34:0:3, Rosetta-System-Architecture 23:0:1, Token-Quick-Reference 117:0:0, Transformer-Development-Guide 18:0:0, MCP-Evolution-Roadmap 0:0:0. The census output sha256 is `0e3af163…`, unchanged from `9bfb6e92d`. The PR pastes these docs' `--census` lines too. `law-ratified` reads one LAW line for each of the eight files Item 7's PR changes. `check:id-uniqueness` (`scripts/check-id-uniqueness.ts`, a `consumer-guard.yml` step) is in no row's `checks`, so it is not a registered instrument. The retitle leaves MIG's explicit `id:` alone, so the check cannot move (run at `32cbfaf26`: PASS). The PR re-runs it.
- **Not a registered instrument**: `scripts/__tests__/install-doc.test.ts`, whose `walkthroughPointerViolations` rule site 20 extends, is named in no `classification-map.md` row's `checks` (`git grep -n install-doc governance/classification-map.md`: 0 hits at `9bfb6e92d`). The census convention therefore does not reach it, and no census line is owed. The change is named at site 20 with two bite tests. If the census reader holds that its run in the root lane makes it one, the dispute goes to Peter (README § "Conventions", "The census reader").

## 11. Counter-arguments (fold-back applied)

- **Folded in**:
  - "A list grants LAW edits too, so it is wider than CORRECTION needs" (Lina's consult residual). The list cannot be narrowed by path, but the charter sentence now says EXECUTION and CORRECTION only, and § 8 says plainly that a path cannot enforce that.
  - "Inferred entries widen scope on the author's reading": each was listed only on its seat's confirmation, and all were confirmed at R1.
  - "Shared files force a pick": they are F-1, with section consults (§ 3.5).
  - "The author grades his own entries": two of the author's consult-round firm entries are re-graded inferred here under § 3.1's rule (Process-Task-Type-Definitions, Steering-Addressing-Conventions), and one inferred entry is re-graded firm (Process-Development-Workflow, `owner: thurgood` at `thurgood.md` L35). The author's consult also said Lina's L556 sentence was the model for content as well as form; that was wrong (Item 2).
  - At R2: the Process unit is now scoped (Stacy); outputs follow their source (Ada); a reader is named (Stacy); F-8 moves to Ada, which takes the Integration Guide off the author's list.
  - At R5: every fix the seven entries named is folded (§ 12, `[THURGOOD R5]`); the item that each fix closes says so. Two consult widenings and one scoping go to Peter as F-16 and F-17 rather than being folded, because they go beyond his words.
  - At R6: Peter's rulings on F-14, F-16, F-17, the stub and (g2) are applied, each with the owner's limit as he was asked it. The reference sweep is not trusted to the census list alone: site 13 (g) re-greps the tree before the PR opens, on the edit-discipline rule that "every count … was wrong at least once". Reading the census's "prose to read" found one line the move makes false (MCP-Evolution-Roadmap L171), and it is in the sweep.
  - At R4: "a doc split is bigger than a listing and widens #895" (the author's own residual on Item 8's vehicle). Each split moves text verbatim, adds no seat, and merges before the application PR, so no file is ever listed to the wrong seat; the edit sites are written out (sites 13–21). Carrying a line only after re-checking it against code caught one false line before it travelled (Item 7, the 119 Decision 4a path). The author's consult was wrong once (a Spec 133 citation that does not exist) and is corrected in Item 8.
- **Surviving**:
  1. **Cost for a question practice settled.** Thirteen owner CORRECTIONs merged without this ballot. It buys decidability and Kiro enforcement at the price of 80 first signatures as ruled, nine unit re-confirms and re-signs (and Item 8's one overlay unit), and lock slots for the application PR and the Item 7 and 8 PRs. The cheaper option is one owner table that every charter cites. It would not be enforced, and the generated "treat paths outside this set as read-only" sentence would stay false.
  2. **Behavioral scope stays behavioral on Claude Code.** Write scope there is a sentence, not a gate. Kiro enforces the list; CC does not, and F-12 (a) reads it monthly, after merge.
  3. **Concentration.** As ruled, the author gains the register (F-5), the signing brief (F-7) and Process-Orchestration-Model-Selection (F-9), and under F-12 (a) the read that checks every seat's CORRECTIONs. Item 7 also moves text into his own MCP-Relationship-Model. With F-8 at Ada this is smaller than at draft, but most of the Civitas text Stacy audits against still sits in one seat.
  4. **Items 7 and 8 were drafted after the required reviewer's first round.** All seven seats read them at R5 and found five defects that would have shipped (two dangling Reference pointers, a stranded `(§ Platforms)`, a wrong pointer, an unsupported claim) plus a wrong signing act and a rule-9 authorship error; all are fixed. What survives: the round was one pass, so a defect of the same class may remain, and the two items still add lock-carrying PRs before the application PR, which delays the class fix.
  5. **The narrow split fixes one journey, not the guide.** The guide stays about 10,000 words, with section consults for six seats besides its owner, and Lina's discovery point (a long doc that half-matches component questions) is not addressed. The by-owner-lines carve would address more of it, at the cost of cross-doc pointers that every seat but Lina found not worth it.
  6. **The retitle leaves the filename and the title apart** (Ada's consult). `MCP-Integration-Guide.md`, id `mcp-integration-guide`, will hold a guide titled for DTCG consumption, and its basename and its true "MCP server resources" clause still match "mcp" queries. Only a rename closes that gap, and no seat wants a rename now (Item 7, "No rename"). Site 13 (h) measures how much the retitle buys. Ada confirmed the title's words at `[ADA R7]` (site 13 (d)); her residual joins this one: both titles share "DTCG … Guide", so a "dtcg" query ranks both, and site 13 (h) reports that rank too.
  7. **The consults F-16 and F-17 add.** Leonardo's R6 counter-argument survives: apart from the YAML example and the Governance pointer, every line of § "Product Tokens" now needs Ada, so "I own the section only in name". Each of F-17's consults also makes more hunks two-seat changes (Ada's surviving cost). The owners' limits keep each consult to facts only the consulted seat can falsify. They do not shorten the list of seats an edit must reach.

## 12. Review round record

### Round 1 — consulted seats (read at `74fe04340`), spliced byte for byte

#### [ADA R1]

Read at `origin/main` `31e2fe535` and `origin/ballot/governance-write-scope-by-file`.

**Inferred entries: all six confirmed.**
- `rosetta-system-principles.md`, `Token-Quick-Reference.md`, `Token-Resolution-Patterns.md`, `Token-Semantic-Structure.md`: my routes (`ada.md` L36–80) send me to each one, and the Civitas overview gives "Rosetta content" to me.
- `DTCG-Integration-Guide.md`: it documents `src/generators/DTCGFormatGenerator.ts`, which my `writeScope` covers.
- `Transformer-Development-Guide.md`: it documents `src/generators/transformers/**`, which my scope also covers. § 3.3 accepts that argument for Lina's `component-metadata-schema-reference.md`. I withdraw "weakest claim".

**Forks.**
- **F-1 (PTG)**: Ada, Leonardo and Lina consulted as written; three charters already give it `owner: ada`.
- **F-3**: Figma to me and browser distribution to Lina, as recommended. The test I applied is the doc's subject: Figma covers token push and the transformer, and browser distribution covers loading the components and the Component Reference.
- **F-4**: MCP-Integration-Guide to me, but **the consults are incomplete**. § "MCP Tool Contracts" documents `find_components`, an Application MCP tool, so Lina must be consulted alongside Thurgood. For component-mcp-query-guide to Lina, add me as consulted on § "Token Query Tools (Application MCP)".
- **F-8**: final position **Ada**, with Thurgood consulted on the install region and § 6, and Leonardo on § 7. Most of the guide describes `init`, `generate`, `sync` and platform output, all under `src/cli/**` and my pipeline. A CLI change and its doc fix should land in one seat, which also eases surviving counter-argument 3. I can live with Thurgood.

**What the map misses.** A CORRECTION to `Token-Governance.md` regenerates my charter's ambient embed. #872 also touches `.claude/agents/ada.md`, `canonical/_consumer-output/**`, `_fixture-output/**` and `generated.lock`, and none of these is listed. The same is true of every `governanceAsLaw` file. Item 1 should either list those outputs or rule that a regeneration follows its source. Otherwise Item 2 grants a CORRECTION the seat cannot complete.

**Item 2 (site 2)**: confirmed; its EXECUTION gloss matches README L47.

#### [LINA R1]

Read at `31e2fe535`; line numbers are `lina.md`'s.

- **Inferred entries: all eleven confirmed.**
  - `stemma-system-principles.md`: route L135.
  - `Component-Inheritance-Structures.md`: route L151; In Scope L380.
  - `Component-Primitive-vs-Semantic-Philosophy.md`: no route names it, so § 3.3's "Lina's routes" is wrong for this file. Its subject is L380's "family architecture".
  - `Component-Quick-Reference.md`: L143. `Component-Readiness-Status.md`: L147.
  - `Component-Schema-Format.md`: L49, L175; In Scope L378.
  - `Component-Templates.md`: L67. `Component-MCP-Document-Template.md`: L233, L422.
  - `Component-Meta-Data-Shapes-Governance.md`: L53.
  - `component-metadata-schema-reference.md`: it documents `application-mcp-server/**` output (L292).
  - `Component-Development-Guide.md` (F-1): L61.
- **F-1**: agreed, all six. PTG L41 reads "governed by Ada + Lina".
- **F-2**: Thurgood owns it, and I am consulted on § "Contract Type Validation Checklists". Decisive reason: it is the standard my contract tests are audited against. If its author holds the correction pen, a "CORRECTION" that bends a checklist to fit my tests is the LAW change that § 8 cannot detect.
- **F-3**: I agree. I take browser distribution. Its § "Component Reference", § "Demo Pages" and its custom-element troubleshooting are component surface (#488). Figma goes to Ada, and I am consulted on § "Design Extraction Workflow" (`figma-component-generator.ts` is mine, L297).
- **F-4**: agreed. Add Ada consulted on § "Token Query Tools (Application MCP)" (L287–328).
- **Product MCP owner**: none. No writeScope in any of the eight charters lists `product-mcp-server/**`. Leonardo's routes carry its tools (`leonardo.md` L172–184), so consult Leonardo on § "Product MCP" (L329–482). The code-owner gap needs filing, as § 8 files the ballots gap.
- **What the map misses**: In Scope L386 still says "Maintained steering docs" about two files that are now in `governance/`. Next to site 4's "You do NOT write to `.kiro/steering/`", that label reads as a contradiction. The choice is to relabel it, at the cost of re-hashing `#in-scope`, or to leave it stale; Thurgood's call.

#### [LEONARDO R1]

Read at `31e2fe535`.

- **`Layout-Specification-Vocabulary.md`: confirm.** Sources: my route `layout-vocabulary` (`leonardo.md` L49–52). Spec 069 `task-2-completion.md` § "Process": I rewrote Thurgood's draft. It is co-authored, so list it with consults: Ada on §§ 1–2 (she reviewed them), Lina on § 8 (Thurgood + Lina, `069 tasks.md` L122), and each platform seat on its own § 7 subsection. My first CORRECTION is already visible: L402 reads "Web (Kenya / Sparky)" and L406 says "Kenya can use generator output", but Kenya is iOS.
- **F-1, PHP: list it to me.** **But the map's source is wrong**: Spec 070's `completion/task-4-completion.md` names `**Agent**: Thurgood` for `997e9ac4a`. It stays inferred on my route (L106–108) and its substance: Tiers 1–2 and § "Direction-Specific Patterns" are my exchanges with the platform seats. Add Thurgood as a consult on § "Tier 3: System Escalation Requests", his triage intake. The Stacy consults are right.
- **F-1, PTG: Ada owns it, with me consulted on § "Authoring Workflow". Agree.** That section names me as the primary author of product tokens and the one who decides their outcomes.
- **F-1, the cross-platform framework: Lina owns it, with me consulted. Agree.** My `governanceAsLaw` assert pins § "Decision Framework" with two `mustContain` strings (L22–29). My route reads § "Decision Criteria" (L41–44). Consult me on both.
- **F-8: Thurgood as owner is fine, but my consult is on the wrong section.** § 7 is join CLI mechanics, not my substance. Consult me on § "Walkthrough: Specify your first screen" (L328) and on § "Specifying screens (Product MCP)" through § "Product MCP Example Queries" (L673–967). Those set the screen-spec conventions I author against.
- **Outside my row:** site 8 is in my `#in-scope` unit; I re-confirm it. Its consumer disposition must remove the bullet: a consumer Leonardo has no `governance/`.

#### [STACY R1]

Read at `74fe04340`; lines cited at `31e2fe535`.

**Width.** I can live with 64 to 78 exact paths on two conditions.
- **W-1, the register is misstated (F-5).** `classification-map.md` has 46 `owner:` fields: Thurgood 25, **Stacy 12**, Lina 5, Ada 4. "Four are Ada's" leaves out 17 second-seat rows, 12 of them mine.
- **W-2, a new fact with no reader.** The ballot makes "a CORRECTION by a seat whose `writeScope` does not list the file" decidable but names no reader. My governance-edit-kind read never compares author with list, and on Claude Code nothing does (§ 11, residual 2). Name a reader, or say in § 8 that it goes unread. Do not edit my charter for it: that puts a Stacy unit and its signer in the range.
- § 8's "only detector" should also carry § 2.2's caveat: my read needs a credentialed `gh pr view`, and 16.2.0 left 30 bodies unread.

**Item 2 (bound 1): not decidable as written.** Step 1 of § "The Process" fires whenever "a governance doc … needs updating", which is every edit, so it contradicts the new LAW-only bullet. Step 2 requires "the surviving counter-argument … the impact", and a CORRECTION PR body owes neither (README L48). Step 4 applies after the vote, a PR before it. A reader holding both units gets two answers. Scope § "The Process", or have the practice unit map a PR onto each step.

**F-1 (PHP).** Leonardo, with me consulted on § "Lessons Synthesis Review" and § "Stacy's Role in the Protocol". Decisive: he wrote it (`997e9ac4a`) and receives its reports. Any change to my role stays LAW (README L42), so the consult covers only CORRECTION and EXECUTION.

**F-5.** Thurgood, on one condition: a hunk on a row whose `owner` is not Thurgood names that owner on `**Consulted**:`, and its history line says "on the owner's word", as L904 and L956 already do. Decisive: the row-owner consult becomes decidable from git, which no path can do. Unlisting it would stall owed census-field EXECUTION behind F-10.

**F-7.** Thurgood. Decisive: the brief restates ratified clauses, and `verify-signing-chain` decides each act, so the brief's author moves no verdict. A hunk on a C1 confirm or sign act names me as consulted.

**Census (§ 10).** I read seven lines. The grammar and the in-scope calls hold (ordinary-input precedent).
- **C-1**: the site 11 records are inputs of `fired-records` (`proposed`, `issues-owned.sh --pr`, L1216), and no line names it. That is a drafter finding.
- **C-2**: `charter-write-scope-render-fidelity` has `checks: []`, so it is not a registered instrument. Drop its line.
- Optional: paste `verify-signing-chain --census-routed` counts before and after application; routed should rise by exactly site 10's new rows, with unsigned-routed at 0.

**My seat.** I own no `governance/*.md` file. The new rows are routed `no-consumer-counterpart` rows (`freshness.ts` L428), so the next population's rate jumps. Thurgood's 15 to 19 are signed by me, so they enter Peter's sample and the delegate audit. Site 10 should state its row count for that reconciliation.

#### [DATA R1]
- **Inferred entries**: none are listed to me (§ 3.3 lists Data nothing), so I confirm or strike none. **I claim no `governance/*.md` file.** Source: `canonical/agents/data.md` writeScope (`.kiro/specs/**`, `docs/specs/**`, `.kiro/issues/**`, `harness/android/**`, the two Kotlin probe/parse scripts and their tests, `harness/pins.yaml`); the only governance docs it names are two ambient locks, `owner: lina` and `owner: ada`.
- **F-1, `platform-implementation-guidelines.md`: agree, owner Lina.** Decisive reason: Data holds the lock as a *consumer* (`data.md` governanceAsLaw, two asserted sections: "Android Implementation Patterns" and "3. Token Usage Consistency"), not as an author. Consult Data (and name him on `**Consulted**:`) on any hunk in those two sections, and on the `Dp`/`TextUnit`/`Float` per-family table, which I read at every call site. Other hunks need no Data consult. The asserted `mustContain` strings already fail mechanically if a hunk removes them, so the consult covers meaning, not presence.
- **Android facts**: Lina asks me about Android facts; I answer for Kotlin and Compose behaviour. I do not own the doc, and I never edit it.
- **Map error about my seat**: none. Line refs `data.md` L33–34 and L44–45 are right.
- **Outside my row, F-1 `Product-Token-Governance.md`**: § "Authoring Workflow" and § "System-First Value Selection" are the text I author product tokens under (my charter routes to the first). Please add Data, with Kenya and Sparky, to the consult list for those two sections. They bind all three platform seats, not only Leonardo.
- **Surviving counter-argument** (to my own position): naming a consult in a ballot rather than the charter means I only learn of a hunk if the PR body names me. I cannot see it otherwise.

#### [KENYA R1]
- **Own no `governance/*.md` file: confirmed.** My charter's Owns lines are iOS screens and the iOS harness lane (`harness/ios/**`, `probe-swift.ts`, `parse-swift.ts`, `pins.yaml` `ios:`). Every governance doc I read is routed in (`kenya.md` § Routing: platform-implementation-guidelines, Product-Token-Governance, the test and process docs). I claim none and ask for none. The map is right about my seat. One note: `harness/README.md` is Thurgood's and I review only my sections, so it is not a `governance/` question.
- **F-1, `platform-implementation-guidelines.md`: Lina as owner, accepted.** I hold no lock on it. My position is a consult on § "iOS Implementation Patterns" only, not the whole file. The decisive reason is that I am the only seat that can falsify an iOS fact there, such as a SwiftUI API, minimum version or theming access path. A `grep` for iOS 17 or 17.5 in it today returns nothing, so no stale minimum is waiting. I can fill the consult line cheaply.
- **F-1, `Product-Token-Governance.md`: Ada as owner, no objection.** I consume § "Authoring Workflow" and § "Naming Conventions". I do not need a consult on edits to them. If a hunk changes what a platform agent must surface or author, that is LAW, and Leonardo's consult covers it.
- **F-10: adopt, with one condition.** The condition is that the rule 10 filing names a time bound. The file's falsehood can mislead an iOS build while it waits for Peter. This is a preference, not a blocker.
- **Outside my row.** The § 9 consult list never says who reads a consult line on the unlisted files. Please state that the `**Consulted**:` line is the only record, so a seat that never opens this ballot is not expected to know it.

#### [SPARKY R1]
- **Claims no governance doc.** Confirmed. My Owns line is web screens only. The three `governanceAsLaw` entries in `canonical/agents/sparky.md` (L24-25, L31-32, L38-39) say `owner: ada`, `owner: lina`, `owner: lina`; they are ambient loads, not claims. Nothing in my charter names `browser-distribution-guide.md`, so I have no inferred entry to confirm or strike.
- **F-1, `Web-Authoring-Standards.md`: Lina, as recommended.** Decisive reason: the file's substance is component CSS, and I consume it. I am not the owner (`owner: lina`, corrected 2026-07-11). Correction to the map: "holds the lock" is wrong for me. A `governanceAsLaw` lock means the file is always-loaded in my context; it does not give me control of the file. Please reword the § 7 row and the F-1 "Why the second seat" cell for this file to "loaded as ambient law by Sparky".
- **Consult me by section, not by file.** The file has two sections written for me: § "Product Token Authoring (Sparky)" (L235) and § "Screen-Specific Guidance (Sparky)" (L324). Those two are where I am the primary reader. I ask that any CORRECTION or LAW edit to them carry `**Consulted**: Sparky`. The Hard Rules and Quality Patterns sections do not need me.
- **F-1, Product-Token-Governance and platform-implementation-guidelines.** No objection: Ada and Lina respectively. On platform-implementation-guidelines, a web-fact edit should carry me on `**Consulted**:`, as the row says.
- **F-3, `browser-distribution-guide.md`: Lina, no objection.** It is a web consumption guide, but I don't claim it. I did not ask for it, and the ballot notes that an owner who did not ask may not tend it. My read is that Lina is the right owner and I am the right consult for the loading and usage sections.
- **Residual.** The F-1 counter-argument (a consult recorded only in a ballot is easily forgotten) applies to my two sections. If Peter wants them to survive, the section names should be in the charter, not only in this file.

### Incorporation

#### [THURGOOD R2] — author incorporation, 2026-11-28T13:25:04Z (the conflict restated: the author is folding consults on his own charter)

**Stacy**
- W-1, the register count → F-5 restated: 46 `owner:` fields, Thurgood 25, Stacy 12, Lina 5, Ada 4 (verified by `grep`). Her condition is adopted in § 3.5 and F-5.
- W-2, no reader for author-vs-list → Item 6 and F-12. The recommendation is (a), the monthly walk (site 12), with (b) and (c) offered. Her charter is not edited.
- The caveat on "only detector" → § 8, both bullets.
- Item 2 is not decidable → folded. § "The Process" gains a scoping sentence in all three charters (sites 2 (a), 4 (a), 6 (a)), at the cost of three more units (§ 9, site 10).
- F-1 (PHP), F-5, F-7 → adopted with her conditions, and her decisive reasons replace or join the author's.
- Census C-1 → the `fired-records` line is added. C-2 → the render-fidelity line is dropped. The optional census-routed counts and the row count per seat → site 10.

**Ada**
- The outputs gap → Item 5 and F-11, recommended (a). The rule rides the charter sentence and site 9.
- F-4 consults → Lina added on § "MCP Tool Contracts"; Ada added on component-mcp-query-guide's token tools.
- F-8 → the recommendation changes to Ada.
- Inferred sources → § 3.3 carries her sources.

**Lina**
- The Primitive-vs-Semantic source → corrected in § 3.3: In Scope L380; no route.
- F-2 → her decisive reason replaces the author's.
- Product MCP code in no `writeScope` → named in F-4, consulted to Leonardo for the doc section, filed in the separate records PR.
- In Scope L386 → site 4 (c) relabels it, at the cost of `#in-scope`'s re-hash.
- F-3 → her Design Extraction consult added.

**Leonardo**
- The PHP source → corrected: Thurgood authored `997e9ac4a`. Thurgood is added as consulted on § "Tier 3". It stays Leonardo's, on his route and its substance.
- Layout-Specification-Vocabulary's consults → § 3.5. The Kenya-as-web falsehood (L402, L406) is routed to him as his own CORRECTION, not fixed here.
- F-8's sections → corrected in § 3.5.
- The cross-platform framework's two sections → § 3.5.
- Site 8's consumer removal → Item 3 and site 10.

**Data**
- Section consults on platform-implementation-guidelines → § 3.5.
- PTG → Data is added on both sections. **Kenya and Sparky are not added**: Kenya declines in her entry and Sparky asks for none. Data's request for them is recorded in F-1.

**Kenya**
- The F-10 time bound → folded into Item 4 and site 9.
- "Who reads a consult line" → § 3.5's first paragraph: the PR's `**Consulted**:` line is the only record, owed by the author.
- iOS section only → § 3.5.

**Sparky**
- Ambient load, not a lock → § 3.1's last bullet, § 7, and the F-1 wording. "Lock" is withdrawn throughout.
- His two WAS sections → § 3.5, by section, not by file.
- Browser distribution loading consult → § 3.5.
- His residual (put the section names in the charter) → recorded in F-1's surviving counter-argument, not adopted.

**Not adopted, with reasons**
- Sparky's charter-level section names: they re-hash more units and lengthen each charter for a consult the PR body already carries.
- Data's request to add Kenya and Sparky on PTG: their own entries decide their own consults.

### Round 2 — required reviewer (read at `81607cc84`), spliced byte for byte

#### [STACY R2]

Read at `81607cc84`; its charters equal `31e2fe535`'s.

1. **Conditions met.** W-1: 46 `owner:` fields, Thurgood 25, Stacy 12, Lina 5, Ada 4, re-counted at both SHAs. W-2: Item 6 names a reader; my charter is not edited. The § 8 caveat is in. Bound 1: the scoping sentence makes § "The Process" decidable for a listed file.

2. **I accept Items 5 and 6**, with F-11 (a) and F-12 (a) or (b). Not F-11 (b): it allows hand edits of generated charters. Item 5's decider holds: `guardedRoots()` (`generate.ts` L793–829) covers every output it names; a wrong lock only forces a full run.
   - **One gap of Item 5's class.** `governance/Component-Family-Navigation.md` is the `source` of `canonical/operative-sets/component-family-navigation.yaml` (confirmer Lina). A CORRECTION in its three units moves a `canonicalHash`, and the freshness sweep reds `122-diff-guard` until Lina re-confirms, in files no list covers and no regeneration produces. Name it in Item 5 or § 8.
   - **What I sign**: Thurgood's `#the-process`, `#what-this-means-in-practice`, `#trigger-types` (F-12 (a)) and his 15 to 18 first signatures, all in Peter's sample. Item 5 adds no act of mine.

3. **The census reproduces.** Seven `not in scope` lines in README L35's grammar; each instrument is named in a row's `checks`; no rule changes; `fired-records` is at L1216. The governance-examples guard does not load these sites.

4. **For Peter: F-11 and F-12 only.** The Navigation gap is Thurgood's to draft; a fix that widens a grant rides Item 5's ruling.

### Cross-read — Data and Kenya, on the PTG section consults

Each seat appended a `## Cross-read` section to its own R1 file in the orchestrator's folder (`consults-2026-11-27/answers-865-866/data-ws-r1.md` and `kenya-ws-r1.md`). Those appendices are not spliced into Round 1 above, which holds the entries as first written; their final positions are quoted in `[THURGOOD R3]` below.

#### [THURGOOD R3] — author incorporation, 2026-11-28T13:37:34Z

**Stacy R2**
- Conditions W-1, W-2 and bound 1 → she finds them met; nothing changes.
- Items 5 and 6 → accepted with F-11 (a) and F-12 (a) or (b), not F-11 (b). Recorded in F-11 and F-12. The author's recommendations, F-11 (a) and F-12 (a), are unchanged.
- The Navigation gap → folded into Item 5 as a second paragraph: the same PR carries the confirmer's re-confirmation of each moved unit, in the confirmer's own commit. That is a signing act and needs no grant, so it widens no scope and rides no other ruling. F12′ is not in play, because the doc is routed into Lina's charter, not embedded (`lina.md` L126–129).
- What she signs, and the census → nothing to change; her reproduction is recorded here.

**The Data/Kenya cross-read (one round, run by the orchestrator)**
- Data, final position, verbatim (`data-ws-r1.md` § "Cross-read"):
  > Final position: keep Data on the consult for PTG § "Authoring Workflow" and § "System-First Value Selection". Decisive reason: I author product tokens under those two sections, and an EXECUTION or CORRECTION hunk (not LAW, so no ballot consults all seats) can change what I must do or where it routes without anyone asking me. I can falsify those hunks. I can live with Kenya's position: she does not author product tokens under those sections, and each seat's own entry decides for that seat, as Thurgood R2 ruled.
- Kenya, final position, verbatim (`kenya-ws-r1.md` § "Cross-read"):
  > Final position: no consult for Kenya on Product-Token-Governance § "Authoring Workflow" or § "System-First Value Selection", and Thurgood R2's rule that a seat's own entry decides for that seat is right. Decisive reason: I only apply what Leonardo's spec and those sections say, and a change to what they require is LAW, which Leonardo's consult and Peter's merge already cover. I can live with Data's position: it costs me nothing if he is consulted, and his reading of those sections as binding all three platform seats is fair. If Peter wants all three named, I accept the line.
- **Outcome**: no change. § 3.5 keeps Data, not Kenya, on PTG § "Authoring Workflow" and § "System-First Value Selection", as R2 had it. The two positions differ and neither seat objects to the other's. Under F-1, Peter may name all three platform seats; Kenya accepts that.

**Sparky's request** (his section names in the owner's charter, not this ballot) stays not adopted. It is a difference from the author's recommendation, and Peter rules on it under F-1.

### Round 3 — the Item 7 and Item 8 consults (read at `ff0d3ff67`), final positions quoted byte for byte

Peter asked for both consults on 2026-11-28 (§ 13: F-4, "Yes, run the consult, please"; F-8, "Let's run the consult first, please."). The orchestrator's briefs and the answers are in its folder `consults-2026-11-27/answers-865-866/` and are not committed, as for the first consult round (§ 1). Each seat answered, then appended a `## Cross-read` after reading the others. The cross-read sections are quoted below byte for byte; the whole answers are named with the first 16 hex digits of their sha256 at R4, so a reader can confirm the files read are the files named.

**Item 7 (MCP-Integration-Guide).** Brief `mcp-guide-split-brief.md`, cross-read brief `mcp-split-cross-read.md`. Answers: `thurgood-mcp-split.md` `65344efbc00c1277…`; `ada-mcp-split.md` `ed9e85232d5ea2d1…`; `lina-mcp-split.md` `3bfff5a3e4fa206f…`.

#### Thurgood, cross-read (`thurgood-mcp-split.md`)

> **Final position**: MCP-Relationship-Model, as a dedupe. Decisive reason: the end states converge. Lina's CORRECTION to the query guide's stale entries is owed either way, with the code as referent and no ballot. Once it lands, the guide carries the per-tool contracts under both answers. What remains to decide is where MIG's few unique lines land. MRM already holds the cross-server confidence model, and I verify it against code.
>
> **Can I live with Lina's?** Yes, if MRM's per-tool blocks become pointers to the guide. Otherwise two copies remain. The MIG deletion is still LAW (Item 7).

#### Ada, cross-read (`ada-mcp-split.md`)

> **Final position: dedupe into MRM, and fix the query guide's stale entries separately as a CORRECTION.** Decisive reason: MRM already holds a copy, so moving there leaves one copy; merging into the query guide leaves three unless MRM is cut too.
>
> **Can I live with Lina's answer?** Yes, but only as fork (b), with MRM's per-tool blocks cut to pointers. Her worry, two contradictory `find_components` contracts, is closed by the CORRECTION either way.
>
> **Correction to my § 3**: the lock's `inputClosure` covers `governance/**` (`diff-guard.ts` L69), so the lock needs a refresh.

#### Lina, cross-read (`lina-mcp-split.md`)

> **Final position: dedupe into MCP-Relationship-Model, as Thurgood and Ada answer.** I checked this at `origin/main`. MRM already holds `find_docs` (L53–56), keyworded `find_components` (L81–84) and the confidence model, and I missed that. Merging into component-mcp-query-guide would make a third copy. My point about the drift stands, but it lands as its own CORRECTION in my seat: the query guide's stale `find_components` and `get_token_details` entries, checked against `application-mcp-server/src/index.ts`. I can fully live with that. Making the query guide the single per-tool reference is Thurgood's fork (b), for later.

**Item 8 (DesignerPunk-Integration-Guide).** Brief `integration-guide-split-brief.md`, cross-read brief `ig-split-cross-read.md`. Answers: `thurgood-ig-split.md` `40494fcf856fdf5f…`; `ada-ig-split.md` `f2dbd49b0be268c7…`; `lina-ig-split.md` `53de48aba53fef0c…`; `leonardo-ig-split.md` `9b798760870d22b3…`.

#### Thurgood, cross-read (`thurgood-ig-split.md`)

> 1. **Breadth: I move to Ada's owner-lines carve.** Lina's discovery evidence (`discovery-calibration-only.ts:124`; `fresh-set` L647/691) meets my own test: the component sections have a different reader and a different change source. I would not split the lifecycle reference out: it has the same owner and would add five cross-doc pointers. On the MCP Query Reference, I can live with deleting it only as a move. component-mcp-query-guide lacks nine Application MCP tools (grep), so those rows must land there first. I can live with the wider carves; they add hops and gain no ownership.
> 2. **Vehicle: Item 8 in #895.** A separate item edits two seats' `writeScope` twice. I can live with that if F-8 lists the whole file to Ada meanwhile.
> 3. **Product Tokens: (b), into product-token-governance.** The rule and the YAML format then sit in one doc. I can live with (a).

#### Ada, cross-read (`ada-ig-split.md`)

> 1. **Breadth: narrow. I've changed my position.** Thurgood checked that the MCP table is the only list of every tool (`get_layout_template` and the design-language tools are nowhere else), so deleting it would lose content. Lina's 530 words are small enough that consults cover them. Correct the stale rows in place. I can live with owner lines. Lina's variant adds pointers between docs that one owner holds, so I'd rather not.
> 2. **Vehicle: (a), Item 8**, once Leonardo confirms his carve. It avoids a second charter edit and signing. I can live with (b), with me as interim owner.
> 3. **Product Tokens: stays in the entry doc, with Leonardo consulted on the YAML.** Four of its five parts are config, `generate` and `validate`, which is my CLI and my tokens. I can live with Leonardo's doc. I can't live with Product-Token-Governance (PTG), because that puts reference text into a law doc.

#### Lina, cross-read (`lina-ig-split.md`)

> 1. **Breadth: Narrow; I drop my variant.** Ada is right that two single-owner docs add pointers and nothing for ownership. Thurgood is right that about 530 words doesn't earn an id; heading consults cover my sections. I withdraw "delete the MCP Query Reference": grep shows neither MRM nor component-mcp-query-guide lists `get_layout_template`, `list_layout_templates` or the four design-language tools. I can live with the by-owner-lines split if the table stays until its targets hold every row.
> 2. **Vehicle: (a), Item 8.** One charter edit and one signing, not two. I can live with (b).
> 3. **Product Tokens: no lean.** It's Ada's doc and Leonardo's fork; either works for me. Check the overlap with PTG first.
>
> **For Thurgood:** PR-1's review table is superseded; I make no live claim. Two CORRECTIONs are owed regardless: the table's `find_components` lacks `keyword`, and component-mcp-query-guide L283's path is dead (mine).

#### Leonardo, cross-read (`leonardo-ig-split.md`)

> Agreement list: right. I withdraw my token-cost reason (`get_section` already exists; L529 is a CORRECTION owed anyway).
>
> 1. **Breadth: narrow.** My block and the Product MCP table move. Only my block has both a different reader and a change source of its own (ballot-edited format law). The rest is one install, run and upgrade journey. Lina's component doc: livable (her surface). Deleting the query reference: only once every row has landed in an owner doc, given Thurgood's missing-tools point. Lina's journey docs: no, for Ada's reason that they add cross-doc pointers.
> 2. **Vehicle: Item 8 (a).** I confirm the carve, removing Thurgood's residual. (b) is livable.
> 3. **Product Tokens: in my doc, with Ada consulted on its generate and validate lines.** I withdraw the fork: all four of us place it there. On Thurgood's fork, it gets a new id, not `layout-specification-vocabulary`, which has a different reader.

#### [THURGOOD R4] — author incorporation, 2026-11-28T21:33:54Z

**The rulings** (§ 13). Every fork is marked ruled in § 5, with a pointer here. The body follows them: § 3.2 gains the "As ruled" table (85 files, 81 listed, 4 unlisted, 80 new `writeScope` entries); § 3.4 names the unlisted set; § 3.5 updates MCP-Integration-Guide and DesignerPunk-Integration-Guide and adds the new doc; Item 3 applies; sites 4 (c), 7, 8, 9 and 12 apply, and site 11's F-12 (b) record is dropped; F-9's revision lists Process-Orchestration-Model-Selection to the author, which the conflict-of-interest box and § 11 now say.

**Item 7.** All three seats end at MCP-Relationship-Model, as a dedupe; that is the item. Where they differ:
- **The rgba example** (Ada's condition; the author's consult had listed it to carry): F-13. The author withdraws his listing on Ada's reason, and recommends hers.
- **Retitle** (Ada: a fork for Peter; the author: hers to call): F-14, recommended not now.
- **One per-tool reference** (the consult's fork (b); every seat can live with it): named as the class option, not drafted.
- **Lina's merge-into-the-query-guide answer**: withdrawn by her at the cross-read; her stale-entry CORRECTION stands in § 8.
- **Ada's correction** (the lock's input closure covers `governance/`): agreed and verified, site 21.
- **Not carried**: MIG's 119 Decision 4a path, false at `ff0d3ff67` (Item 7).

**Item 8.** All four seats end at the narrow split, as Peter ruled it. Where they differ:
- **Product Tokens**: Thurgood's cross-read said Product-Token-Governance, Ada's the entry doc; Leonardo's says all four place it in his doc. Peter's ruling settles it (F-8 point 3), and § 3.5 gives Ada's consult on the generate and validate lines.
- **Vehicle**: all four take Item 8 (option (a)).
- **The MCP query reference**: kept, with Lina's and Thurgood's reason, until its rows have homes; Ada and Leonardo agree at the cross-read.
- **Aliases on the new doc** (Leonardo would seed two; the author's consult said none): F-15, recommended none under Steering-Addressing-Conventions Convention 4.
- **Leonardo's transition stub**: no seat objected; it is site 17 (f), with a removal record (site 21).
- **Merging the Product MCP example queries and table into one** (Leonardo's carve): not in Item 8, which moves text verbatim. It is Leonardo's to propose once he owns the doc.
- **Kenya, Data and Sparky** are named as § "Platforms" section consults, on Ada's and Thurgood's naming. None of the three was in this consult.
- **The author's own consult**: its Spec 133 L38 citation does not exist (Item 8); corrected.

### Round 4 — the R5 review of Items 7 and 8 (read at `8b61a23ad`), spliced byte for byte

The orchestrator routed one round on Items 7 and 8 after R4, to Stacy as required reviewer, to Ada, Lina and Leonardo for their docs, and to Kenya, Data and Sparky to confirm or decline their § "Platforms" consults. Each entry below is spliced byte for byte from its file in the orchestrator's folder (sha256 prefix in brackets). All seven say they can ratify, as drafted or with the fixes they name; none says it cannot.

Files: `stacy-895-r5.md` `60c8bb1e9e355d10…`; `ada-895-r5.md` `b6fe6a395bda7a0d…`; `lina-895-r5.md` `26a7192457d6e83d…`; `leonardo-895-r5.md` `ab7ff221a792b343…`; `kenya-895-r5.md` `bbf08938607c27f2…`; `data-895-r5.md` `f64e4442dabda231…`; `sparky-895-r5.md` `29b88c0bc2189960…`.

#### [STACY R5]

Read at `8b61a23ad`; line numbers at `ff0d3ff67`. Everything below is *verified* unless marked otherwise.

**Items 7 and 8, sites 13–21**
1. **Site 17.** The guide's Reference has two more pointers into the moved text: L445 (`see "Product Tokens"`) and L487 (`see "Specifying screens (Product MCP)" below`). Item 8 lists only L343, L349, L350 and PTG L60. `walkthroughPointerViolations` reads only the walkthrough span, so both pointers would dangle and nothing would flag them. Fix: a new site 17 (i) that rewrites both in the `product-screen-spec-guide § "…"` form. Item 8 should then count five lines.
2. **Site 16.** The moved L758 says `(§ Platforms)`, the guide's install-region section. The new doc has no such heading, and the byte-for-byte rule forbids a fix. Fix: one named exception, `(designerpunk-integration-guide § "Platforms")`.
3. **Site 14 (f).** "with `platform` in the bullet before last" is wrong. After the insert, the bullet before last is the new "Covers components only" bullet. Edit (e) is to L83. Fix: "in the `ApplicationSummary` bullet".
4. **Site 14 (g).** Carried line 7 does not verify "(higher-contrast, accessibility-compliant)", and the test it cites has `base` equal to `wcag` (`tool-boundary.contract.test.ts` L272). Fix: drop it or cite a referent. The substance is Ada's call.
5. **Site 21.** Under `.kiro/issues/README.md` rule 9, only a record's owner authors its body. Thurgood filing a record that Leonardo owns is a claims-pass finding. Fix: Leonardo authors it in his own commit. His write scope covers it, and it is not a charter file, so F12′ is unaffected. Also name the seat that deletes the stub at 17.0.0; the guide will be Ada's by then.

**§ 10.** I agree that `install-doc.test.ts` is not a registered instrument. It appears in no row's `checks` and is not in `in-lane-guards.json`. `console-fail-root-lanes` covers "every root-lane test file", but it does not reach this file: `scripts/jest.config.js` loads no console-fail setup. Nothing goes to Peter. One gap: the `law-ratified` line covers only the application PR, but the PRs for Items 7 and 8 also carry LAW lines, the new file's line among them. Fix: name those PRs in the line. *Unverified*: the governance-examples digest, which I did not reproduce. The not-in-scope form does not require one.

**§ 13.** The transcription is byte-identical to `peter-895-forks.md` (sha256 matches, same order). But the F-8 line at 19:58:02 contains a "Narrow means: …" paragraph that is not marked as text Peter saw or as the orchestrator's gloss. "What the rulings decide" rests on it for two limbs: Ada's generate/validate consult, and the MCP query reference staying. Fix: the orchestrator says which it is. If Peter did not see it, mark it as gloss and list those two limbs as new text for his ratification read.

**§ 3.2.** The counts are right. There are 84 files at all three SHAs, and the map divides them exactly, with nothing missing and nothing counted twice. That gives 27/32/19/3 listed and 4 unlisted. The 80 new entries are right too: Lina's file is the only governance entry already listed.

**F-13–F-15.**
- **F-13** is a recommendation, since no seat holds (b). What it leaves out: choosing (b) breaks Ada's condition for F-4 and reopens MIG's placement. Fix: say so.
- **F-14** is a real fork, but "later" has no record. A retitle has no EXECUTION clause and corrects no falsehood (the description is already DTCG-only), so it is LAW and Peter's to rule, not "her call". Fix: (a) files an Ada-owned record with a trigger.
- **F-15** is not a fork. "Reactive only" binds Leonardo too, so its counter-argument ("his call") contradicts its own ground. Fix: drop it, and name a missed query as the trigger for an alias.

**Additions beyond Peter's words.**
- **The § "Platforms" consults** fall inside F-1 (A) and F-8's "consults by section", on condition that Kenya, Data and Sparky confirm this round. A seat that declines is dropped.
- **The stub, its `tag:v17.0.0` record and its 17.0.0 LAW deletion** go beyond F-8's four points. They need no separate ruling, but mark them as an addition, as Items 4–6 are, and name them in the ratification ask.

**Can ratify with the fixes above**: none of them changes a ruling. Fixes 1, 2 and 5 stop a falsehood or a rule-9 finding from shipping.

#### [ADA R5]

Read at `8b61a23ad`, sources at `ff0d3ff67`. Every premise below is *verified* by reading the file at that commit unless it is marked *unverified*.

**1. Site 13** is sound. Deleting L31–157 leaves L29's `---` and then L158. The token lines MIG has (L106–130) are all in MRM L86–108 except L124's last two sentences, and line 7 carries those.

**Site 14 (g)**. The parenthetical "(higher-contrast, accessibility-compliant)" is not borne out by the code. In `ColorTokens.ts` most primitives have `wcag` equal to `base`. Where they differ, `wcag` is lighter in both modes (for example `rgba(58, 58, 69, 1)` → `rgba(82, 82, 92, 1)`), which lowers the contrast on a light surface. "Compliant" also implies that `base` is not, which goes against Core Goals' WCAG 2.1 AA. **Fix**: carry the line as "Each mode carries a `base` and a `wcag` value, both colours, not contrast ratios." The `TokenRefResolver` sentence is true as written: L111 returns the chased value as it is. A second point, which is optional: L104's "for theme-varying tokens" is too narrow. The resolver bundles any token that chases to a colour primitive (L98, L111), and the live server returns the bundle for `gray300`. **Fix** in the same hunk: "for a colour token".

**2. F-13**: I agree with the recommendation, no. The live application MCP here serves `oklch(…)` for `gray300`, while `ColorTokens.ts` holds `rgba` at both `ff0d3ff67` and `origin/main`. The cause is *unverified*, but a concrete value has already drifted. **F-14**: this is Peter's call, not mine, because his F-4 item 3 held renames. Under (a), file a record owned by Ada with `**Trigger**: tag:v17.0.0`, so the retitle does not linger.

**3. Site 17** misses two pointers in text that stays with me. Neither is in the walkthrough span, so site 20's guard catches neither:
- L445 `(see "Product Tokens")`. **Fix**: change it to `(see product-screen-spec-guide § "Product Tokens")`.
- L487 `(see "Specifying screens (Product MCP)" below)`. This pointer dangles, and "below" becomes false. **Fix**: change it to `(see product-screen-spec-guide § "Specifying screens (Product MCP)")`.

**Site 16**: L758, in the moved Generation paragraph, says `(§ Platforms)`, and that resolves to nothing in the new doc. **Fix**: allow one named exception to byte-for-byte, `(designerpunk-integration-guide § "Platforms")`. The same sentence's "a theme type `generate` does not emit" is false. The guide's own § "Platforms" says `generate` writes `DesignerPunkTheme` and `LocalDPTheme`, and `SwiftEmitter.ts` L58 extends `DesignerPunkTheme`. **Fix**: add it to § 8's CORRECTION list. The record I owe for § 8's guide items has not been filed yet. I file it when briefed.

**Sites 18 and 20** are sound. Site 20's new form gets the rewritten pointers checked, which today's rule would skip.

**4. Consult scope**: I need the whole of § "Product Tokens" except the YAML example's fields:
- the opening definition, which is Token Governance's definition of a system token;
- Configuration, because `productTokens` sits in `defineConfig`, which is in my scope;
- Generation and Validation;
- the MCP-query line, whose "resolved system token values" is the same resolver claim as site 14 (g).

This goes beyond Peter's "generate/validate lines", so it needs his word. Surviving counter-argument: every edit Leonardo makes to that section becomes a two-seat change. The section is 45 lines and is rarely edited.

**Can ratify with the fixes above.** The three pointer fixes keep Item 8's move from leaving dangling references. The wording fix to site 14 (g) keeps an unsupported claim out of MRM.

#### [LINA R5]

**Premises.** All *verified* at `8b61a23ad`, whose `governance/` and `application-mcp-server/src/` equal `ff0d3ff67`'s. `QueryEngine.ts` L279 and L299 are the `platform` filter. L289 filters only the component map; patterns are in a separate map, reached only by `getPattern`.

**1. Site 14 (e).** Correct, against MIG and the code. `purpose` is a substring filter, so it is rightly left out. No fix.

**2. Site 14 (f).** The text is true, but the pointer misreads once applied. After the insert, the `platform` bullet (L83) is the third of six, not "the bullet before last". The bullet before last is the new "Covers components only" bullet, which the pointer does not claim. **Fix**: ``with the bullet above it, and `platform` in the `ApplicationSummary` bullet``.

**3. Site 15.** Correct. But Item 8 makes L283 false: it describes its target as holding "Product MCP setup", and that setup moves to Leonardo's doc. **Fix**: in § 8 and Item 7's "Not in this item", my CORRECTION bullet adds "and L283's 'Product MCP setup'". Same PR as the dead path.

**4. Sites 13 (a) and 14 (a)** send readers to my guide for "each tool's parameters". There, `find_components` (L130–152) has no `keyword`, `context` or `limit` parameter. It gives the return type as `ComponentCatalogEntry[]` (the code returns `ApplicationSummary`) and claims a purpose ranking the filter does not do. I will open that CORRECTION before Item 7's PR merges, so the new pointers do not land on a stale contract. § 8 records the sequence; no other text changes.

**5. § 8 dropped one of my named CORRECTIONs.** My cross-read named the Integration Guide's L1021 `find_components({ context, purpose, platform })`, which has no `keyword`. **Fix**: add it to the Integration Guide bullet: Ada's, with Lina consulted, referent `application-mcp-server/src/index.ts` L111.

**6. My consults in § 3.5.** Both are right as far as they go. I ask for two additions; Peter decides:
- **New doc**: the `_componentGaps` paragraph in § "Writing Screen Specs" (guide L815). It restates the gap-detection fact (L684) I am consulted on; a hunk to one alone could make them disagree.
- **Integration Guide**: § "Walkthrough: See DesignerPunk working", in its "What the agent does" and "How you know it worked" bullets. They give `find_components({ context: "forms" })` and name `Input-Text-Base` and `Button-CTA` as results; no seat is consulted on them. Both come back from the live index today.

**Can ratify with the fixes above.** Finding 2 is a wrong pointer that would be applied verbatim, and finding 5 drops a CORRECTION the record should carry. Findings 3, 4 and 6 change no ruling.

#### [LEONARDO R5]

Read at `8b61a23ad` (the ballot) and `ff0d3ff67` (the files it cites), by `git show`. No commits. *Verified* means read or scripted at those SHAs.

**Q1. Site 16 and site 17 (f).**
- Filename and id: confirmed, `product-screen-spec-guide`. It is kebab-case (Convention 3), and `name:` slugs to the id (Convention 1). The metadata form is confirmed too.
- **Site 16, the opening paragraph.** It places setup in § "Walkthrough: Specify your first screen", but setup is in the install region. Fix, in my wording: "This guide is the screen-specification reference for a product repo: the format the Product MCP reads, and the tools that read it. Setting up the repo is the install region of [DesignerPunk Integration Guide](designerpunk-integration-guide), and a first screen is its § "Walkthrough: Specify your first screen"." The pointer stays as it is. `**Purpose**:` gains "the Product MCP's tools and the governance gradient", to match `description:`.
- **Site 16, a pointer the byte-for-byte move breaks.** *Verified*: guide L758 (moved; § "Product Tokens", **Generation**) says "(§ Platforms)". `## Platforms` (L114) stays in the guide. `walkthroughPointerViolations` scans only the walkthrough span (test L703–719), so nothing catches the break. Fix: site 16 makes one exception in the text, `(§ Platforms)` → `(designerpunk-integration-guide § "Platforms")`, under the moved pointer, with Ada consulted because the paragraph is hers. I grepped the moved text by script for every heading that stays in the guide and found no other.
- Site 17 (f): confirmed.

**Q2. Site 19.** The new text is true: the tree, with flows and verticals, moves with the section (*verified*). I re-confirm its substance. **The signing act it names is wrong.** *Verified*: the overlay pin `sha256:3bfa452c…` equals the canonical unit's `canonicalHash` on both my sheets (confirmations L129, signatures L178), and `derive.ts` L196 checks each pin against its canonical unit. Editing the overlay body moves only `renderedHash`. Fix site 19, Item 8 "Who, and when" and § 6 to say: the pin does not move, no re-confirmation is owed, and I **re-sign**. The precedent is the "only `renderedHash` moved" shape (signatures L97), not confirmations L65.

**Q3. The removal record.** `tag:v17.0.0` fires only after 17.0.0 has shipped, so the record can lapse but never prompts the deletion in time. *Verified*: `issues-owned.sh` prints nothing for it until the tag exists. Fix: use `release:17.0.0:phase-1`, which prints `due:17.0.0` and is read at that release's walk. The record also names Ada as consulted, because the stub is in her guide.
**F-15**: I accept the recommendation. Both terms are already in the title or a heading, and the convention binds me too.

**Q4.** Leaving out the merge of the example queries with the table is acceptable. A byte-for-byte move can be checked. Leaving out a charter route is also acceptable: after site 19, the consumer charter's Step 3 names `product-screen-spec-guide` directly, and in this repo there is no `product/`. I need nothing added.

**Can ratify with the fixes above.** None of them changes what Peter approved. The site 19 fix corrects which signing act is owed.

#### [KENYA R5]
- **Confirm the § "Platforms" consult on the Integration Guide, scoped to § "iOS" and the Native status note's iOS lines (§ 3.5).** I am the seat that can falsify an iOS fact there: the 18.0 deployment target, the `DesignerPunkTheme` extension for product tokens, and the pinned-error wording.
- *Verified* (read at `8b61a23ad`): site 17 (a)–(h) edits only L343–351 in the walkthrough, the L421 `## Reference` intro, the L673–982 block, § "Product MCP" and `Last Reviewed`. It does not touch § "Platforms" (`### iOS`, L168 onward) or § "Walkthrough: Build for iOS or Android" (L415), so Item 8 changes nothing I ship and the consult owes me no hunk today. The consult covers later hunks.
- *Verified*: the iOS section's one product-token line (the `ProductTokens.ios.swift` extension on `DesignerPunkTheme`) stays in the Integration Guide. Leonardo's new doc takes the screen-spec block and the Product MCP table. If a later edit moves that line to the new doc, I would want to see the hunk, because I would have to check the iOS claim there.
- Nothing is wrong or unclear to me in Items 7 and 8. I did not read the whole ballot beyond § 3.5, § 12 and site 17.

**Can ratify as drafted.** The consult line fits my seat and site 17 leaves my section unchanged.

#### [DATA R5]
- **Confirm.** I accept the § "Platforms" § "Android" consult on the Integration Guide (§ 3.5). *Verified* at `8b61a23ad`: Item 8 moves only L673–982 and L1056–1073 and edits L343, L349, L350, L421 and the stub (site 17). Android's § "Platforms" § "Android" (L181 onward: the `DesignTokens.android.kt` lines, `LocalDPTheme`, the reserved Kotlin packages) is untouched, so nothing I ship changes. I read the consult as owed only for a hunk inside § "Android" and not for the guide as a whole, as § 3.5 says ("Where a consult names sections, a hunk outside them owes none").

**can ratify as drafted** for my part: no Android text is in any moved or re-pointed hunk.

#### [SPARKY R5]

- **Confirm.** I accept the § "Platforms" § "Web" section consult on the Integration Guide (§ 3.5), as Ada's and Thurgood's naming has it. I have no charter claim on the file. Treat the consult as a read of the Web section when someone edits it.
- **Premise *verified* (read at `8b61a23ad`).** Site 17 does not touch § "Web". The section is L118–168 of the guide, and a grep of it for screen, product, "Writing Screen Specs", "UI Tree", "One-off" and "Governance Gradient" finds only "Web products are supported." (L124). None of the moved text (L673–982, L1056–1073) is cited from it, and none of the stub or pointer rewrites (a)–(g) lands in it. Nothing I ship changes.

**Can ratify as drafted.** The Web section is outside every Item 8 hunk, so my consult costs nothing now and applies only to later edits.

#### [THURGOOD R5] — author incorporation, 2026-11-28T21:56:06Z

Every premise below was re-checked at `ff0d3ff67` unless it says otherwise.

**Fixes adopted** (none changes a ruling):
- **L445 and L487** (Stacy 1, Ada 3): site 17 (i) re-points both. Item 8 now counts five guide lines plus PTG L60. Verified: L445 reads `(see "Product Tokens")`, L487 `(see "Specifying screens (Product MCP)" below)`.
- **L758's `(§ Platforms)`** (Stacy 2, Ada 3, Leonardo Q1): site 16 names it as the one exception to byte for byte, Ada consulted. Verified: `## Platforms` is L114 and stays.
- **Site 14 (f)** (Lina 2, Stacy 3): the pointer now reads "with the bullet above it, and `platform` in the `ApplicationSummary` bullet", Lina's wording.
- **Site 14 (g) and carried line 7** (Ada 1, Stacy 4): "(higher-contrast, accessibility-compliant)" is not carried; the line reads "both colors, not contrast ratios". The author judged the spelling: "colors", to match MRM. Ada's L104 wording is site 14 (g2), marked optional and named in the ratification ask.
- **Site 19, Item 8 and § 6** (Leonardo Q2): no re-confirmation is owed; Leonardo re-signs, on the `signatures/leonardo.md` L97 precedent. Verified: the pin `3bfa452c…` equals `canonicalHash` at `confirmations/leonardo.md` L129 and `signatures/leonardo.md` L178.
- **Site 16** (Leonardo Q1): his opening paragraph and `**Purpose**:` wording, committed with credit. Filename, id and metadata confirmed.
- **§ 8** (Lina 3, 4 and 5, Ada 3): Lina's L283 "Product MCP setup", her fuller `find_components` list and her sequencing (she opens her CORRECTION before Item 7's PR merges, also in Item 7's "Not in this item"); the guide's `find_components` row, with its owner (Ada) and referent. Lina cites it as L1021; at `ff0d3ff67` it is L1022, and the ballot says so. Ada's L758 "a theme type `generate` does not emit": its owner after the move is Leonardo, with Ada consulted as the referent's owner; that is the author's judgment of ownership, since the line moves.
- **§ 10** (Stacy, § 10): the `law-ratified` line now names the Item 7 and Item 8 PRs. Stacy agrees `install-doc.test.ts` is not a registered instrument, so nothing goes to Peter there. She did not reproduce the governance-examples digest; the not-in-scope form does not require it.
- **Site 21 and README rule 9** (Stacy 5, Leonardo Q3): Leonardo authors the removal record in his own commit, with `release:17.0.0:phase-1` and Ada consulted. Ada deletes the stub at that release, as a PRE-DECLARED EXECUTION this item names (R4 called the deletion LAW, which was wrong once the ballot names the edit), with Leonardo consulted.
- **The addition** (Stacy, "Additions"): the stub, its record and its deletion are marked as an addition beyond F-8's four points and named in the ratification ask. The § "Platforms" consults are inside F-1 (A) and F-8, now that Kenya, Data and Sparky confirmed.
- **§ 13** (Stacy, § 13): the orchestrator's correction is carried, and the sha256 updated. The two limbs Stacy flagged rest on lines Peter saw at 19:47:53Z, so they are not new text for his ratification read.

**Fork forms** (the drafter's call, each on Stacy R5):
- **F-13** becomes a recommendation: no seat holds the other option, and taking it would break Ada's F-4 condition.
- **F-14** stays a fork, now stated as LAW and Peter's. Its option (a) files an Ada-owned record. Ada offered `tag:v17.0.0`; Leonardo's reasoning about `tag:` tokens applies to it too. The trigger is the owner's, so both are carried.
- **F-15** is not a fork: Convention 4 binds Leonardo, who accepts. A missed query triggers an alias.

**New forks** (beyond Peter's words, so written as forks, not folded in): **F-16**, Ada's wider Product Tokens consult; **F-17**, Lina's two consult additions and Kenya's Native status lines. Kenya's confirmation scopes her consult to § "iOS" and the Native status note's iOS lines. The note sits under § "Android" (L194), so that part goes beyond § 3.5; the author carries it as F-17 (c) rather than reading it into her confirmation.

**Confirmations** (Kenya, Data, Sparky): each confirms its § "Platforms" consult. Each verified that Item 8 leaves its section untouched, so no hunk is owed to it today. Data reads his consult as owed only for hunks inside § "Android", which is § 3.5's rule.

### Round 5 — the R6 owner reads on F-14, F-16 and F-17 (read at `32cbfaf26`), spliced byte for byte

The orchestrator asked the owners and the consulted seats about the R5 forks before putting them to Peter. Kenya and Ada answered on the R5 head. Leonardo answered on F-16, and on F-17 (a), whose doc is his. Ada answered on F-17 (b) and (c), whose doc is hers. Four entries are spliced below byte for byte from their files in the orchestrator's folder, each under its own `####` heading. The fifth, `ada-895-f17-owner.md`, opens with an H1, so it is quoted byte for byte as a blockquote under a heading the author added, as in Round 3. Each file is named with the first 16 hex digits of its sha256.

Files: `kenya-895-r6.md` `c170573a98e197d9…`; `ada-895-r6.md` `1d05ffd5994d64ad…`; `leonardo-895-f16.md` `0eba213ea6ece4ac…`; `leonardo-895-f17-owner.md` `83e47226f1f99a48…`; `ada-895-f17-owner.md` `1231b52ba6845408…`.

#### [KENYA R6]

**Yes to F-17 (c).** I read the note on `main` (L194 onward, *verified*). Its three "iOS:" bullets carry facts only my seat can falsify. Those facts are the 18.0 target, the pinned-error list in `harness/expected/harness-ios-components.tsv` and "themed is compile evidence only". The bullets were written in my words at Spec 129 task 18.3. § "iOS" also points readers to this note, so a hunk to one bullet without the other could leave them disagreeing. Scope: the three "iOS:" bullets and the Swift half of the "build Swift and Kotlin" bullet. Not the Android bullets or the planned-work list.

#### [ADA R6]

Ballot read at `32cbfaf26` (*verified*).

**(1) F-14: `**Trigger**: release:17.0.0:phase-1`.** I am withdrawing `tag:v17.0.0`. Leonardo is right. `scripts/issues-owned.sh` L326–330 (*verified*) prints `due:17.0.0` for a `release:` token. It prints nothing for a `tag:` token until the tag exists, and by then the record has lapsed. The retitle should be raised at that walk, and in the same walk I delete the guide's stub (site 21). Both are edits of mine to a guide at the same release, so one walk reads them together.

**(2) L758: keep Thurgood's assignment.** Leonardo authors the CORRECTION after the move, and I am consulted. If I fixed it before Item 8 merges, I would change the bytes that site 16 moves "byte for byte with two exceptions". That would make the spec stale or need a third exception. My record carries the line until the move. The truth is verified: `SwiftEmitter.ts` L57 extends the theme type, and `KotlinEmitter.ts` L18 reads `LocalDPTheme`. Suggested wording: "…and, for a theme-varying `ref`, the generated theme (`DesignerPunkTheme` on iOS, `LocalDPTheme` on Android)."

#### [LEONARDO R6]

*Verified: F-16 at `32cbfaf26` (L386–L392); § "Product Tokens" at guide L721–L766 on `main`.*

**I accept in part.** Every part Ada names states a fact she owns: the system-token definition, the `defineConfig` key, and `generate`/`validate`. Her R5 also found that the claim "a theme type `generate` does not emit" is false in Generation, which shows these lines drift away from her code. A hunk to any of them already owes her a consult as the referent's owner, so widening it costs nothing.

**The one part I limit: the MCP-query line.** Ada is consulted only on its clause "resolved system token values". The `get_product_tokens` call is a Product MCP tool that I consume and document, and its code is in no seat's write scope.

**Final**: accept, except that the MCP-query line is limited to its resolver clause. **Surviving counter-argument**: apart from the YAML example and the Governance pointer, every line needs Ada, so I own the section only in name.

#### [LEONARDO R-F17 (a)]

**Answer: accept with a limit.**

**Limit**: Lina is consulted on the `_componentGaps` paragraph's claims about what the gap check reads and returns: matched against `component-meta.yaml` plus product one-offs, and the `not-found` issue type and the UI tree path in each gap. The consult does not reach my guidance on what to do with a gap (typo, old name, one-off), which is screen-spec craft and stays mine.

**Why**: the paragraph restates the gap-detection fact (L684) that Lina is already consulted on, and she can falsify it where I cannot. A two-seat hunk is cheap here because the paragraph is short.

**Premises**:
- *Verified*: `governance/DesignerPunk-Integration-Guide.md` on `main` (35456bdbc) has the paragraph at L815 and the detection fact at L684. The Item 8 guide `product-screen-spec-guide.md` is not on `main` yet, so the line numbers are the pre-move ones.
- *Unverified*: whether the paragraph's text survives the move unchanged.

#### Ada, F-17 owner read (`ada-895-f17-owner.md`), quoted byte for byte

> # Ada: #895 F-17 owner read, items (b) and (c)
>
> **(b) Accept.** Lina's premise is *verified* (`lina-895-r5.md` items 4 and 6): the walkthrough bullets give `find_components({ context: "forms" })` and name results that only the live index can falsify. I own the walkthrough, and no seat is consulted on those bullets now.
>
> **(c) Accept with a limit.** Kenya's consult covers the three "iOS:" bullets and the Swift half of the "build Swift and Kotlin" bullet, as `kenya-895-r6.md` scopes it. The limit: the consult adds no veto over the Android bullets, the planned-work list or Data's lines. Kenya's premise is *verified* in her R6 (L194 on `main`). I did not re-read L194 myself, so for me it is *unverified*.
>
> **Surviving cost**: each consult makes more hunks two-seat changes. The note is rarely edited.

#### [THURGOOD R6] — author incorporation, 2026-11-29T15:25:00Z

Peter ruled every open fork on 2026-11-29 (§ 13). His words are carried there verbatim, from the orchestrator's record. Each is applied as he was asked it, with the owner's limit where the question carried one, and no further.

**The rulings applied**:
- **F-14 (b)**: the retitle is LAW in Item 7's PR, and Ada authors the hunk (site 13 (d)). No retitle record is owed, so **Ada R6 point (1) is moot**: it chose that record's trigger. It stays above as her position. Peter added the reference sweep, and historical records stay as written. The sweep is in Item 7, "The retitle and the reference sweep", and in site 13 (e)–(h) and site 14 (a), with who authors each hunk and who is consulted on it.
  - The four link texts are in Ada's docs. *Verified*: each file is in her § 3.3 table, and each line reads `[MCP Integration Guide](mcp-integration-guide)` at `ff0d3ff67`, the same as the census's `35456bdbc`.
  - The census's "prose to read" was read. MCP-Evolution-Roadmap L171 becomes false when Item 7 moves the bundle text, so it is in the sweep (site 13 (f)), in the author's own doc. classification-map L284 and L559 are dated sweep dispositions that name the filename, and they stay.
  - `scripts/governance-examples/check.ts` names MIG at L104, not the census's L102. It is keyed by filename either way.
  - The `aliases:` line is read and stays. The `find_docs` "mcp" check is site 13 (h). Its baseline, MIG ranked third with `title:mcp`, was read in the live index on 2026-11-29.
  - Site 14 (a)'s link text uses the new title.
- **F-16 (a)**, with Leonardo's limit: § 3.5.
- **F-17**, all three, each with its owner's limit: § 3.5 and § 7.
- **The transition stub (a)**: marked ruled at Item 8, site 17 (f) and site 21. The text is as written.
- **Site 14 (g2) (a)**: a regular sub-site. One fix the ruling needs but does not change: (g)'s pointer is a `moved` pointer, and (g2) amends words that were already on L104. So (g2) carries its own `amended` pointer, as README § "Conventions" requires for changed text.

**Ada R6 point (2), L758**: the author's assignment stands. Leonardo authors the CORRECTION after the move, and Ada is consulted. Ada's suggested wording is carried as its text in § 8, with her referents. *Verified* at `32cbfaf26`: `SwiftEmitter.ts` L57 is `public extension ${themeName} {`, and L18 sets `themeName` to `DesignerPunkTheme`. `KotlinEmitter.ts` L18 is `const localTheme = 'LocalDPTheme'`.

**The confirmations**: Kenya R6 scopes F-17 (c) exactly as Ada's limit does. Ada does not re-read L194 herself and marks it unverified for her. The author read the note at `32cbfaf26`. It opens at L194. Then come the three iOS bullets (L197–199; the third begins `iOS "themed"`), the two "Android:" bullets (L200–201), the "build Swift and Kotlin" bullet (L202), and the planned-work list (L204 onward).

**Placed without a ruling, so named here**:
- **The retitle's words.** Peter ruled that the doc is retitled, not what it is called. The ballot has to give exact text, so the author drafts "DTCG Token Consumption Guide" (`name: DTCG-Token-Consumption-Guide`), from the doc's own aliases and Purpose line. Ada authors the hunk, so she confirms these words or gives her own before Peter ratifies (site 13 (d)).
- **The straggler grep** (site 13 (g)) and **the `check:id-uniqueness` run** (§ 10). The author adds them so the sweep is complete. Each is a check, not an edit.

### Round 6 — Ada's confirmation of the retitle's words (read at `8a88576aa`), spliced byte for byte

The orchestrator asked Ada to confirm or replace the author's draft at site 13 (d). Her entry is spliced below byte for byte from `ada-895-retitle.md` in the orchestrator's folder, sha256 `48224971b5ac9d3e…` (first 16 hex digits).

#### [ADA R7]
- **Confirm** site 13 (d)/(e): title `DTCG Token Consumption Guide`, `name: DTCG-Token-Consumption-Guide`, `description: DTCG token consumption guide —`. Why: it names the doc's real job (reading the DTCG file), leads with "DTCG" like the aliases, and "Token Consumption" separates it from "DTCG Integration Guide" (export and format) by its second words, not only its first. Residual: both are "DTCG … Guide", so a `find_docs` query for "dtcg" ranks both; the (h) rank check reports that, and the description's retained "MCP server resources" keeps "mcp" queries finding it. Site 14 (a) uses the same link text.

#### [THURGOOD R7] — author incorporation

- Site 13 (d)'s words stand: title `DTCG Token Consumption Guide`, `name: DTCG-Token-Consumption-Guide`, `description: DTCG token consumption guide —`. Ada confirmed them, so "owed before ratification" is closed (§ 13, header, § 11).
- Her residual is carried into site 13 (h), which now also pastes the "dtcg" ranking, and into § 11 residual 6. No wording changed beyond that. No fork is open.

## 13. Rulings (Peter)

**Source.** Peter's answers to F-1 to F-12, received 2026-11-28, and to F-14, F-16, F-17, the transition stub and site 14 (g2), received 2026-11-29. All were received in the orchestrator's session, and each carries the orchestrator's `date -u` time at receipt. They are carried below exactly as the orchestrator's record `consults-2026-11-27/answers-865-866/peter-895-forks.md` writes them, line for line and in the order received. The record's sha256 is `ec20116ea57fe3e15201eb85dab5af837d5cd7af167f2ca0827f2e9132144bf8`, as it stands after its ratification section was added. Before that it was `f6b13d34…`; at R5 it was `6c42ba85…`, and at R4 `69bf9b8e…`. Each `##` heading in the record is set as `####` here, so it sits inside this section. Nothing else differs. Wherever an answer is not a bare letter, the orchestrator's text it responds to is carried too. Text in that record that is not Peter's is the orchestrator's framing or reading, as the record marks it. Recorded at `[THURGOOD R4]`; the correction carried at `[THURGOOD R5]`; the 2026-11-29 rulings carried at `[THURGOOD R6]`; the ratification carried at the Status commit.

**Read the F-8 line at 19:58:02Z with the correction at the end.** Its "Narrow means: …" paragraph is the orchestrator's paraphrase, not text Peter saw word for word (Stacy R5 asked; the orchestrator's correction answers). The text Peter answered "As recommended" to is the orchestrator's message of 2026-11-28T19:47:53Z, whose relevant lines the correction quotes verbatim. The two limbs Stacy flagged rest on those lines: Ada's consult ("with Ada consulted on the `generate` and `validate` lines") and the query reference staying ("the MCP query reference stays until every tool it lists has a home in an owner's doc"). The line ranges and the doc name are the drafter's detail, as the correction says.


- F-1: received 2026-11-28T19:07:39Z — "(A), keep consults in the ballot"
- F-2: received 2026-11-28T19:09:52Z — "(A)"
- F-3: received 2026-11-28T19:11:23Z — "(A)"
- F-4: received 2026-11-28T19:21:51Z — "Yes, run the consult, please". This answers the orchestrator's proposal, quoted here: "On F-4 I'd record it like this: component-mcp-query-guide → Lina, with its consults. You agreed with that part. MCP-Integration-Guide → Ada, provided the split happens first. If that works for you, I'll run the consult and we can move on to F-5." Earlier in the same exchange Peter wrote: "(A) seems at least half-correct … The Component-MCP-query-guide assignment seems right, but I don't see the logic of the MCP Integration Guide going to Ada." He also asked: "So why use the ballot? What makes it more complicated than splitting the doc, updating the MCPs and agent prompts?"
- F-5: received 2026-11-28T19:26:34Z — quoting the orchestrator's "(A) with Stacy's condition", Peter wrote: "Approved"
- F-6: received 2026-11-28T19:27:12Z — "(A)"
- F-7: received 2026-11-28T19:28:46Z — "(A)"
- F-7 (confirmation): received 2026-11-28T19:28:49Z — quoting the orchestrator's "(A) with Stacy's consult", Peter wrote: "Agreed."
- F-4 follow-up (Item 7): received 2026-11-28T19:36:04Z — "Yes to Item 7. Provide cross-linking if you think that'd be appropriate." Next line in the same message: "I'm still not quite sure what to make of F-8. Why Ada?"
- F-8: received 2026-11-28T19:40:09Z — Peter asked "Should we consider breaking this one up, too? Honest thoughts?", then "Let's run the consult first, please." F-8 is NOT yet ruled.
- F-9: received 2026-11-28T19:43:26Z — "(A) for all four"
- F-9 (revised; supersedes the line above): received 2026-11-28T19:43:43Z — "(A) but Process-Orchestration-Model-Selection to Thurgood"
- F-10: received 2026-11-28T19:44:36Z — "(A)"
- F-11: received 2026-11-28T19:46:49Z — "(A)". The options were lettered (a)/(b)/(c); read as (a), the recommendation.
- F-8: received 2026-11-28T19:58:02Z — "As recommended". The orchestrator's recommendation, quoted: "1. Re-rule PR-1 to allow the split. 2. Choose the narrow split. 3. Put Product Tokens in Leonardo's doc. 4. Ship it as Item 8 in #895." Narrow means: only Leonardo's product and screen-spec block, plus the Product MCP table, moves to a new doc Leonardo owns; everything else stays in the guide under Ada, with consults by section. The MCP query reference stays until every tool it lists has a home in an owner's doc. Product Tokens goes in Leonardo's doc, with Ada consulted on the generate/validate lines. Once the split is ruled, Ada owns the guide. PR-1 is re-ruled: Peter, 2026-10-03, "one document, with a marked install region".
- F-12: received 2026-11-28T21:24:46Z — "(A)". The options were lettered (a)/(b)/(c); read as (a), the recommendation, quoted: "(a) Recommended: Thurgood checks it on his monthly health walk. Move to an automatic check (c) later if the monthly read finds real problems."

All twelve forks are now answered. Peter has ruled on the forks and approved Items 7 and 8 in principle. He has not yet seen or ratified the drafted text of Items 7 and 8, or the ballot as a whole.

#### Correction to the F-8 entry above (orchestrator, 2026-11-28, after Stacy's R5 question)

In the F-8 entry, the paragraph "Narrow means: …" is the orchestrator's paraphrase. It is not text Peter saw word for word. Every point in it does rest on text Peter saw, in the message he answered with "As recommended": the orchestrator's message of 2026-11-28T19:47:53Z (from the session transcript). The relevant lines from that message, verbatim:

- "**Narrow** moves only Leonardo's product and screen-spec block, plus the Product MCP table, into a new doc he owns. Everything else stays in the guide under Ada, with consults by section."
- "**Either way:** the MCP query reference stays until every tool it lists has a home in an owner's doc. Six tools appear nowhere else."
- "**3. Where Product Tokens goes.** Every seat can live with **Leonardo's new doc**, with Ada consulted on the `generate` and `validate` lines."
- "**4. Vehicle.** All four want the split to go into #895 as Item 8. That means one charter edit and one signing round, not two. Once the split is ruled, Ada owns the guide."
- "**1. Re-rule PR-1.** On 2026-10-03 you ruled \"one document, with a marked install region\". Splitting the guide reverses that ruling, so the decision needs to name PR-1."

The line ranges "L673–982" and the doc name are not in that message. They are the drafter's detail.

#### F-14 (ratification batch): Peter's ruling (verbatim)

The orchestrator asked: rename MCP-Integration-Guide (its `name:`, H1 and the start of its `description:`; filename and id kept) (a) at 17.0.0, with an Ada-owned record on `release:17.0.0:phase-1`, or (b) now, in Item 7's PR, with Ada authoring the hunk?

Peter, received 2026-11-29T15:06:59Z: "(b), but we'll also want to check references, cross-links, and such to the document's name"

Reading:
- F-14 is (b). The retitle is LAW under #895, in Item 7's PR, with Ada authoring the hunk. No Ada record on `release:17.0.0:phase-1` is needed for the retitle; the stub's removal record (site 21) stands.
- Added by Peter: Item 7's PR sweeps references to the doc's name.
- The orchestrator's census at `main` `35456bdbc` (`git grep` for the name and the id):
  - **Link texts naming the title**, which change:
    - `governance/DTCG-Integration-Guide.md` L600
    - `governance/Rosetta-System-Architecture.md` L631
    - `governance/Token-Quick-Reference.md` L403
    - `governance/Transformer-Development-Guide.md` L490
  - **Prose to read**:
    - `governance/MCP-Evolution-Roadmap.md` L171
    - `governance/classification-map.md` L284 and L559
  - **Keyed by filename or id, unaffected**:
    - `scripts/__fixtures__/discovery-oracle.ts` L155
    - `scripts/governance-examples/check.ts` L102
    - `.kiro/sync-manifest.json`
    - the release-1 cohort fixtures
  - **Historical**, proposed to stay as written:
    - release notes 13.0.0
    - `docs/specs/**` summaries
    - `.kiro/issues/2026-10-25-token-docs-unvetted-name-hits.md`, an Ada-owned record (rule 9)
  - **To check as well**: the doc's `aliases:` line, and `find_docs` ranking after the retitle.
- **To confirm with Peter**: whether historical records stay as written. That is the orchestrator's proposal, not his words.

#### F-14 history question and F-16: Peter's rulings (verbatim)

The orchestrator asked:
1. Do historical records stay as written: the 13.0.0 release notes, old spec summaries, and Ada's record `.kiro/issues/2026-10-25-token-docs-unvetted-name-hits.md`?
2. F-16: (a) widen Ada's consult to the whole of § "Product Tokens" except the YAML example's fields, with Leonardo's limit that on the MCP-query line Ada is consulted only on its clause "resolved system token values"; or (b) keep it as ruled, on the generate and validate lines only?

Peter, received 2026-11-29T15:09:51Z:
> Re: 1, Yes.
> Re: 2, (a)

Reading:
- Item 7's reference sweep leaves historical records as written.
- F-16 is (a), with Leonardo's limit (`leonardo-895-f16.md`).

#### The transition stub and F-17: Peter's rulings (verbatim)

The orchestrator asked:
1. The transition stub (Item 8, site 17 (f) and site 21, an addition beyond F-8's four points): (a) keep a one-paragraph stub under the guide's § "Product Data Directory" until 17.0.0, with a Leonardo-owned removal record on `release:17.0.0:phase-1` and Ada deleting the stub at 17.0.0; or (b) no stub?
2. F-17: all three consult additions, with the owners' limits, or drop any?
   - (a) Lina on the `_componentGaps` paragraph. Leonardo's limit: what the check matches and returns, not what to do with a gap (`leonardo-895-f17-owner.md`).
   - (b) Lina on § "Walkthrough: See DesignerPunk working". Ada accepts (`ada-895-f17-owner.md`).
   - (c) Kenya on the Native status note. Ada's limit: the three "iOS:" bullets and the Swift half of the "build Swift and Kotlin" bullet only, with no say over the Android bullets, the planned-work list or Data's lines.

Peter, received 2026-11-29T15:14:27Z:
> Re: 1, (a)
> Re: 2, All three with the limits

#### Site 14 (g2): Peter's ruling (verbatim)

The orchestrator asked: "Your call on (g2): (a) take it, or (b) leave it?" (In MCP-Relationship-Model L104, "for theme-varying tokens" becomes "for a color token", Ada's R5 offer.)

Peter, received 2026-11-29T15:18:56Z: "(a)"

#### Ratification: Peter's words (verbatim)

The orchestrator asked: "ratify #895 as it stands at `e900049b4`, or change something first?"

Peter, received 2026-11-29T15:41:43Z: "Ratified"

Reading: #895's ballot is ratified as folded at head `e900049b4` (PR #895). Thurgood writes Peter's dated words into the Status line, which is the ratifying record. One ruling, one record: Thurgood files it.

All of #895's open forks are now ruled: F-14 (b) with the reference sweep, historical records as written; F-16 (a) with Leonardo's limit; F-17 (a), (b) and (c) with the owners' limits; the transition stub (a); site 14 (g2) (a). What remained was Peter's reading and ratification of the whole ballot, after Thurgood's fold; he ratified it (below).

**What the rulings decide** (the author's reading; each is applied in the body and marked **Ruled** in § 5):
- **F-1** (A): all six files listed to their owners with § 3.5's consults; consults stay in this ballot.
- **F-2** (A), **F-3** (A), **F-6** (A), **F-10** (A): as recommended.
- **F-4**: component-mcp-query-guide to Lina with its consults; MCP-Integration-Guide to Ada, provided the split (Item 7) happens first.
- **F-5**: (A) with Stacy's condition. **F-7**: (A) with Stacy's consult.
- **F-8**: the orchestrator's four-point recommendation of 19:47:53Z, on the verbatim lines in the correction: PR-1 re-ruled, the narrow split, Product Tokens in Leonardo's doc with Ada consulted on its `generate` and `validate` lines, the MCP query reference kept until every tool it lists has a home, shipped as Item 8; "Once the split is ruled, Ada owns the guide", with consults by section.
- **F-9**: the revised answer governs: Process-Orchestration-Model-Selection to Thurgood; the other three files unlisted.
- **F-11** and **F-12**: (A), read as (a).
- **Item 7**: approved in principle, with cross-linking at the author's judgment.
- **The unlisted set** (§ 3.4): `governance/release-management-system.md`, `governance/AI-Collaboration-Framework.md`, `governance/technology-stack.md`, `governance/a-vision-of-the-future.md`.
- **F-14**: (b). Peter, 2026-11-29T15:06:59Z: "(b), but we'll also want to check references, cross-links, and such to the document's name". MIG is retitled now, in Item 7's PR, as LAW, and Ada authors the hunk (site 13 (d)). No retitle record is filed. Peter's addition: Item 7's PR sweeps references to the doc's name (Item 7; site 13 (e)–(h); site 14 (a)).
- **The F-14 history question**: "Re: 1, Yes." (2026-11-29T15:09:51Z). The sweep leaves historical records as written: the 13.0.0 release notes, `docs/specs/**` summaries and Ada's record `.kiro/issues/2026-10-25-token-docs-unvetted-name-hits.md`.
- **F-16**: "Re: 2, (a)" (2026-11-29T15:09:51Z). Ada is consulted on the whole of § "Product Tokens" except the YAML example's fields. On the MCP-query line she is consulted only on its clause "resolved system token values" (Leonardo's limit, part of the option as asked). See § 3.5.
- **The transition stub**: "Re: 1, (a)" (2026-11-29T15:14:27Z). The stub, Leonardo's removal record on `release:17.0.0:phase-1` and Ada's deletion at 17.0.0 stand as written at site 17 (f) and site 21.
- **F-17**: "Re: 2, All three with the limits" (2026-11-29T15:14:27Z). (a) Lina is consulted on what the `_componentGaps` paragraph says the check matches and returns, not on what to do with a gap. (b) Lina is consulted on § "Walkthrough: See DesignerPunk working". (c) Kenya is consulted on the Native status note's three "iOS:" bullets and the Swift half of its "build Swift and Kotlin" bullet only. See § 3.5.
- **Site 14 (g2)**: "(a)" (2026-11-29T15:18:56Z). Taken, as a regular sub-site.

**Ratified** (Peter, 2026-11-29T15:41:43Z, "Ratified", at `e900049b4`): the ballot as a whole, which includes the text of Items 7 and 8 as folded at R6. No fork was open. No owner read was owed: Ada confirmed the retitle's words, the author's draft at site 13 (d), at `[ADA R7]` (§ 12 Round 6).
