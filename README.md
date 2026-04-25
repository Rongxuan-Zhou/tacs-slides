# TACS — MS Thesis Defense Slides

**Author:** Rongxuan Zhou · Northeastern University ECE
**Advisor:** Prof. Gilbert Yang Ye · **Committee:** Prof. Taskin Padir, Prof. Zhi Tan

## Stack

- `reveal.js` v5.1.0 via CDN (no install)
- KaTeX via CDN for equations
- Custom academic CSS (`css/academic.css`) — serif (Charter/Palatino), tacsblue `#0F4D92`

## Live preview

Open `index.html` directly in a browser, **or** serve locally (videos autoplay more reliably over HTTP):

```bash
python3 -m http.server 8080
# then open http://localhost:8080 in Chrome/Firefox
```

## Deploy as a website (GitHub Pages)

This repo is static and Pages-ready. After pushing to GitHub:

1. Repo → **Settings** → **Pages**
2. **Source**: *Deploy from a branch*
3. **Branch**: `main` · **Folder**: `/ (root)` · Save

The `.nojekyll` at the root disables Jekyll so reveal.js assets serve untouched.
Site goes live at `https://<user>.github.io/<repo>/` within ~1 minute.

## Navigation

| Key | Action |
|---|---|
| `→` / `space` | next slide |
| `←` | prev |
| `s` | speaker notes + timer (pop-out window) |
| `o` | overview |
| `f` | fullscreen |
| `b` | blackout |

## Structure (20 slides, 20–25 min)

1. Title
2. **Motivation** — `demo_grid_3tasks_5s.mp4` (looped)
3. The Gap (positioning table)
4. Core challenge (action-space vs state-space)
5. Preliminaries (Tweedie + DDIM)
6. §3 divider
7. Method diagram
8. Algorithm box
9. Adaptive gs(τ)
10. §4 divider
11. Experimental setup
12. Pareto main result
13. Headline numbers
14. **Demo** — `demo_grid_v8.mp4` (looped, dark background)
15. 5-seed validation
16. gs ablation
17. In-loop compounding analysis
18. Limitations
19. Summary
20. Thank you / Q&A

## Assets

`assets/figures/` and `assets/videos/` contain the actual PNGs and MP4s used by the deck.
This repo is **self-contained** — no symlinks back into the parent paper repo.

## Export to PDF (optional, for distribution)

Append `?print-pdf` to the URL in Chrome, then File → Print → Save as PDF:

```
http://localhost:8080/?print-pdf
```

Videos will render as their poster frame in PDF — keep the HTML deck for the actual defense.
