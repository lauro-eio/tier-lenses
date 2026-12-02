# Test-site — catalog preview (archived)

**Promoted 2026-12-02** into live [`../../site/`](../../site/).  
Keep this folder as a historical snapshot — do not treat it as the publish root.

## What was here

| Path | Role |
| --- | --- |
| [`index.html`](index.html) | Hub: tier-lenses brief + GTY + 2 placeholders |
| [`tier-lenses/`](tier-lenses/) | Tier primer (EN / ES) |
| [`workshops/gty/`](workshops/gty/) | Real lite sell sheet EN + ES (`GTY —` commercial title) |
| [`workshops/placeholder-a/`](workshops/placeholder-a/) | Lorem shell — layout fit |
| [`workshops/placeholder-b/`](workshops/placeholder-b/) | Lorem shell — layout fit |

## Preview locally (snapshot only)

```bash
python3 -m http.server 8767 --directory special-projects/tier-lenses/_archive/test-site
```

Open `http://127.0.0.1:8767/`.

Live edits belong under [`../../site/`](../../site/).
