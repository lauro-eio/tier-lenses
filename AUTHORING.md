# Authoring — tier-lenses

Policies: [`../POLICIES.md`](../POLICIES.md). Channel: **`html` only** ([`META.md`](META.md)).  
Published voice/look: [`brand.md`](brand.md). Requirements & locks: [`new-special-project.md`](new-special-project.md).

## What this is

1. Language gate → locale partner catalog.
2. Executive **tier brief** (T1–T4).
3. **Workshop sell sheets** — lite objectives, syllabus, per-tier lenses; one page per title × locale.

## Language-first nav (locked)

| Page | Links |
| --- | --- |
| `site/index.html` | English → `en.html` · Español → `es.html` |
| `site/en.html` / `es.html` | Single links to same-locale brief + workshops |
| Inner pages | Hub → locale catalog; sibling EN ↔ ES switch |

Do not put per-row language picks on the catalog hub.

## Sources (do not rewrite locks here)

1. Pedagogy + `tier_lenses.json`
2. Codebook EN + `catalog-es.md` ES titles
3. `pipeline/output/briefs/{code}/spine-lock.md` for syllabus
4. M01 case openings under `content/{code}/t{n}/m01/en/` for scenes
5. Editor maps in [`briefs/`](briefs/) — never under `site/`

## Published files

| Piece | Path |
| --- | --- |
| Gate | `site/index.html` |
| Locale hubs | `site/en.html`, `site/es.html` |
| Brief | `site/tier-lenses/index.html`, `es.html` |
| Workshops | `site/workshops/{code}/index.html`, `es.html` |

Codes (alphabetical): ATC, EIG, GTY, HWF, PRL, SWW, TCM, TDC, TFS.

## Workshop page order

Intro → objectives → syllabus → sticky tier nav → one active panel.  
Spine rule on every page. Public title = `{CODE} — {commercial name}`.

## Workflow

1. Draft source notes in `briefs/` if useful.
2. Edit `site/` (EN first, then ES).
3. Link new workshops from both locale hubs.
4. Preview per [`VIEW.md`](VIEW.md).
5. Commit + push the **tier-lenses** client remote.

## Do not

- Put `_work/`, briefs, or scripts under `site/`
- Upload this HTML into Egregor
- Publish into `global-leadership-preview` or `go2-view`
- Fork a different T1–T4 model or module spine
- Dump full workshop packs onto the reseller brief
