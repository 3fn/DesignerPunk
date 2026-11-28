# Ballot Measure: each seat's owned governance docs, listed by file in its write scope, and the Ballot Measure Model text that matches

**Date**: 2026-11-28 (drafted from 2026-11-28T13:12:58Z, `date -u`; R1 folded at `[THURGOOD R2]`, 2026-11-28T13:25:04Z; Stacy R2 and the Data/Kenya cross-read folded at `[THURGOOD R3]`, 2026-11-28T13:37:34Z)
**Drafted by**: Thurgood (Civitas steward; author of the edit-kinds ballot `2026-10-18-governance-edit-kinds`, whose CORRECTION row this ballot makes decidable, and of the six-roots ballot whose by-file form it reuses).
**Status**: **DRAFT**. Nothing here is applied. A merge of this file's PR ratifies nothing; only Peter's dated words in this Status line do (`.kiro/docs/ballots/README.md` § "The Ratification Protocol").
**Read at**: `origin/main` `31e2fe535` for every line number below. The branch was re-read at `e91332d94` after #872, #893 and #894 merged; none of them touches a charter or a cited line.
**Owner**: Thurgood.
**Required reviewer**: **Stacy**, mandate: **attack the width**. She audits the governance-edit-kind read after merge, she is the census reader, and she confirms and signs every unit of the author's own charter (§ 6).
**Consulted**: Ada — confirms all six inferred entries, F-3 as recommended, adds Lina and herself as F-4 consults, F-8 to her (can live with Thurgood), and names the regenerated outputs no listing covers; Lina — confirms all eleven inferred entries, F-2 to Thurgood because the standard her tests are audited against must not sit with her pen, Product MCP code in no write scope, L386 still says "steering docs"; Leonardo — confirms Layout-Specification-Vocabulary with section consults, PHP to him though Thurgood wrote `997e9ac4a`, F-8 consult on his screen-spec sections, not § 7; Stacy — width acceptable on two conditions (register count wrong, name a reader for author-vs-list), the Process unit not decidable as written, census gains fired-records and drops render-fidelity, F-5 and F-7 to Thurgood with conditions; Data — claims no governance doc, PIG to Lina with his consult on two Android sections and the type table only, asks platform seats on PTG's two sections; Kenya — claims no governance doc, PIG consult on iOS Implementation Patterns only, needs no PTG consult, F-10 with a time bound; Sparky — claims no governance doc, loads three docs as ambient law and holds no lock, consult him on WAS's two Sparky sections, not the file
**Unit**: a standalone record-first ballot. Application edits `canonical/agents/**` and `.kiro/docs/ballots/README.md`, so **Peter merges both PRs** under the governance carve-out.
**Amends**: the `writeScope` frontmatter of `canonical/agents/{ada,lina,thurgood,leonardo}.md`; in `canonical/agents/{ada,lina,thurgood}.md`, § "The Process" and § "What This Means in Practice"; `canonical/agents/lina.md` § "In Scope" L386; `canonical/agents/thurgood.md` § "Trigger Types" (under F-12 (a)); `canonical/agents/leonardo.md` § "In Scope" (only if a file is listed to him); `.kiro/docs/ballots/README.md` § "When a governance edit needs a ballot — three kinds" (only under F-10).

> ## Conflict of interest, stated first
>
> **The author's own charter is in range, and he gains the third-largest list (15 to 18 files), including the register Stacy reads (`classification-map.md`, under F-5).** Under F-12 (a) he also gains the walk read that checks every seat's CORRECTIONs, his own included. The six-roots conditions apply: this disclosure; every file enumerated, with a source; every inferred entry confirmed by its seat (all were, at R1); Stacy attacks the width. **The author does not confirm or sign his own units**: their C1 confirmer and signer is Stacy (`canonical/operative-sets/thurgood.yaml` `confirmer: stacy`; all 119 signatures in `thurgood.dispositions.yaml` are hers). How F12′ is met is § 6.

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

A file no seat's `writeScope` lists after application is **unlisted**: the five files of F-6 and F-9 under the recommendations, plus any fork Peter leaves unplaced. The applied ballot records the set by name in § 13's rulings, so the walk read (F-12) can tell an unlisted file from an unclaimed one.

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
| `MCP-Integration-Guide.md` (F-4) | Ada | Thurgood and Lina on § "MCP Tool Contracts (Spec 121 additions)" (docs MCP tools and Application MCP tools, `find_components` among them) |
| `component-mcp-query-guide.md` (F-4) | Lina | Ada on § "Token Query Tools (Application MCP)" (L287–328); Leonardo on the "Product MCP" part (L329–482); Thurgood on the "Docs MCP" part (L483–) |
| `classification-map.md` (F-5) | Thurgood | each row's `owner`, on any hunk in that row; the row's history line says "on the owner's word" (as L904 and L956 do) |
| `signing-seat-brief.md` (F-7) | Thurgood | Stacy on any hunk describing a C1 confirm or sign act; any other seat whose act a hunk describes |
| `DesignerPunk-Integration-Guide.md` (F-8) | Ada | Thurgood on the install region (`scripts/derive-install-doc.ts` derives `docs/consumer/INSTALL.md` from it) and § "6. Your agent layer"; Leonardo on § "Walkthrough: Specify your first screen" (L328) and § "Specifying screens (Product MCP)" through § "Product MCP Example Queries" (L673–967) |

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

Leonardo's charter has no Ballot Measure Model section. If `Layout-Specification-Vocabulary.md` or `Product-Handoff-Protocol.md` (F-1) is listed to him, his § "In Scope" gains one bullet with Item 2's content (site 8), which its consumer disposition removes, because a consumer Leonardo has no `governance/` (Leonardo R1). If neither is listed, his charter is not edited.

### Item 4 — [author's addition — Peter rules, F-10] "owner" defined for `governance/*.md`

One sentence after the edit-kinds table makes the CORRECTION row's "the owner" decidable: the owner of a `governance/*.md` file is the seat whose charter `writeScope` lists it. An unlisted file has no owner and takes LAW edits only. A falsehood found in it is filed under `.kiro/issues/README.md` rule 10, with the trigger `release:next:phase-1`, or `**Class**: P0` where it meets that definition, so the next release's walk reads it as a floor-class row (the time bound is Kenya R1's; the form is README § "A CORRECTION's sweep").

### Item 5 — [added at R2 — Peter rules, F-11] regenerated outputs follow their source

A CORRECTION or EXECUTION edit to a listed file that is embedded in a charter (every `governanceAsLaw` doc, and the always-set docs) changes generated outputs: `.claude/agents/**`, `.kiro/agents/**`, `canonical/_consumer-output/**`, `canonical/_fixture-output/**` and `canonical/generated.lock`, as #872 did (Ada R1). Without a rule, Item 2 grants an edit the seat cannot complete. The rule: **the same PR may carry the outputs the regeneration command produces from that edit, none edited by hand**. `122-diff-guard` decides that they equal what the generator renders from the PR's sources, and the PR body states the lock's `outputs` hash before and after (six-roots § 3.3). The outputs are not added to any `writeScope`, because a glob would also allow a hand edit.

**A listed file that is an operative-set source** (added at R3; Stacy R2). One governance file is the `source` of an operative-set record: `governance/Component-Family-Navigation.md`, record `canonical/operative-sets/component-family-navigation.yaml`, confirmer Lina, units `#purpose`, `#key-characteristics` and `#family-overview:preamble` (verified at `e91332d94`: it is the only `governance/` source among the 17 records). A CORRECTION or EXECUTION in one of those units moves its `canonicalHash`, and the freshness sweep reds `122-diff-guard` until the confirmer re-confirms. Nothing regenerates that, and no list covers it. **The same PR carries the confirmer's re-confirmation of each moved unit**, in the confirmer's own commit, separate from the edit. That is a signing act, and signing acts need no grant (ballot `2026-10-01-signing-act-chain` M1), so this widens no scope. Lina is both the file's owner and its confirmer, so her CORRECTION there takes two commits: the edit, then her confirmation. F12′ is not in play: the doc reaches Lina's charter as a route (`lina.md` L126–129), not an embed, so the edit regenerates no `.claude/agents/lina.md`. A file added later as an operative-set source takes the same rule.

### Item 6 — [added at R2 — Peter rules, F-12] a reader for "the author is the listing seat"

The ballot makes one new fact decidable: whether a PR's EXECUTION or CORRECTION line on a `governance/*.md` file was authored by the seat whose `writeScope` lists it. At draft it named no reader (Stacy R1, W-2). Stacy's governance-edit-kind read does not compare author with list, and on Claude Code nothing enforces scope. Under F-12 (a), Thurgood's monthly walk gains one read, in § "Trigger Types" (site 12): for every PR merged since the last walk that carries an EXECUTION or CORRECTION `**Edit kind**:` line on a `governance/*.md` file, compare the body's `Agent:` field with the `writeScope` that lists the file at the merge commit; and list every `governance/*.md` file that no `writeScope` lists and § 3.4's set does not name. A mismatch, or an unclaimed file, is a walk finding on the authoring seat. It reads records, never verdicts. Stacy's charter is not edited.

## 5. Forks for Peter

Each fork has the author's recommendation, the seats' positions at R1, and the counter-argument that survives. "Consulted on X" is § 3.5.

**F-1. Six files with an owner and a second seat on named sections.** Product-Token-Governance → Ada; platform-implementation-guidelines, cross-platform-vs-platform-specific-decision-framework, Web-Authoring-Standards, Component-Development-Guide → Lina; Product-Handoff-Protocol → Leonardo. Consults as § 3.5.
- **Recommendation**: list each to its owner, with § 3.5's section consults. **Option B**: leave all six unlisted.
- **R1**: every seat named agrees with the owner of each file. On PTG, Data asks that Data, Kenya and Sparky be consulted on § "Authoring Workflow" and § "System-First Value Selection"; **Kenya declines her consult** ("I do not need a consult on edits to them"), and Sparky raises no objection and asks for none. The author adds Data, as he asked for himself, and neither Kenya nor Sparky. **Cross-read** (§ 12, `[THURGOOD R3]`): Data keeps his consult, Kenya declines hers, and each can live with the other's position; Kenya accepts the line if Peter wants all three named. PHP's source is corrected: Thurgood authored `997e9ac4a` (`070-agent-architecture/completion/task-4-completion.md` L7); it stays Leonardo's on his route and its substance.
- **Surviving counter-argument**: a consult recorded in a ballot reaches a seat only through the PR body (Data R1, Sparky R1). Sparky would put his section names in the owner's charter instead; that makes each charter sentence longer and re-hashes more units, and the author does not recommend it.

**F-2. `Test-Behavioral-Contract-Validation.md`** — both Lina's and Thurgood's charters route to it.
- **Recommendation**: Thurgood, with Lina consulted on § "Contract Type Validation Checklists". The decisive reason is Lina's (R1), and it replaces the author's: it is the standard her contract tests are audited against, so if their author held the correction pen, a CORRECTION that bends a checklist to fit the tests would be the LAW change § 8 cannot detect.
- **R1**: Lina agrees.
- **Surviving counter-argument**: its longest section (L169–449) is contract substance, which Lina knows better, and it widens the author's list.

**F-3. `Figma-Workflow-Guide.md` and `browser-distribution-guide.md`**.
- **Recommendation**: Figma to Ada (token push and the transformer), Lina consulted on § "Design Extraction Workflow" (`figma-component-generator.ts` is hers). Browser distribution to Lina (§ "Component Reference", § "Demo Pages" and custom-element troubleshooting are component surface, #488), Ada consulted on § "Token Loading" and § "Bundle Files Reference", Sparky on the loading sections.
- **R1**: Ada, Lina and Sparky agree.
- **Surviving counter-argument**: the build half of browser distribution describes Ada's `build-browser-bundles.js`; a build change and its doc fix land in two seats.

**F-4. `MCP-Integration-Guide.md` and `component-mcp-query-guide.md`**.
- **Recommendation**: MCP-Integration-Guide to Ada (loading and querying DTCG tokens), Thurgood and Lina consulted on § "MCP Tool Contracts". component-mcp-query-guide to Lina (mostly the Application MCP), Ada on its token tools, Leonardo on its Product MCP part, Thurgood on its Docs MCP part.
- **R1**: Ada and Lina agree, each adding the other's consult (folded in).
- **New gap**: `product-mcp-server/**` is in no seat's `writeScope` (Lina R1; the author's `grep` of the eight charters agrees). Its code owner is unnamed, so its doc section's consult goes to Leonardo, whose routes carry its tools (`leonardo.md` L172–184). The gap is filed in a separate records PR (§ 8).
- **Surviving counter-argument**: a guide split across three servers is where a single owner is least natural; Option B, unlisted, stays defensible.

**F-5. `classification-map.md`** — its 46 `owner:` fields are Thurgood 25, Stacy 12, Lina 5, Ada 4 (Stacy R1, W-1, verified by `grep`; the draft's "four are Ada's" left out 17 second-seat rows).
- **Recommendation**: Thurgood, the register's steward, on Stacy's condition: a hunk on a row whose `owner` is not Thurgood names that owner on `**Consulted**:`, and the row's history line says "on the owner's word". That makes the row-owner consult decidable from git, which no path can do. Most edits to the register are LAW anyway (a `check_state` move, a new row).
- **R1**: Stacy agrees, on that condition; unlisting it would stall owed census-field EXECUTION behind F-10.
- **Surviving counter-argument**: concentration. The register is what Stacy reads to audit the author's instruments, and the author already owns most of those instruments.

**F-6. `release-management-system.md`** — Ada, Stacy and Peter each own steps it describes.
- **Recommendation**: unlisted. It describes release law (`RELEASE-FLOW.md`), which is Peter-merged with no seat scope.
- **R1**: no seat commented.
- **Surviving counter-argument**: under F-10, a falsehood in it waits for the next release's walk instead of the steward's fix.

**F-7. `signing-seat-brief.md`**.
- **Recommendation**: Thurgood, with Stacy consulted on any hunk describing a C1 confirm or sign act. Stacy's decisive reason: the brief restates ratified clauses, and `verify-signing-chain` decides each act, so its author moves no verdict.
- **R1**: Stacy agrees, on that condition.
- **Surviving counter-argument**: the author is a party to the chain it explains.

**F-8. `DesignerPunk-Integration-Guide.md`**.
- **Recommendation, changed at R2**: **Ada**, with Thurgood consulted on the install region and § "6. Your agent layer", and Leonardo on his screen-spec sections (§ 3.5). The draft said Thurgood. Ada's argument (R1) decides it: most of the guide describes `init`, `generate`, `sync` and platform output, under `src/cli/**` and her pipeline, so a CLI change and its doc fix land in one seat. It also eases the concentration residual (§ 11, 3).
- **R1**: Ada's final position is Ada, and she can live with Thurgood. Leonardo said Thurgood as owner is fine, and corrected his consult sections. **These two differ only on the draft's recommendation; neither objects to the other's.**
- **Surviving counter-argument**: `scripts/derive-install-doc.ts` is Thurgood's and derives from the install region, so the region's owner and its deriving script are in two seats. The consult covers it, and a change to either still needs the other.

**F-9. The four files no record places** — `AI-Collaboration-Framework.md`, `Process-Orchestration-Model-Selection.md`, `technology-stack.md`, `a-vision-of-the-future.md`. These are Peter's to place.
- **Recommendation**: all four unlisted. AI-Collaboration-Framework is every seat's, and the values ballot drafted alongside this one edits it by LAW. Process-Orchestration-Model-Selection governs the orchestrator, who is not a seat. technology-stack states Peter's technology choices. a-vision-of-the-future is Peter's philosophy.
- **Alternative for Process-Orchestration-Model-Selection**: Thurgood, as a process-standard Civitas doc.
- **R1**: no seat commented.
- **Surviving counter-argument**: four files where an observed falsehood waits for the next release's walk (F-10). technology-stack is read by four seats' routes and is the most likely to go stale.

**F-10. Item 4, the "owner" sentence in the ballots README.**
- **Recommendation**: adopt it, with Kenya's time bound folded in (the filing takes `release:next:phase-1`, or P0).
- **Option B**: no sentence; an unlisted file's CORRECTION stays as ambiguous as today.
- **R1**: Kenya adopts it on the time bound (a preference, not a blocker); no seat objects.
- **Surviving counter-argument**: it adds a requirement (file a record instead of fixing), so it is LAW in its own right, and a falsehood in an unlisted file can mislead a reader until the next release.

**F-11. Item 5, regenerated outputs follow their source.** *(new at R2)*
- **Recommendation**: (a), the rule, with `122-diff-guard` as its decider.
- **Option (b)**: list the outputs in every seat's `writeScope`. That would allow hand edits to every seat's generated charter, so the author does not recommend it.
- **Option (c)**: no rule; practice continues as in #550 and #872.
- **R1**: Ada raised the gap and offered (a) or (b). **R2**: Stacy accepts (a) and not (b), because (b) allows hand edits of generated charters; she verified Item 5's decider (`guardedRoots()`, `generate.ts` L793–829, covers every output it names).
- **Surviving counter-argument**: `.claude/agents/<seat>.md` is on F12′'s own-charter list. A seat that later signs in a range that also carries its own CORRECTION's regeneration reds the chain. That is a sequencing hazard for lock-carrying PRs, not a defect in the rule.

**F-12. Item 6, who reads author-vs-list.** *(new at R2)*
- **Recommendation**: (a), Thurgood's monthly walk reads it (site 12).
- **Option (b)**: § 8 says the fact goes unread until a mechanical check exists, and a record charters that check.
- **Option (c)**: a limb in `law-ratified`, which is a required check. That changes an instrument's rule, so it needs its own census and ballot.
- **R1**: Stacy asks for a named reader or a plain statement, and asks that her charter not be edited. Both (a) and (b) meet that. **R2**: she accepts (a) or (b).
- **Surviving counter-argument**: under (a) the author reads the scope of every seat's CORRECTIONs, his own included, once a month, after merge. The read needs a credentialed `gh pr view`, as Stacy's does.

## 6. Signing, and F12′

`verify-signing-chain` F12′ (`tools/agent-generator/regrounding/verify-signing-chain.ts` L909–910, L1073–1082): a seat that signs in a range must not, in any commit of the range, edit `canonical/agents/<seat>.md` or `.claude/agents/<seat>.md` under its own single `Agent:` trailer.

**How this ballot meets it**:
- **Thurgood authors every charter hunk**, his own and Ada's, Lina's and Leonardo's, and every regeneration commit (`.claude/agents/**` included).
- **Thurgood signs nothing in the range.** His own units are confirmed and signed by Stacy. Stacy's charter is not edited.
- **Ada, Lina and Leonardo sign in the range and author none of their charter text.** A seat that wants different words drafts them in scratch; Thurgood commits them with credit by SHA. A seat fixes a mistaken act by redoing it in one fresh commit, never by a follow-up edit to a sheet section.
- Before the application PR opens, the author runs `verify-signing-chain --ci --base $(git merge-base origin/main HEAD) --head HEAD`.

## 7. Who is affected, and what each consult was asked

| Seat | Why affected | Asked | R1 |
|---|---|---|---|
| **Ada** | gains 23 to 27 files; § "The Process" and § "What This Means in Practice" amended | inferred entries; F-1 (PTG), F-3, F-4, F-8; Item 2's text | all confirmed; F-4 consults added; F-8 to her; Item 5's gap |
| **Lina** | gains 25 to 31 files; two practice units and In Scope L386 amended | inferred entries; F-1 to F-4; the Product MCP owner | all confirmed; F-2 reasoning; Product MCP unowned; L386 |
| **Thurgood** | author; gains 15 to 18 files; two practice units amended, and § "Trigger Types" under F-12 (a) | (author) | — |
| **Leonardo** | may gain 1 to 2 files and an In Scope bullet; loads the cross-platform framework as ambient law | Layout-Specification-Vocabulary; F-1; F-8 | Layout confirmed with consults; PHP source; F-8 sections |
| **Stacy** | required reviewer; confirms and signs the author's units | width; census; Item 2; F-1 (PHP), F-5, F-7 | width acceptable on W-1 and W-2; Process undecidable; census C-1 and C-2 |
| **Data** | loads platform-implementation-guidelines and PTG as ambient law | F-1; claims nothing | claims nothing; section consults; PTG consults |
| **Kenya** | platform facts | F-1; claims nothing | claims nothing; iOS section only; no PTG consult; F-10 time bound |
| **Sparky** | loads WAS, PTG and Contract-System-Reference as ambient law | F-1, F-3; claims nothing | claims nothing; ambient, not a lock; two WAS sections |

## 8. What this does not fix

- **A path cannot tell edit kinds apart.** Kiro's `allowedPaths` will allow a LAW-shaped edit to a listed file as readily as a CORRECTION. Edit-kind lines, `law-ratified`, `**Consulted**:` lines and Peter's merge all stay, and Stacy's post-merge governance-edit-kind read stays the only detector of a LAW change dressed as a CORRECTION. That read needs a credentialed `gh pr view`, and at 16.2.0 it left 30 bodies unread (Stacy R1).
- **Scope stays behavioral on Claude Code.** Kiro enforces the lists; CC does not. Under F-12 (a), an out-of-list CORRECTION is found at the monthly walk, after merge, not before.
- **`.kiro/steering/**` is not covered.** Identity docs keep their profile-author and confirmer model.
- **A new governance doc must name its owner in the PR that adds it** (site 9, under F-10). Nothing mechanical enforces that; under F-12 (a) the walk lists any file nobody lists or names unlisted.
- **Two gaps of the same class, outside this ballot**, are filed in a separate records PR: `.kiro/docs/ballots/**` is in no seat's write scope, though every drafting seat writes there; and `product-mcp-server/**` is in none either (Lina R1).
- **No count of `writeScope` entries is pinned** (resolved). `tools/agent-generator/__tests__/entry-tree.test.ts` L22–35 derives Lina's members from her frontmatter and anchors three existing members, `governance/component-meta-authoring-guide.md` among them, which stays. No sweep under `tools/agent-generator/sweeps/` reads `writeScope`. What binds each new entry is `consumer-profile.real.test.ts` L153–183: every `no-consumer-counterpart` row must carry a C1-correct signature.
- **#872 did not wait for this ballot.** It merged on 2026-11-28 (`fe85410e2`) as Ada's CORRECTION, on § 2.2's footing.

## 9. Edit sites (applied after ratification, exactly as ruled)

Each site's file list follows the rulings: a fork left unlisted is dropped from it.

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
  - The second filename is also corrected to the file's real name. If F-1 leaves both files unlisted, this site is dropped.

**Site 5 — `canonical/agents/thurgood.md` frontmatter `writeScope`.** After L326 (`  - "tools/agent-generator/__fixtures__/stale-unit/**"`), the same comment and one line per file of § 3.3's Thurgood table and the forks ruled to him.

**Site 6 — `canonical/agents/thurgood.md`, two units.**
- **(a) § "The Process"** (L645–650): site 2 (a)'s sentence, before step 1.
- **(b) § "What This Means in Practice"** (L652–658).
  - **Before** (L654–658): L654 and L655 as quoted in § 2.1; L656 "You draft proposals in the conversation, Peter decides"; L657 "This applies to ALL documentation changes, no matter how small"; L658 "Even though Thurgood is the governance specialist, governance docs are still shared knowledge — the ballot measure model applies".
  - **After**: site 2 (b)'s four bullets, then:
    > - Even though you are the governance specialist, governance docs are still shared knowledge: the ballot measure model applies to every LAW change, and stewardship never makes you the author of a file another seat's write scope lists

**Site 7 — `canonical/agents/leonardo.md` frontmatter `writeScope`** (only if a file is listed to him). After L279 (`  - ".kiro/issues/**"`), the same comment and his files.

**Site 8 — `canonical/agents/leonardo.md` § "In Scope"** (only if site 7 applies). After L318 (the Delegate signing audit bullet), insert:
  > - **Governance docs you maintain** (ballot 2026-11-28-governance-write-scope-by-file): the `governance/` files your write scope lists. On a listed file you author EXECUTION and CORRECTION edits, each named by its `**Edit kind**:` line and carrying the consults that ballot names for the file; the same PR may carry the outputs its regeneration produces, none edited by hand. A LAW edit still needs a ratified ballot, and every PR on these paths stays Peter-merged. You do not write to `.kiro/steering/` or to a `governance/` file your write scope does not list.

**Site 9 — `.kiro/docs/ballots/README.md`** (only under F-10). After the table (L48), insert:
  > **Who "the owner" is** *(ballot 2026-11-28-governance-write-scope-by-file)*: the owner of a `governance/*.md` file is the seat whose charter `writeScope` lists it. A file no seat lists has no owner and takes LAW edits only; a falsehood found in it is filed under `.kiro/issues/README.md` rule 10 with the trigger `release:next:phase-1`, or `**Class**: P0` where it meets that definition. A PR that adds a `governance/*.md` file names its owner in its body and, in the same PR, lists it in that seat's `writeScope` or names it unlisted. A CORRECTION or EXECUTION PR on a listed file may carry the outputs its regeneration produces, none edited by hand; `122-diff-guard` decides them, and the body states the lock's `outputs` hash before and after.
  - Under F-10 (b) with F-11 (a), only its last sentence is inserted.

**Site 10 — the consumer profile and operative sets, re-confirmed and re-signed** (the six-roots Errata (a) and (f) precedent).
- Each new `writeScope` entry: one dispositions row (Item 1) and one **first signature** by the seat's C1 signer. **The application PR states the row count per seat** (64 to 78 in all; § 9 of the PR body), for Stacy's population reconciliation: Thurgood's rows are signed by her, so they enter Peter's sample and the delegate audit (Stacy R1).
- The application PR pastes `verify-signing-chain --census-routed` before and after: routed rises by exactly the new rows, and unsigned-routed stays 0 (Stacy R1).
- Each amended unit:

  | Seat | Units | Confirmer and signer |
  |---|---|---|
  | Ada | `#the-process`, `#what-this-means-in-practice` | Ada |
  | Lina | `#the-process`, `#what-this-means-in-practice`, `#in-scope` | Lina |
  | Thurgood | `#the-process`, `#what-this-means-in-practice`, `#trigger-types` (F-12 (a)) | Stacy |
  | Leonardo | `#in-scope` (if site 8 applies) | Leonardo |

  For each unit:
  - the author re-drafts the operative-set record's items as verbatim substrings of the new unit, and its confirmer **re-confirms** it;
  - the dispositions row's removal texts are rewritten to the new text. Each row is `re-pointed`, and its removals quote the old text byte for byte (for example `ada.dispositions.yaml` L19, "`.kiro/steering/` or `governance/` files"; Lina's `#in-scope` removal quotes L386 whole). Nothing mechanical checks that text, so it is named here. Leonardo's `#in-scope` row gains a removal for site 8's bullet. Thurgood's `#trigger-types` row gains a removal for site 12's bullet;
  - the overlay unit's pin (`## @unit … @ sha256:…`) moves to the new hash; **its consumer prose does not change**, because a consumer seat's governance is its own team's docs;
  - the row is **re-signed** by its C1 signer.

**Site 11 — regeneration, lock and records.**
- Regenerate `.claude/agents/{ada,lina,thurgood,leonardo}.md` and `.kiro/agents/{…}.json` (Kiro `allowedPaths` gains the files); `122-diff-guard` read green.
- `canonical/generated.lock`: the `outputs` hash moves; the PR body states the before and after hashes (six-roots § 3.3). The application PR takes a slot in the one-lock-PR-at-a-time order.
- Records: under F-12 (b), a `.kiro/issues/` record owned by Thurgood that charters the author-vs-list check; the README § "Ballots on record" entry at ratification.

**Site 12 — `canonical/agents/thurgood.md` § "Trigger Types"** (only under F-12 (a)). After L563 (the proposed-row register read), insert:
  > - **The governance write-scope read** (ballot 2026-11-28-governance-write-scope-by-file, Item 6): for every PR merged since the last walk that carries an EXECUTION or CORRECTION `**Edit kind**:` line on a `governance/*.md` file, compare the body's `Agent:` field with the `writeScope` that lists the file at the merge commit; then list every `governance/*.md` file that no `writeScope` lists and that ballot's unlisted set does not name. A mismatch or an unclaimed file is a walk finding on the authoring seat. Read for records, never for verdicts; the read needs a credentialed `gh pr view`, and an unread body is reported as unread.

## 10. Census

Ballots README § "Conventions", "Instrument census". Every edit site is an ordinary input of the instruments below. No instrument's code, rule, pattern or grammar changes, so no item runs a census mode and there is no appendix.

- `**Census**: not in scope — 122-diff-guard (tools/agent-generator/diff-guard.ts, with workflow-rules-guard.ts) — the edited canonical units and frontmatter (sites 1–8, 12, and site 10's dispositions) are its ordinary inputs, regenerated and lock-refreshed at application, where its verdict is read; Item 5 names it as the decider of regenerated outputs, a use of its existing verdict, not a change to its rule`
- `**Census**: not in scope — 122-canonical-vs-truth and 122-sweep-1..8 (tools/agent-generator/canonical-vs-truth.ts, tools/agent-generator/sweeps/**) — they load canonical/** as ordinary inputs; no sweep reads a writeScope count; no rule they implement changes; read green at application`
- `**Census**: not in scope — verify-signing-chain (tools/agent-generator/regrounding/verify-signing-chain.ts, with C1 and signatures.ts) — site 10's first signatures, re-confirms and re-signs are its ordinary inputs, read by --ci at application; F12′ is met by § 6`
- `**Census**: not in scope — lane-functional-root (npm run test:agent-generator: consumer-profile.real.test.ts, entry-tree.test.ts) — each new row is in the signed population and is signed at site 10; entry-tree derives members from the frontmatter and its three anchors are unchanged`
- `**Census**: not in scope — law-ratified (scripts/completion-claims/merge-hold.ts --job law-ratified) — this ballot and the application PR's governance files are its ordinary inputs; the application PR's LAW lines cite this ballot, which must read RATIFIED at that head; F-12 (c), a limb in it, is not recommended and would need its own census`
- `**Census**: not in scope — fired-records (row issues-obligation-lapse, classification-map.md L1216; bash scripts/issues-owned.sh --pr, warn-only, non-required) — site 11's record under F-12 (b) and the ballots-on-record entry are its ordinary inputs; no rule it implements changes` *(added at R2; Stacy R1, C-1)*
- `**Census**: not in scope — check-section-citations (scripts/check-section-citations.ts) — the new text adds no MCP section citation`

The draft's line for `charter-write-scope-render-fidelity` is dropped: that row has `checks: []`, so it names no registered instrument (Stacy R1, C-2).

## 11. Counter-arguments (fold-back applied)

- **Folded in**:
  - "A list grants LAW edits too, so it is wider than CORRECTION needs" (Lina's consult residual). The list cannot be narrowed by path, but the charter sentence now says EXECUTION and CORRECTION only, and § 8 says plainly that a path cannot enforce that.
  - "Inferred entries widen scope on the author's reading": each was listed only on its seat's confirmation, and all were confirmed at R1.
  - "Shared files force a pick": they are F-1, with section consults (§ 3.5).
  - "The author grades his own entries": two of the author's consult-round firm entries are re-graded inferred here under § 3.1's rule (Process-Task-Type-Definitions, Steering-Addressing-Conventions), and one inferred entry is re-graded firm (Process-Development-Workflow, `owner: thurgood` at `thurgood.md` L35). The author's consult also said Lina's L556 sentence was the model for content as well as form; that was wrong (Item 2).
  - At R2: the Process unit is now scoped (Stacy); outputs follow their source (Ada); a reader is named (Stacy); F-8 moves to Ada, which takes the Integration Guide off the author's list.
- **Surviving**:
  1. **Cost for a question practice settled.** Thirteen owner CORRECTIONs merged without this ballot. It buys decidability and Kiro enforcement at the price of 64 to 78 first signatures, seven to nine unit re-confirms and re-signs, and a lock slot. The cheaper option is one owner table that every charter cites. It would not be enforced, and the generated "treat paths outside this set as read-only" sentence would stay false.
  2. **Behavioral scope stays behavioral on Claude Code.** Write scope there is a sentence, not a gate. Kiro enforces the list; CC does not, and F-12 (a) reads it monthly, after merge.
  3. **Concentration.** Under every recommendation the author gains the register (F-5) and the signing brief (F-7), and under F-12 (a) the read that checks every seat's CORRECTIONs. With F-8 at Ada this is smaller than at draft, but most of the Civitas text Stacy audits against still sits in one seat.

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

## 13. Rulings (Peter)

_(empty)_
