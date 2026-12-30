SQUASH TABATA TIMER
===================

A single-file, mobile-friendly Tabata and interval timer designed for squash
conditioning and court drills. Built with vanilla HTML, CSS, and JavaScript
with no external dependencies.

FEATURES
--------
- Squash-themed UI:
  - Glass court floor SVG proportioned to WSF singles court dimensions
    (6.40m x 9.75m), including the short line, half-court T-line, and both
    service boxes.
  - Extra-dimmed court markings on the landing/idle screen with a dark radial
    scrim so text and controls stay readable.
  - Color-coded phases:
    - Idle / Ready: Slate (#0f172a)
    - Warmup: Amber (#b45309)
    - Work: Court Green (#047857)
    - Rest: Red (#b91c1c)
    - Complete: Indigo (#312e81)
- Presets (all with a 10s warmup):
  - 60:10 x 20 (60s work, 10s rest, 20 rounds)
  - 50:10 x 16 (50s work, 10s rest, 16 rounds)
  - 48:12 x 16 (48s work, 12s rest, 16 rounds)
- Custom steppers:
  - Adjust Warmup/Warn (0-60s), Rounds (1-30), Work (5-180s), and Rest
    (0-120s).
- Running controls:
  - Stacked PAUSE/RESUME, SKIP, and RESET buttons while a session is active.
  - Large current-round readout (Round X of Y) and total remaining time.
- Audio & Screen Wake Lock:
  - Web Audio API tones for phase changes and 3-second countdowns (toggleable).
  - Screen Wake Lock API to keep the display awake on supported HTTPS browsers.

LOCAL TESTING
-----------
1. Place index.html in a folder.
2. Serve the folder over HTTP (recommended for Web Audio and Wake Lock):
     python -m http.server 8000
3. Open http://localhost:8000 in Chrome or Safari.

DEPLOYMENT (GITHUB PAGES)
-------------------------
1. Commit index.html to the root of your repository.
2. Enable GitHub Pages in repository settings.
3. On iPhone/iPad Safari, open the site and tap Share > Add to Home Screen
   for full-screen app-like use. After updates, do a hard refresh or reopen
   the tab/web app to clear cached assets.