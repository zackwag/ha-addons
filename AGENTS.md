# AGENTS.md

## Project overview

A Home Assistant app (formerly add-on) repository for zackwag's `*2mqtt` bridges. Each app is a folder whose `Dockerfile` builds from the bridge's published Docker Hub image; nothing is built or published by this repo's CI.

## Repository structure

- `repository.yaml` — app repository metadata read by the Supervisor
- `<app>/config.yaml` — app manifest: version, arches, options and schema
- `<app>/Dockerfile` — a single `FROM` line on the bridge's published image; the Supervisor builds it on the device
- `<app>/translations/en.yaml` — option names and descriptions shown in the configuration tab
- `<app>/icon.png` — store icon, from home-assistant/brands when the brand exists
- `<app>/DOCS.md` — shown on the app's Documentation tab
- `<app>/CHANGELOG.md` — written by release-please; shown in the update dialog

## Versions

Each app is a release-please package (`release-please-config.json`), tagged `<app>-vX.Y.Z`, with its version in `config.yaml` (updated through release-please's YAML updater, which rewrites the whole file in its own formatting, so comments there don't survive). Don't bump versions or edit `CHANGELOG.md` by hand.

The app's version is independent of its bridge's. The bridge's version lives only in the `Dockerfile`'s `FROM` tag, which the bridge's release workflow bumps with a PR here: `fix(<app>): update to X.Y.Z` for a bridge patch release, `feat(<app>): …` otherwise. Don't add Dependabot's `docker` ecosystem, or it would open duplicate `FROM` bumps.

Home Assistant only applies `config.yaml` and translation changes to installed apps when the app's version changes, so app-only changes need a release too.

## Adding an app

1. Add a folder following `channels2mqtt/`: `config.yaml` (no `image:`), `Dockerfile`, `translations/en.yaml`, `icon.png`, `DOCS.md` but no `CHANGELOG.md`; release-please creates it on the first release.
1. Add it to `packages` in `release-please-config.json` and to `.release-please-manifest.json` at its starting version.
1. Add a linter step for it to the `Add-on Lint` job in `.github/workflows/lint.yml`.
1. Add it to the list in `README.md`.
1. In the bridge's repo, add the `FROM` bump step to its release workflow (see channels2mqtt's `release-please.yml`).

## Commit and PR conventions

- Conventional Commits for PR titles, scoped to the app, e.g. `feat(channels2mqtt): update to 1.7.0`.
- Squash merge only; `main` is protected and requires the `Conventional Commits`, `ShellCheck`, `actionlint` and `Add-on Lint` checks.
