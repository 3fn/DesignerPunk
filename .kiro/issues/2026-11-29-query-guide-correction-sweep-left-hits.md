# The component-mcp-query-guide CORRECTION's sweep: 69 dead `.kiro/steering/` paths and four MCP-contract lines left in other files

**Date**: 2026-11-29
**Owners**: Lina (filer; the rows the tables below name to her). Thurgood and Ada for the rows named to them: this record is filed for them under rule 10, and rule 9 applies to every later edit.
**Filed by**: Lina, under rule 10, in the CORRECTION PR on `governance/component-mcp-query-guide.md` (branch `fix/component-mcp-query-guide-contracts`), whose `**Sweep**:` lines this record carries (`.kiro/docs/ballots/README.md` § "A CORRECTION's sweep"). Read at `c13f27055`.
**Class**: P0 false-claim · defect *(set 2026-11-29, Lina, rule 12. Each left row in § 2 and § 3 rows 3–4 is false where its reader meets it, in a served `governance/` doc, so it meets the release falsity floor's definition (RELEASE-FLOW 3a: served docs are fixed, not disclosed). Surviving counter-argument: each dead path keeps the right file name, and the docs MCP resolves most legacy `.kiro/steering/` paths through its legacy-path manifest, so a reader who knows the move usually finds the doc. Two do not resolve even there (`Component-Quick-Reference.md` and `Component-Readiness-Status.md` have no manifest entry). Only Peter downgrades a P0.)*
**Trigger**: `release:next:phase-1` — the next release's phase 1 reads every row; each is fixed by its owner's CORRECTION before then, or goes to Peter as a floor-class row. *(Set 2026-11-29, Lina, rule 9. The sweep rule sets this token for a left hit that is false where its reader meets it.)*

---

## 1. Observations this record carries for the filing PR

Two observations behind the filing PR's hunks are not in ballot `2026-11-28-governance-write-scope-by-file` § 8, which carries the rest. This record is their committed form (rule 10, the observation-record sentence). Both are fixed in the filing PR.

- **The `concept` examples match no contract.** `find_components`' parameter table gave `"keyboard_navigation"` and `"hover"`, and the "keyboard navigation" usage pattern gave `concept: "focusable"`. The `concept` filter is an exact key lookup (`application-mcp-server/src/query/QueryEngine.ts` L297, `m.contracts.active[filters.concept!]`), and contract keys are `{category}_{concept}` (`interaction_focusable`, `interaction_hover`, `interaction_keyboard_navigation`). Live probe, 2026-11-29: `find_components({ concept: "focusable" })` returned `{ data: [] }`; `find_components({ concept: "interaction_keyboard_navigation" })` returned four rows.
- **The email usage pattern's ranking.** It said `Input-Text-Email` "will rank highest (purpose match)". Live probe, 2026-11-29: `find_components({ purpose: "email" })` returned `Input-Text-Base` first, then `Input-Text-Email`, in name order (QueryEngine L428). This is § 8's ranking finding, met in a second place.

## 2. Left: dead `.kiro/steering/` paths in files the filing PR does not correct

The class: a `.kiro/steering/<Name>.md` path in a `governance/` doc where no such file exists. Since Spec 119, `.kiro/steering/` holds only the nine identity docs. The command:

```
git grep -noE '\.kiro/steering/[A-Za-z0-9_-]+\.md' -- governance/ | while IFS=: read f l p; do [ -e "$p" ] || echo "$f:$l:$p"; done
```

At `c13f27055`: 73 hits. The filing PR fixes the 4 in `component-mcp-query-guide.md` (L126, L281, L282, L283). Left, 69:

| File | Lines | Owner | Note |
|---|---|---|---|
| `Component-Quick-Reference.md` | L25, L26, L38–L52, L66, L305–L308 (22) | Lina | |
| `Component-Inheritance-Structures.md` | L109, L172, L226, L275, L329, L380, L437, L489, L535, L581, L642, L672, L716, L807 (14) | Lina | |
| `Component-Readiness-Status.md` | L547–L559, L622 (14) | Lina | L622 is a `getSection` example whose path has no legacy-manifest entry |
| `Component-Development-Standards.md` | L479, L485, L496, L619 | Lina | |
| `component-metadata-schema-reference.md` | L225, L226, L227 | Lina | |
| `Component-Meta-Data-Shapes-Governance.md` | L35, L118 | Lina | |
| `Contract-System-Reference.md` | L256, L257 | Lina | embedded in her charter (`governanceAsLaw`), so its fix carries the regenerated outputs (ballot `2026-11-28-governance-write-scope-by-file` Item 5) |
| `Component-Development-Guide.md` | L70 | Lina | |
| `Component-MCP-Document-Template.md` | L247 | Lina | |
| `component-meta-authoring-guide.md` | L229 | Lina | |
| `Test-Development-Standards.md` | L2025, L2035, L2055 | Thurgood | |
| `Process-Development-Workflow.md` | L153 | Thurgood | |
| `MCP-Integration-Guide.md` | L52 | Ada | inside § "MCP Tool Contracts", which ballot #895 Item 7 (site 13) deletes; closes at that merge if nothing else re-adds it |

A file's fixing PR re-runs the command, fixes each hit to the doc's `governance/` path or its `id:` link, and checks each named file exists under `governance/` (some do not: for example `Component-Primitive-vs-Semantic-Philosophy.md` and `Token-Family-Blend.md` must be checked, not assumed).

## 3. Left: MCP-contract lines in other files

| # | File and line | Owner | What | Truth |
|---|---|---|---|---|
| 1 | `governance/DesignerPunk-Integration-Guide.md` L1022 | Ada, Lina consulted | `find_components({ context, purpose, platform })` has no `keyword`. Already in ballot #895 § 8 as Ada's; it had no record. An omission | `application-mcp-server/src/index.ts` L111 |
| 2 | `governance/DesignerPunk-Integration-Guide.md` L1033 | Ada | `get_token_details` row: "value, family, platforms, formula, theme-varying status, consumers" omits the resolved-value triple and `themeResolutions`, and a semantic token carries no `value`. Whether a one-row summary owes them is the owner's call | `application-mcp-server/src/indexer/TokenIndexer.ts` `getDetails` (L304) |
| 3 | `governance/MCP-Relationship-Model.md` L99 | Thurgood, Ada consulted | The null-contract's third bullet says a literal or unresolvable reference returns "token self-name". The resolver returns the reference itself, or the literal (parsed as a number when it is one), for a single reference that is not a primitive; only a token with several references and no `value` key, or none, returns its own name | `application-mcp-server/src/indexer/TokenRefResolver.ts` `resolve` (L105), L124–125 and L145–148 |
| 4 | `application-mcp-server/src/index.ts` L107 | Lina | `find_components`' own `concept` description gives `"keyboard_navigation"`, which matches no contract (§ 1). Code, not a governance edit; an agent reads it in the tool list | the `concept` filter, QueryEngine L297 |

Row 3 also stands in `governance/MCP-Integration-Guide.md` L119, inside the section Item 7 deletes. In that section too, L84's example `find_components({ keyword: "login", category: "input" })` names a category no contract carries (the categories are accessibility, animation, composition, content, interaction, layout, state, validation and visual), so it returns nothing; Ada's, and it closes at Item 7's merge if nothing re-adds it.

## 4. Owed after Item 8

`component-mcp-query-guide.md` § "Related Documentation", the Integration Guide bullet's "and Product MCP setup": true today (the Integration Guide holds § "Specifying screens (Product MCP)" and § "Product MCP (product architecture queries)"), false once ballot #895 Item 8 moves that text to `governance/product-screen-spec-guide.md` (ballot § 8). Lina's CORRECTION, opened after Item 8's PR merges.

## 5. Ada's consult on the filing PR's `get_token_details` hunk (appended 2026-11-29, Lina)

Ada's verdict, verbatim: "**Verdict**: accept with fixes." She read the filing PR at `7b894ce65`. Her four wording fixes are folded into the filing PR in a later commit. Her answer also widens § 3 row 3 and adds row 5:

| # | File and line | Owner | What | Truth |
|---|---|---|---|---|
| 3 (widened) | `governance/MCP-Relationship-Model.md` L99, L100 and L102 | Thurgood, Ada consulted | L99, as row 3 states. L100: a token with no references returns its own name with `'partial'`; `null` comes back only when the resolver has no entry for the token. L102: "the token's self-name" is not the only `'partial'` value, since a single non-primitive reference returns the reference itself, or the literal. The same three lines stand in `governance/MCP-Integration-Guide.md` L119, L120 and L122, inside the section Item 7 deletes | `application-mcp-server/src/indexer/TokenRefResolver.ts` L115–116, L124–128, L134–139, L145–148, L151–152 (Ada's verified lines) |
| 5 | `application-mcp-server/src/indexer/TokenIndexer.ts` L323 (the `resolveTriple` doc comment, L320–324) | Lina, Ada consulted | The comment repeats the error: "multi-ref \| literal \| unresolvable → token self-name / 'partial'", and "no-ref-no-value (resolver returns null)". A code comment, no behaviour change. It is in Lina's write scope (`application-mcp-server/**`). Ada is consulted because the resolution contract is her token fact. Fix it in the same PR as row 4 | as row 3 |

Ada also found that the product MCP's resolver matches, at `product-mcp-server/src/indexer/TokenRefResolver.ts` L113–114. So the error is in the descriptions, not in either resolver.
