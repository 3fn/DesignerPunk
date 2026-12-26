---
id: component-mcp-query-guide
inclusion: manual
name: component-mcp-query-guide
description: MCP tool reference — all tools across Application, Product, and Docs MCPs with parameters, response shapes, and usage patterns. Load when querying any MCP server or building MCP integrations.
---

# MCP Query Guide

**Date**: 2026-02-28
**Last Reviewed**: 2026-05-06
**Updated**: 2026-11-29
**Purpose**: Documents all MCP tools, parameters, and usage patterns across Application, Product, and Docs MCP servers
**Organization**: process-standard
**Scope**: cross-project
**Layer**: 3
**Relevant Tasks**: mcp-documentation, component-development, product-development
**Spec**: 064 (Component Metadata Schema), 096 (Token Data Index), 097 (Product MCP Intelligence Layer)

---

# Application MCP

## Server Info

- **Name**: `mcp-component-server`
- **Transport**: stdio
- **Start**: `npx designerpunk mcp:app` (from any project with `@3fn/core` installed, or from the DesignerPunk repo)
- **Components directory**: `src/components/core` (default)

**Data Freshness**: All MCP servers auto-detect stale data via a 30-second threshold gate. If source files change, the next tool call triggers an automatic rebuild before responding. No manual health checks or rebuilds needed during normal operation. Agents following the write-side rebuild protocol (documented in agent prompts) get immediate freshness after writes.

---

## Tools

### get_component_catalog

Browse all indexed components. ~50 tokens per component.

**Parameters**: none

**Returns**: `QueryResult<ComponentCatalogEntry[]>`

**Example response** (truncated):
```json
{
  "data": [
    {
      "name": "Badge-Count-Base",
      "type": "type-primitive",
      "family": "Badge",
      "purpose": "Display a numeric count indicator...",
      "readiness": "production-ready",
      "platforms": ["web", "ios", "android"],
      "contractCount": 7
    }
  ],
  "error": null,
  "warnings": [],
  "metrics": { "responseTimeMs": 1 }
}
```

---

### get_component_summary

Get a component summary with contract categories, token count, and annotations. ~200 tokens.

**Parameters**:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | Component name (e.g., `"Badge-Count-Base"`) |

**Returns**: `QueryResult<ComponentSummary>`

**Example response**:
```json
{
  "data": {
    "name": "Badge-Count-Base",
    "type": "type-primitive",
    "family": "Badge",
    "readiness": "production-ready",
    "description": "Type primitive count badge component...",
    "platforms": ["web", "ios", "android"],
    "contractCategories": ["content", "visual", "accessibility"],
    "contractCount": 7,
    "tokenCount": 0,
    "annotations": {
      "purpose": "Display a numeric count indicator...",
      "usage": {
        "whenToUse": ["Showing unread message or notification counts"],
        "whenNotToUse": ["Displaying text labels — use Badge-Label-Base"]
      },
      "contexts": ["navigation-tabs", "list-items"],
      "alternatives": [
        { "component": "Badge-Label-Base", "reason": "When the indicator shows text labels instead of numbers" }
      ]
    },
    "composesComponents": [],
    "inheritsFrom": null
  },
  "error": null,
  "warnings": [],
  "metrics": { "responseTimeMs": 0 }
}
```

---

### get_component_full

Get complete assembled metadata including all contracts, properties, composition rules, and token relationships.

**Parameters**:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | Component name |

**Returns**: `QueryResult<ComponentMetadata>`

See [Component Metadata Schema Reference](component-metadata-schema-reference) for the full field reference. *(corrected 2026-11-29 by Lina: the path was `.kiro/steering/component-metadata-schema-reference.md`, where no file has been since the docs moved to `governance/`; observation: ballot 2026-11-28-governance-write-scope-by-file § 8; truth: `governance/component-metadata-schema-reference.md`, `id: component-metadata-schema-reference`; prior text at `c13f27055`)*

---

### find_components

Find components by one or more filters, or by free-text keyword. All parameters are optional and combinable — multiple filters intersect (AND logic).

**Parameters**:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `category` | string | no | Contract category (e.g., `"accessibility"`, `"interaction"`) |
| `concept` | string | no | Full contract name, `{category}_{concept}` (e.g., `"interaction_keyboard_navigation"`, `"interaction_hover"`) |
| `platform` | string | no | Platform filter (e.g., `"ios"`, `"web"`) |
| `purpose` | string | no | Case-insensitive substring of the purpose or description field |
| `context` | string | no | Usage context, exact match against component-meta `contexts` (e.g., `"forms"`, `"settings-screens"`) |
| `keyword` | string | no | Free-text, tokenized discovery; multi-word queries supported (e.g., `"primary action button"`) |
| `limit` | number | no | Maximum number of rows returned; applied after ordering |

**Returns**: `QueryResult<ApplicationSummary[]>` — each row is the component summary plus its promoted selection guidance (`purpose`, `whenToUse`, `whenNotToUse`, `alternatives`, `contexts`) and `viability.internalOnly`. Rows from a `keyword` query also carry `matchedOn`, `matchConfidence` and `rank`.

**Behavior**:
- `category`: Returns components with any active contract in that category (including inherited)
- `concept`: Returns components with that exact contract name; a bare concept such as `"focusable"` matches nothing
- `platform`: Returns components whose schema declares that platform
- `purpose`: Keeps components whose purpose or description contains the string; it filters, it does not rank
- `context`: Keeps components whose `contexts` list contains the value exactly
- Without `keyword`, every filter is an exact constraint: rows carry no `matchConfidence`, `matchedOn` or `rank`, and come back in name order
- `keyword`: tokenized term matching (split on whitespace, camelCase and hyphens; lowercased; stop words dropped) over name, family, purpose, contract names, `whenToUse`, `contexts`, `alternatives` and description, plus any `aliases`; `whenNotToUse` is not searched. A row matches when at least one query term matches. Rows are ordered by `matchConfidence` tier, then by term coverage, then by own-name hits, then by name; `rank` is 1-based over the returned rows. A query with no match, or made only of stop words, returns `{ data: [], error: null }`. The tier model is MCP Relationship Model § "Discovery Confidence Model"
- `keyword` does not change the exact-match semantics of the other filters; it narrows with them
- An internal-only component is returned, flagged by `viability.internalOnly: true`; the caller gates on it
- Covers components only: experience patterns are in a separate index (`list_experience_patterns`, `get_experience_pattern`)
- Multiple filters: Results must match ALL filters (intersection)

*(corrected 2026-11-29 by Lina: the entry had no `context`, `keyword` or `limit` parameter, gave the return type as `ComponentCatalogEntry[]`, gave `concept` examples that match no contract, and said `purpose` ranks purpose matches above description matches; observation: ballot 2026-11-28-governance-write-scope-by-file § 8, and for the `concept` examples .kiro/issues/2026-11-29-query-guide-correction-sweep-left-hits.md § 1; truth: `application-mcp-server/src/index.ts` L100–115 and L621–632, `application-mcp-server/src/query/QueryEngine.ts` `findComponents` (L276); prior text at `c13f27055`)*

---

### check_composition

Check whether a parent component can contain a child component.

**Parameters**:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `parent` | string | yes | Parent component name |
| `child` | string | yes | Child component name |
| `parentProps` | object | no | Parent prop values for evaluating conditional rules |

**Returns**: `QueryResult<CompositionResult>`

**Example response**:
```json
{
  "data": {
    "allowed": true,
    "reason": "No composition constraints prohibit this combination",
    "rule": "static"
  },
  "error": null,
  "warnings": [],
  "metrics": { "responseTimeMs": 0 }
}
```

---

### get_component_health

Get index health status, component count, and any warnings or errors.

**Parameters**: none

**Returns**: `QueryResult<IndexHealth>`

**Example response**:
```json
{
  "data": {
    "status": "healthy",
    "componentsIndexed": 20,
    "lastIndexTime": "2026-02-28T21:37:17.628Z",
    "errors": [],
    "warnings": ["Component directory has no schema.yaml: Avatar-Base"]
  },
  "error": null,
  "warnings": [],
  "metrics": { "responseTimeMs": 0 }
}
```

---

## Usage Patterns

### "I need a component for email input"

1. Search by keyword:
   ```
   find_components({ keyword: "email input" })
   ```
2. Review results — rows are ranked; read `matchConfidence` and `rank`, then each row's `purpose` and `whenToUse`. A `purpose` filter (`find_components({ purpose: "email" })`) also finds `Input-Text-Email`, but returns its matches in name order, unranked
3. Get summary to confirm:
   ```
   get_component_summary({ name: "Input-Text-Email" })
   ```

### "What components support keyboard navigation?"

```
find_components({ concept: "interaction_keyboard_navigation" })
```

For components that can take keyboard focus, use `concept: "interaction_focusable"`. A bare concept such as `"focusable"` matches nothing.

*(corrected 2026-11-29 by Lina: this pattern used `concept: "focusable"`, which returns no rows, and the email pattern said a `purpose` search ranks `Input-Text-Email` highest, where `purpose` filters and returns name order; observation: .kiro/issues/2026-11-29-query-guide-correction-sweep-left-hits.md § 1; truth: `application-mcp-server/src/query/QueryEngine.ts` `findComponents` (L276), the `concept` and `purpose` filters and the name-order sort; prior text at `c13f27055`)*

### "Can Badge-Count-Base go inside Container-Card-Base?"

```
check_composition({ parent: "Container-Card-Base", child: "Badge-Count-Base" })
```

### "What components are in the Badge family?"

1. Get catalog:
   ```
   get_component_catalog()
   ```
2. Filter results client-side by `family === "Badge"`

### "Show me everything about a component before I use it"

Progressive disclosure workflow:
1. `get_component_catalog()` — browse all components (~50 tokens each)
2. `get_component_summary({ name: "..." })` — check if it fits (~200 tokens)
3. `get_component_full({ name: "..." })` — full detail for implementation

### "Which iOS components handle accessibility?"

Combine filters:
```
find_components({ platform: "ios", category: "accessibility" })
```

---

## Response Wrapper

All tools return a `QueryResult<T>`:

```json
{
  "data": "...",
  "error": "string or null",
  "warnings": ["array of warning strings"],
  "metrics": { "responseTimeMs": 0 }
}
```

- `data` is null when `error` is set
- `warnings` are non-fatal issues (e.g., missing parent contracts)
- `metrics.responseTimeMs` measures query execution time

---

## Related Documentation

*(corrected 2026-11-29 by Lina: the first three bullets below cited `.kiro/steering/` paths, where none of the files has been since the docs moved to `governance/`; observation: ballot 2026-11-28-governance-write-scope-by-file § 8; truth: `governance/component-metadata-schema-reference.md`, `governance/component-meta-authoring-guide.md` and `governance/DesignerPunk-Integration-Guide.md` and their `id:` lines; prior text at `c13f27055`)*

- [Component Metadata Schema Reference](component-metadata-schema-reference) — Full field reference for all response types
- [Component-Meta.yaml Authoring Guide](component-meta-authoring-guide) — How to write component-meta.yaml files
- [DesignerPunk Integration Guide](designerpunk-integration-guide) — Complete MCP query reference table and Product MCP setup

---

## Token Query Tools (Application MCP)

Added by Spec 096. These tools query the token data index built during `npx designerpunk generate`.

### search_tokens

Find tokens by family, tier, or name. All parameters optional and combinable.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `family` | string | no | Token family (e.g., `"spacing"`, `"color"`) |
| `tier` | string | no | Token tier: `"primitive"`, `"semantic"`, or `"component"` |
| `name` | string | no | Partial name match |

### get_token_details

Full details for a single token.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | Token name (e.g., `"space100"`, `"color.action.primary"`) |

**Returns**: the token's index entry (`name`, `tier`, `family`, `category` or `component`, `value` for a primitive only (semantic and component tokens carry no `value` key), `formula`, `primitiveReferences`, `themeVarying`, `platforms` with the web, iOS and Android names (and `platformNotes` where a name is `null`), and `consumers`), plus the resolved-value triple and `themeResolutions`, both below. An unknown name returns `{ error: "Token '<name>' not found" }`.

**Resolved-value triple** (the base, light, resolution):

| Field | Type | Meaning |
|-------|------|---------|
| `resolvedValue` | number, string, object or null | The value at the end of the token's reference chain |
| `resolvedUnitType` | string or null | Unit type of that value |
| `resolutionDepth` | `'full'`, `'partial'` or null | Whether the chain reached a primitive |

- A primitive: its own value, `'full'`.
- A semantic or component token whose single reference, or whose `value` reference, is a primitive: that primitive's value, `'full'`.
- A token with several references and no `value` reference (a composite such as a typography token), or with no references: the token's own name, `'partial'`.
- A token whose reference is not a primitive (a literal or an unresolved name): the reference itself, `'partial'` (a component's numeric literal comes back as a number: `avatar.icon.size.xs` → `12`).
- All three are `null` when the resolver has no entry for the token.

Read `resolutionDepth` before trusting `resolvedValue`: when it is `'partial'`, `resolvedValue` is a name or a literal, not a resolved value. When the chain ends at a color primitive, `resolvedValue` is a per-mode bundle, `{ light: { base, wcag }, dark: { base, wcag } }`, not a scalar.

**`themeResolutions`** (always present): `themeResolutions.dark` is the token's dark-theme override resolved the same way, with its `primitiveReferences`, its own triple and `modeValue`, the dark `base` value as one scalar (`null` when the resolved value is not a mode bundle, as for a composite override, whose parts are in `primitiveReferences`). It is `null` when the token has no dark override, which means dark resolves like the base triple. It is also `null` for every token when the dark overrides file cannot be read; a health warning says so. For a token with an override, read the dark value from `themeResolutions.dark.modeValue`, not from `resolvedValue.dark`: the base triple follows the light reference, and today every color primitive in `token-index/primitives.yaml` carries the same value in both mode slots.

*(corrected 2026-11-29 by Lina: the entry had no resolved-value triple or `themeResolutions`, and listed a value for every token; observation: ballot 2026-11-28-governance-write-scope-by-file § 8; truth: `application-mcp-server/src/index.ts` L216–227 and L600–603, `application-mcp-server/src/indexer/TokenIndexer.ts` L25–46, L157–164, `getDetails` (L304), `resolveTriple` (L326) and `resolveThemeResolutions` (L347), and `application-mcp-server/src/indexer/TokenRefResolver.ts` `resolve` (L105); prior text at `c13f27055`)*

### get_token_family

All tokens in a family across all tiers.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `family` | string | yes | Family name (e.g., `"spacing"`, `"color"`) |

### get_token_consumers

Components that reference a token.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | Token name |

---

# Product MCP

## Server Info

- **Name**: `mcp-product-server`
- **Transport**: stdio
- **Start**: `npx designerpunk mcp:product`
- **Product directory**: `product/` (default), configurable via `PRODUCT_DIR` env var
- **Component catalog**: `src/components/core` (default), configurable via `COMPONENT_DIR` env var

## Tools

### get_product_overview

Product context, configuration, and principles.

**Parameters**: none

### list_experience_map

All verticals, flows, and feature pages — enriched with component references, domain object references, and blocked reasons. Supports filtering.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `status` | string | no | Filter by status (`not-started`, `in-progress`, `complete`, `blocked`) |
| `platform` | string | no | Filter by platform status |
| `usesComponent` | string | no | Filter by component usage in UI tree |
| `usesDomainObject` | string | no | Filter by domain object reference |
| `usesToken` | string | no | Filter by token usage in UI tree `tokens:` blocks |

### find_screens

Discovery and impact analysis. All filters are conjunctive (AND). Returns enriched screen summaries.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `context` | string | no | Substring match against screen type, name, and tags |
| `status` | string | no | Filter by status |
| `platform` | string | no | Filter by platform status |
| `usesComponent` | string | no | Screens whose UI tree references this component |
| `usesDomainObject` | string | no | Screens that reference this domain object |
| `usesToken` | string | no | Screens whose `tokens:` blocks reference this token |

**No params** → returns all screens. **No matches** → returns empty array.

### get_screen_spec

Full screen spec with optional platform filter. Includes `_componentGaps` for any components not found in the ecosystem catalog or product one-offs.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | Screen name |
| `platform` | string | no | Platform filter (`web`, `ios`, `android`) |

### get_screen_state_model

Returns the `state-model` section from a screen spec as-is, without UI tree, accessibility, or UX direction.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `screen` | string | yes | Screen name |

### get_product_component

Direct query for a product one-off component's schema and contracts.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | One-off component name |

### get_domain_object

Domain object definition and list of screens that reference it.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | string | yes | Domain object name |

### find_principles

Find design principles by keyword. Principles use YAML frontmatter with `keywords` array on markdown files.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyword` | string | yes | Keyword to search |

### find_templates

Find product templates by category or by which screen uses them.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `category` | string | no | Template category (`layout`, `content`) |
| `usedBy` | string | no | Screen name |

### list_product_templates

All product-specific layout and content patterns.

**Parameters**: none

### get_product_health

Index status, data counts, reverse index sizes, gap counts, and warnings.

**Parameters**: none

### rebuild_product_index

Re-index all product data and rebuild reverse indexes. Returns new health status.

**Parameters**: none

## Usage Patterns

### "Which screens use Button-CTA?"

```
find_screens({ usesComponent: "Button-CTA" })
```

### "Which screens are blocked on iOS and why?"

```
find_screens({ status: "blocked", platform: "ios" })
```
→ Returns enriched entries with `blockedReasons`.

### "If I change this token, what screens are affected?"

```
find_screens({ usesToken: "color.action.primary" })
```

### "What data drives this screen?"

```
get_screen_state_model({ screen: "legislation-list" })
```

### "What's the schema for this product component?"

```
get_product_component({ name: "legislation-card" })
```

### "What are our design principles about theming?"

```
find_principles({ keyword: "dark-theme" })
```

---

# Docs MCP

## Server Info

- **Name**: `mcp-docs-server`
- **Transport**: stdio
- **Start**: `npx designerpunk mcp:docs`

## Tools

| Tool | Parameters | Purpose |
|------|-----------|---------|
| `find_docs({ concept })` / `find_docs({ list: true })` | `concept` or `list`/`cursor`/`limit` (all optional) | Discover docs by concept, or list all (paginated) |
| `get_document_summary({ path })` | `path` (required) | Document outline (~200 tokens) |
| `get_document_full({ path })` | `path` (required) | Complete document content |
| `get_section({ path, heading })` | `path`, `heading` (both required) | Specific section by heading |
| `list_cross_references({ path })` | `path` (required) | Cross-references in a document |
| `get_index_health()` | none | Index health status |
