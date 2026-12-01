# Authoring — tier-lenses

Policies: [`../POLICIES.md`](../POLICIES.md). Channel: **`html` only** ([`META.md`](META.md)).  
Published voice/look: [`brand.md`](brand.md) — resellers, not factory chrome.

## What this is

A navigable **executive brief** that explains Global Leadership T1–T4 tier lenses for resellers.  
Ship as static HTML under `site/tier-lenses/` — English + Spanish.

## Sources (do not rewrite locks here)

1. Read [`../../global-leadership/docs/locks/pedagogy.md`](../../global-leadership/docs/locks/pedagogy.md) for the audience table.
2. Read [`../../global-leadership/specs/schemas/tier_lenses.json`](../../global-leadership/specs/schemas/tier_lenses.json) for dial fields (actor, arena, pledge_target, write_about / never_use, per-asset lines).
3. Optional outline / excerpts go in [`briefs/`](briefs/) — never under `site/`.

Keep the brief aligned with those files. If locks change, update HTML (or regenerate from a brief draft) — do not invent a second tier model.

## Published files

| Locale | Path | URL (after Vercel) |
| --- | --- | --- |
| EN | `site/tier-lenses/index.html` | `/tier-lenses/` |
| ES | `site/tier-lenses/es.html` | `/tier-lenses/es.html` |

Hub: [`site/index.html`](site/index.html) links both.

## Workflow

1. Draft outline in `briefs/` if useful.
2. Replace stubs in `site/tier-lenses/` with the real brief (EN first, then ES).
3. Keep navigation light: tier jump links, EN ↔ ES toggle, hub link.
4. Preview locally per [`VIEW.md`](VIEW.md).
5. Commit + push the **tier-lenses** client remote (not catalog preview remotes).

## Do not

- Put `_work/`, briefs, or scripts under `site/`
- Upload this HTML into Egregor
- Publish into `global-leadership-preview` or `go2-view`
- Nest another git remote under this folder
- Fork a different T1–T4 model than pedagogy + `tier_lenses.json`
