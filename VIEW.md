# tier-lenses HTML → Vercel

Publish root is **`site/`** ([`../POLICIES.md`](../POLICIES.md)).

| Piece | Path |
| --- | --- |
| Hub | [`site/index.html`](site/index.html) |
| English brief | [`site/tier-lenses/index.html`](site/tier-lenses/index.html) |
| Spanish brief | [`site/tier-lenses/es.html`](site/tier-lenses/es.html) |
| Vercel | [`vercel.json`](vercel.json) → `outputDirectory: site` |

## Local preview

```bash
python3 -m http.server 8765 --directory site
```

Then open `http://127.0.0.1:8765/` (hub) or `/tier-lenses/` (EN) / `/tier-lenses/es.html` (ES).

## Ship

This folder is the **client git repo** (remote e.g. `lauro-eio/tier-lenses`). After HTML changes:

```bash
cd special-projects/tier-lenses
git add site
git commit -m "Update tier-lenses brief HTML"
git push
```

Vercel: one project on that remote, output = **`site`**.  
Do **not** publish into `global-leadership-preview` or `go2-view`.

## First-time remote (when ready)

```bash
cd special-projects/tier-lenses
git init -b main
# create GitHub repo, add origin, push
# Vercel → Import → Root Directory blank (repo root) → Output Directory: site
```
