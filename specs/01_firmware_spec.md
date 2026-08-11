# 01 — Firmware Specification (Draft v0.1)

**Project:** Environmental sensor node firmware (PM, T/RH/pressure, CO2 → Home Assistant + sensor.community)
**Status:** Draft — first pass
**Date:** 2026-06-01
**Depends on:** `specs/00_hardware_spec.md` (HW, pinouts), `research/hardware-notes.md`
**Reference impl:** ESPHome gist https://gist.github.com/NetBUG/256f1d6c724b6bd47176112cf6aed4a3

---

## 1. Goal & scope

Define the firmware for the two hardware variants (Outdoor ESP8266 + SPS30; Indoor ESP32-C3 + PMS6003 + MH-Z19B + BME280 + OLED). The firmware must:

- Read all sensors and publish to **Home Assistant** (local, low-latency).
- Push to **sensor.community** + **madavi.de**, with a transport layer that lets **new APIs be added without touching measurement code**.
- Be maintainable, OTA-updatable, and resilient to sensor/Wi-Fi faults.

Two implementation paths are specified. **ESPHome is the recommended/primary path** (matches the gist and spec 00); a **native Arduino path via pioarduino** is given for users who want C++ control. The two are mutually exclusive per device — pick one.

## 2. Firmware strategy — pick one path

| | **Path A — ESPHome (recommended)** | **Path B — Native Arduino (pioarduino)** |
|---|---|---|
| Effort | Low; YAML + small lambdas | High; full C++ |
| All our sensors supported out of the box | ✅ built-in components | ✅ via libraries |
| HA integration | Native API, zero glue | MQTT or HTTP, you write it |
| sensor.community/madavi upload | `http_request` + lambda | you write HTTP POSTs (or reuse airRohr) |
| OTA | built-in | via ArduinoOTA/PlatformIO |
| Custom logic (odd sensors, math) | possible but awkward | unrestricted |
| Toolchain | **ESPHome CLI / HA add-on** (not pioarduino) | **VS Code + PlatformIO/pioarduino** |

**Recommendation:** Path A for both units. Choose Path B only if you need behavior ESPHome can't express, or you specifically want to extend the official **airRohr** firmware.

> ⚠ Toolchain note: ESPHome is **not** installed or built through pioarduino. ESPHome ships its own toolchain (it uses PlatformIO internally, but you drive it via the ESPHome CLI / dashboard). See §5.A. pioarduino (§5.B) is only for Path B.

## 3. Existing code to reuse (don't reinvent)

### 3.A Path A — ESPHome built-in components
All needed drivers ship with ESPHome; no external libraries.

| Function | Component | Docs |
|----------|-----------|------|
| SPS30 PM (outdoor) | `sps30` (I2C only) | https://esphome.io/components/sensor/sps30.html |
| PMS6003 PM (indoor) | `pmsx003` (`type: PMSX003`) | https://esphome.io/components/sensor/pmsx003.html |
| MH-Z19B CO2 | `mhz19` | https://esphome.io/components/sensor/mhz19.html |
| BME280 T/RH/P | `bme280_i2c` | https://esphome.io/components/sensor/bme280.html |
| OLED display | `ssd1306_i2c` (+ `font`, `display`) | https://esphome.io/components/display/ssd1306.html |
| HA link | `api` | https://esphome.io/components/api.html |
| HTTP upload | `http_request` + automations | https://esphome.io/components/http_request.html |
| Anemometer (future) | `pulse_counter` / `pulse_meter` | https://esphome.io/components/sensor/pulse_counter.html |
| Wind vane (future) | `adc` | https://esphome.io/components/sensor/adc.html |
| OTA / Wi-Fi / secrets | `ota`, `wifi`, `!secret` | https://esphome.io/ |

> The referenced **gist** is the working starting point for the `http_request` lambdas to sensor.community + madavi (incl. NaN guards, `X-Sensor`/`X-Pin` headers). Reuse its POST blocks.

### 3.B Path B — Arduino libraries (pioarduino)
| Function | Library | Source |
|----------|---------|--------|
| **Whole-firmware reference** | **airRohr** (official sensor.community firmware: SPS30/SDS011/PMS+BME280+upload+multi-API) | https://github.com/opendata-stuttgart/sensors-software |
| SPS30 | Sensirion embedded-sps / arduino-sps (I2C) | https://github.com/Sensirion/arduino-sps |
| PMS6003 | PMS Library (fu-hsi) | https://github.com/fu-hsi/PMS |
| MH-Z19B | MH-Z19 (WifWaf) or ErriezMHZ19B | https://github.com/WifWaf/MH-Z19 , https://github.com/Erriez/ErriezMHZ19B |
| BME280 | Adafruit BME280 (+ Adafruit Unified Sensor) | https://github.com/adafruit/Adafruit_BME280_Library |
| OLED | U8g2 (olikraus) or Adafruit SSD1306 (+GFX) | https://github.com/olikraus/u8g2 |
| JSON payloads | ArduinoJson (bblanchon) | https://github.com/bblanchon/ArduinoJson |
| HTTP/Wi-Fi | core `HTTPClient` / `ESP8266HTTPClient` | Arduino-ESP32 / ESP8266 core |
| HA link | PubSubClient (MQTT) or HTTP | https://github.com/knolleary/pubsubclient |

> For Path B the pragmatic move is to **fork airRohr** (it already does outdoor PM + BME280 + sensor.community/madavi) and add the MH-Z19B + OLED for the indoor unit, rather than start blank.

## 4. Code to develop (tasks)

These are the parts **not** provided by libraries/components. Each applies to whichever path is chosen; the "How" column notes the mechanism.

| # | Task | How (Path A / Path B) | Acceptance |
|---|------|-----------------------|------------|
| T1 | **Multi-target upload abstraction** — one measurement set fans out to N endpoints (sensor.community, madavi, +future), each with its own URL/headers/payload mapping. Adding an API = adding a config entry, not editing sensor code. | A: a reusable `script:` / packaged lambda taking (endpoint, pin, payload); B: a `struct Target{url,headers,map}` + loop | Add a 3rd endpoint by config only; existing two unaffected. |
| T2 | **PM duty-cycling** — spin fan, settle, sample, sleep; align cadence to sensor.community (~145 s) to spare the laser. Indoor: PMS **SET** pin. Outdoor: SPS30 has a long-life auto-cleaning fan, so duty-cycling is optional (`sps30` `idle_interval`). | A: `update_interval` + `pmsx003` sleep / `switch` on SET GPIO10, or `sps30: idle_interval:`; B: timer state machine | Valid sample each upload; for the PMS, fan off between cycles; SPS30 auto-clean interval left at default. |
| T3 | **MH-Z19B calibration policy** — disable/keep ABC deliberately; gate readings until warm-up done; optional manual zero-cal (HD pin or UART command) at known 400 ppm. | A: `mhz19: automatic_baseline_calibration:` + `mhz19.calibrate_zero` action; B: library ABC + calibrate calls | CO2 plausible (~420 ppm fresh-air after cal); ABC choice documented in config. |
| T4 | **OLED UI (indoor)** — cycle pages: PM2.5/PM10, CO2, T/RH/P, plus Wi-Fi/upload status. | A: `display:` lambda + `interval`; B: U8g2 draw loop | Each metric visible; updates live; shows offline/error state. |
| T5 | **Outdoor anemometer + wind vane (future)** — pulse→m/s calibration, vane ADC→degrees mapping, add wind to sensor.community payload. | A: `pulse_counter` + `adc` + filter; B: ISR counter + ADC read | Wind speed/dir reported once HW added; documented scale factors. |
| T6 | **Health & fault handling** — NaN/stale guards before upload (gist has this), Wi-Fi reconnect, sensor-timeout watchdog, expose RSSI/uptime to HA. | A: `lambda` guards + `wifi`/`watchdog`; B: explicit checks | No upload of NaN/garbage; node self-recovers from Wi-Fi/sensor dropouts. |
| T7 | **Registration & identity** — sensor.community/madavi `X-Sensor` (chip id) + per-stream `X-Pin` (PM vs BME vs CO2), and HA entity naming. | A: `!secret` + header config; B: constants | Streams land under correct pins; reproducible per device. |
| T8 | **Provisioning/secrets & OTA** — Wi-Fi creds via `secrets.yaml`/build flags; first flash over USB, subsequent OTA. | A: `!secret`, `ota`; B: `ArduinoOTA` + build-time creds | No secrets in VCS; OTA works after first cable flash. |

> sensor.community API contract for T1/T7: https://github.com/opendata-stuttgart/meta/wiki/APIs and the push endpoint https://api.sensor.community/v1/push-sensor-data/ . Pin numbering convention follows the gist (PM stream and BME stream use different `X-Pin`).

## 5. Integration & toolchain setup

### 5.A Path A — ESPHome (recommended) — install + flash

ESPHome is **separate from pioarduino**. Install via one of:

1. **Home Assistant add-on** (easiest if you run HA): Settings → Add-ons → **ESPHome Device Builder** → install → open Web UI. Edits + flashes from the browser; OTA after first USB flash.
   - The add-on comes in three release channels: **normal/stable** (pick this), **beta** (next-version RC; only for a not-yet-released fix you need), **dev** (≈nightly, can break; contributors/edge-testing only). C3/C6 are long-supported in stable, so stable is correct here. Note: downgrading dev/beta→stable can be messy (schema/artifact mismatch).
2. **CLI (pip):** `pipx install esphome` (or `pip install esphome`), then `esphome run <node>.yaml`. Python 3.9+.
3. **Docker:** `docker run --rm -v "${PWD}":/config -it ghcr.io/esphome/esphome run <node>.yaml`.
4. **VS Code:** install the **ESPHome** VS Code extension for YAML schema validation/autocomplete; it talks to an ESPHome dashboard (it does **not** replace the CLI/add-on for building). Flashing still via CLI/dashboard.

First flash must be over USB (`esphome run` picks the serial port); thereafter OTA over Wi-Fi.

Minimal per-node YAML skeleton (indoor, C3 — pins per spec 00 §6.6/§6.8):

```yaml
esphome:
  name: aq-indoor
esp32:
  board: esp32-c3-devkitm-1
  framework: { type: esp-idf }      # or 'arduino' if a component needs it
logger:
  hardware_uart: USB_SERIAL_JTAG    # keep both UARTs free for sensors
wifi: { ssid: !secret wifi_ssid, password: !secret wifi_pass }
api:                                  # -> Home Assistant
ota:
i2c: { sda: GPIO4, scl: GPIO3 }
uart:
  - id: uart_pms                      # UART0
    tx_pin: GPIO21
    rx_pin: GPIO20
    baud_rate: 9600
  - id: uart_co2                      # UART1
    tx_pin: GPIO5
    rx_pin: GPIO6
    baud_rate: 9600
sensor:
  - platform: pmsx003
    type: PMSX003
    uart_id: uart_pms
    pm_2_5: { name: "PM2.5" }
    pm_10_0: { name: "PM10" }
  - platform: mhz19
    uart_id: uart_co2
    co2: { name: "CO2" }
    automatic_baseline_calibration: false   # T3 decision
  - platform: bme280_i2c
    temperature: { name: "Temp" }
    humidity:    { name: "RH" }
    pressure:    { name: "Pressure" }
http_request:                          # T1 transport (fill from gist)
display:
  - platform: ssd1306_i2c             # T4
    model: "SSD1306 128x64"
# ... sensor.community/madavi POSTs via http_request + on_value lambdas (see gist)
```

Outdoor (ESP8266) differs: `esp8266:` platform, `sps30` (I2C only) sharing the BME280 bus on GPIO4/5 — no UART sensor, so `logger` stays on the default UART0/USB (spec 00 §6.5/§6.7).

### 5.B Path B — VS Code + pioarduino (native Arduino)

**pioarduino** is the community-maintained fork of the PlatformIO `espressif32` platform that tracks current Arduino-ESP32 (3.x) / ESP-IDF 5.x cores — needed because newer chips (C3/C6/H2) outran the stock PlatformIO platform.

Setup:
1. Install **VS Code** + the **PlatformIO IDE** extension.
2. Create a project; in `platformio.ini` point the ESP32 env at the **latest pioarduino release** (check the repo for the current tag): `platform = https://github.com/pioarduino/platform-espressif32/releases/download/<latest>/platform-espressif32.zip`.
3. Build/Upload/Monitor with the PlatformIO toolbar (or `pio run -t upload`, `pio device monitor`).

`platformio.ini` skeleton (indoor C3 via pioarduino; outdoor ESP8266 uses the stock esp8266 platform):

```ini
[env:aq-indoor-c3]
platform = https://github.com/pioarduino/platform-espressif32/releases/download/<latest>/platform-espressif32.zip
board = esp32-c3-devkitm-1
framework = arduino
monitor_speed = 115200
lib_deps =
    adafruit/Adafruit BME280 Library
    adafruit/Adafruit Unified Sensor
    olikraus/U8g2
    wifwaf/MH-Z19
    fu-hsi/PMS Library
    bblanchon/ArduinoJson

[env:aq-outdoor-esp12]
platform = espressif8266        ; stock platform; pioarduino is ESP32-only
board = esp12e
framework = arduino
monitor_speed = 115200
lib_deps =
    sensirion/arduino-sps
    adafruit/Adafruit BME280 Library
    adafruit/Adafruit Unified Sensor
    bblanchon/ArduinoJson
```

> Fastest Path B start: clone **airRohr** (`sensors-software`), open in PlatformIO, and add MH-Z19B + OLED for the indoor build instead of writing from scratch.

## 6. Per-unit configuration matrix

| Aspect | Outdoor (ESP8266) | Indoor (ESP32-C3) |
|--------|-------------------|--------------------|
| PM sensor | SPS30 (`sps30`) on I2C (GPIO4/5, addr 0x69, SEL→GND) | PMS6003 (`pmsx003`) on UART0 (GPIO21/20) |
| CO2 | — | MH-Z19B (`mhz19`) on UART1 (GPIO5/6) |
| Weather | BME280 5V on I2C GPIO4/5 | BME280 3.3V on I2C GPIO4/3 |
| Display | none | SSD1306 on I2C GPIO4/3 |
| Logging | UART0/USB (no UART sensor) | USB-Serial-JTAG |
| Upload | HA + sensor.community + madavi | HA + sensor.community + madavi |
| Future | anemometer (GPIO12) + vane (A0) | — |

## 7. Validation / acceptance

- [ ] Each node boots, joins Wi-Fi, appears in Home Assistant with all entities.
- [ ] sensor.community + madavi receive valid posts (correct `X-Sensor`/`X-Pin`); verify on the device's sensor.community page.
- [ ] No NaN/garbage uploaded; node recovers from Wi-Fi drop and sensor timeout (T6).
- [ ] Indoor CO2 reads plausibly (~420 ppm fresh air after cal); ABC policy documented (T3).
- [ ] OLED cycles pages and shows error/offline state (T4).
- [ ] Adding a hypothetical 3rd API requires config-only change (T1).
- [ ] OTA update succeeds after the initial USB flash (T8).

## 8. Open questions

1. Confirm ESPHome `pmsx003` `type: PMSX003` reads the PMS6003 correctly (same 32-byte Plantower frame) — verify against live data; adjust type if PM values look wrong.
2. ABC on or off for the indoor MH-Z19B (T3) — depends on whether the room sees fresh-air baselines regularly.
3. HA transport for Path B if ever used: MQTT vs HTTP.
4. sensor.community sensor/pin IDs per stream (register devices; record in `secrets`).
5. pioarduino release pin: which tag to standardize on for reproducible builds.
