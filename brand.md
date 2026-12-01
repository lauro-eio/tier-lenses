# Brand — tier-lenses

**Status:** Locked for published HTML.  
**Audience:** Content resellers (commercial partners), not engineers or factory operators.  
**Related:** [`META.md`](META.md), [`AUTHORING.md`](AUTHORING.md), [`../POLICIES.md`](../POLICIES.md) § Brand.

| Field | Value |
| --- | --- |
| Mark | Egregor — [`site/assets/egregor-logo.png`](site/assets/egregor-logo.png) |
| Primary | `#1c2128` |
| Accent | `#9e1b2e` |
| Paper / surface | `#ffffff` on soft `#f3f5f7` |
| Locales | EN + ES, equal weight |

No separate client logo. Do not hotlink raw URLs or absolute OS paths.

---

## Voice (published pages)

Write for someone who **sells and positions** Global Leadership workshops.

- Lead with **who the learner is** and **what changes by tier** — not file paths or schemas.
- Plain commercial English / Spanish. Short sentences. One idea per section.
- Name tiers as people can say them: Operator, Frontline leader, Operational manager, Strategic leader (plus T1–T4 once for SKU talk).
- Spanish must pass the GL aloud test (natural spoken ES, not calqued EN).

**Reject on the page**

- Engineer / factory chrome: `channel`, `html`, `stub`, `SoT`, `engagement`, `Vercel`, `outputDirectory`, repo paths
- Schema ids as headlines (`tier_2_frontline_leader`, `audience_id`, Bloom labels as the story)
- “Scaffold”, “TBD”, dashed placeholder boxes once real copy exists
- Hub copy that sounds like an internal status board

Internal docs (`README`, `AUTHORING`, `META`) may keep operator language. **Published `site/` must not.**

---

## Look (published pages)

- One calm brief composition: brand mark, clear title, short lede, easy tier navigation, EN ↔ ES.
- Hierarchy over decoration. Prefer readable type and spacing; avoid dashboard cards, pill clusters, and dense tables as the first screen.
- Tier jumps and language switch are first-class; repo/hub plumbing stays secondary or off-page.
- Same visual system in EN and ES — only the words change.

---

## Content vs locks

Pedagogy + `tier_lenses.json` stay the **facts**. This file locks **how** those facts are presented to resellers. If a sentence helps a reseller pitch a tier, keep it; if it only helps an author run the factory, leave it in `AUTHORING.md`.
