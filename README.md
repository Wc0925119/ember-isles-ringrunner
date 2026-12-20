# Ember Isles Ringrunner

[![Make the best flight game on make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![Entry rank](https://make.fun/badge/best-flight-game-20261220-1200/Wc0925119/ember-isles-ringrunner/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![Entry reward](https://make.fun/badge/best-flight-game-20261220-1200/Wc0925119/ember-isles-ringrunner/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

An original offline flight game for the make.fun bounty
[Make the best flight game](https://make.fun/bounty/best-flight-game-20261220-1200).
At dusk over a volcanic archipelago, take off from the island strip in chase
view — lit instrument cluster and HUD altitude, speed and heading always in
frame — thread all eight glowing rings in order over ocean, islands and
volcano, then land back on the home runway before dark.

## Play

Open `game/index.html` in a desktop browser (Chrome recommended). It plays
entirely offline from its own files — no network requests, no external assets;
all art is drawn in code and all sound is synthesized with WebAudio.

To build the entry output with Node.js 22 or later:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` through the vendored make.fun library in
`vendor/makefun-game.ts`.

## Controls

| Input | Action |
| --- | --- |
| Shift / Ctrl (or + / -) | Throttle up / down |
| W / S or ↑ / ↓ | Pitch (pull W to lift off once fast enough) |
| A / D or ← / → | Bank and turn |
| Mouse | Steer (move to bank and pitch) |
| Space | Brake / flaps |
| P | Pause |
| R | Restart |

## The flight

- **Take off** down the lit strip; rotate above roughly 190 km/h.
- **Thread the gold ring** — the arrow and minimap point to the next one, and a
  pillar of light marks it over the isles. Each ring scores, faster is better.
- **Land** back on the strip after the last ring for a time bonus. Landing
  early, splashing down, or meeting a hillside all end the flight, as does
  nightfall at five minutes.
- Watch the lit instrument cluster and HUD: altitude, speed and heading are
  always in view, along with throttle, score, ring count and flight time.

## License

MIT — see `LICENSE`.

---

Built for [make.fun](https://make.fun) — see the bounty page above.
