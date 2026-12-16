# Wrap-up animations — sound test

Sound effects for the 56 wrap-up Lottie animations, in six flows to compare.

## Preview

**Online:** https://murtazibog.github.io/sound-test/


The preview runs all pages in order, like the real flow, with a switch between the six versions.
Lottie needs the files served over http, so start a local server in this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/preview.html, click **Tap to start with sound**, and scroll (or use ↑ ↓).

## Flows

| Folder | What it is |
|---|---|
| `original/` | The approved version: soft, simple 1–2 note sounds matched to each page |
| `fun/` | Same timing as Original, brighter and more playful sounds (marimba, kalimba, bubbles, sparkles) |
| `fun2/` | Fun character, but every sound is a short phrase; notes are timed to each element's motion |
| `filled/` | Original plus a quiet background bed in every pause, and soft touches (65%) on small secondary motion |
| `continuous/` | Sustained sounds: chord swells, gliding notes and held steps instead of single notes |
| `continuous2/` | Original effects at full level with the continuous sounds underneath at 40% |

## Files

- `<flow>/*.json` — Lottie files with the sounds embedded as audio layers (lottie-web plays them).
- `cues-<flow>.json` — frame-by-frame cue sheet per page: frame, time, sound file, volume, what happens on screen.
  The iOS and Android Lottie players ignore audio layers, so apps should play the MP3 at the listed frame.
- `Wrap-up sound cues - <flow>.docx` — the same breakdown as a Word document.
- `sounds/` — every MP3 used by any flow.
- `sections.json` — page order and the states of each page, used by the preview.

All animations run at 30 fps; frame ÷ 30 = seconds. Sounds are quiet by design: play them at full volume
(except rows marked with a volume in the cue sheets).
