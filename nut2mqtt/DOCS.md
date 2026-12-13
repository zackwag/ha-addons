# NUT2MQTT

Publishes UPS status from [Network UPS Tools](https://networkupstools.org/) to Home Assistant via MQTT Discovery, with optional buttons and switches for NUT instant commands. See the [project README](https://github.com/zackwag/nut2mqtt) for the entities it creates.

The app runs the NUT driver and server for UPSes plugged into this machine by USB, and one bridge per UPS. It can also bridge UPSes on other NUT servers.

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| `mqtt_broker` | `core-mosquitto` | MQTT broker host; the default is the Mosquitto broker app |
| `mqtt_port` | `1883` | MQTT broker port |
| `mqtt_username` | — | MQTT username |
| `mqtt_password` | — | MQTT password |
| `upses` | one USB UPS | The UPSes to bridge; see below |
| `sensors` | none | Changes or additions to the default sensors; see below |

Each entry in `upses` has:

| Field | Required | Description |
| --- | --- | --- |
| `friendly_name` | yes | Home Assistant device name. Entity IDs come from it, so each UPS needs its own |
| `name` | yes | UPS name on its NUT server, such as `ups` |
| `host` | no | Leave blank for a UPS plugged into this machine by USB. For a UPS on another NUT server, that server's address |
| `driver` | no | NUT driver for a USB UPS. Defaults to `usbhid-ups`; many cheaper units need `nutdrv_qx` |
| `upscmd_username` | no | Adds buttons and switches for instant commands, such as muting the beeper. For a USB UPS the app creates this NUT user |
| `upscmd_password` | no | Password for `upscmd_username` |
| `exclude` | no | Keys of default sensors, buttons or switches to leave out, such as `input.transfer.high` |
| `driver_options` | no | Extra `ups.conf` lines for a USB UPS, such as `offdelay = 600` |

### Sensors

Each UPS starts with the sensors, buttons and switches in [`config.yaml.example`](https://github.com/zackwag/nut2mqtt/blob/main/config.yaml.example). Each `sensors` entry changes one of those sensors or adds a new one:

| Field | Required | Description |
| --- | --- | --- |
| `ups` | yes | The UPS's `friendly_name` |
| `key` | yes | NUT variable, such as `device.serial`. Run `upsc` on the NUT server to see what the UPS reports |
| `friendly_name` | for a new key | Entity name |
| `unit` | no | Unit of measurement |
| `device_class` | no | Home Assistant device class |
| `state_class` | no | `measurement`, `total` or `total_increasing` |
| `icon` | no | Such as `mdi:identifier` |
| `entity_category` | no | `diagnostic` or `config` |

For a default key, only the fields you set change.

### A USB UPS

If Home Assistant runs in a VM, pass the UPS through to the VM. In Proxmox, that's the VM's Hardware → Add → USB Device → Use USB Vendor/Device ID.

### A UPS on another NUT server

On that server, `upsd.conf` must listen on the network (`LISTEN 0.0.0.0 3493`). For instant commands, its `upsd.users` must have the user from `upscmd_username`, with `instcmds` for the commands in use.

## Moving from the container or a standalone bridge

Stop the old bridge first. Use the same `friendly_name` as its `ups.friendly_name` so the entity IDs stay the same.

A bridge that used to run on the NUT server itself now reaches it over the network, so its device identifier changes. Home Assistant moves its entities to a new device, and you can delete the empty old one.
