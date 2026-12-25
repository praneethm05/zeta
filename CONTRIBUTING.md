# Contributing to Zeta

Thanks for helping improve Zeta.

## Report a problem

[Open an issue](https://github.com/praneethm05/zeta/issues) with the steps to reproduce it, your device and OS version, and whether the spawn and destroy animations were on. Never attach real participant data.

## Make a change

1. Fork the repository and create a branch from `main`.
2. Run `npm ci`, then `npx expo start`.
3. Make one focused change.
4. Run `npm run typecheck`.
5. Play a full round on a device or simulator and check the exported JSON.
6. Open a pull request that explains what changed and how you tested it.

## Changes that affect research data

Changes to timing, phases, spawning or recorded fields can make new sessions impossible to compare with old ones. For these changes:

- Open an issue before writing code.
- Describe the effect on existing data in the pull request.
- Do not rename a field in `SessionData` or change its meaning without discussing it first.
- Keep `reaction_ms` independent of visual effects that play after the tap.
