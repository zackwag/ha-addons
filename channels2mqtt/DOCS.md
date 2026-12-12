# Channels2MQTT

Publishes Channels DVR recordings and upcoming scheduled shows to Home Assistant as sensors via MQTT Discovery. See the [project README](https://github.com/zackwag/channels2mqtt) for the sensors it creates and example automations.

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| `channels_host` | — | Channels DVR server IP or hostname |
| `channels_port` | `8089` | Channels DVR server port |
| `mqtt_host` | `core-mosquitto` | MQTT broker host; the default is the Mosquitto broker app |
| `mqtt_port` | `1883` | MQTT broker port |
| `mqtt_user` | — | MQTT username |
| `mqtt_pass` | — | MQTT password |
| `poll_interval` | `60` | Poll interval in seconds |
| `latest_include_watched` | `false` | Include watched recordings in the latest recording sensor |
| `all_include_watched` | `false` | Include watched recordings in the all recordings sensor |
| `latest_include_in_progress` | `false` | Include in-progress recordings in the latest recording sensor |
| `include_imports` | `true` | Include imported/watched-folder recordings (those without a channel) |
| `mqtt_topic` | `channels2mqtt/latest_recording` | Latest recording state topic |
| `upcoming_topic` | `channels2mqtt/upcoming_recordings` | Upcoming recordings state topic |
| `all_recordings_topic` | `channels2mqtt/all_recordings` | All recordings state topic |
