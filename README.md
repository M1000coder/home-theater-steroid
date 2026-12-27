# 🎬 Home Theater Steroid

**Screen, sound and seating for movie nights.**

Built for home cinema builders and film fans: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Watch log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Home Theater Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Screen width: Diagonal (in) = 65, Aspect factor = 0.87 → **143.64 cm**
- Viewing distance: Screen width (m) = 1.44, Factor = 1.6 → **2.30 m**
- Throw distance: Screen width (m) = 1.44, Throw ratio = 1.4 → **2.02 m**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/home-theater-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Watch log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Screen width** (cm)
- **Viewing distance** (m)
- **Throw distance** (m)
- **Speaker angle** (degrees)
- **Subwoofer crossover** (Hz)
- **Room volume** (m3)
- **Projector brightness** (lumens)
- **Movie marathon time** (hours)
- **Popcorn for guests** (g)
- **Setup cost per film** (€)
- **Acoustic panels area** (m2)
- **Streaming data** (GB)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
