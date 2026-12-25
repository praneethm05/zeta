# Working on Zeta

Zeta is a React Native research app on Expo SDK 54. Read the matching docs before using an Expo API: https://docs.expo.dev/versions/v54.0.0/

## Commands

- Install: `npm ci`
- Run: `npx expo start`
- Check: `npm run typecheck`

## Rules

- Timing, phases, spawning and `SessionData` fields affect research data. Do not change them as a side effect of other work.
- Keep participant data on the device unless the user exports it.
- Never commit real participant data.
- Keep the app compatible with Expo Go.
