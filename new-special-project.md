# tier-lenses — requirements & locks

**Audience:** Content resellers (partners who sell/position Global Leadership).  
**Channel:** `html` only → Vercel `site/` · remote `lauro-eio/tier-lenses`.  
**Locales:** EN + ES, equal weight. Spanish must pass the GL aloud test.

Not a workshop factory pack. Not Egregor upload. Catalog factories stay under `global-leadership/`.

---

## What we ship

| Surface | Role | Status |
| --- | --- | --- |
| `site/index.html` | Language gate (EN / ES) | Live |
| `site/en.html` · `site/es.html` | Locale partner catalogs | Live |
| `site/tier-lenses/` | Tier primer (T1–T4) + GTY M01 showcase | Live |
| `site/workshops/{code}/` | Lite sell sheets EN + ES (9 codebook titles) | Live |
| `_archive/test-site/` | Historical catalog snapshot (promoted 2026-12-02) | Archive |

---

## Requirements

### Language-first navigation

1. Landing (`index.html`) offers **language only** — English / Español.
2. Locale hubs (`en.html` / `es.html`) list brief + workshops as **single links** in that language.
3. Inner pages stay in the chosen locale; chrome keeps an EN ↔ ES sibling switch.
4. **Hub** on inner pages returns to the **locale catalog**, not the language gate.
5. Rejected: per-row English · Español picks on the catalog hub.

### Tier primer (brief)

1. Explain how T1–T4 change the **same** program — who the learner is, what changes by tier.
2. Sticky chrome (brand through badge) + sticky tier nav; **one panel at a time** (T1–T4 + GTY example).
3. EN ↔ ES language switch; hub link to locale catalog.
4. Voice/look per [`brand.md`](brand.md) — commercial, not factory chrome.

### Workshop sell sheets (catalog)

1. Each workshop is its **own page** — content must not bleed across titles.
2. Lite **objectives** + **syllabus** + **tier lenses** (T1–T4) on every workshop page.
3. Same sticky chrome + one-panel tier UX as the brief.
4. Public title = **code + commercial name** (not bare SKU, not name alone).
5. On the page, state the spine rule so resellers get it:
   > Same program. Four altitudes. The module list doesn’t fork; the room and the pressure do.
6. EN + ES for every codebook title.

### Page order (workshop)

Intro → objectives → syllabus → sticky tier nav → one active tier panel.  
Do **not** put the tier block between intro and objectives. No pop-ups for tier content.

---

## Locks

### Pedagogy / data (do not fork)

| Source | Role |
| --- | --- |
| `global-leadership/docs/locks/pedagogy.md` | Audience table, Bloom, lens focus |
| `global-leadership/specs/schemas/tier_lenses.json` | Dial × tier |
| `global-leadership/pipeline/config/codebook.json` | EN program + lens titles |
| `global-leadership/gl-factory/Notes/catalog-es.md` | ES program + lens titles |
| `global-leadership/pipeline/output/briefs/{code}/spine-lock.md` | Syllabus spine |
| [`brand.md`](brand.md) | How facts are said on published HTML |

If locks change, update HTML — do not invent a second T1–T4 model or a second module list.

### GTY naming (public) — pattern for all codes

| Locale | Pattern |
| --- | --- |
| EN | **`{CODE} — {program_title_en}`** |
| ES | **`{CODE} — {program_title_es}`** |

H1 = commercial name; code line / badge carries the SKU.

### Scenes

- T1–T3: curated M01 case openings from `content/{code}/t{n}/m01/en/`.
- T4: real pack when `content/{code}/t4/` exists; else lens illustration + note.
- ES scenes: aloud Spanish of the curated EN openings until ES packs exist.
- Editor maps: [`briefs/`](briefs/).

### Publish / tree

- Vercel serves **`site/` only** (`outputDirectory: site`).
- Briefs, `_work/`, `_archive/` stay **off** publish.
- Do not nest another git remote under this folder.
- Do not publish into `global-leadership-preview` / `go2-view`.

### Rejected (do not reopen without unlock)

- Mid-page tier block between intro and objectives
- Pop-ups / modals for tier panels
- Bare code as the only public title
- Per-row language picks on the catalog hub
- Engineer chrome on `site/` (`SoT`, repo paths, `channel`, scaffold language)
- Full workshop packs dumped onto the reseller brief
