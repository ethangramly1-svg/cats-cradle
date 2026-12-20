# cats-cradle

An interactive Cat's Cradle string-game simulator in a single self-contained HTML file (HTML + CSS + vanilla JavaScript on Canvas, no dependencies).

## Run it

Open `index.html` in any modern browser — no build step or server needed.

## Features

- **String physics:** a closed 240-segment Verlet rope with tension, elasticity, gravity and damping. Segments have a hard max-stretch clamp, and fingers can't pull the string past its length. Strands on the same layer collide with each other, and loops slide around fingertips.
- **Two players' hands:** 20 draggable fingertip anchors. Pinch a strand and drop it on a finger to loop it on, or lift a loop off to move it. A Pin/Lock tool holds fingers in place, and multi-touch works.
- **Guided Tutorial:** walks through Position 1 → Opening A → Soldier's Bed → Candles → Manger → Diamonds → Cat's Eye → Fish in a Dish. The strands to pick up glow, target rings pulse on the right fingers, and each step can auto-perform.
- **Free Play:** morph into any preset, reset, or undo.
- **Look:** braided string texture, drop shadows, and a gap cut into the lower strand at every crossing. Materials: Neon Yarn, Red Twine, Rainbow Cord.

Keyboard: `Space` auto-steps, `Ctrl/Cmd+Z` undoes, `R` resets, `L` toggles the lock tool.

Each figure is a stylised 2D route that looks like the named figure. It does not simulate the real 3D topology.
