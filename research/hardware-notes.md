# Hardware research notes (intermediary data)

Collected 2026-05-30 to support `specs/00_hardware_spec.md`.

## Electrical summary of parts in hand

| Part | Supply | Logic level | Interface(s) | Notes |
|------|--------|-------------|--------------|-------|
| ESP8266 ESP-12 (AiThinker) | 3.3V | 3.3V | 1× full UART (UART0 GPIO1/3, or swapped GPIO15/13) + UART1 TX-only (GPIO2) | **Only one bidirectional UART.** Bare module needs external 3.3V LDO. ADC `A0` is 0–1.0V only. Boot-strap pins: GPIO0(pull-up), GPIO2(pull-up), GPIO15(pull-down). |
| ESP32-C3 (mini) | 3.3V | 3.3V | **2 HW UARTs**, 1 I2C, native USB-Serial-JTAG | **WiFi 4 + BLE5.** Mature ESPHome support. **Recommended indoor MCU.** Avoid strapping GPIO2/8/9, USB GPIO18/19, flash GPIO11–17. |
| ESP32-C6 | 3.3V | 3.3V | ≥2 general UARTs via GPIO matrix + LP-UART, native USB-Serial-JTAG | WiFi 6 + 802.15.4 (Thread/Zigbee). Indoor *alternative*; newer in ESPHome. Avoid strapping GPIO8/9/15, USB-JTAG GPIO12/13, USB GPIO19/20, flash pins. |
| ESP32-H2 | 3.3V | 3.3V | 2 HW UARTs, native USB | **NO WiFi** (802.15.4/BLE only) → unusable here; can't reach HA/sensor.community over IP. |
| SPS30 (Sensirion) | 5V (VDD 4.5–5.5V) | I2C lines TTL-5V **and** LVTTL-3.3V compatible | **I2C** (addr 0x69) or UART, SEL pin selects | Laser PM1.0/2.5/4/10 + particle-number counts + typical size. Auto-cleaning fan, >8 yr rated life. 5-pin JST ZHR-5 (1.5 mm): VDD/SDA/SCL/SEL/GND. **ESPHome `sps30` is I2C only.** SEL→GND at power-up selects I2C. Outdoor candidate. |
| PMS6003 (new) | 5V (fan+logic) | **3.3V TTL UART** | UART 9600 8N1, SET (sleep), RESET | Plantower PMSx003 family pinout/protocol. PM1.0/2.5/10. Indoor candidate. |
| MH-Z19B (CO2) | 5V (Vin 3.6–5.5V) | 3.3V TTL UART | UART 9600 8N1, PWM, analog (AOT), HD cal pin | NDIR CO2, well-documented Winsen module; canonical ESPHome `mhz19` sensor. 5-pin cable: Red=Vin, Black=GND, Green=TXD, Blue=RXD, Yellow=HD. UART gives calibrated ppm + ABC/zero-cal control. |
| BME280 (3.3V, 6-pin) | 3.3V | 3.3V | I2C or SPI | Bare Bosch breakout. Use on the clean 3.3V I2C bus. Addr 0x76/0x77. |
| BME280 (5V, 4-pin) | 5V | 5V-tolerant (onboard reg+level shifter) | I2C only | "GY-BME280" style with regulator; convenient when only 5V available. |
| SSD1306 OLED (4-pin) | 3.3–5V | I2C | I2C | Addr 0x3C (sometimes 0x3D). Indoor status display. |

## Key constraint that drives the whole design

**UART count.** Both PM sensors and the MH-Z19B are UART devices.
- ESP8266 has effectively **one** usable bidirectional UART. → fine for a unit with a *single* UART sensor (PM only).
- An indoor unit needs **two** UART sensors simultaneously (PM + CO2) → use a Wi-Fi chip with ≥2 hardware UARTs: **ESP32-C3** (recommended) or **ESP32-C6** (alt). **ESP32-H2 excluded — no Wi-Fi.** Falling back to ESP8266 indoors would force MH-Z19B onto PWM single-wire (no ESPHome native support, loses calibration commands).

→ Natural split: **outdoor = ESP8266 + SPS30 (I2C)**, **indoor = ESP32-C3 + PMS6003 + MH-Z19B**.
The SPS30-over-I2C outdoor node consumes **no** UART — even cleaner fit for the single-UART ESP8266. The two-UART constraint is purely an indoor (PMS6003 + MH-Z19B) requirement.

## Level shifting

Not required. The serial sensors (PMS6003, MH-Z19B) output **3.3V TTL** on TX → safe into a 3.3V MCU RX. MCU TX at 3.3V meets the logic-high threshold of the Plantower/Winsen RX inputs. I2C runs at 3.3V; the 5V 4-pin BME280 and the OLED tolerate a 3.3V bus. The SPS30 is powered at 5V VDD but its SDA/SCL are spec'd LVTTL-3.3V-compatible, so it joins the 3.3V I2C bus with no shifter (use 3.3V pull-ups).

## Power budget (5V rail)

| Load | Typical | Peak |
|------|---------|------|
| ESP (WiFi TX) via LDO | ~80 mA | ~350–500 mA |
| PM fan (SPS30 / PMS6003) | ~60–80 mA | ~100 mA at fan start (SPS30 auto-clean spins fan to max ~10 s) |
| MH-Z19B | <40 mA | ~150 mA (IR lamp pulse) |

→ 5V supply ≥ **1 A**. Add 470–1000 µF bulk cap on the 5V rail near the sensors + 100 nF decoupling per device. Bare ESP-12 needs an **AMS1117-3.3** (≥1A) LDO; dev boards already include one.

## Interface decisions (as requested)

- **MH-Z19B → UART** (9600 8N1). Calibrated digital ppm, ESPHome native `mhz19` component, ABC on/off + zero-point calibration over the wire. PWM only as fallback if UART pins run out.
- **PMS6003 → UART** (9600 8N1), active mode. Optionally wire **SET** to a GPIO for hardware sleep / duty-cycling. ESPHome `pmsx003` component.
- **SPS30 → I2C** (addr 0x69, SEL→GND at power-up). ESPHome `sps30` (I2C only — UART not implemented). Long-life auto-cleaning fan; optional `idle_interval` sleep rather than aggressive duty-cycling.

## ESPHome software mapping

- Outdoor (ESP8266): `sps30` + `bme280_i2c` share the I2C bus (GPIO4/5); no UART sensor, so `logger` stays on the default UART0/USB.
- Indoor (ESP32-C6): two `uart:` buses (PMS + MH-Z19B), `pmsx003`, `mhz19`, `bme280_i2c`, `ssd1306_i2c`. Logging over native USB-Serial-JTAG (no UART consumed).
- Upload to sensor.community / madavi via `http_request` + lambda (matches the referenced gist); Home Assistant via native ESPHome API.

## Sources
- SPS30 datasheet (5V VDD, I2C 5V-TTL & 3.3V-LVTTL compatible, SEL→GND for I2C, pinout): https://sensirion.com/media/documents/8600FF88/64A3B8D6/Sensirion_PM_Sensors_Datasheet_SPS30.pdf
- ESPHome `sps30` component (I2C only; UART not implemented; addr 0x69; auto-clean): https://esphome.io/components/sensor/sps30.html
- SPS30 Mechanical Design & Assembly Guidelines (inlet ABOVE outlet, ~10 cm clearance both ports, don't mount over vent holes / in >1 m/s flow, no exhaust recirculation): https://cdn.sparkfun.com/assets/4/a/8/d/f/SPS30_Mechanical_Design_and_Assembly_Guidelines_v1.0_D1.pdf
- Sensirion arduino-sps (Path B I2C library): https://github.com/Sensirion/arduino-sps
- PMSx003 pinout/levels: https://www.letscontrolit.com/wiki/index.php/PMSx003
- MH-Z19 family (proxy for MH-Z19B protocol/levels): https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19b-co2-ver1_0.pdf , https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19c-pins-type-co2-manual-ver1_0.pdf
- sensor.community API: https://github.com/opendata-stuttgart/meta/wiki/APIs
- Reference ESPHome gist: https://gist.github.com/NetBUG/256f1d6c724b6bd47176112cf6aed4a3
