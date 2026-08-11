# Firmware — flashing & configuring the nodes

ESPHome configs for the air-quality nodes. Hardware: `specs/00_hardware_spec.md`.

| File | Node | MCU | Sensors |
|------|------|-----|---------|
| `aq-outdoor.yaml` | Outdoor (external PCB) | ESP8266 ESP-12 | SPS30 (I2C), BME280 (I2C) |
| *(indoor — TBD)* | Indoor | ESP32-C3 | PMS6003, MH-Z19B, BME280, OLED |

## One-time setup (you have Home Assistant)

1. **Install the add-on:** HA → Settings → Add-ons → Add-on Store → **ESPHome Device Builder** → Install → Start → enable *Show in sidebar* → Open Web UI.
2. **Create the device:** ESPHome dashboard → **+ New device** → name `aq-outdoor`. It generates an **API encryption key** and **OTA password** and writes them into `secrets.yaml` for you.
3. **Paste the config:** open the device's YAML (⋮ → Edit) and replace its contents with `aq-outdoor.yaml` from this repo. Keep the dashboard-generated secret *names* (`api_encryption_key`, `ota_password`) — they match this config.
4. **Wi-Fi creds:** dashboard → ⋮ (top-right) → **Secrets** → set `wifi_ssid`, `wifi_password`, `fallback_ap_password`. (See `secrets.yaml.example`.)

## First flash — over USB (required once)

ESP8266 has no native USB, so the *first* flash is serial. Two cases:

- **PCB has onboard USB-serial + auto-reset** (CP2102/CH340 + DTR/RTS): just plug it into the computer running your browser → in the ESPHome dashboard click **Install → Plug into this computer** (browser WebSerial; use Chrome/Edge). Auto-reset handles bootloader entry.
- **Bare ESP-12 + external USB-TTL adapter** (FTDI/CP2102, **3.3 V logic**): wire `TX↔RX`, `RX↔TX`, GND↔GND, and **hold GPIO0 → GND while powering/resetting** to enter the bootloader. Then **Install → Plug into this computer**. Release GPIO0 and power-cycle after flashing.
  - If the browser can't see the port, download the binary (**Install → Manual download → Modern format**) and flash at <https://web.esphome.io> or with `esptool.py`.

Power the SPS30 fan from a solid **5 V ≥1 A** supply during flashing, or power the board from USB alone with the sensors briefly disconnected.

## After the first flash

- The node joins Wi-Fi and is reachable **OTA** — every later change is wireless: dashboard → **Install → Wirelessly**.
- **HA discovery:** Settings → Devices & Services → the **ESPHome** integration auto-discovers `aq-outdoor.local` → **Configure** (it asks for the API key, already in secrets) → entities appear: PM2.5, PM10, PM<1/<4µm, Temperature, Humidity, Pressure, plus diagnostics.

## Verify

- Dashboard → **Logs** (USB or wireless): confirm the I2C scan finds **0x69 (SPS30)** and **0x76/0x77 (BME280)**, the SPS30 fan spins, and values are non-NaN.
- In HA, check the entities update (~145 s PM, ~60 s weather).
- Calibrate the BME280 temperature offset against a reference, then uncomment the `offset:` filter in `aq-outdoor.yaml` (spec 00 §6.4a).

## sensor.community / madavi (optional, later)

Register the node at sensor.community, then enable the commented `http_request`/`interval` block in `aq-outdoor.yaml` with your sensor IDs/pins. Lambdas: see the reference gist and firmware spec **T1**.
