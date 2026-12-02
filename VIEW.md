# tier-lenses HTML → Vercel

Publish root is **`site/`** ([`../POLICIES.md`](../POLICIES.md)).

| Piece | Path |
| --- | --- |
| Language gate | [`site/index.html`](site/index.html) |
| EN catalog | [`site/en.html`](site/en.html) |
| ES catalog | [`site/es.html`](site/es.html) |
| English brief | [`site/tier-lenses/index.html`](site/tier-lenses/index.html) |
| Spanish brief | [`site/tier-lenses/es.html`](site/tier-lenses/es.html) |
| Workshops | [`site/workshops/{code}/`](site/workshops/) (`index.html` EN · `es.html` ES) |
| Vercel | [`vercel.json`](vercel.json) → `outputDirectory: site` |

## Local preview

```bash
python3 -m http.server 8765 --directory site
```

Open `http://127.0.0.1:8765/` (language gate) → `/en.html` or `/es.html`.

## Ship

```bash
cd special-projects/tier-lenses
git add site
git commit -m "Update partner catalog HTML"
git push
```

Vercel: one project on that remote, output = **`site`**.  
Do **not** publish into `global-leadership-preview` or `go2-view`.
