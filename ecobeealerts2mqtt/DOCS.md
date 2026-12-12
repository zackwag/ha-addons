# EcobeeAlerts2MQTT

Publishes ecobee thermostat reminders (filter changes, maintenance and so on) to Home Assistant as binary sensors via MQTT Discovery: one per reminder, `on` while it's due. See the [project README](https://github.com/zackwag/ecobeeAlerts2mqtt) for how the entities behave.

## First run

1. Register a developer app at ecobee.com → Developer → Create New, with Authorization Method **ecobee PIN** and scope **Smart Read**. Put its API key in `ecobee_api_key`.
1. Start the app and open its Log tab. It prints a PIN and waits.
1. Go to ecobee.com → My Apps → Add Application and enter the PIN.

The app saves its refresh token and reuses it after restarts, so you only do this once.

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| `ecobee_api_key` | — | ecobee developer app API key |
| `ecobee_refresh_token` | — | Skips the PIN step; only used until the app has saved its own token |
| `mqtt_host` | `core-mosquitto` | MQTT broker host; the default is the Mosquitto broker app |
| `mqtt_port` | `1883` | MQTT broker port |
| `mqtt_username` | — | MQTT username |
| `mqtt_password` | — | MQTT password |
| `poll_interval_seconds` | `300` | Poll interval in seconds; ecobee limits API calls per hour |
| `reminders_only` | `false` | Only publish maintenance reminders, skipping alerts like a sensor's low battery |
| `mqtt_discovery_prefix` | `homeassistant` | MQTT Discovery prefix |
| `mqtt_topic_prefix` | `ecobeeAlerts2mqtt` | State topic prefix |

## Moving from the container

Stop the container first, since both connect with the MQTT client ID `ecobeeAlerts2mqtt`. To skip the PIN step, copy `refresh_token` from the container's `/data/ecobee_token.json` into `ecobee_refresh_token` before starting the app. The topics and entity IDs are the same, so existing automations keep working.
