# HAN/P1 power meter reader

ESP32-C3 + ESPHome dongle that reads the HAN/P1 port on Swedish smart electricity meters and sends live power, voltage, current and energy readings to Home Assistant.

The design targets the Swedish HAN port standard: RJ12/6P6C connector, 5 V supply from the meter, 115200 baud, and an open-collector inverted data signal. Dutch/Belgian DSMR P1 meters that use the same plain-text P1 format should work the same way. **Norwegian/Danish M-Bus HAN ports need different hardware.** Encrypted meters (for example Luxembourg Smarty) need a `decryption_key` added to the `dsmr:` section.

## Files

| File | Purpose |
| --- | --- |
| [han-p1-reader.yaml](han-p1-reader.yaml) | ESPHome configuration |
| [secrets.yaml.example](secrets.yaml.example) | Template for Wi-Fi and security secrets |
| [docs/hardware.md](docs/hardware.md) | Parts list, wiring and assembly |
| [docs/flashing-and-home-assistant.md](docs/flashing-and-home-assistant.md) | Flashing, OTA updates and Home Assistant setup |

`secrets.yaml` holds the local secrets and is listed in `.gitignore`. The Wi-Fi password in it is a placeholder: replace `CHANGE_ME_12345` with your real password before flashing.

## Quick start

1. Ask your grid operator to activate the HAN port (in Sweden this is usually done on the operator's customer pages).
2. Build the dongle according to [docs/hardware.md](docs/hardware.md).
3. Put the real Wi-Fi password in `secrets.yaml`.
4. Flash `han-p1-reader.yaml` following [docs/flashing-and-home-assistant.md](docs/flashing-and-home-assistant.md).
5. Plug the dongle into the meter, adopt it in Home Assistant, and add the energy sensors to the Energy dashboard.

## Exposed entities

- Energy imported/exported total (kWh, usable in the Energy dashboard)
- Active power imported/exported total and per phase (kW)
- Voltage and current per phase
- Meter identification, Wi-Fi signal, uptime, ESPHome version and restart button

Meters do not all send the same fields. Sensors the meter does not send stay `unknown` and can be removed from the YAML.
