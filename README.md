# Tournament boards

TV displays for tournaments at the Sheboygan Lakers Ice Center, run on the rink TVs through PiSignage. Every page is laid out for a 1920×1080 (16:9) screen.

Pages are organised as `YEAR/TOURNAMENT-NAME/` and served by GitHub Pages at
`https://sheboyganlakerstech.github.io/tournament-boards/YEAR/TOURNAMENT-NAME/`.

When a tournament ends, add its folder to `exclude` in `_config.yml`. The files stay in the repo but the pages go offline. Don't add a `.nojekyll` file, because it makes GitHub Pages ignore that list.

## 2027 / Shoreline Showdown (Pee Wee C/Silver, Squirt B, Jan 8–10)

- `2027/shoreline-showdown/` is a placeholder until GameSheet is set up. Build the scoreboard from `2026/lakefront-faceoff/index.html`.
- `2027/shoreline-showdown/coming-soon.html` is the advertisement to run before the tournament, with a countdown to January 8.
- `2027/shoreline-showdown/social.png` is the same advertisement without the countdown, sized for social media posts (1080×1350). It is a picture of `social.html`; after editing that page, make it again by running this in the tournament folder:
  `google-chrome --headless --hide-scrollbars --window-size=1080,1350 --virtual-time-budget=8000 --screenshot=social.png "file://$PWD/social.html"`
- `2027/shoreline-showdown/welcome.html` is the welcome slide, with the presenting sponsor and a QR code to the tournament page.

## 2026 / Lakefront Face-Off (Pee Wee B, Squirt C, Dec 11–13)

**Ended, no longer published.** Kept here as a reference for setting up new tournaments. To publish it again, remove its line from `_config.yml`.

- `2026/lakefront-faceoff/` is the scoreboard. It rotates through GameSheet games, standings and brackets for both tournaments. Sizing, crop and scroll settings are at the top of its script.
- `2026/lakefront-faceoff/welcome.html` is the welcome slide, with the presenting sponsor and a QR code to the tournament page.

Add `?view=N` (1–6) to the scoreboard address to hold one view on screen, or `?view=N&measure` to read off page heights.

To preview locally, run `python3 -m http.server` in this folder. Opening the files straight from disk won't work, because GameSheet refuses to load inside a page opened that way.
