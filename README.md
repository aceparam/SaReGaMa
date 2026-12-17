# SaReGaMa

A playable Hindustani instrument in a single HTML file. No build step, no dependencies, no audio samples.

- **Raga of the hour**: the page reads the clock, picks the thaat traditionally linked to that prahar, and recolours itself (dawn, day, dusk, night). Add `?h=7` to the URL to preview another hour.
- **Ten thaats**: pads retune to komal and tivra swaras, shown in Bhatkhande notation. The chakra draws each thaat as a shape on the twelve semitones.
- **Pads**: three octaves, multi-touch, slide a finger to glide. Keyboard: `Q–U` mandra, `A–J` madhya, `Z–M` taar.
- **Six voices**: harmonium, bansuri, sitar, sarangi, shehnai, santoor, plus a tanpura drone.
- **Tala**: Teental, Keherwa, Dadra, Rupak, Jhaptal, Ektal with a synthesised theka.
- **Sargam notebook**: turn on Write, play, then replay, loop or share. The composition is stored in the link itself.

## Run

Open `index.html` in a browser.

## Deploy

`netlify.toml` publishes the repository root as a static site. Connect the repo in Netlify and deploy; there is no build command.

## iPhone sound

iOS silences Web Audio when the ringer switch is off and only unlocks audio on a tap. The Begin screen handles both: it starts the audio context from a real tap and puts the page in a media playback session.
