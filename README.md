# 🎵 Music Studio

A web-based music studio and synthesizer built with the Web Audio API. Create, play, and export your own chiptune-style music right in the browser — no installation required.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## 🎹 Features

- **Polyphonic Synthesizer** — Play melodies with configurable waveforms (sine, square, sawtooth, triangle)
- **Drum Machine** — Built-in drum pads with kick, snare, hi-hat, and clap sounds
- **Step Sequencer** — 16-step sequencer with adjustable BPM (60–240)
- **Multi-Track Recording** — Layer up to 4 independent tracks
- **MIDI Keyboard Support** — Plug in a USB MIDI controller for live playing
- **Export to WAV** — Download your creations as high-quality WAV files
- **Preset Library** — Quick-start templates for various music styles
- **Keyboard Shortcuts** — Full keyboard control for efficient workflow

## 🚀 Quick Start

This is a static site — no build step required!

```bash
# Clone the repo
git clone https://github.com/kamalcr7/music-studio.git

# Open in browser
cd music-studio
# Just open index.html or serve with any static server:
python3 -m http.server 8080
# Then open http://localhost:8080
```

## 🎯 How to Use

1. **Play Mode**: Click the piano keys or use your computer keyboard to play notes
2. **Sequencer**: Click cells in the step sequencer grid to create patterns
3. **Drums**: Click drum pads or use number keys for beats
4. **Tracks**: Add multiple tracks and layer different instruments
5. **Export**: Click "Export WAV" to save your composition

## ⌨️ Keyboard Controls

| Key | Action |
|-----|--------|
| `A`-`K` | White piano keys |
| `W`-`E`-`T`-`Y`-`U` | Black piano keys |
| `1`-`4` | Drum pads |
| `Space` | Play/pause |
| `←`/`→` | Navigate sequencer |
| `↑`/`↓` | Change octave |

## 📦 Deployment

### Cloudflare Pages

```bash
npx wrangler pages deploy . --project-name music-studio --branch main
```

### Any Static Host

Just upload the files to any static hosting service (GitHub Pages, Netlify, Vercel, etc.).

## 🛠️ Tech Stack

- **Web Audio API** — Real-time audio synthesis and processing
- **Web MIDI API** — MIDI controller support
- **Vanilla JavaScript** — No framework, no build tools
- **CSS3** — Modern dark-themed UI with animations

## 📄 License

MIT
