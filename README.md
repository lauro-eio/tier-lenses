# tier-lenses

Partner catalog for **Global Leadership tier lenses** (T1–T4) and workshop sell sheets.  
**One git remote → Vercel `site/`**. Policies: [`../POLICIES.md`](../POLICIES.md).

Open [`site/index.html`](site/index.html) → choose language → locale catalog.

| Engagement | Channel | Where |
| --- | --- | --- |
| Partner catalog (brief + workshops) | `html` | [`site/`](site/) |

| Path | Role |
| --- | --- |
| [`site/`](site/) | Vercel publish root |
| [`site/index.html`](site/index.html) | Language gate |
| [`site/en.html`](site/en.html) · [`site/es.html`](site/es.html) | Locale catalogs |
| [`site/tier-lenses/`](site/tier-lenses/) | Tier primer EN + ES |
| [`site/workshops/`](site/workshops/) | Nine codebook sell sheets EN + ES |
| [`META.md`](META.md) | Channel + status |
| [`brand.md`](brand.md) | Reseller voice + look |
| [`briefs/`](briefs/) | Draft / source maps (not on Vercel) |
| [`AUTHORING.md`](AUTHORING.md) | How to extend brief + workshops |
| [`VIEW.md`](VIEW.md) | Ship to GitHub / Vercel |
| [`new-special-project.md`](new-special-project.md) | Requirements & locks |

## Sources (locked GL)

| Doc | Role |
| --- | --- |
| [`../../global-leadership/docs/locks/pedagogy.md`](../../global-leadership/docs/locks/pedagogy.md) | Audience table, Bloom, lens focus |
| [`../../global-leadership/specs/schemas/tier_lenses.json`](../../global-leadership/specs/schemas/tier_lenses.json) | Dial × tier |
| [`../../global-leadership/pipeline/config/codebook.json`](../../global-leadership/pipeline/config/codebook.json) | EN titles |
| [`../../global-leadership/gl-factory/Notes/catalog-es.md`](../../global-leadership/gl-factory/Notes/catalog-es.md) | ES titles |

**Not** a client workshop package. **Not** Egregor upload. Catalog factories stay under `global-leadership/`.

Remote: `lauro-eio/tier-lenses` → Vercel `outputDirectory: site`.
