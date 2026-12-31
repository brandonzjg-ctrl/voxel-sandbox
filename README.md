# Voxel Sandbox

A Minecraft-style voxel world in a single HTML file. Three.js is vendored in `lib/three.min.js` — no build step, no server code. Open `index.html` in a desktop browser (Chrome/Chromium recommended: it uses pointer lock, fullscreen and WebAudio).

## Play

- Open `index.html` directly, or serve the folder: `python3 -m http.server 57700` → http://127.0.0.1:57700/
- Click **Click to play**, press **H** for the in-game help, **F** for fullscreen.
- The full notes — the world, your body, the heart and the ECG Monitor, lightning, villagers, water and growing — live in `notes.html`, linked from the title screen (**Notes & controls →**) and from the in-game help panel.

## Controls

| Action | Keys |
|---|---|
| Move | W A S D |
| Look | Mouse |
| Fly up / down | Space / Shift |
| Boost (faster, burns stamina) | R |
| Inventory / craft | E or I (Esc closes) |
| Mine / attack | Hold left click |
| Place block / use item | Right click |
| Hotbar | 1–9 / mouse wheel |
| Fullscreen | F or the top-right button |
| Creative mode | M |
| Third-person view | V |
| Help | H |
| Release mouse | Esc |

## What's in the game

- **Endless generated world** — plains, hills, mountains, forests, beaches, lakes, rivers, caves. Chunks stream in as you explore; coal, iron, diamond, emerald and netherite ore seams; trees (some pine), wildflowers, mushrooms that sprout after rain in shady groves.
- **Mining, smelting, crafting** — tiered pickaxes, furnaces, ingots, tools, shears, beds, torches, chests, iron armour, a 3×3 crafting grid in the inventory (with a paper doll of what you're wearing).
- **Day, night and weather** — the Cleanup Crew (zombies, skeletons, spiders, creepers) comes out at night, and torches keep them away. Rain can bring lightning: standing in the open (and carrying metal) draws bolts, and a full iron set reflects them.
- **Villages** — four named villagers with jobs and personalities who craft and trade: farmers, blacksmiths, librarians, clerics, butchers, masons.
- **Farming & advanced growing** — wheat, radish, pumpkin, watermelon, potato, carrot and tomato on farmland; rice in shallow water. Peas keep producing when picked, peanuts flower then bear at the base, blueberry bushes re-berry, and apple and orange saplings grow into fruit trees whose canopies fruit again and again. Wild fruit trees hide among the forest oaks.
- **A living body** — hearts and blood, hunger, thirst, stamina, greens, lungs/oxygen and germs: eat, drink (smelt a filled bottle to make it safe), and watch the bars.
- **A 10-stage heart & the ECG Monitor** — shock, lightning, a gut infection or a weak heart can tip your heart into a rhythm disorder: tachycardia → bigeminy → atrial flutter → AFib → AV fusion → ventricular tachycardia → VFib → unstable VT → PEA → flatline. Rest, a Medkit, a bed or the ECG Monitor (right-click to read your heart, stand still to stabilize) can bring it back. The monitor draws the ECG-sandbox waveform engine: real P-QRS-T complexes and all 17 ECG-sandbox rhythms, from sinus and bradycardia to coarse and fine VFib, asystole and PEA.
- **Creative mode** — M: no mob damage, 1e39 of everything.

## Single-file build

`voxel-sandbox.html` is the whole game in one portable file — Three.js is inlined, so it runs on its own with no folder around it. Rebuild after editing `index.html` or `lib/three.min.js`:

```bash
python3 make-standalone.py
```

## Files

- `index.html` — the whole game (HTML + CSS + JS) + `lib/three.min.js`.
- `lib/three.min.js` — Three.js UMD build, vendored.
- `make-standalone.py` — builds `voxel-sandbox.html` (index.html with Three.js inlined).
- `notes.html` — the notes & controls page (the game's long title-screen text lives here).

## Entry gate

The page opens with the same one-time entry gate as the hub (brandonzjg-ctrl.github.io): player
name, birthdate, parent/guardian's Gmail when under 13, Valley Policies tick, then a 6-digit seal
code shown on the slip. The card is stored in `localStorage` `sandbox-hub-card-v1`, shared with the
hub and the other sandboxes on GitHub Pages, so entering on any one of them signs you in
everywhere and the browser remembers you. `window.__gate.status()` → `'passed' | 'pending'`,
`window.__gate.state()`, `window.__gatePass()` hook. The `<!-- sandbox-gate:start -->` block sits
right after `<meta charset>` and blocks the game's keys while it is up.
