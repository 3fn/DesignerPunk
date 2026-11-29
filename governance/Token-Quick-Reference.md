---
id: token-quick-reference
inclusion: manual
name: Token-Quick-Reference
description: Token documentation routing table — maps token types to their MCP document paths and common usage patterns. Load when selecting tokens, finding token documentation, or routing to the right token family guide.
---

# Token Quick Reference

**Date**: 2025-12-01
**Purpose**: Routing table for token documentation - helps AI agents find the right MCP document for each token type
**Organization**: process-standard
**Scope**: cross-project
**Layer**: 2
**Relevant Tasks**: component-development, token-selection, styling
**Last Reviewed**: 2026-08-25

---

## Token System Overview

For comprehensive understanding of the token system architecture, mathematical foundations, and cross-platform strategy, see:
- **Token System Overview**: `docs/token-system-overview.md`

## Purpose

This document serves as a routing table for token documentation—it helps AI agents quickly find the right MCP document for each token type without loading full reference docs. This is not a reference itself; it routes to where values are documented.

## Token Documentation Map

Query these with the docs MCP by `id` (e.g. `get_document_summary({ path: "token-family-color" })`). The source files live in `governance/`.

| Token Type | Purpose | MCP Document ID |
|------------|---------|-----------------|
| Color | Semantic color tokens organized by concept (feedback, identity, action, contrast, structure, progress) | `token-family-color` |
| Spacing | Layout spacing values based on 8-unit baseline grid (grouped, related, separated, sectioned, inset patterns) | `token-family-spacing` |
| Sizing | Component dimensions (width, height, box size) based on the 8-unit grid — separate from spacing | `token-family-sizing` |
| Typography | Font styles and sizes combining fontSize, lineHeight, fontFamily, fontWeight, letterSpacing | `token-family-typography` |
| Shadow | Elevation shadows for depth and hierarchy (container, navigation, dropdown, modal, toast, tooltip) | `token-family-shadow` |
| Glow | Glow effects for emphasis and interactive states | `token-family-glow` |
| Blend | Color blending and overlay effects | `token-family-blend` |
| Blur | Blur radius primitives used by shadow composition and surface effects | `token-family-blur` |
| Layering | Z-index layers for stacking context (container, navigation, dropdown, modal, toast, tooltip) | `token-family-layering` |
| Motion | Animation timing and easing (duration, easing curves, transitions) | `token-family-motion` |
| Radius | Corner rounding values (none, subtle, small, normal, large, full, circle) | `token-family-radius` |
| Border | Border width values (none, default, emphasis, heavy) for form elements, cards, dividers | `token-family-border` |
| Opacity | Transparency values for overlays, hover effects | `token-family-opacity` |
| Accessibility | Focus indicators, tap area sizing (WCAG compliance), icon tokens | `token-family-accessibility` |
| Responsive | Breakpoints (xs, sm, md, lg) and density scaling (compact, default, comfortable, spacious) | `token-family-responsive` |
| Semantic Structure | Token architecture patterns and primitive→semantic hierarchy | `token-semantic-structure` |

---

## Mode-Aware Token Lookup (Spec 080)

Semantic color tokens support light/dark mode through a two-level resolution system. Use this guide to determine how a token behaves across modes.

**Prerequisite fact (Spec 112).** Color primitives have **no mode dimension**. A primitive is a single OKLCH triple (`{ l, c, h }`) composed from channel references in `src/tokens/color/` — the same value in light and dark. Mode differentiation therefore happens **only** at the semantic tier, via a theme override. Zero primitives in the system carry differing light/dark values.

### Does My Token Need a Dark Override?

| Question | Answer | Resolution Level |
|----------|--------|-----------------|
| Is the token mode-invariant *by design* (print, glow, scrim, contrast.onLight/onDark)? | Yes → same value in both modes, declared as intentional | Mode-invariant — listed in `MODE_INVARIANT_TOKENS` (`src/validators/ModeParity.ts`); no theme-file entry needed |
| Is the same value correct in both modes? | Yes → no override | **Level 1** — leave the token **commented out** in the dark theme file; it falls back to the base (light) reference |
| Does the token need a *different primitive* in dark mode (role remapping)? | Yes → override needed | **Level 2** — add an active entry to the appropriate theme's SemanticOverrides |

> **Level 1 does not mean "the primitive handles it."** No primitive varies by mode. Level 1 means *the token deliberately resolves to the same value in both modes*, and the commented-out theme-file line is the record of that decision. A token that must actually change in dark mode needs a Level 2 override — there is no other mechanism.

### Level 1 Example (Falls Back to Base — Same Value in Both Modes)

`color.feedback.error.text` references `pink400` (`src/tokens/semantic/ColorTokens.ts`). It has no active dark override; the entry sits commented out in the dark theme file (`src/tokens/themes/dark/SemanticOverrides.ts` — search the token name):
```typescript
// color.feedback.error.text: { value: 'pink400' }
```
`pink400` resolves to one OKLCH value used in both modes — `l` 0.55 (`src/tokens/color/channels/lightness/chromatic.ts`), `c` 0.203 (`src/tokens/color/channels/chroma/chromatic.ts`), `h` 10 (`src/tokens/color/channels/hues.ts`). The emitted CSS carries a single value with no `light-dark()` wrapper — regenerate with `npm run generate:platform-tokens` and grep `--color-feedback-error-text` in `dist/DesignTokens.web.css` (`dist/` is generated, not committed):
```css
--color-feedback-error-text: oklch(0.55 0.203 10);
```

### Level 2 Example (Semantic Override)

`color.structure.canvas` references `white100` in light mode, but dark mode needs `gray400` (a different primitive). The dark theme overrides the reference — an active entry in `darkSemanticOverrides` (`src/tokens/themes/dark/SemanticOverrides.ts` — search the token name):
```typescript
// Dark theme SemanticOverrides
export const darkSemanticOverrides: SemanticOverrideMap = {
  'color.structure.canvas': { primitiveReferences: { value: 'gray400' } },
};
```
Because the modes now resolve to different values, the generator emits a mode-aware value — regenerate with `npm run generate:platform-tokens` and grep `--color-structure-canvas` in `dist/DesignTokens.web.css`:
```css
--color-structure-canvas: light-dark(oklch(1 0 260), oklch(0.42 0.018 260));
```

### Which File Actually Changes a Color?

| Goal | Edit | Note |
|------|------|------|
| Make a semantic token differ by mode | The theme's `SemanticOverrides.ts` (Level 2) | The only mechanism that produces mode variance |
| Change a primitive's color value | `src/tokens/color/channels/**` (lightness / chroma / hue) | Changes the primitive in **both** modes and every theme; composed into named primitives in `src/tokens/color/primitives/**` |
| — | ~~`src/tokens/ColorTokens.ts`~~ | **Deprecated (Spec 115).** `SemanticValueResolver.resolveColorPrimitive()` consults `composedColorMap` first, so for all 50 OKLCH primitives the legacy `light`/`dark`/`wcag` slots are never read on the CSS/Swift/Kotlin path. Only the four shadow primitives (`shadowBlack100`, `shadowBlue100`, `shadowOrange100`, `shadowGray100`) still fall through to it — on **every** path, DTCG/Figma export included. The DTCG/Figma primitive export was repointed at the OKLCH source on 2026-09-12 (`DTCGFormatGenerator.resolveColorValue()` now checks `composedColorMap` first and emits sRGB hex), so it is no longer a second color source. Guarded by `src/generators/__tests__/DTCGColorOklchParity.test.ts`. Full deletion of the legacy file is Spec 115 Phase B. |

### Context Resolution

Mode (light/dark) and theme (base/wcag/custom) are independent dimensions. The base system produces 4 contexts:

| Context | Mode | Theme | Override Source |
|---------|------|-------|----------------|
| light-base | light | base | No overrides (base tokens) |
| light-wcag | light | wcag | WCAG theme SemanticOverrides |
| dark-base | dark | base | Dark theme SemanticOverrides |
| dark-wcag | dark | wcag | Composed: dark + wcag + dark-wcag SemanticOverrides |

**Custom themes (Spec 094)**: Products register additional themes via `designerpunk.config.ts`. `npx designerpunk generate` applies each registered theme. `dark` and `wcag` replace DesignerPunk's built-in maps for the contexts above (a built-in map the config does not register is still applied, with a warning, until the next major release). Any other theme adds contexts to the resolution matrix: a dark-only or light-only theme adds one context and shows the base in its other scheme; a theme with mode `'both'` (or the `{ light, dark }` form) adds two (light + dark). On web it is written as `:root[data-theme="<name>"]` when it overrides a colour (a theme that overrides no colour writes no web block, and shows the base tokens); on iOS and Android it is a theme instance. *(corrected 2026-11-08: a theme that overrides no colour writes no web block; `.kiro/issues/2026-11-08-themes-line-web-clause-false-for-empty-theme.md`; truth: `src/generators/TokenFileGenerator.ts` L1116; prior text at `5386f93ba`)*

The **ThemeRegistry** holds registered themes and computes the theme-varying token names. `generate` builds it from the config's themes (the `dark` and `wcag` maps as registration resolves them, and every other registered theme), and resolves the four contexts through `SemanticOverrideResolver.resolveAllContexts()`. `SemanticOverrideResolver.resolveForRegistry()`, which produces `ResolvedThemeSet[]` (one entry per theme context), exists but is not called by the build, and no test calls it.

**Base vs product themes**: The paths in this section (`src/tokens/themes/dark/`, `wcag/`, `dark-wcag/`) are the base system's built-in theme files, shipped with `@3fn/core`. Product teams creating custom themes do NOT edit these files — they create their own `SemanticOverrides.ts` and register it in `designerpunk.config.ts`, and `generate` applies it (above). See Token-Governance § "Theme Registry (Spec 094)" for product theme governance. *(Amended 2026-11-08 by ballot 2026-11-08-token-governance-theme-registry-as-shipped, item 8; prior text at `3f739b07f`.)*

**Theme-varying vs static tokens** — two distinct computations; do not conflate them:

- **Platform generators (iOS/Android dist output)**: a token is theme-varying if its name appears in the registry-wide union of overridden tokens across the themes registered with the build — the `dark` and `wcag` maps `generate` applies and the other themes in `designerpunk.config.ts` — or if its base light and dark values differ. On iOS/Android these tokens are left out of `DesignTokens`; they are members of the generated theme type (protocol/data-class properties). Everything else stays static. The web generator does not use this set: it emits every semantic token on `:root` (mode-varying ones as `light-dark()`) and the WCAG overrides under `:root[data-theme="wcag"]`.
- **Token-index / MCP `themeVarying` field**: `true` iff the token's resolved value differs between base light and base dark — independent of `config.themes`, and excluding WCAG-only overrides that produce no base-mode light/dark variance.

Why both exist: the index's flag must agree with the web base `:root` block, which varies by mode only, while the native generators leave out every token any built-in theme overrides.

### Platform Theme Output

What each platform emits today:

| Platform | Theme mechanism | Static tokens | Theme-varying tokens |
|----------|----------------|---------------|---------------------|
| Web | Mode: `light-dark()` values with `color-scheme: light dark` on `:root`. Theme: `:root[data-theme="wcag"]` and one `:root[data-theme="<name>"]` block for each other registered theme; each matches only `<html>`, so a theme applies page-wide | CSS custom properties on `:root` | On `:root` (mode-varying values as `light-dark()`); WCAG overrides under `:root[data-theme="wcag"]` |
| iOS | `@Environment(\.dpTheme)` with the `DesignerPunkTheme` protocol; the `<name>Theme(_ family:)` modifier selects `base` or `wcag` by scheme | `DesignTokens` static lets | Every colour semantic is a theme member, none a `DesignTokens` member; four fixed instances in `<Name>Themes` (`baseLight`, `baseDark`, `wcagLight`, `wcagDark`). The `_wcag` static lets are gone: read `<Name>Themes.wcagLight.<prop>` |
| Android | `LocalDPTheme` (a `staticCompositionLocalOf`) with the `DesignerPunkTheme` data class; `<Name>Theme(family, darkTheme) { }` selects `Base` or `Wcag` | `DesignTokens` object constants | Every colour semantic is a theme member, none a `DesignTokens` member; four fixed instances in `<Name>Themes` (`BaseLight`, `BaseDark`, `WcagLight`, `WcagDark`). The `_wcag`, `_wcag_light` and `_wcag_dark` constants are gone: read `<Name>Themes.WcagLight.<prop>` |

A theme registered in `designerpunk.config.ts` adds a `:root[data-theme="<name>"]` block to the web row and, on iOS and Android, one instance for each mode it covers beside the four fixed ones. There is no dark `data-theme` block: dark mode is `light-dark()`. Whether a subtree can be themed on web is not decided yet (Spec 129).

### Governance Tools

| Tool | Command | Purpose |
|------|---------|---------|
| Mode parity audit | `npm run audit:mode-parity` | Reports Level 1/Level 2/mode-invariant/missing for all color tokens |
| Theme drift audit | `npm run audit:theme-drift` | Diffs generated skeleton against existing theme file |
| Theme skeleton | `npm run generate:theme-skeleton` | Regenerates complete theme file from registry |

### MCP Queries for Mode Architecture

```
get_section({ path: "rosetta-system-architecture", heading: "Stage 4: Mode Resolution (Spec 080)" })
get_section({ path: "token-quick-reference", heading: "Mode-Aware Token Lookup (Spec 080)" })
```

---

## Color Token Concept Lookup

Color tokens follow the **Nathan Curtis concept-first naming model**. Use this table to find the right concept for your use case:

| Concept | Purpose | Token Pattern | Use Cases |
|---------|---------|---------------|-----------|
| **Feedback** | Communicate system status | `color.feedback.{role}.{property}` | Form validation, alerts, notifications, selection states |
| **Identity** | Distinguish entity types | `color.identity.{role}` | Avatars, attribution, human vs agent distinction |
| **Action** | Visual emphasis for interactions | `color.action.{emphasis}` | Buttons, links, CTAs (primary = emphasized, secondary = de-emphasized) |
| **Contrast** | Readable content on backgrounds | `color.contrast.{surface}` | Text/icons on colored surfaces (onLight, onDark) |
| **Structure** | Visual organization and layering | `color.structure.{role}` | Canvas, surface, border colors |
| **Progress** | Communicate position in multi-step flows | `color.progress.{state}.{property}` | Pagination dots, steppers, multi-step forms |

### Feedback Concept Tokens

| Role | Properties | Use Case |
|------|------------|----------|
| `success` | `.text`, `.background`, `.border` | Form validation success, confirmation messages |
| `error` | `.text`, `.background`, `.border` | Form validation errors, error messages |
| `warning` | `.text`, `.background`, `.border` | Caution messages, attention-required indicators |
| `info` | `.text`, `.background`, `.border` | Help text, informational messages |
| `select` | `.text.{state}`, `.background.{state}`, `.border.{state}` | Selection states (rest, default) |

### Identity Concept Tokens

| Token | Use Case |
|-------|----------|
| `color.identity.human` | Human entity visual identity (warm, approachable) |
| `color.identity.agent` | AI agent visual identity (distinct, technical) |

### Action Concept Tokens

| Token | Use Case |
|-------|----------|
| `color.action.primary` | Emphasized actions - hero CTAs, main buttons |
| `color.action.secondary` | De-emphasized actions - list items, repetitive actions |
| `color.action.navigation` | Navigation actions - inline links, breadcrumbs |

**Note**: `primary`/`secondary` represent visual emphasis, not action type. Use `primary` for single, focused instances; `secondary` for repetitive instances to avoid UI over-saturation.

### Contrast Concept Tokens

| Token | Use Case |
|-------|----------|
| `color.contrast.onLight` | Dark content on light backgrounds |
| `color.contrast.onDark` | Light content on dark/colored backgrounds |
| `color.contrast.onAction` | Content on action-colored backgrounds (theme-conditional) |

### Structure Concept Tokens

| Token | Use Case |
|-------|----------|
| `color.structure.canvas` | Base canvas - page backgrounds |
| `color.structure.surface` | Elevated surface - cards, containers |
| `color.structure.border` | Standard borders - UI element borders, dividers |
| `color.structure.border.subtle` | Semi-transparent borders (baked-in alpha) |

### Progress Concept Tokens

| State | Properties | Use Case |
|-------|------------|----------|
| `current` | `.background`, `.text` | Active position indicator ("you are here") |
| `pending` | `.background`, `.text`, `.connector` | Upcoming/incomplete steps |
| `completed` | `.background`, `.text`, `.connector` | Finished steps (typically with checkmark) |
| `error` | `.background`, `.text` | Steps with problems requiring attention |

### Component Tokens

Component tokens are keyed `<component>.<property>…`, with no family segment: `avatar.size.md`, `buttonicon.inset.medium`, `progress.node.gap.sm`. They are declared with `defineComponentTokens`. Its `family` is a string, and the call accepts any family; DesignerPunk's own component tokens use spacing, sizing and borderWidth, and none uses color. A component token in the color, fontWeight, fontFamily, duration, easing or scale family is not supported on iOS or Android today. On iOS, a token in any of these families fails to compile by reference, and by value a color token fails to compile and a fontWeight or duration token has the wrong type. On Android, a duration, easing or scale token by reference names a member that does not exist, and a token by value has the wrong type in every one of these families but duration. On web, a color or duration token by value is written as a bare number. With no family segment in the key, there is no `color.{component}…` component-token shape. *(corrected 2026-11-27: the call was said to take numeric families only, with no color family; DesignerPunk record `2026-11-27-served-docs-say-component-tokens-take-numeric-families-only`; prior text at `3a3bd072b`)* A component's colors reference the semantic color tokens directly:

| Component | Color tokens | References |
|-----------|--------------|------------|
| Avatar | `color.identity.human` / `color.identity.agent` (background), `color.contrast.onDark` (icon), `color.structure.border` (border) | Identity, Contrast, Structure concepts |
| Badge-Count-Notification | `color.feedback.notification.background`, `color.feedback.notification.text` | Feedback concept |

---

## Common Patterns

These are frequently used token combinations for common UI scenarios. Doc references are MCP document IDs.

### Button Component
- **Typography**: `token-family-typography` → label styles (`typography.labelSm`, `typography.labelMd`, `typography.labelLg`) or button styles (`typography.buttonSm|buttonMd|buttonLg`)
- **Spacing**: `token-family-spacing` → inset patterns for padding (`space.inset.150`, `space.inset.200`)
- **Color**: `token-family-color` → `color.action.primary`, `color.action.secondary`, `color.contrast.onAction`
- **Radius**: `token-family-radius` → `radius.small` / `radius.normal`
- **Border**: `token-family-border` → `border.default` for outlined variants

### Card Component
- **Shadow**: `token-family-shadow` → `shadow.container` (resting), `shadow.hover`
- **Radius**: `token-family-radius` → `radius.normal` / `radius.large`
- **Spacing**: `token-family-spacing` → inset patterns for padding, `space.related.*` / `space.separated.*` for stacking
- **Border**: `token-family-border` → `border.default`
- **Color**: `token-family-color` → `color.structure.surface`, `color.structure.border`

### Form Input
- **Typography**: `token-family-typography` → `typography.input` for input text, `typography.labelMd` / `typography.labelMdFloat` for labels
- **Border**: `token-family-border` → `border.default` at rest, `border.emphasis` for focus
- **Radius**: `token-family-radius` → `radius.small` / `radius.normal`
- **Spacing**: `token-family-spacing` → inset for padding
- **Color**: `token-family-color` → `color.feedback.error.text`, `color.feedback.success.text` for validation
- **Accessibility**: `token-family-accessibility` → focus indicators, tap areas

### Alert/Notification
- **Color**: `token-family-color` → Feedback concept tokens:
  - Success: `color.feedback.success.{text|background|border}`
  - Error: `color.feedback.error.{text|background|border}`
  - Warning: `color.feedback.warning.{text|background|border}`
  - Info: `color.feedback.info.{text|background|border}`
- **Radius**: `token-family-radius` → `radius.normal`
- **Spacing**: `token-family-spacing` → inset patterns

### Avatar Component
- **Color**: `token-family-color` → Identity and Contrast concepts:
  - Human: `color.identity.human` (background), `color.contrast.onDark` (icon)
  - Agent: `color.identity.agent` (background), `color.contrast.onDark` (icon)
  - Border: `color.structure.border`
- **Radius**: `token-family-radius` → `radius.circle` (50% — circle from a square); `radius.full` is the pill/capsule case

### Progress Indicator (Pagination/Stepper)
- **Color**: `token-family-color` → Progress concept tokens:
  - Current: `color.progress.current.{background|text}`
  - Pending: `color.progress.pending.{background|text|connector}`
  - Completed: `color.progress.completed.{background|text|connector}`
  - Error: `color.progress.error.{background|text}`
- **Sizing**: `token-family-sizing` → Progress component node dimensions:
  - Node sizes: `progress.node.size.{sm|md|lg}` (base), `progress.node.size.{sm|md|lg}.current` (emphasized, +4 over base)
  - Connector: `progress.connector.thickness` (references `borderWidth100`)
- **Spacing**: `token-family-spacing` → `progress.node.gap.{sm|md|lg}`
- **Accessibility**: `token-family-accessibility` → tap areas for interactive nodes

### Modal/Dialog
- **Shadow**: `token-family-shadow` → `shadow.modal`
- **Layering**: `token-family-layering` → `zIndex.modal`, `elevation.modal`
- **Opacity**: `token-family-opacity` → `opacity.heavy` for backdrop scrim
- **Radius**: `token-family-radius` → `radius.normal` / `radius.large`
- **Motion**: `token-family-motion` → `motion.modalSlide` for enter/exit
- **Color**: `token-family-color` → `color.structure.surface` for modal background, `color.scrim.standard` for the scrim

### Interactive States
- **Blend**: `token-family-blend` → `blend.hoverDarker` / `blend.hoverLighter`, `blend.pressedDarker` / `blend.pressedLighter`
- **Opacity**: `token-family-opacity` → overlay transparency
- **Color**: `token-family-color` → `color.feedback.select.*` for selection states
- **Motion**: `token-family-motion` → `motion.focusTransition`, `motion.buttonPress`, `motion.selectionTransition`
- **Accessibility**: `token-family-accessibility` → `accessibility.focus.{width|offset|color}`

### Responsive Layout
- **Responsive**: `token-family-responsive` → breakpoints (`breakpointXs|Sm|Md|Lg`) for layout changes
- **Spacing**: `token-family-spacing` → grid gutters and margins (`gridGutter*`, `gridMargin*`)
- **Typography**: `token-family-typography` → font scale selection per breakpoint

## MCP Query Examples

Use these MCP queries to access token documentation progressively:

### Get Document Summary
Returns metadata and outline (~200 tokens) to understand document structure:

```
get_document_summary({ path: "token-family-color" })
get_document_summary({ path: "token-family-spacing" })
get_document_summary({ path: "token-family-typography" })
```

### Get Specific Section
Returns targeted content (~2,000 tokens) for specific information:

```
// Get color concept tokens by category
get_section({ path: "token-family-color", heading: "Feedback Concept" })
get_section({ path: "token-family-color", heading: "Identity, Action, Contrast, Structure, Progress" })

// Get primitive color families
get_section({ path: "token-family-color", heading: "Neutral Partition" })
get_section({ path: "token-family-color", heading: "Chromatic Families" })

// Get spacing scale values
get_section({ path: "token-family-spacing", heading: "Primitive Spacing Tokens" })

// Get typography composition patterns
get_section({ path: "token-family-typography", heading: "Typography Token Categories" })

// Get shadow elevation levels
get_section({ path: "token-family-shadow", heading: "Shadow Semantic Tokens" })

// Get radius values
get_section({ path: "token-family-radius", heading: "Primitive Radius Tokens" })

// Get border width values
get_section({ path: "token-family-border", heading: "Primitive Border Width Tokens" })

// Get opacity values
get_section({ path: "token-family-opacity", heading: "Primitive Opacity Tokens" })

// Get breakpoint values
get_section({ path: "token-family-responsive", heading: "Breakpoint Tokens" })

// Get tap area requirements
get_section({ path: "token-family-accessibility", heading: "Tap Area Tokens" })
```

### Get Full Document
Returns complete content (2,000-15,000 tokens) when comprehensive reference needed:

```
get_document_full({ path: "token-family-color" })
```

### Recommended Workflow

1. **Start with this Quick Reference** to identify which token docs you need
2. **Use the Color Token Concept Lookup** to find the right concept for your use case
3. **Query document summary** to understand structure
4. **Query specific sections** for targeted information
5. **Query full document** only when comprehensive reference is required

### Color Token Selection Decision Tree

```
What are you building?
├─ Status/Feedback UI (alerts, validation, notifications)
│   └─ Use: color.feedback.{success|error|warning|info}.{text|background|border}
├─ Selection/Toggle UI (checkboxes, radio, tabs)
│   └─ Use: color.feedback.select.{text|background|border}.{rest|default}
├─ Entity Distinction (avatars, attribution)
│   └─ Use: color.identity.{human|agent}
├─ Interactive Elements (buttons, links)
│   └─ Use: color.action.{primary|secondary}
├─ Content on Colored Backgrounds
│   └─ Use: color.contrast.{onLight|onDark}
└─ Page Structure (backgrounds, surfaces, borders)
    └─ Use: color.structure.{canvas|surface|border}
```

---

## Related Documentation

### Token System
- [Token System Overview](../docs/token-system-overview.md) - Complete token system architecture
- [Rosetta System Architecture](rosetta-system-architecture) - Token pipeline architecture
- [Token Governance](token-governance) - Token selection and creation governance

### DTCG Integration
- [DTCG Integration Guide](dtcg-integration-guide) - Integrating DesignerPunk tokens with external design tools
- [Figma Workflow Guide](figma-workflow-guide) - Bidirectional Figma integration: token push and design extraction
- [Transformer Development Guide](transformer-development-guide) - Building custom token transformers
- [DTCG Token Consumption Guide](mcp-integration-guide) - Programmatic token loading and querying *(amended 2026-11-29 by ballot 2026-11-28-governance-write-scope-by-file Item 7; prior text at `c13f27055`)*
