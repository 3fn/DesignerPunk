# Issue: `product-mcp-server/**` is in no seat's write scope, so the Product MCP's code has no named owner

**Date**: 2026-11-28
**Owner**: Thurgood (filer, as Civitas steward: an unowned infrastructure path is the steward's to route; Civitas overview § "The Three-Layer Boundary"). **Decision**: Peter, by ballot, because a seat's write scope moves only by a `canonical/agents/**` edit with every affected seat consulted (ballot `2026-10-17-standing-write-scope-six-roots` § 3 item 1).
**Trigger**: `release:next:phase-1` — the event that owes the close is a ruling that names the code's owner, or that leaves it unowned on purpose; the next release's walk reads this record if neither has happened.
**Class**: P2 obligation (record) · charter *(set 2026-11-28, Thurgood, filer, rule 12: no seat's charter claims the path, and the generated write-scope sentence tells every seat to treat it as read-only; no consumer is misled.)*
**Source**: `[LINA R1]` on ballot `2026-11-28-governance-write-scope-by-file` (#895), F-4: "No writeScope in any of the eight charters lists `product-mcp-server/**`." Verified 2026-11-28 by `grep -n '"product-mcp-server' canonical/agents/*.md` at `e91332d94`: no hit. Filed under `.kiro/issues/README.md` rule 10, in a records PR separate from #895, at the orchestrator's direction.

---

## What is known

- The code lives at `product-mcp-server/` and ships as `dist/mcp/product-mcp.js` (Civitas overview § "What Civitas Contains").
- The last two changes to `product-mcp-server/src/` were #209 (`57a3ab980`, carrying `Agent: Lina`) and #215 (`d566b30ff`, Spec 123 U1). Commit history is not a source of ownership.
- Leonardo's routes carry its tools (`leonardo.md` L172–184). Until this record closes, #895's § 3.5 consults Leonardo on the "Product MCP" part of `component-mcp-query-guide.md`. That is a doc consult and does not make him the code's owner.

## What closes it

A ruling that either lists `product-mcp-server/**` (or its parts, by file) in a named seat's `writeScope`, or records it as unowned on purpose. Either needs a ballot. This record proposes neither and picks no seat.
