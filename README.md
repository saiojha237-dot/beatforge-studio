<p align="center">
  <img src="logo.png" alt="BeatForge FL Logo" width="120" />
</p>

<h1 align="center">BeatForge FL — macOS 27 Liquid Glass Studio</h1>

<p align="center">
  A browser- and desktop/mobile-ready DAW &amp; beat-making studio featuring a macOS 27 Liquid Glass UI, FL-style Channel Rack, Piano Roll, 16-Bar Playlist, Pro Mixer, 16-Pad MPC, Vocal Auto-Tune DSP, AI Beat &amp; Lyric Studio, and 16-bit WAV export.
</p>

<p align="center">
  <a href="https://saiojha237-dot.github.io/beatforge-studio/"><strong>Launch Web App</strong></a> &bull;
  <a href="https://github.com/saiojha237-dot/beatforge-studio/releases/latest"><strong>Download Desktop &amp; Android Releases</strong></a>
</p>

---

## Use Online (Web App)

Open BeatForge FL directly in your browser via GitHub Pages:
**https://saiojha237-dot.github.io/beatforge-studio/**

## Download App (Mac, Windows & Android)

Pre-built installers are available on the [Releases page](https://github.com/saiojha237-dot/beatforge-studio/releases/latest):

- **macOS (Universal — Apple Silicon & Intel):** `.dmg` / `.zip`
- **Windows (x64):** `.exe` installer & portable `.exe`
- **Android:** `.apk`

## Features

- **FL-Style Channel Rack & Graph Editor:** 16-step and 32-step sequencer with per-step velocity/pitch editing, 3x hi-hat rolls, swing control, and dual-deck **Deck A + Deck B** live beat layering.
- **Piano Roll & Chord Stamps:** Interactive piano roll with 1-note, Minor, Major, Min7, and Punjabi chord stamps, Slide/Glide mode, and a step velocity lane.
- **16-Bar Arrangement Playlist:** Paint pattern blocks, Deck B layers, and vocal clips, or use 1-click Auto-Arrange and switch between `PAT` and `SONG` playback.
- **Pro Mixer & Master FX Slot Rack:** Live peak dB meters, vertical faders, panning, 808 Heavy Punch drive/sub boost, 3-band Master EQ, and Studio Reverb & Delay.
- **Custom Beat Maker & 16-Pad MPC:** Tap pads or keyboard shortcuts (`1-4`, `Q-R`, `A-F`, `Z-V`) with live quantized recording, Euclidean rhythm builder, 100+ demo beats, and local custom beat pack import/export.
- **Vocals & Auto-Tune DSP:** Synced microphone vocal recording with 4-beat count-in, latency compensation, autocorrelation pitch-lock to the master key/scale, vocal compression, presence EQ, glass reverb, and sync delay.
- **AI Studio:** Describe a beat style, BPM, and instruments to generate patterns into the Channel Rack, or generate hooks and lyrics across multiple languages.
- **16-Bit Stereo WAV Export:** Render full mixes, instrumental stems, or auto-tuned vocals offline to `.wav`.

## Run Locally

### Desktop (Electron)
```bash
npm install
npm start
```

### Android (Capacitor)
```bash
npm install
npm run build:android
```

### Web
Open `index.html` directly in any modern browser.

## License

See [LICENSE](LICENSE).
