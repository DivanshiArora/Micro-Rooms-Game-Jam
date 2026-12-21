# Little Things, Big Worlds: Mystery Room

A 5-chamber HTML5 puzzle-platformer built as a single zero-dependency file (`index.html`) with Web Audio SFX, dynamic room themes, and local progress saving.

**Play Live:** [https://divanshiarora.github.io/Micro-Rooms-Game-Jam/](https://divanshiarora.github.io/Micro-Rooms-Game-Jam/)

## The 5 Rooms
1. **Big & Small Light:** Use blue and amber light zones to shrink or grow, press the heavy switch while Big, and escape.
2. **Shadow:** Step on lamp pads to cast shadow bridges across dark pits and unlock both plates.
3. **Gravity:** Flip gravity up and down to navigate hazards, hit both switches, and reach the exit.
4. **Weather:** Toggle strong crosswinds on and off to clear chasms and reach the exit plate.
5. **Magnetism:** Flip polarity (`N+` / `S-`) while watching the auto-flip countdown ring around your character.

## Controls
- **Move:** `Arrow Keys` or `WASD`
- **Jump:** `Space` / `Up` / `W` (Rooms 3–5)
- **Room Dial (Flip Gravity / Wind / Polarity):** `G`
- **Reset Room:** `R`
- **Mute / Unmute SFX:** `M`
- **Mobile:** On-screen touch pad included

## Features & Design Notes
- Single-file build (`index.html`) with no external assets or dependencies
- Procedural Web Audio sound effects (toggleable with `M`)
- Custom dark HUD with locked-room progression bar backed by `localStorage`
- Diegetic countdown ring for Room 5's auto-flipping polarity, screen shake feedback, and generous room timers with a 3-mistake limit per room

## Run Locally
Open `index.html` directly in any modern browser—no build step or server required.
