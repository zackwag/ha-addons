# Pesetech2MQTT

Controls Pesetech/Lepu artificial skylights over Bluetooth Mesh, with on/off, brightness and color temperature, as Home Assistant lights via MQTT Discovery. See the [project README](https://github.com/zackwag/pesetech2mqtt) for pairing the skylights and exporting the mesh file.

## Requirements

- An MQTT broker, such as the Mosquitto broker app, and the MQTT integration.
- A Bluetooth LE adapter on this machine, within range of a skylight. The app uses the first adapter (`hci0`); Bluetooth proxies don't work.

## First run

1. Provision the skylights and export the mesh file as described in the [project README](https://github.com/zackwag/pesetech2mqtt#pairing).
1. Fill in the MQTT options, then start the app once. It stops because the mesh file is missing, but Home Assistant creates its config folder: `app_configs/…_pesetech2mqtt`, or `addon_configs/…_pesetech2mqtt` in some file apps.
1. Copy the export into that folder as `pesetech_mesh.json`.
1. Turn on **Watchdog** so Home Assistant restarts the app if Bluetooth fails, then start it.

The app imports every skylight in the file on that start and reuses the saved configuration afterwards. The folder holds your mesh keys, so don't share it.

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| `mqtt_host` | `core-mosquitto` | MQTT broker host; the default is the Mosquitto broker app |
| `mqtt_port` | `1883` | MQTT broker port |
| `mqtt_username` | — | MQTT username |
| `mqtt_password` | — | MQTT password |

## Moving from the container

Stop the container first, since only one copy can use the skylights at a time. Then, before the first successful start, copy everything from the container's data folder into the app's config folder, including the hidden `.cache` folder. That keeps the gateway's identity on the mesh. Without it the app joins as a new node at the same address, and the skylights may ignore it.

The topics and entity IDs stay the same, so existing automations keep working.

## Bluetooth

On Home Assistant OS the app can use the same adapter as the Bluetooth integration. If either one becomes unreliable, disable the Bluetooth integration for that adapter and restart the app.
