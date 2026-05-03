# SaReGaMa – Indian Classical Music Synthesizer

A beautiful, interactive web application for playing and composing Indian classical music using the Web Audio API.

## Features

🎵 **Interactive Keyboard**
- Three octave ranges: Mandra (lower), Madhya (middle), Taar (upper)
- Play notes with mouse clicks, touch, or keyboard shortcuts
- Real-time display of note names in both Latin and Devanagari scripts

🎺 **Multiple Instruments**
- Harmonium
- Bansuri (Flute)
- Sitar
- Violin / Sarangi
- Shehnai
- Tanpura (Drone)

🎼 **Sargam Composer**
- Build and save sequences of notes
- Adjustable note durations (¼, ½, 1, 2 beats)
- Add rests to your compositions
- Loop playback functionality
- Undo and clear options

⏱️ **Tempo & Metronome**
- Adjustable tempo (40-240 BPM)
- Multiple Taal (time signatures): Tintal, Rupak, Dadra, Keherwa, and more
- Visual beat indicator with distinct sounds for the first beat

🎹 **Scale Control**
- Choose from all 12 Western notes as the Sa (root note)
- Automatic Western note labeling based on selected scale

## Getting Started

### No Installation Required!
This is a static website. Simply open `index.html` in any modern web browser.

### Keyboard Shortcuts

**Mandra (Lower) Octave**
- Q, W, E, R, T, Y, U, I

**Madhya (Middle) Octave**
- A, S, D, F, G, H, J, K

**Taar (Upper) Octave**
- Z, X, C, V, B, N, M, comma

## Deployment

### Deploy to Netlify

1. **Connect your repository to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Click "New site from Git"
   - Select your repository

2. **Deploy settings are pre-configured**
   - `netlify.toml` contains all necessary build and deployment settings
   - No build process is required (static site)
   - The site will be published from the root directory

3. **Environment**
   - No environment variables required
   - Works completely client-side

### Or Deploy Manually

```bash
# Using Netlify CLI
netlify deploy --prod --dir=.
```

## Technical Details

- **Pure Static Site**: No server-side processing required
- **Web Audio API**: Synthesizes sounds using browser audio capabilities
- **Responsive Design**: Works on desktop and mobile devices
- **No Dependencies**: Zero external dependencies, pure HTML/CSS/JavaScript

## Browser Support

Works on all modern browsers that support:
- Web Audio API
- CSS Grid and Flexbox
- ES6 JavaScript

## Music Theory

The synthesizer implements the Indian classical music scale system:
- **Sa** (सा) – Tonic
- **Re** (रे) – 2nd
- **Ga** (ग) – 3rd
- **Ma** (म) – 4th
- **Pa** (प) – 5th
- **Dha** (ध) – 6th
- **Ni** (नि) – 7th
- **Ṡa** (सां) – Octave

## Credits

Built with Web Audio API for creating authentic synthesized Indian classical instruments and traditional Taal patterns.

---

**Sa Re Ga Ma Pa Dha Ni Sa** 🎵
