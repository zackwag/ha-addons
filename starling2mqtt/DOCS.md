# Starling2MQTT

Bridges Nest devices from a Starling Home Hub to Home Assistant via MQTT Discovery, including control from Home Assistant and camera snapshots. See the [project README](https://github.com/zackwag/starling2mqtt) for the entities it creates and what each option does.

## Requirements

- A Starling Home Hub with **Developer Connect** enabled and an API key (Starling app → Developer Connect). Give the key `read`. Add `write` to control devices from Home Assistant and `camera` for snapshots.
- An MQTT broker, e.g. the Mosquitto broker app.

## Configuration

The options match the sections of the bridge's `config.yaml`: `starling`, `mqtt`, `devices`, `properties` and `snapshots`. At minimum, set the hub's host and API key and the MQTT username and password.

MQTT TLS isn't exposed as an option; it's meant for brokers outside Home Assistant.

## Moving from the standalone container

Stop the container before starting the app. Both use the MQTT client ID `starling2mqtt`, so running both makes the broker disconnect them in turn.

The app keeps `published_entities.json` in its own `/data`. Without the container's copy, the first start can't remove entities that were stale under the container; entities it still publishes are unaffected, because their unique IDs don't change.
