# baby-smash

A zero-dependency, single-file HTML keyboard game for babies (14mo+). Every keypress triggers simultaneous sound and visual feedback — all synthesized via Web Audio API, no external resources needed.

Double-click `index.html` and your baby can start smashing the keyboard.

## Features

### Audio
- **4 keyboard rows, 4 instruments** — Number row (music box / sine+overtone), top row (flute / sine+LFO vibrato), home row (piano / triangle), bottom row (cello / sawtooth+triangle sub)
- **C major pentatonic scale** — Only consonant notes (C-D-E-G-A), impossible to hit a wrong note
- **Multi-press chords** — Multiple keys play simultaneously, pentatonic harmony ensures it always sounds good
- **Speed reward** — Faster pressing increases volume and particle density (5s sliding window)
- **Surprise scale** — 3% chance of a C major ascending scale burst (C5-D5-E5-F5-G5-A5)
- **Space chord** — C major arpeggio (C-E-G) + full-screen firework
- All synthesized via Web Audio API — no audio files, no network

### Visual
- **Per-key color** — Each key maps to a unique HSL hue, evenly distributed across the spectrum
- **Emoji + geometry mix** — 50% chance of emoji (animals, fruits, plants) vs. geometric shapes (circle, star, diamond, blob, ring)
- **3D spheres** — Circles rendered with radial gradient + multiple box-shadows for a 3D ball effect
- **Burst particles** — 5–18 colored particles explode from the keypress position
- **Floating fade animation** — Elements scale up, float, and fade out over 5 seconds
- **Canvas comet trail** — Mouse cursor leaves a comet-like trail with multiple shapes; head is largest, tail fades away
- **Full-screen firework** — Space bar triggers 3-layer concentric particle rings + center flash
- **Combo easter egg** — 5+ keypresses within 2 seconds triggers screen flash + giant emoji
- **Ambient idle** — After 10s of inactivity, floating light dots + center emoji appear to invite interaction

### Parent Features
- **Safe exit** — Press Esc twice, or click the back button (top-left)
- **System key interception** — F12, F11 and most system keys are captured to prevent interruptions
- **Touch support** — Screen divided into 3 zones mapped to keyboard rows
- **Full-screen auto-enter** — Click anywhere to enter full-screen mode

## How to Use

1. Open `index.html` in a browser (Chrome, Edge, or Firefox recommended)
2. Click anywhere to enter full-screen mode
3. Let your baby smash the keyboard!
4. Press Esc twice to exit

## Technical

| Aspect | Approach |
|--------|----------|
| Dependencies | Zero — no CDN, no audio files, no images |
| Audio | Web Audio API, synthesized at runtime |
| Animations | CSS `animation` GPU-accelerated (float, pop, particle) |
| Mouse trail | Canvas 2D with `requestAnimationFrame` |
| Keyboard | Capture-phase listeners for F12/F11 interception |
| Touch | Touch events with 3-zone mapping |
| File size | ~24KB single HTML file |
| Compatibility | Chrome, Edge, Firefox, Safari |

## License

MIT
