# CK42X Brain H4x Manifestation Lab

> gold on black. sting once.

A static, local-first manifestation and state-training tool for imaginative rehearsal, sleep-onset practice, inertia check-ins, crossing logs, and recognition notes.

The app is a single-page browser tool: no backend, no account system, no telemetry, and no live API calls.

## Live app

- GitHub Pages: https://lordbuffcloud.github.io/ck42x-brain-h4x-manifestation/
- CK42X listing: https://www.ck42x.com/tools/brain-h4x-manifestation

## Features

- Active assumption builder with sensory specificity prompts
- Timed sustained-state practice with optional WebAudio binaural drone
- Sleep-onset/SATS guidance flow
- Inertia check-ins and trend sparkline
- Crossing and recognition logs
- Export JSON, Import JSON, and Reset Local Data controls

## Data and privacy

All personal entries are stored in this browser's `localStorage` under the `ck42x.brainH4x.manifestation.*` namespace. Nothing is sent to a server. Export a JSON backup before switching devices or clearing browser data.

This is a reflection and attention-training tool. It is not medical, mental-health, legal, or financial advice.

## Run locally

Any static file server works:

```bash
python3 -m http.server 4175
```

Then open `http://127.0.0.1:4175/`.

## License

MIT.
