# Tournament boards

TV displays for tournaments at the Sheboygan Lakers Ice Center, run on the rink TVs through PiSignage. Every page is laid out for a 1920×1080 (16:9) screen.

Pages are organised as `YEAR/TOURNAMENT-NAME/` and served by GitHub Pages at
`https://sheboyganlakerstech.github.io/tournament-boards/YEAR/TOURNAMENT-NAME/`.

## 2026 / Lakefront Face-Off (Pee Wee B, Squirt C, Dec 11–13)

- `2026/lakefront-faceoff/` is the scoreboard. It rotates through GameSheet games, standings and brackets for both tournaments. Sizing, crop and scroll settings are at the top of its script.
- `2026/lakefront-faceoff/welcome.html` is the welcome slide, with the presenting sponsor and a QR code to the tournament page.

Add `?view=N` (1–6) to the scoreboard address to hold one view on screen, or `?view=N&measure` to read off page heights.

To preview locally, run `python3 -m http.server` in this folder. Opening the files straight from disk won't work, because GameSheet refuses to load inside a page opened that way.
