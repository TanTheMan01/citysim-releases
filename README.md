# citysim-releases

Public download channel for **CitySim** (D&D city-campaign tracker).
The source code lives in a **private** repository; this repo only carries
what friends' apps need to download — no credentials required.

## What's here

- `citysim.db` — the live campaign database (latest state). The CitySim app
  checks this automatically and offers to update; a copy of your previous
  database is always kept before replacing it.
- `citysim.db.meta` — sha256 + month label of `citysim.db` (how the app
  knows whether an update exists).
- **Releases** (tab above) — versioned app builds: `CitySim-<ver>-windows-x86_64.zip`,
  `CitySim-<ver>-darwin-arm64.zip`, `CitySim-<ver>-linux-x86_64.zip`
  (each bundles the campaign DB of that moment), plus the portable zip.

## Do not edit by hand

Files here are published by scripts in the private repo:

- `scripts/publish-db.sh` — pushes the latest `data/citysim.db` + meta
- `scripts/publish-release.sh` — creates the versioned release with the
  CI-built binary zips

Editing here by hand will desync `citysim.db.meta` from `citysim.db`.