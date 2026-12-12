# NUT2MQTT

Publishes UPS status from [Network UPS Tools](https://networkupstools.org/) to Home Assistant via MQTT Discovery, with optional buttons and switches for NUT instant commands. See the [project README](https://github.com/zackwag/nut2mqtt) for the bridge config format.

The app runs the NUT driver and server for a UPS plugged into this machine by USB, and one bridge per UPS. Other UPSes can be bridged from the NUT servers they're already attached to.

## Setup

Everything lives in the app's config folder, `addon_configs/<id>_nut2mqtt` on the Samba share (or `/addon_configs/<id>_nut2mqtt` in the Studio Code Server or SSH apps). Install the app, then add:

- `nut/`, the NUT server config for the USB UPS: `nut.conf`, `ups.conf`, `upsd.conf` and `upsd.users`. Start from the [examples](https://github.com/zackwag/nut2mqtt/tree/main/nut). The section name in `ups.conf` (for example `[ups]`) is the UPS name.
- One bridge config per UPS, such as `den.yaml` and `office.yaml`, in the format of [`config.yaml.example`](https://github.com/zackwag/nut2mqtt/blob/main/config.yaml.example). Point `mqtt.broker` at `core-mosquitto` to use the Mosquitto broker app.

Each bridge config needs its own `mqtt.client_id` and `mqtt.base_topic`. Each UPS also needs its own `ups.friendly_name`, since entity IDs come from it.

Restart the app after changing any of these files.

### The USB UPS

Set `ups.name` to the section name from `ups.conf`, such as `ups`. If Home Assistant runs in a VM, pass the UPS through to the VM first. In Proxmox, that's the VM's Hardware → Add → USB Device → Use USB Vendor/Device ID.

### A UPS on another NUT server

Set `ups.name` to `upsname@host`, such as `ups@192.168.1.20`. On that server, `upsd.conf` must listen on the network (`LISTEN 0.0.0.0 3493`). For `commands` or `switches`, `upsd.users` must also have the user from `ups.upscmd_username`.

## Moving from the container or a standalone bridge

Stop the old bridge first, since it uses the same `mqtt.client_id`. Copy its `config.yaml` into the config folder under a new name, and for the container, copy its `nut/` folder too. Entity IDs stay the same, because they come from `ups.friendly_name`.

Changing a remote UPS's `ups.name` to `upsname@host` changes its device identifier. Home Assistant moves its entities to a new device, and you can delete the empty old one.
