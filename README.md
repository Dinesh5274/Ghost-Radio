# G0230: Ghost Radio

A three-floor top-down survival horror game built with HTML5 Canvas and synthesized Web Audio — no external assets or downloads required.

## How to Play

Open `index.html` in any modern web browser and click **START GAME**.

1. Explore each floor of **Facility 09** while avoiding drifting entities.
2. Collect glowing **battery cells** (`+25%` battery, `+25` score) to keep your radio and flashlight powered.
3. Find the yellow **maintenance note** and press `E` to read the hidden target frequency.
4. Open the **Ghost Radio** with `SPACE`, tune to the target frequency (`A`/`D`), align the green wave with the gold reference wave (`W`/`S`), and hold `SPACE` for 1 second to lock the signal.
5. Once locked, reach the green **exit portal** and press `E` to advance.

## Controls

| Key | Action |
| --- | --- |
| `WASD` / Arrow Keys | Move (or tune/align inside the radio) |
| `E` | Inspect clue note / enter unlocked exit |
| `SPACE` | Open radio / hold 1s to lock aligned signal |
| `R` | Reset radio frequency and wave phase |
| `P` | Pause / resume |
| `M` | Toggle synthesized audio on / off |
| `ESC` | Close radio overlay |

## Floors

1. **Floor 01 — The First Signal** (180s, 1 entity)
2. **Floor 02 — The Distorted Signal** (165s, 2 entities, interference zones)
3. **Floor 03 — The Final Broadcast** (150s, 2 faster entities, interference zones)

## Features

- Synthesized Web Audio sound effects (footsteps, radio chirps, whispers, growls, heartbeat, ambient drone) with smooth fade and mute toggle
- Analog-style oscilloscope radio with `88–108 MHz` tuner dial, signal strength meter, wave alignment glow, and in-radio clue recall
- Directional flashlight beam that flickers on low battery
- Flickering emergency lamps, CRT scanline overlay, proximity danger vignette, and damage screen shake
- Collectible battery cells and persistent high score (`localStorage`)
- Pause/resume support, accessible live status regions, and pulsing low-resource HUD alerts

## Project Structure

- `index.html` — page structure, HUD pills, and controls
- `style.css` — dark facility theme, CRT scanlines, animations, and responsive layout
- `script.js` — game loop, level layouts, entity AI, radio mechanics, rendering, and Web Audio synthesizer
