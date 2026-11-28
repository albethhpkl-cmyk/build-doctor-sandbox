# build-doctor-sandbox

Demo target for [Build Doctor](https://github.com/albethhpkl-cmyk/build-doctor) (Agentware Hackathon 2026, Developer Workflow track).

A tiny Node project with a **deliberately failing build**: `src/dates.js` formats a UTC deadline with the runner's local timezone, so `test/dates.test.js` fails on CI runners ahead of UTC (this workflow runs with `TZ: Pacific/Auckland`, UTC+13 — expected `2026-11-30`, received `2026-12-01`).

Build Doctor watches this repo's Actions runs, diagnoses the timezone bug, verifies the UTC fix in a scratch repro, and files the fix as a **draft PR**. It never merges.

```bash
npm test   # fails under TZ=Pacific/Auckland, passes elsewhere — that is the bug
```
