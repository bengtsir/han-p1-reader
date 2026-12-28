# Building the dongle

## Parts list

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | ESP32-C3 SuperMini (or another ESP32-C3 board with a 5 V input and onboard 3.3 V regulator) | The config uses GPIO20 for data and GPIO8 for the onboard LED. |
| 1 | RJ12 / 6P6C plug + 6-wire cable, or a 6P6C cable with an RJ12 screw-terminal breakout | All 6 positions must have contacts. A breakout board makes wiring easier and helps avoid mistakes. |
| 1 | 4.7 kΩ resistor, 1/4 W | Pull-up for the open-collector data line, connected to **3.3 V**. |
| 1 | Schottky diode, e.g. 1N5817 or SS14 | Stops the 5 V from USB from feeding back into the meter while the board is connected to a computer. |
| 1 | 470 µF, 10 V or higher, electrolytic capacitor | Buffers Wi-Fi current spikes on the meter's 5 V supply. |
| 1 | 100 nF ceramic capacitor | Supply decoupling, recommended. |
| — | Perfboard, wire, heat-shrink, small enclosure | Keep the data and GND wires short. |
| — | USB-C data cable | Needed for the first flash. |

### Level converter?

You don't need one. The meter's data output is open collector, so it only pulls the line low. With the pull-up resistor connected to the ESP32-C3's **3.3 V** pin, the GPIO never sees 5 V. The signal is inverted, and ESPHome handles that with `inverted: true` on the UART RX pin, so no transistor inverter is needed.

> **Never** connect the pull-up resistor to 5 V. ESP32-C3 GPIOs are not 5 V tolerant.

## HAN/P1 RJ12 pinout (Swedish HAN standard)

| RJ12 pin | Meter signal | Connect to |
| --- | --- | --- |
| 1 | +5 V supply (max. 250 mA) | Diode anode → diode cathode → ESP32-C3 `5V` |
| 2 | Data request | RJ12 pin 1 (+5 V), so the meter sends data all the time |
| 3 | Data GND | ESP32-C3 `GND` |
| 4 | Not connected | — |
| 5 | Data out (open collector, inverted) | ESP32-C3 `GPIO20`/`RX` |
| 6 | Power GND | ESP32-C3 `GND` |

Pin numbering: hold the plug with the locking clip facing away from you, the gold contacts facing you and the cable pointing down. Pin 1 is on the left.

Wire colors are not standardized, and flat cables can be wired straight or crossed. Check every connection with a multimeter.

## Schematic

```text
 RJ12 (meter)                                   ESP32-C3 SuperMini

 1 +5V ──┬──────|>|────────┬──────────────────── 5V
         │   Schottky      │
         │   (A → K)     470µF + 100nF
         │                 │
 2 REQ ──┘                 ├──────────────────── GND
                           │
 3 DGND ───────────────────┤
                           │
 6 PGND ───────────────────┘

                 3V3 ── 4.7kΩ ──┐
                                │
 5 DATA ────────────────────────┴─────────────── GPIO20 (RX)

 4 NC
```

The 470 µF capacitor's negative lead (marked stripe) goes to GND. The diode's cathode (marked stripe) faces the ESP32-C3.

## Assembly

1. Solder the Schottky diode in series between RJ12 pin 1 and the ESP32-C3 `5V` pin.
2. Connect RJ12 pin 2 to RJ12 pin 1 (the meter side of the diode).
3. Connect RJ12 pins 3 and 6 to ESP32-C3 `GND`.
4. Solder the 470 µF and 100 nF capacitors between the ESP32-C3 side of the diode and `GND`, as close to the board as possible.
5. Connect RJ12 pin 5 to `GPIO20`.
6. Solder the 4.7 kΩ resistor between `GPIO20` and the ESP32-C3 `3V3` pin.
7. Leave RJ12 pin 4 unconnected.
8. Insulate everything and mount it in an enclosure. Make sure the BOOT/RESET buttons and USB-C port can still be reached during setup.

## Checks before plugging into the meter

1. With the board disconnected, measure resistance:
   - RJ12 pin 3 to pin 6: about 0 Ω
   - RJ12 pin 5 to `3V3`: about 4.7 kΩ
   - RJ12 pin 1 to `GND`: not a short
2. Flash the firmware over USB first, as described in [flashing-and-home-assistant.md](flashing-and-home-assistant.md).
3. Disconnect USB, then plug the RJ12 cable into the meter's activated HAN port.
4. Measure about 4.5–4.8 V on the ESP32-C3 `5V` pin (5 V minus the Schottky drop) and about 3.3 V on `3V3`.

## Safety and power notes

- Only use the meter's low-voltage HAN/P1 connector. Never open the meter or work on mains wiring.
- The Swedish HAN port can supply up to 250 mA. ESP32-C3 Wi-Fi peaks are short, so the 470 µF capacitor matters. If the dongle reboots when Wi-Fi is weak, add a second 470 µF capacitor or set `output_power: 15dB` under `wifi:`.
- The diode lets you plug in USB while the dongle is connected to the meter, but it is still safest to unplug it from the meter while flashing.
