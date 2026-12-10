# Drift: handover notes

## Version
v0.1.0 (MVP). `VERSION` in `index.html`, `version.json` and the cache name in `sw.js` must be bumped together.

## Files
- `index.html`: the whole game (HTML, CSS, JS)
- `manifest.json`, `sw.js`, `icons/`: PWA install + offline
- `version.json`: read by the in-game update check (menu screen only)

## How it works
- **Sound** (`createAudio`): pink-noise body (lowpass ~1.3 kHz), white-noise patter (bandpass ~2.8 kHz, slow LFO), brown-noise rumble (lowpass 320 Hz). Binaural: 200 Hz sine hard-left, 208 Hz hard-right through a ChannelMerger (8 Hz beat). Noise buffers are crossfaded at the loop point so there are no clicks. The audio context is only created inside the Begin tap. Master gain fades in over a few seconds.
- **Puzzle**: rounds go `[pairs, decoys]` = 3+2, 3+1, 2+1, 2+0, 1+1, then 1+0 forever. Speed drops 22% each round (floor 2.5 px/s). A "level" (rounds + minutes played) lowers two ceilings that only ever go down: screen brightness (to 25%) and volume (to 55% of the slider).
- **Fade-out**: 2 min (`IDLE_MS`) with no pointer/key input starts a 45 s (`FADE_MS`) fade of screen (black veil) and sound (squared curve). Then audio is stopped and the context closed, the animation loop stops, and the wake lock is released so the phone can sleep. A tap during the fade stops it at its current level (nothing gets brighter or louder; only touching the volume slider lifts the sound cap).
- **Morning**: the session `{start, end}` sits in localStorage. Reopening the app with one stored shows "Good morning" and how long Drift ran. Done clears it. Quitting to the menu by hand clears it (no morning screen). If the app was hidden for 20+ min mid-session, coming back counts as morning.
- **Wake lock**: requested on Begin so the screen doesn't lock and kill the audio mid-session; released when the fade ends.

## Kralnu Standard: how it was fitted to a sleep game
- Menu: Begin (primary), Settings, More (How to Play, What's New, Credits, Review, Support, Get Latest), Install (only when installable). Version bottom-right.
- **Deliberate deviation:** one Volume slider instead of separate Music/SFX. The brief asks for one slider, and Drift has no sound effects.
- Pause menu (faint icon top-right): Volume, Resume, How to Play, Main Menu.
- Update banner only shows on the menu, never during play (nothing may wake the player).
- No splash credit wording beyond "built with Claude"; full credit in Credits.

## Tested (v0.1.0)
Headless Chromium, Pixel 7 emulation, see the session report. Not tested on a real iPhone/Android device.

## Known limits
- iOS Safari: if the phone is locked, the browser suspends audio. The wake lock (iOS 16.4+) keeps the screen on so this shouldn't happen during a session; older iOS may lock and stop the sound early.
- `navigator.audioSession.type = 'playback'` is set so iOS plays with the silent switch on (Safari 17+). Older iOS will be silent with the ringer switch off.
- The binaural beat only works with headphones; through a speaker it's just a hum.
- An LCD screen still glows faintly when "black"; OLED phones are truly dark.
- `window.__drift` is a read-only debug hook used by the automated tests.

## Ideas for later (not in MVP on purpose)
More soundscapes/puzzles were explicitly out of scope for v0.1.0.
