# Jaykumar Pardeshi — Legendary Portfolio V6

## Why this is a rebuild
The previous versions experimented with wheel locking, discrete realm states, horizontal camera stages and multiple animation controllers. That produced visible jumps and competing motion.

V6 uses one principle:

**native browser scroll position is the master timeline.**

There is no wheel interception, no scroll lock and no stage-to-stage snapping.

Scroll progress continuously drives:
- camera translation and rotation
- map perspective/depth
- blood route progression
- moving beacon
- realm emergence
- information crossfade
- global progress indicator
- hero parallax

This makes the whole sequence behave like one continuous cinematic scene.

## Design direction
Original fantasy/medieval mechanical-map homage. No proprietary TV footage, music, logos or copied title assets are required.

## Deployment
Upload `index.html`, `westeros-hero.png`, and `resume.pdf` to a GitHub repository. Enable GitHub Pages from the repository's Pages settings.


## V8 motion philosophy
The map is now intentionally restrained. Scroll movement is primarily communicated by the red blood route:
the route progressively draws, a luminous blood marker travels along the exact SVG path, and a soft focus field follows it.
The terrain/camera moves only slightly, preserving geographic continuity and making the blood journey the dominant visual cue.


## V9 map treatment
The map is larger and more tactile, with layered relief, mountain ridges, forests, rivers, parchment-like shading and stronger depth.
The active blood position now creates a localized red atmospheric spill over the map. The current realm glows and pulses as the blood reaches it, while the route itself remains the dominant motion cue.


## V10 — Living Map Architecture
The map is now a fixed geographic world. Scroll progress is the master timeline:
one SVG blood path controls route reveal, the traveling blood marker, localized red atmospheric spill,
and landmark state. Seven original fantasy castles are anchored directly to the map coordinates.
Each landmark moves through dormant → approaching → active → passed states, with the active castle
lighting its windows and receiving a red blood glow. The map/camera no longer translates between realms,
so the blood journey stays geographically locked to the world.


## V11 chapter navigation
Each chapter can now be advanced with a single click using the fixed NEXT CHAPTER control.
Navigation uses native smooth scrolling with a restrained cinematic curtain/title transition, chapter progress dots, keyboard support, and clickable realm landmarks.
