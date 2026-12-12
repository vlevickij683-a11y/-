# PAWN DOOM V2

## Main menu
Landscape layout: animated fictional monster comedy scene on the left; right column with Start Game, Continue, Credits in that order. Continue disabled without a valid save. Show V2.0 in a bottom corner. Fade music between menu and gameplay. Credits include asset authors and licenses.

## Saving
Every 10 seconds during active gameplay, on level transition and app background. Capture a small immutable game-state snapshot on the simulation thread; serialize and write using a single background worker, coalescing pending snapshots. Use atomic replacement and retain a previous valid snapshot. Validate schema version on load. Persist player position, health, armor, loaded ammunition, level seed, enemies and progress. Starting a new game must confirm before replacing existing progress. Measure frame timing on Android; zero stalls cannot be guaranteed without profiling.

## Visual direction
Industrial environments, laboratories, tunnels, technical rooms and a fictional boss arena. Ambient particles, contrasting lighting and modular procedural rooms. Touch analog controls. Preserve V1 archive unchanged.

## Status
Design specification only; implementation and device testing pending.
