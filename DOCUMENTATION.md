# 🎵 Music Studio

## Quick Summary

A browser-based music production studio featuring a polyphonic synthesizer, drum machine, and 16-step sequencer — all powered by the Web Audio API. No installation or build step required; just open `index.html` in any modern browser.

## 30-Second Explanation

Music Studio is a single-page HTML/JS application that turns your browser into a chiptune-style music workstation. It provides a clickable piano keyboard with both mouse and computer-keyboard input, a 4-track 16-step drum sequencer with adjustable BPM (60–240), four drum pad sounds (kick, snare, hi-hat, clap), and WAV export. The synth supports configurable oscillator waveforms (sine, square, sawtooth, triangle) and volume control. All audio is generated client-side using the Web Audio API — no server, no samples, no dependencies.

## Tech Stack

| Layer    | Technology                     |
|----------|--------------------------------|
| Audio    | Web Audio API (OscillatorNode, GainNode) |
| UI       | Vanilla JavaScript (ES6)       |
| Styling  | Vanilla CSS3 (Flexbox, Grid)   |
| Input    | Keyboard events, mouse/touch   |
| Export   | WAV file generation (PCM 16-bit, 44.1kHz) |

## Dependencies

**Zero external dependencies.** Everything is self-contained in `index.html` — inline CSS and inline JavaScript. The only requirement is a modern browser with Web Audio API support (Chrome, Firefox, Safari, Edge).

## Project Structure

```
music-studio/
├── index.html        # Single-page application (all HTML, CSS, JS inline)
├── README.md         # Project overview, features, and usage guide
├── .gitignore
└── .github/
    └── workflows/
        └── deploy-pages.yml   # GitHub Actions: deploy to GitHub Pages
```

## Architecture / Data Flow

```
User Input (click/keyboard)
        │
        ▼
  ┌─────────────────┐
  │  JavaScript Core │
  │  - initAudio()   │──► AudioContext (lazy init on first interaction)
  │  - keyAction()   │──► OscillatorNode + GainNode → masterGain → destination
  │  - playDrum()    │──► Short percussive oscillator bursts (~150ms)
  │  - sequencer     │──► setInterval loop at 16th-note resolution
  │  - exportWAV()   │──► Raw PCM buffer → Blob → download link
  └─────────────────┘
        │
        ▼
  Web Audio API → AudioDestination (speakers)
```

- **Synth**: Each note creates a transient `OscillatorNode` connected through a `GainNode` with exponential decay envelope.
- **Sequencer**: Runs on `setInterval` at `60000 / BPM / 4` ms. Iterates 16 steps × 4 tracks, firing `playDrum()` for active cells.
- **Export**: Synthesises WAV data in-memory using the current sequencer pattern and melody notes, writes a RIFF/WAV header, and triggers a download via Blob URL.
- **AudioContext** is created lazily on the first user interaction (click or key press) to comply with browser autoplay policies.

## How to Run Locally

```bash
# Clone the repo
git clone https://github.com/kamalcr7/music-studio.git

# Serve with any static file server (or open index.html directly)
cd music-studio
python3 -m http.server 8080

# Then open http://localhost:8080
```

## Agent Context

Music Studio is a purely client-side application. There is no build system, no package manager, no server-side logic. All state is in-memory and ephemeral (no localStorage). The GitHub workflow `deploy-pages.yml` deploys `index.html` as a static site to GitHub Pages. The exported WAV file is the only output persistence mechanism. The codebase is a single file — modifications to audio engine, UI, or export logic all happen within `index.html`.
