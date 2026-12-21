# cats-cradle

An interactive Cat's Cradle string-game simulator in a single self-contained HTML file (HTML + CSS + vanilla JavaScript on Canvas, no dependencies).

## Run it

Open `index.html` in any modern browser — no build step or server needed. Hand tracking needs a webcam, an internet connection the first time, and a page opened directly in the browser (camera access is blocked inside most embedded previews).

## Features

- **String physics:** a closed 240-segment Verlet rope with tension, elasticity, gravity and damping. Segments have a hard max-stretch clamp, and fingers can't pull the string past its length. Strands on the same layer collide with each other, and loops slide around fingertips.
- **Two players' hands:** 20 draggable fingertip anchors. Pinch a strand and drop it on a finger to loop it on, or lift a loop off to move it. A Pin/Lock tool holds fingers in place, and multi-touch works.
- **Guided Tutorial:** walks through Position 1 → Opening A → Soldier's Bed → Candles → Manger → Diamonds → Cat's Eye → Fish in a Dish. The strands to pick up glow, target rings pulse on the right fingers, and each step can auto-perform.
- **Free Play:** morph into any preset, reset, or undo.
- **Look:** braided string texture, drop shadows, and a gap cut into the lower strand at every crossing. Materials: Neon Yarn, Red Twine, Rainbow Cord.

- **✨ String on my real fingers (AR):** a full-screen mirror of your webcam with a glowing string figure drawn on your actual fingertips. There are eight figures: Opening A, Cat's Whiskers, Jacob's Ladder, Eiffel Tower, Witch's Broom, Star, Inuit Net and Cat's Eye. Effects include neon trails, sparks, light pulses travelling along the string, and a gap where one strand passes over another. Make a fist to switch figures, or yank your hands apart to snap the string and watch it re-form. There are five colour themes and a 📸 snapshot button, and demo hands are available when there's no camera.
- **Use your real hands (webcam):** press 📷 and your fingertips drive the pegs. Pinch thumb and index to grab a strand, then open them over another fingertip to loop it on. It can track one player's hands, either player, or two people at once. Tracking runs in the browser with MediaPipe Hand Landmarker, which is downloaded on demand (about 8 MB, first use only), and no video leaves the device.
- **Real string guide:** step-by-step instructions for making figures with a physical loop of string: Opening A, the two-player Cat's Cradle game, and Jacob's Ladder. It also covers string tips and the terms instructions use, and each figure can be shown in the simulator.

Keyboard: `Space` auto-steps, `Ctrl/Cmd+Z` undoes, `R` resets, `L` toggles the lock tool, `H` turns hand tracking on or off, `G` opens the guide, `A` opens AR mode (in AR: `←`/`→` change figure, `Esc` closes).

Each figure is a stylised 2D route that looks like the named figure. It does not simulate the real 3D topology.
