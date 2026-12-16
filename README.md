# Home Assistant Apps

Home Assistant apps (formerly add-ons) for my MQTT bridges.

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fzackwag%2Fha-addons)

## Apps

- [Channels2MQTT](channels2mqtt) — Channels DVR recordings and upcoming shows as Home Assistant sensors
- [Starling2MQTT](starling2mqtt) — Nest devices from a Starling Home Hub via MQTT Discovery
- [EcobeeAlerts2MQTT](ecobeealerts2mqtt) — ecobee thermostat reminders as Home Assistant binary sensors
- [NUT2MQTT](nut2mqtt) — UPS status and controls from Network UPS Tools, for local USB and remote UPSes
- [Pesetech2MQTT](pesetech2mqtt) — Pesetech/Lepu artificial skylights over Bluetooth Mesh

## Updates

Each app has its own version, separate from its bridge's. Its `Dockerfile` is a single `FROM` line on the bridge's published image, which the Supervisor builds on install and update. When a bridge releases, its release workflow opens a PR here bumping that `FROM` tag. release-please then opens a release PR for the app, and merging that is what offers the update in Home Assistant. App-only changes (options, translations, docs) release the same way.
