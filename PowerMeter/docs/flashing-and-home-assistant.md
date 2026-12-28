# Flashing and Home Assistant setup

## 1. Prepare the configuration

1. Open [../secrets.yaml](../secrets.yaml) and replace `CHANGE_ME_12345` with the real password for `Vettekulla_Asus_24`. ESPHome requires at least 8 characters.
2. Keep `api_encryption_key`. Home Assistant asks for it when you add the device.
3. If you build with the ESPHome Device Builder in Home Assistant, copy the five entries from `secrets.yaml` into the Device Builder's own secrets file (**Secrets** in the top-right menu).

## 2. First flash over USB

The first flash must be done over USB. Disconnect the dongle from the meter first.

### Option A: ESPHome Device Builder in Home Assistant (recommended)

1. In Home Assistant, go to **Settings → Apps** (called **Add-ons** in older versions) and install **ESPHome Device Builder**. Start it and open its web UI.
2. Click **New device**, choose **Continue**, name it `han-p1-reader`, and select **ESP32-C3**.
3. Click **Edit** on the new device and replace the generated YAML with the contents of [../han-p1-reader.yaml](../han-p1-reader.yaml). Save.
4. Click **Install**:
   - If Home Assistant is opened in Chrome or Edge on the same computer as the ESP32-C3, choose **Plug into this computer**.
   - Otherwise choose **Manual download**, then **Factory format**, and flash the `.bin` file from <https://web.esphome.io> in Chrome or Edge.
5. Connect the ESP32-C3 to the computer with a USB-C data cable and select its serial/JTAG port.

### Option B: ESPHome command line

From this folder:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install esphome
esphome run han-p1-reader.yaml
```

Select the USB serial port when prompted.

### If the ESP32-C3 port does not appear or flashing fails

1. Hold **BOOT**.
2. Press and release **RESET** (or unplug and replug USB while holding BOOT).
3. Release **BOOT** and retry the flash.
4. After flashing, press **RESET** once.

## 3. Check the log

Before connecting the dongle to the meter, confirm that it joins Wi-Fi:

```powershell
esphome logs han-p1-reader.yaml
```

The onboard LED blinks while there is a warning or error, such as no Wi-Fi connection or no API client. Once it is connected and Home Assistant is attached, the LED turns off.

## 4. Install at the meter

1. Unplug USB.
2. Plug the RJ12 cable into the meter's HAN/P1 port.
3. Within about 30 seconds the dongle should connect to Wi-Fi. Most meters send a telegram every 1–10 seconds.

If Wi-Fi fails, the dongle starts the fallback access point **HAN P1 Reader Fallback**. Connect to it with the `fallback_ap_password` from `secrets.yaml` and enter the Wi-Fi details in the captive portal.

## 5. Add it to Home Assistant

1. Go to **Settings → Devices & services**. Home Assistant usually shows `han-p1-reader` as a discovered ESPHome device.
2. Click **Add** and enter the `api_encryption_key` from `secrets.yaml`.
3. If it is not discovered, click **Add integration → ESPHome** and enter `han-p1-reader.local` (or the device's IP address), port `6053`.

## 6. Energy dashboard

1. Go to **Settings → Dashboards → Energy** (or **Energy** in the sidebar, then its settings).
2. Under **Electricity grid → Grid consumption**, add **Power Meter Energy Imported**.
3. If you have solar or other production, add **Power Meter Energy Exported** under **Return to grid**.
4. Optionally add **Power Meter Power Imported** as the live grid power sensor.

Long-term energy statistics take about an hour to show up.

## 7. Later updates

After the first USB flash, update over Wi-Fi with **Install → Wirelessly** in the Device Builder, or:

```powershell
esphome run han-p1-reader.yaml --device han-p1-reader.local
```

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No DSMR sensors update | HAN port activated by the grid operator; RJ12 pins 1/2 connected to 5 V; data on pin 5; pull-up to 3.3 V |
| `CRC mismatch` in the log | Data/GND wiring or a weak pull-up. Try 2.2 kΩ. Only set `crc_check: false` for meters that do not send a CRC |
| `Telegram too long` or partial telegrams | Increase `rx_buffer_size` and `max_telegram_length` to 2048 |
| Unreadable characters in the log | Confirm 115200 baud and that `inverted: true` is set on `GPIO20` |
| Device reboots at the meter | Supply droop: add capacitance or reduce Wi-Fi `output_power` |
| Some sensors stay `unknown` | The meter does not send those OBIS codes; remove them from the YAML |
