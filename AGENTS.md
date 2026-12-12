# AGENTS.md

## Project overview

A Home Assistant add-on repository for zackwag's `*2mqtt` bridges. Each add-on is a folder with a `config.yaml` whose `image:` points at the bridge's published Docker Hub image; nothing is built here.

## Repository structure

- `repository.yaml` — add-on repository metadata read by the Supervisor
- `<addon>/config.yaml` — add-on manifest: version, image, arches, options and schema
- `<addon>/DOCS.md` — shown on the add-on's Documentation tab
- `<addon>/CHANGELOG.md` — shown on update; links to the bridge's releases

## Versions

Each add-on's `version` must match a published tag of its image. Bridges' release workflows open a PR here bumping it after the image is pushed, so don't bump versions by hand. This repo has no release-please.

## Adding an add-on

1. Add a folder with `config.yaml`, `DOCS.md` and `CHANGELOG.md`, following `channels2mqtt/`.
1. Add a linter step for it to the `Add-on Lint` job in `.github/workflows/lint.yml`.
1. Add it to the list in `README.md`.
1. In the bridge's repo, add the version bump step to its release workflow (see channels2mqtt's `release-please.yml`).

## Commit and PR conventions

- Conventional Commits for PR titles, scoped to the add-on, e.g. `feat(channels2mqtt): update to 1.7.0`.
- Squash merge only; `main` is protected and requires the `Conventional Commits`, `ShellCheck`, `actionlint` and `Add-on Lint` checks.
