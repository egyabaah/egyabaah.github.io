# egyabaah.github.io

Personal portfolio: one static page (`index.html`, `styles.css`, `assets/`). No build step, no
framework, no cookies, no tracking. A little inline JavaScript runs the light/dark switch, the phone menu, the
"road so far" timeline (the road draws itself and each story fades in as you scroll) and the
email link. Without JavaScript, or with reduced motion turned on, the timeline shows everything
at once, and without JavaScript the email shows as `name [at] domain`.

Headings use [Fraunces](https://github.com/googlefonts/fraunces) (SIL Open Font License, see
`assets/fonts/OFL-Fraunces.txt`), served from this site rather than a font service. The file is
trimmed to weights 600–800 and Latin characters (30 KB).

## Preview locally

```bash
python3 -m http.server 8791 --bind 127.0.0.1
```

Then open http://127.0.0.1:8791/.

## Before publishing

- [ ] Read the intro, the project texts and the "road so far" stops, and change anything
      that doesn't sound like you.
- [ ] Add the "Code" links once these repositories are public (TODO comments in
      `index.html`): `android-gui-agent`, `voicen`, `llm-evaluator-for-pct`, and the
      TinyGPT code-along (local `nanoGPT` repo, not on GitHub yet).
- [ ] Confirm the PCT project may name Thermo Fisher Scientific publicly.
- [ ] Retake the Voicen screenshots with a public-domain book.
- [ ] Optional: add a CV at `cv.pdf` and link it in the header and footer.

## Image sources

- `assets/android-gui-agent.gif`: `docs/assets/demo-markor.gif` from android-gui-agent; the
  `-still.png` is its first frame, shown when the visitor prefers reduced motion.
- `assets/pct-walkthrough.mp4`: `docs/screenshots/platform-walkthrough.gif` from the evaluator,
  converted to H.264 (blank first 0.2 s cut); `pct-walkthrough-poster.jpg` is its frame at 15.2 s.
- `assets/voicen-icon.png`: the Voicen app icon, scaled to 192 px.
- `assets/voicen-reader.jpg`, `voicen-library.jpg`, `voicen-voices.jpg`: Android screenshots of
  Voicen, with the status bar and system navigation bar cropped off.
