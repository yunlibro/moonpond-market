# Moonpond Market — A Tiny Fishing Day

A cozy 90-second fishing day where a hat-wearing cat casts from a dock, fights the tension needle to land six species of fish, and sells every catch at the dock shop before sunset.

## How to play

1. **Hold** the button (or Space) to charge cast power, **release** to cast. Longer casts reach rarer fish.
2. Watch the bobber. When the **"!"** pops, **tap fast** to hook — too early scares the fish, too late loses it.
3. **Hold / release** to keep the tension needle inside the green zone. Too much tension snaps the line; too little lets the fish slip away. Fill the reel bar to land it.
4. Every landed fish is counted in the **Catch Log**, added to the species dex, and sold automatically for coins.
5. Spend coins mid-day in the **Dock Shop**: Glitter Bait (rarer fish), Bamboo Rod (wider safe zone), Warm Tea (+15 seconds).
6. The sky turns to sunset as the 90-second day runs out. Beat your best day total, saved locally.

## Features

- Complete loop: cast → wait → bite timing → tension reeling → catch counted → log + shop → sunset score
- 6 original species from Pond Minnow to the crowned Golden Moonfish, with rarity tiers, weights and coin values
- Animated pond: rippling water, bubbles, fish shadows, splashes, a bending rod, day-to-sunset sky
- Sound effects generated in code (no audio files), mutable
- Mouse, touch and keyboard (Space) controls; responsive layout for desktop and mobile
- **Fully offline**: one self-contained `game/index.html`, no network requests, no external assets or libraries
- Original art, names and code, drawn entirely with Canvas

## Tech

Single static HTML file with inline CSS/JS (Canvas 2D + WebAudio). Open `game/index.html` in desktop Chrome and play — nothing to install.

## License

MIT — see `LICENSE`.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with `buildDossier` from
`vendor/makefun-game.ts`, the make.fun dossier library copied unchanged from
the official kit. Screenshots are real renders of the game in a browser:
waiting on the bobber, the bite moment, reeling with the tension meter, and
the catch log with the dock shop.
