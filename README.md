# Ete Cafe — playable showcase

A phone-first 3D café tycoon / serve-the-tables game set in a seaside tea garden. Serve tea and toast, hire staff, unlock the beach, the grill and the evening dinner deck.

**▶ Play: https://oguzhanturkmen09.github.io/ete-cafe-showcase/**

Version: v17.4.1 · Language: Turkish (UI) · Works in any modern browser, best on a phone.

| Title | Gameplay (phone) | Gameplay (desktop) |
|---|---|---|
| ![](screenshots/01-title-phone.png) | ![](screenshots/02-gameplay-phone.png) | ![](screenshots/03-gameplay-desktop.png) |

## Highlights

- **One self-contained file.** The whole game is a single ~1.3 MB `index.html`: code, 3D engine (three.js), fonts and procedurally generated textures are embedded. No backend, no external requests.
- **Gameplay.** 4 chapters, a mastery track and a finale. Customers with patience, orders and tips, serve streaks, seven staff roles that coordinate, regulars with their own short stories, a day/night cycle and daily tasks.
- **Hybrid 3D + 2D.** A 3D scene with a 2D UI layer anchored to it, plus a full "Simple 2D" renderer as a fallback for weak phones (`?gfx=2d`).
- **Runs on weak phones.** Automatic quality steps, battery saver (30 fps), blank-screen and shader-error detection with safe modes.
- **No assets, no paid services.** All sounds are synthesized with WebAudio.
- **Saves that travel.** A checksummed save code moves progress between devices without a server.
- **Tested.** Game logic runs headless in Node with automated logic, layout and reachability checks, and an automated player runs the full game to measure pacing.

This repository contains the built game only.
