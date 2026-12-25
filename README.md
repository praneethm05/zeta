<p align="center">
  <img src="assets/AppLogo.png" alt="Zeta logo" width="120">
</p>

# Zeta

[![Typecheck](https://github.com/praneethm05/zeta/actions/workflows/typecheck.yml/badge.svg)](https://github.com/praneethm05/zeta/actions/workflows/typecheck.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Zeta is an open-source mobile game for studying reaction time, attention and target selection. Participants tap planets during a 60-second round, and the app records every trial as structured JSON that can be exported for analysis.

It was built for cognitive research at Christ University, Bangalore, with React Native, Expo and TypeScript. It runs on iOS and Android, needs no account or server, and works in Expo Go.

## Why Zeta

A reaction-time average alone does not explain why someone tapped one target before another. For each successful tap, Zeta also records the other planets on screen, with their colour, size and position. That makes it possible to study choice as well as speed.

- **Three load phases** in every round, from isolated targets to a crowded screen
- **Balanced presentation**: all 9 screen zones and all 6 colours are drawn from shuffled queues
- **Trial-level data** for hits, expired targets and missed taps
- **Local by default**: sessions stay on the device until someone exports them
- **Configurable animation**: spawn and destroy animations can be switched off

## Quick start

You need Node.js 20.19 or later and a phone with a version of Expo Go that supports SDK 54.

```bash
git clone https://github.com/praneethm05/zeta.git
cd zeta
npm ci
npx expo start
```

Scan the QR code with your phone to open the app.

## How a round works

| Phase | Time | Max planets | Spawn interval | Planet size | Lifespan |
|---|---|---|---|---|---|
| 1. Isolation | 0-20 s | 2 | 1.5 s | 80-150 px | 4.5-7.0 s |
| 2. Selection set | 20-40 s | 5 | 1.2 s | 65-135 px | 3.5-5.5 s |
| 3. High load | 40-60 s | 8 | 0.9 s | 55-115 px | 2.5-4.0 s |

The participant completes a short profile, plays the round and sees a results summary. Shaking the phone five times pauses the round. Quitting or restarting from there discards it, so partial rounds are never saved.

The phase settings are in `getResearchPhase()` in [`screens/GameScreen.tsx`](screens/GameScreen.tsx).

## Data

Each completed round is one `SessionData` record:

| Group | What it contains |
|---|---|
| Participant | Name or initials, age, dominant hand, gender, gaming frequency |
| Summary | Score, hit rate, reaction times overall and by phase, missed taps |
| `trials` | Planet colour, size, zone, position, lifespan and outcome; hits add tap position, reaction time and the other planets on screen |
| `missed_taps` | Position, time and phase of taps that hit no planet |

The full types are in [`utils/dataLogger.ts`](utils/dataLogger.ts).

**To export:** long-press the score on the results screen. You can share one session, one participant's sessions or everything on the device as JSON.

### Privacy

Records include personal details and are stored unencrypted in the app's local storage. Use participant codes instead of names. The app does not include a consent form, so collect consent separately before a study.

### Measurement limits

- Timing uses JavaScript's `Date.now()`, not native touch timestamps. Zeta has not been validated against laboratory equipment.
- With spawn animation on, the reaction clock resets when the animation finishes. A tap before that is timed from when the planet first appeared. Turn the animation off for a single, consistent starting point.
- With destroy animation on, a hit is logged after the 220 ms animation. This affects the recorded list of other planets, but not `reaction_ms`. Turn it off when studying target choice.

## Project structure

```
App.tsx                  Screen flow: welcome, profile, game, results
WelcomeScreen.tsx        Landing screen, settings and stored data
screens/
  OnboardingScreen.tsx   Participant profile
  GameScreen.tsx         Timer, phases, spawning and trial capture
  PlanetObject.tsx       Planet rendering, animation and reaction timing
  ResultsScreen.tsx      Summary, history and export
utils/dataLogger.ts      Data types, session summary and local storage
```

## Contributing

Bug reports, timing improvements and new analysis fields are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, especially the section on changes that affect research data.

Zeta is maintained by [Praneeth M](https://github.com/praneethm05).

## License

[MIT](LICENSE)
