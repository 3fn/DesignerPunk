---
id: mcp-evolution-roadmap
inclusion: manual
name: MCP-Evolution-Roadmap
description: Known gaps in the MCP knowledge layer and trigger conditions for when to address them. Query when working on MCP-related specs or after product agent consumption reveals friction.
---

# MCP Evolution Roadmap

> **Audience framing**: this describes **DesignerPunk's own process and components**, not yours. **Worked example**: the gaps, priorities and triggers are DesignerPunk's own MCP backlog, and its inventory counts (for example 34 components indexed) are DesignerPunk's components. **Transferable**: recording a known gap with a priority and an explicit trigger for when it becomes worth doing, so deferred work is not forgotten.

**Date**: 2026-03-11
**Last Reviewed**: 2026-06-23
**Purpose**: Capture known MCP knowledge gaps, their assessed priority, and the conditions that trigger action
**Organization**: process-standard
**Scope**: cross-project
**Layer**: 2
**Relevant Tasks**: mcp-development, spec-planning, agent-architecture

---

## Why This Document Exists

Strategic gaps are easy to identify in conversation and easy to forget between specs. This document prevents that amnesia. It captures gaps that are known but intentionally deferred, with explicit trigger conditions for when they become worth addressing.

**When to query this doc:**
- Starting a spec that touches the Application MCP, Docs MCP, or product agent layer
- After a product agent build cycle (e.g., WrKing Class) reveals friction
- During spec sequencing discussions

---

## State after Spec 071 (a dated snapshot, not today's state)

*(corrected 2026-11-09: the heading read as current, and the Product MCP has since shipped (`dist/mcp/product-mcp.js`, built in Spec 081 and extended in 097, 107 and 108). For current counts, ask each server: `get_index_health`, `get_component_health`. `.kiro/issues/2026-11-09-composed-loop-reads-owed-acts.md` item 4; prior text at `430151c01`)*

- Docs MCP: Steering docs, token governance, component standards — queryable via progressive disclosure
- Application MCP: 10 tools, 9 family guidance YAMLs, 9 experience patterns, 34 components indexed
- Product MCP: Not yet built (Spec 070 design outline exists)

---

## Known Gaps

### Gap 1: Escalation and Degradation Paths

**What's missing**: Components have flat `alternatives` in component-meta.yaml, but no directional distinction between "escalate to a more complex component" and "degrade to a simpler fallback." An agent hitting a component gap (e.g., Chip-Choice doesn't exist) has no explicit fallback chain.

**Where it lives**: Application MCP — family guidance YAMLs, alongside `selectionRules`

**Priority**: Medium. Component gaps are real (Chip-Choice, Textarea, Search). Fallback guidance is currently implicit in `whenNotToUse` but not structured for agent consumption.

**Trigger**: A product agent build reveals repeated friction around component gaps — the agent doesn't know what to use instead and makes poor substitutions.

**Possible approach**: Add `escalatesTo` and `degradesTo` fields to family guidance YAML schema. Lightweight, optional, same pattern as `composesWithFamilies`.

---

### Gap 2: Context Signals (Density, Modality, Brand)

**What's missing**: No structured way to express that the same component should use different tokens or configurations based on context — density (compact/default/comfortable), modality (desktop/mobile/car), or brand. Currently, platform divergence is handled architecturally (True Native build-time separation) and density is handled via size props (standard/condensed), but neither is formalized as queryable metadata.

**Where it lives**: Layered. Data at Docs MCP (component metadata), resolution at Application MCP (context-aware queries), decision at Product MCP (product agent knows its context).

**Priority**: Low. DesignerPunk serves one brand, one product. Density is handled by size variants. Platform is handled by architecture. These signals become valuable when serving multiple products with different density/brand needs.

**Trigger**: A second product consumes DesignerPunk with different density or brand requirements, OR WrKing Class needs the same component to behave differently across form factors in ways that size props don't cover.

**Possible approach**: Context signal metadata on components, with Application MCP resolving the right token set for a given context. Significant architectural work — don't start without a real consumer need.

---

### Gap 3: Component Sentiment / Intent Valence

**What's missing**: No formal tag for the emotional or action weight of a component variant (e.g., destructive, warning, positive). This is currently encoded implicitly in variant names and selection rule rationale.

**Where it lives**: Docs MCP — component-meta.yaml or schema

**Priority**: Low. Variant logic and selection rules already convey intent. A separate sentiment field adds maintenance surface for marginal signal.

**Trigger**: A product agent consistently picks the wrong emotional weight for actions — e.g., uses a primary button for a destructive action because nothing in the metadata signals "this is destructive."

**Possible approach**: Optional `sentiment` or `intent` tag on variant-level selection rules. Minimal schema addition.

---

### Gap 4: Observability and Consumption Feedback

**What's missing**: No feedback loop from product agent consumption back to the design system. When an agent overrides a discouraged pattern, selects a component, or hits a gap, that information is lost. There's no way to know adoption rates, override frequency, or where guidance fails.

**Where it lives**: Product MCP — requires a consumer that reports telemetry back to the system layer.

**Priority**: Low now, high long-term. This is the difference between a design system that guesses what's useful and one that knows. But it requires a product agent consuming the system at scale before there's anything to observe.

**Trigger**: A product agent is actively building with the MCP and the team wants to understand which guidance is effective vs. ignored. Specifically: if discouraged pattern overrides exceed ~30%, that's a signal the guidance is wrong or the component has a gap.

**Possible approach**: Product agent logs consumption events (component selected, pattern used, override triggered). Periodic analysis — not real-time infrastructure. Start manual (review agent logs), automate only if the manual process proves valuable.

---

### Gap 5: Agent Review Cycle Friction

**What's missing**: No structured mechanism for multi-agent review of shared artifacts. The current workflow requires Peter to act as a message bus: agent A produces a document → Peter tells agent B to review → agent B writes a findings file → Peter tells agent A findings exist → agent A incorporates. For Spec 077 formalization, this produced 3 review cycles × 2 reviewers = 6 handoffs across requirements, design, and tasks documents.

**Pain points observed:**
- Human acts as router between agents who can't communicate directly
- Each agent swap requires rebuilding context from conversation summaries and findings files
- Findings files are full-document reviews when targeted section feedback would suffice
- Review cycles are the dominant time cost of spec formalization (the writing is fast; the feedback loop is slow)

**What works well:**
- Domain boundaries prevent agents from overstepping (Ada doesn't write component tests, Lina doesn't create tokens)
- Findings files create a durable audit trail of review decisions
- Resolution tables in spec documents capture what changed and why
- The async model allows deep, focused review rather than shallow real-time responses

**Where it lives**: Process layer — may be steering doc conventions, workflow changes, tooling, or some combination. Not yet determined.

**Priority**: Medium. Friction is recurring and predictable (every spec formalization hits it), but the current process works and produces quality output. The cost is human time, not quality.

**Trigger**: Spec formalization consistently takes 3+ review cycles, OR Peter identifies the routing overhead as a bottleneck to spec throughput.

**Possible approaches (not yet evaluated):**
- Process: Standardized review protocol with predictable file locations and section-level targeting
- Process: Agents proactively check for review requests at known paths
- Tooling: Multi-agent session for decision-making conversations (Party Mode concept from BMAD Method)
- Tooling: Lightweight orchestration for review routing
- Steering: Conventions that reduce the need for cross-agent review (e.g., clearer domain boundaries in spec templates)
- Steering: Agent-Agent Collaboration Framework — analogous to the AI-Human Collaboration Framework (AI-Collaboration-Framework.md), but governing inter-agent interactions. The human framework codifies candor, counter-arguments, and disagreement protocols for agent↔human. An agent↔agent framework would codify review conventions, findings file format, domain handoff protocols, and escalation paths. Currently these patterns exist as organic practice (findings files, `[ADA]` markers, resolution tables) but aren't formalized.

---

### Gap 6: Behavioral Discovery via Contracts

**What's missing**: The Application MCP supports component discovery by purpose (family guidance, selection rules) and structure (schema, inheritance), but not by behavior. With contracts reframed as core Stemma (Spec 078), the Concept Catalog (112 concepts, 10 categories) provides a structured behavioral vocabulary — but it's not queryable through the MCP.

**What it would unlock:**
- Behavioral search: "which components guarantee keyboard navigation?" → all components with `accessibility_keyboard_navigation` contracts
- Behavioral gap analysis: "I need a component with drag support" → no component has `interaction_drag`, surfacing a discoverable gap
- Composition validation: "do all 4 components in my form guarantee focus management?" → behavioral compatibility check at the composition level
- Accessibility auditing: "which components lack screen reader contracts?" → systematic coverage visibility

**Where it lives**: Application MCP — contracts indexed alongside schema and component-meta, queryable by concept category or specific concept name.

**Priority**: Low. Requires Spec 078 completion (contracts as core Stemma, catalog validation, auto-discovery). Current consumers of contract data are implementing agents and test infrastructure, not product agents. Value increases when product agents are actively composing UIs and need behavioral guarantees.

**Trigger**: A product agent build cycle where component selection requires behavioral guarantees (e.g., accessibility compliance verification), and the agent can't discover which components meet the requirement without manually reading contracts.yaml files.

**Possible approach**: Extend the Application MCP's component indexing to read contracts.yaml alongside schema.yaml and component-meta.yaml. Add a `queryByContract()` or `queryByBehavior()` tool that accepts concept names or categories and returns matching components. The Concept Catalog provides the vocabulary; the contracts.yaml files provide the per-component data.

---

### Gap 7: Source-Embedded Stable Section IDs

**What's missing**: Spec 121 Task 6 gave `get_section` stable IDs (`sectionId`), but they are **positional** (`s{index}` — the heading's order in the document). Positional IDs are stable to heading *rewording* (the named Finding 2 — `"Requirements Document Format"` → `"…(Conditional Loading)"`), but **not** to structural edits that shift order: inserting, deleting, or reordering a section before the target reassigns its index, so a previously-cached `sectionId` silently resolves to a different section. No *read-only* ID scheme can be stable to both rewording and reordering — only IDs **embedded in the source markdown** achieve that.

**Where it lives**: Docs MCP (`section-parser` ID derivation) + a one-time mutation/migration of the steering corpus to embed durable per-heading anchors (e.g. an HTML comment anchor or a frontmatter-managed heading registry).

**Priority**: Low. Positional IDs satisfy Req 5.2's named intent (heading-string drift); the failure mode (reorder/insert-before) is the less-common edit for a stable logical unit, and an agent re-running the summary-first step re-derives the current ID. The durable fix is a corpus-wide source mutation — deliberately scoped out of 121 as read-only-indexer territory.

**Trigger**: Consumers (or Spec 122-generated agents) begin **persisting** `sectionId` values across sessions/edits and observe drift — i.e. a cached ID resolving to the wrong section after a doc is restructured. Also relevant if cross-references start addressing sections by ID rather than heading text.

**Trigger status (Spec 119-A, 2026-06-29 — now firing):** Spec 122-generated agents are the next planned deliverable after 119-A and will persist IDs and address cross-refs by ID — exactly the trigger condition above. The composite `docid#sectionid` addressing grammar (Req 2 AC7/AC8) is designed so as **not to preclude** section-`id` embedding; the grammar leaves the `#sectionid` slot open for Gap 7 to fill without a grammar change. Section-`id` embedding was explicitly excluded from Spec 119-A scope. This gap is therefore the next addressable item on the roadmap. Cross-link: `Steering-Addressing-Conventions.md` § "Convention 2: Composite `docid#sectionid` Addressing Grammar" (id: `steering-addressing-conventions`).

**Possible approach**: Embed a durable anchor per heading in the source markdown (an `<!-- sid:... -->` comment immediately under the heading, or a frontmatter-maintained heading→id registry), have `section-parser` prefer the embedded anchor over the positional fallback, and migrate the corpus once. Keep positional IDs as the fallback for un-anchored headings so the change stays additive. Note: source edits to steering docs route through the ballot-measure model.

---

### Gap 8: `resolvedValue` Type Understates Theme-Varying Shape

**What's missing**: Spec 121 Task 2's `get_token_details` resolved-value triple declares `resolvedValue: number | string | null` (adopted **verbatim** from the product MCP's `TokenRefResolver` contract — Req 2.5, to kill cross-MCP drift). But for a **theme-varying** token, the chain-resolved terminal value is a **per-mode bundle object** (`{ light: { base, wcag }, dark: { base, wcag } }`), still `resolutionDepth: 'full'`. So the declared TypeScript type understates the actual runtime shape — a consumer's type-checker that trusts the declared type would not expect an object. The MCP governance docs (MCP-Relationship-Model) document the runtime reality accurately; the **type** is the gap. *(amended 2026-11-29 by ballot 2026-11-28-governance-write-scope-by-file Item 7; prior text at `c13f27055`)*

**Where it lives**: Both the application MCP and the product MCP `TokenRefResolver` / `ResolvedValueTriple` types (the same understatement exists in both, by construction of the verbatim adoption).

**Priority**: Low. The runtime behavior is correct and Peter-approved (Task 1 Option A — keep the bundle verbatim, do not flatten or relabel `partial`); the docs describe it accurately; the "read `resolutionDepth` first" rule already gates value use. The gap is purely the static type's precision.

**Trigger**: A typed consumer (or a generated client) relies on the declared `resolvedValue` type and breaks or mis-handles a theme-varying token because it didn't expect an object. Resolve **both MCPs together** to preserve the single coherent cross-MCP contract (do not widen one side only — that reintroduces the drift the verbatim adoption avoided).

**Possible approach**: Widen `resolvedValue` to `number | string | ThemeBundle | null` (with a shared `ThemeBundle` type) in **both** `TokenRefResolver` contracts simultaneously, OR — the durable fix — fold it into the shared resolver module already backlogged (Spec 121 design Decision 7), so the type lives in one place.

---

### Gap 9: Personalizable / Portable Documentation

Personalizable documentation + cross-project portability of personalizations — let identity/personalization docs be customized per consumer and ported across projects; candidate home: onboarding. Surfaced during 119-A (identity-layer shipping decision).

**Cross-link**: Spec 119-A (`.kiro/specs/119-A-steering-relocation-serving-contract/`). 119-A's decision to keep the `always`-loaded identity docs shipping in `@3fn/core` (status quo) is what surfaced this — identity/personalization docs ship the same content to every consumer today, with no per-consumer customization or portability path.

---

## Deferred from Spec 071

These were identified in the 071 design outline and explicitly deferred:

| Gap | Status | Reference |
|-----|--------|-----------|
| Token query capability | Deferred — needs Ada's design input | 071 design-outline Gap 2 |
| Negative guidance system | Partially addressed via `discouragedPatterns` | 071 design-outline Gap 3 |
| Cross-layer synthesis | Deferred — respect system/product boundary | 071 design-outline Gap 4 |

---

## Delivery-Layer Hardening (Spec 121) — Actioned

Spec 121 ("MCP Delivery-Layer Hardening") actioned a set of delivery-layer findings surfaced by the portability + consumer-install dry-runs. Recorded here so the roadmap reflects what shipped (distinct from the future-gap and deferred sections above).

### Findings actioned

| Finding | Gap | Resolution | Status |
|---------|-----|------------|--------|
| F9 | `get_token_details` did not chain-resolve semantic/component tokens to a terminal value (primitives carry `value`; semantics carry only `primitiveReferences`) | Added the resolved-value triple (`resolvedValue` / `resolvedUnitType` / `resolutionDepth`), reusing the product MCP's `TokenRefResolver` contract verbatim — additive, `platforms{}` unchanged | ✅ Task 1 |
| F11 + F12 | Discovery by concept/keyword absent across both MCPs — `find_components` matched structured taxonomy only; no `find_docs` | Tokenized keyword discovery on `find_components` (new optional `keyword` param; `when_to_use` now indexed) + new `find_docs` concept-search tool — both additive | ✅ Tasks 2 + 3 |
| F10 | `get_documentation_map()` errored at ~78K chars (over the MCP token limit), breaking progressive-disclosure discovery | Superseded by `find_docs` paginated list/catalog mode (bounded pages, ~6K chars vs ~78K) | ✅ Task 3 (see Supersede below) |
| F1 + F3 | `get_section` under-retrieves stub/sibling sections; ambiguous for non-unique headings | Section addressing by path+parent / stable IDs + summary-first rule | ⏳ Task 6 — planned, not yet shipped |

### Supersede: `get_documentation_map` → `find_docs` (the one justified break)

121's single intentional breaking change. The map was known-unusable-at-scale (F10) and redundant once `find_docs` exists (which provides both concept-search and a paginated catalog mode). Evidence showed **zero consumer code coupling** — the only references lived in doc/config/prompt artifacts, which refresh on upgrade + `sync`. Maintaining two discovery surfaces is debt; paying the supersede cost once is cleaner.

- **Removed:** the `get_documentation_map` MCP tool; its pinned shape test was **rewritten** (explicit supersede, not a silent mutation) to target `find_docs` list mode.
- **Reference sweep (first-party):** retargeted to `find_docs` across the verified set — 5 steering docs (`00-Steering Documentation Directional Priorities`, `Component-Quick-Reference`, `DesignerPunk-Integration-Guide`, `MCP-Relationship-Model`, `component-mcp-query-guide`), the Thurgood prompt (`.kiro/agents/thurgood-prompt.md`, `.claude/agents/thurgood.md`, `product-template/agents/thurgood-prompt.md`), the two MCP `autoApprove` configs (`.kiro/settings/mcp.json`, `.claude/settings.local.json`), the Cursor rules (`.cursor/rules/designerpunk-core.mdc`), and the `.claude/agents/{ada,lina,data}.md` tool grants. The ada/lina/data grants were swept **now** rather than deferred to Spec 122's generator, because they would otherwise dangle against a removed tool. Historical spec/completion docs were left as-is (record of their era).
- **Watch (Spec 123, not 121):** if `sync` does not refresh dp-portfolio's vendored prompts/docs on upgrade, the swept consumer copies go stale — tracked in Spec 123.

### Index-freshness test approach (Decision 4)

The discovery tier-classification / recall-floor contract tests run against a **pinned fixture corpus**, plus a separate lightweight **live-smoke** check that asserts only that the named floor components/docs still exist. Rationale: testing tier classification against live metadata would couple component/doc authoring to MCP-test stability (a routine wording edit could flip a tier and break an unrelated MCP test). The pinned corpus decouples them; the live-smoke check still catches the "floor item was deleted/renamed" regression.

---

## Source

Gaps 1–4 identified during analysis of [Romina Kavcic's machine-readable components framework](https://www.linkedin.com/posts/rominakavcic_designsystem-productdesign-ai-activity-7437135540996644865-Odfd/) (2026-03-11), mapped against DesignerPunk's current MCP architecture. Content was rephrased for compliance with licensing restrictions.
