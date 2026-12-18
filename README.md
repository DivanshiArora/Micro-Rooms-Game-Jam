# Little Things, Big Worlds: Mystery Room

A 5-room browser-based puzzle game built in vanilla HTML, CSS, and JavaScript for the **Her Game Lab (HGL) First Steps Game Jam 2026** (theme: *"Little Things, Big Worlds"*).

Each room revolves around a small trigger that reshapes the rules of the space around you—light beams, shifting shadows, gravity flips, crosswinds, and magnetic polarity.

## Play

Open `index.html` in any modern browser, or enable **GitHub Pages** (`Settings → Pages → Branch: main / root`) to play it live.

## Rooms

1. **Big & Small Light** — Walk through Blue (shrink), Amber (grow), and Green (reset) light beams. Press the heavy switch while Big, then squeeze through the low passage to exit.
2. **Shadow** — Step on lamp pads to cast one solid shadow bridge at a time over dark pits. Hit both **KEY PLATE** and **EXIT PLATE** to unlock the door.
3. **Gravity** — Flip gravity up and down to navigate floors and ceilings past spikes and moving bars.
4. **Weather** — Toggle a strong crosswind on and off to carry jumps across chasms, or calm the air to clear tight spike strips.
5. **Magnetism** — Flip magnetic polarity (**N+** / **S-**) to ride alternating magnetic blocks over spike pits. Polarity auto-flips every **4.5s**, and you have **26s** on the clock to hit both coils and escape.

## Controls

- **Move:** Arrow keys (`←` `→` `↑` `↓`) or on-screen touch pad
- **Jump (Rooms 3–5):** `Space` or `↑`
- **Room Dial (Gravity / Wind / Polarity):** `G` or click the dial in the top-right corner
- **Reset Room:** `R`
- **Mute / Unmute Sound:** `M`

## Rules

- Each room has a countdown timer that starts on your first move.
- **2 mistakes max per room** (`Lives: ●●`). Hitting spikes, lethal red bars, or falling into a shadow pit costs a life; on the second mistake, the room restarts from the beginning.
- Each room displays a one-time intro card before you start.

## Tech Stack

- Single-file **HTML5 Canvas**, **CSS**, and **vanilla JavaScript** (zero dependencies)
- Synthesized sound effects via the **Web Audio API**