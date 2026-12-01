# tier-lenses

Reseller executive brief for **Global Leadership tier lenses** (T1–T4).  
**One git remote → Vercel `site/`**. Policies: [`../POLICIES.md`](../POLICIES.md).

Open [`site/index.html`](site/index.html) (or root redirect [`index.html`](index.html)).

| Engagement | Channel | Where |
| --- | --- | --- |
| Tier lenses brief (EN + ES) | `html` | [`site/tier-lenses/`](site/tier-lenses/) |

| Path | Role |
| --- | --- |
| [`site/`](site/) | Vercel publish root |
| [`site/tier-lenses/index.html`](site/tier-lenses/index.html) | English brief (published) |
| [`site/tier-lenses/es.html`](site/tier-lenses/es.html) | Spanish brief (published) |
| [`META.md`](META.md) | Channel + status |
| [`brand.md`](brand.md) | Reseller voice + look (published HTML) |
| [`briefs/`](briefs/) | Draft / outline (not on Vercel) |
| [`AUTHORING.md`](AUTHORING.md) | How to extend the brief |
| [`VIEW.md`](VIEW.md) | Ship to GitHub / Vercel |

## Sources (locked GL)

| Doc | Role |
| --- | --- |
| [`../../global-leadership/docs/locks/pedagogy.md`](../../global-leadership/docs/locks/pedagogy.md) | Human lock — audience_id, Bloom, lens focus |
| [`../../global-leadership/specs/schemas/tier_lenses.json`](../../global-leadership/specs/schemas/tier_lenses.json) | Machine SoT — dial × tier |

**Not** a client workshop package. **Not** Egregor upload. Catalog factories stay under `global-leadership/`.

Remote (when ready): `lauro-eio/tier-lenses` → Vercel `outputDirectory: site`.
