# FROM CODE TO CLOUD — The Complete Journey of Website Deployment

Interactive, keyboard-driven presentation (React + Vite + Tailwind). No voice-over — sound effects only.

## Option A — Just play it (no installation)

1. Unzip the folder.
2. Open `dist/index.html` by double-clicking it (Chrome or Edge recommended, Firefox also works).
3. Click once anywhere (browsers require one interaction before sound can play), then press **F** for fullscreen.

The whole presentation is bundled into that single `dist/index.html` file, so it works offline too
(only the Google Fonts are fetched online; without internet a fallback font is used).

If `dist/` is missing from your zip, use Option B once to generate it.

## Option B — Run / edit with Node.js

1. Install Node.js (LTS) from https://nodejs.org
2. Open a terminal inside the project folder and run:

```bash
npm install
npm run dev
```

3. Open the printed URL (usually http://localhost:5173).

To produce the standalone file again:

```bash
npm run build      # creates dist/index.html
npm run preview    # optional: serves the built file locally
```

## Keyboard controls

| Key | Action |
| --- | --- |
| ENTER | Next animation stage → then next slide |
| → / SPACE | Next slide |
| ← | Previous slide |
| F | Toggle fullscreen |
| ESC | Exit fullscreen / close the thanks screen |
| M | Mute / unmute sound effects |
| HOME / END | First / last slide |

On the final slide, one more ENTER (or the "One last thing" button) opens the thanks animation.

## Presenting tips

- Click the page once before starting so the typing/chat/deploy sounds are enabled.
- Use the "Skip Intro →" button if you need to jump straight to the title slide.
- "Replay Intro" on the title slide restarts the cinematic opening.

## Deploy it (yes, like the presentation says)

Push the folder to a GitHub repository, open https://vercel.com, "Continue with GitHub",
import the repo and press Deploy — Vercel auto-detects Vite. Your deck gets a public link.
