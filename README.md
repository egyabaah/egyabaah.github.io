# egyabaah.github.io

Personal portfolio: one static page (`index.html`, `styles.css`, `assets/`). No build step, no
scripts, no cookies, no tracking.

## Preview locally

```bash
python3 -m http.server 8791 --bind 127.0.0.1
```

Then open http://127.0.0.1:8791/.

## Before publishing

- [ ] Edit the draft bio in the About section.
- [ ] Confirm the repository links once these repositories are public:
      `android-gui-agent`, `voicen`, `llm-evaluator-for-pct`.
- [ ] Add the Voicen App Store link (search `TODO` in `index.html`).
- [ ] Optional: add a CV at `cv.pdf` and link it in the header and footer.

## Image sources

- `assets/android-gui-agent.gif`: `docs/assets/demo-markor.gif` from android-gui-agent; the
  `-still.png` is its first frame, shown when the visitor prefers reduced motion.
- `assets/llm-evaluator.jpg`: `docs/screenshots/evaluation-comparison.png` from the evaluator,
  scaled to 1440 px wide.
- `assets/voicen-icon.png`: the Voicen app icon, scaled to 192 px.
