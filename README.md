# Rhythm Game Starter Project

This repo contains a complete starter setup for an auto-charted, Guitar-Hero-style rhythm game project.

## Structure

- `tools/` — Python tools for audio analysis and auto-chart generation (FFT, onset detection, chroma).
- `charts/` — Place your cleaned audio and generated JSON charts + Audacity labels here.
- `gh-hero-game/` — Vite + TypeScript web game that loads the charts and lets you play in the browser.

## Quick Start (macOS)

### 1. Install dependencies

- Python 3.10+ (from python.org)
- Node.js (LTS) from nodejs.org
- Audacity (for audio editing + label inspection)
- VS Code (IDE, recommended)

Python packages (in a virtualenv):

```bash
cd tools
python3 -m venv venv
source venv/bin/activate
pip install numpy scipy librosa matplotlib
```

### 2. Prepare audio in Audacity

1. Open your song in Audacity.
2. Trim silence / normalize volume.
3. Optionally add ~0.5–1 s of silence at the beginning.
4. Export as WAV to:

```text
charts/song.wav
```

### 3. Generate charts with the Python GUI

From the `tools/` folder:

```bash
cd tools
source venv/bin/activate  # if not already active
python3 song_to_chart_gui.py
```

In the GUI:

- Select `../charts/song.wav` as the audio file.
- Choose bias (balanced/drums/melody).
- Choose genre (generic/pop/rock/metal/edm/ballad).
- Pick single difficulty or all difficulties.
- Click **Generate Chart**.

Outputs (in `charts/`):

- `chart_easy.json`
- `chart_medium.json`
- `chart_expert.json`
- `song_labels.txt`

You can import `song_labels.txt` into Audacity via **File → Import → Labels…** to visually inspect note placements.

### 4. Set up the web game (Vite + TypeScript)

Install dependencies once:

```bash
cd gh-hero-game
npm install
```

Copy your assets (or move them) into `gh-hero-game/public/`:

```text
gh-hero-game/public/
  song.wav
  chart_easy.json
  chart_medium.json
  chart_expert.json
```

### 5. Run the game

From `gh-hero-game/`:

```bash
npm run dev
```

Open the URL that Vite prints (usually `http://localhost:5173/`).

You’ll see:

- A difficulty selector (Easy / Medium / Expert)
- A Start / Restart button
- A 5-lane note highway
- Falling notes synced to the song
- Score + combo + last judgment shown on screen

Controls:

- **A S D F G** = lanes 1–5

### 6. Typical workflow for a new song

1. Prepare audio in Audacity → export `charts/your_song.wav`.
2. Run `song_to_chart_gui.py` → generate chart JSON + labels.
3. (Optional) import `song_labels.txt` in Audacity to inspect.
4. Copy `your_song.wav` + chosen `chart_*.json` into `gh-hero-game/public/`.
5. Adjust the filenames in `src/main.ts` if needed.
6. Run `npm run dev` and play-test in the browser.

---

## Notes

- Node modules are **not** included in this starter; run `npm install` inside `gh-hero-game/` once.
- You can extend the Python generator with more sophisticated heuristics (different lanes, patterns, etc.).
- You can extend the TypeScript game with better visuals, sound effects, and UI (React, Pixi.js, etc.).
