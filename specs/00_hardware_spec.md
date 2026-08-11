# 00 — Hardware Specification (Draft v0.1)

**Project:** Environmental sensor node (PM2.5/PM10, T/RH/pressure, CO2) → Home Assistant + sensor.community
**Status:** Draft — first pass, not yet built/verified
**Date:** 2026-05-30
**Supporting data:** `research/hardware-notes.md`

---

## 1. Goal & scope

Design a *single* sensor node, buildable as **two variants** from one common electrical design:

- **Variant A — Outdoor:** PM (SPS30) + weather (BME280). Future: anemometer + wind vane.
- **Variant B — Indoor:** PM (PMS6003) + CO2 (MH-Z19B) + weather (BME280) + OLED status display.

Both push to a local Home Assistant (native ESPHome API over Wi-Fi) and to sensor.community / madavi.de (HTTP). The firmware abstracts upload targets so additional citizen-science APIs can be added later without hardware change.

Design priorities: **minimize hardware complexity and cost**, reuse parts in hand, keep ESPHome the firmware path.

## 2. Parts in hand (assigned)

| Part | Assigned to | Why |
|------|-------------|-----|
| ESP8266 ESP-12 (AiThinker) | **Outdoor** MCU | Cheapest; outdoor sensors are all I2C (SPS30 + BME280) + Wi-Fi — no UART sensor at all, so the single bidirectional UART is more than enough. |
| ESP32-C3 (mini) | **Indoor** MCU (recommended) | Needs **two** hardware UARTs (PM + CO2); has Wi-Fi + mature ESPHome support. Two on hand. |
| ESP32-C6 | Indoor MCU (alternative) | Also works (2 UART + Wi-Fi 6 + Thread/Zigbee); newer/less-proven in ESPHome than C3. |
| ESP32-H2 | ❌ not used | **No Wi-Fi** (802.15.4/BLE only) → can't reach HA or sensor.community over IP. |
| SPS30 (Sensirion) | Outdoor PM | Premium laser PM1.0/2.5/4/10 + particle-number counts; auto-cleaning fan, >8 yr rated continuous life → robust for unattended outdoor use. **I2C** interface (no UART consumed). |
| PMS6003 (new) | Indoor PM | New laser → cleaner indoor air-quality baseline. |
| MH-Z19B | Indoor CO2 | Indoor-only metric. |
| BME280 3.3V 6-pin | Indoor weather | Bare breakout sits on clean 3.3V I2C bus. |
| BME280 5V 4-pin | Outdoor weather | Onboard regulator/level-shifter, robust on a 5V-fed node. |
| SSD1306 OLED | Indoor display | Local readout; pointless sealed in an outdoor shield. |

## 3. Key design decision — UART count (rationale)

The *indoor* PM sensor (PMS6003) **and** the MH-Z19B are both UART devices. (The outdoor SPS30 is I2C, so the outdoor node needs **no** UART sensor at all — its single ESP8266 UART stays free for USB logging/flashing.)

- **ESP8266** has **one** hardware bidirectional UART (UART0 on GPIO1/GPIO3, alternately swapped to GPIO15/GPIO13; UART1 on GPIO2 is **TX-only**). It *can* also do **software serial** — and ESPHome's `uart` component bit-bangs a software UART when you request non-hardware pins — so two UART sensors is technically possible on one ESP8266.
- **But software serial is the weak link, not the answer.** ESP8266 software-serial RX is interrupt-driven on a single 80 MHz core, and the WiFi stack's high-priority interrupts routinely drop/corrupt bytes — worst-case for the PMS6003, which *streams* 32-byte frames every ~1 s. Two serial sensors + WiFi + I2C on one core is exactly that load. The MH-Z19B (poll/response) tolerates it better, but overall reliability suffers.
- The indoor unit runs **two** UART sensors at once (PMS6003 + MH-Z19B) → use a chip with **≥2 real hardware UARTs + Wi-Fi**: the **ESP32-C3** (recommended; 2 HW UARTs, Wi-Fi 4, mature ESPHome) or **ESP32-C6** (alternative; +Wi-Fi 6/Thread/Zigbee, newer). Both log over native USB-Serial-JTAG, consuming no UART.

This is the reason the two variants use different MCUs — a reliability choice, not a hard hardware limit. (Other fallbacks if forced onto ESP8266 indoors: drive MH-Z19B over PWM single-wire — loses ESPHome native support and calibration commands. Not recommended.)

**ESP32-H2 is unsuitable** for the indoor (or any) unit here: it has no Wi-Fi (802.15.4/BLE only), so it cannot reach Home Assistant or sensor.community over IP without a Thread/Zigbee gateway and a different firmware stack.

> MCU pin numbers below use the **ESP32-C3** map. C6 equivalents are noted where they differ.

## 4. Interface decisions (as requested)

| Sensor | Chosen interface | Settings | Why not the alternative |
|--------|------------------|----------|-------------------------|
| **MH-Z19B** | **UART** | 9600 8N1 | PWM/analog give raw signal only; UART gives calibrated ppm + ABC-disable and zero-point calibration over the wire (ESPHome `mhz19`). |
| **PMS6003** | **UART** (active mode) | 9600 8N1, optional **SET** GPIO for sleep | UART is its only digital interface; SET enables duty-cycling to extend fan/laser life. |
| **SPS30** | **I2C** | addr `0x69`; SEL→GND at power-up | ESPHome `sps30` implements **I2C only** (UART exists in hardware but is not supported in ESPHome). I2C lines are 3.3V-LVTTL compatible → shares the BME280 bus directly, no level shifter; frees the ESP8266 UART entirely. |
| BME280 | **I2C** | 0x76/0x77 | Fewer pins than SPI; shares bus with OLED. |
| SSD1306 | **I2C** | 0x3C | — |

**No level shifters needed:** all serial sensors are 3.3V TTL; I2C runs at 3.3V. The SPS30 is powered at **5V VDD** but its SDA/SCL are spec'd "TTL 5V *and* LVTTL 3.3V compatible," so it sits on the 3.3V I2C bus directly.

## 5. Power

- Single **5V input** (USB micro/USB-C, supply **≥1 A**). 5V feeds PM fans + MH-Z19B directly.
- 3.3V for MCU + BME280 (3.3V) + OLED: from the dev board's onboard LDO, or an **AMS1117-3.3 (≥1A)** for a bare ESP-12.
- Decoupling: **470–1000 µF** bulk electrolytic on 5V near the PM sensor + **100 nF** per device. The PM fan inrush and MH-Z19B lamp pulse are the worst-case transients.
- Common ground star point at the 5V input.

## 6. Pinouts

> Conventions: serial is **cross-wired** — sensor **TX → MCU RX**, sensor **RX ← MCU TX**. Verify every module's silkscreen before powering; revisions differ. ESP8266 pin names use GPIO numbers (NodeMCU "Dxx" in parentheses).

### 6.1 SPS30 (5-pin JST ZHR-5, 1.5 mm pitch) — outdoor
| SPS30 pin | Name | Connect to |
|-----------|------|------------|
| 1 | VDD (+5V) | 5V rail (4.5–5.5V) |
| 2 | SDA | ESP8266 **GPIO4 (D2)** — shared I2C |
| 3 | SCL | ESP8266 **GPIO5 (D1)** — shared I2C |
| 4 | SEL | **GND** — selects I2C; must be low at/before power-up |
| 5 | GND | GND |

> SPS30 I2C address is fixed at **`0x69`** (no conflict with BME280's 0x76/0x77). Pull-ups go to **3.3V** (shared with BME280). If SEL floats at power-up the sensor comes up in UART mode and won't answer on I2C — tie it hard to GND.

### 6.2 PMS6003 (8-pin Plantower header) — indoor
| Pin | Name | Connect to |
|-----|------|------------|
| 1 | VCC +5V | 5V rail |
| 2 | GND | GND |
| 3 | SET (3.3V; high=run) | C3 **GPIO10** (optional sleep ctrl; else tie to 3.3V) |
| 4 | RXD (3.3V) | C3 UART0 **TX = GPIO21** |
| 5 | TXD (3.3V) | C3 UART0 **RX = GPIO20** |
| 6 | RESET (3.3V, low=reset) | tie to 3.3V (or a spare GPIO) |
| 7,8 | NC | — |

### 6.3 MH-Z19B (UART) — indoor
> Well-documented Winsen module; the canonical sensor for ESPHome `mhz19`. Vin range 3.6–5.5V → use 5V. UART 9600 8N1, TTL **3.3V**.

| MH-Z19B pin | Cable color (5-pin) | Connect to |
|-------------|---------------------|------------|
| Vin (+5V) | Red | 5V rail |
| GND | Black | GND |
| TXD (3.3V TTL) | Green | C3 UART1 **RX = GPIO6** |
| RXD (3.3V TTL) | Blue | C3 UART1 **TX = GPIO5** |
| HD (zero-cal, pull low ~7 s) | Yellow | leave unconnected |
| PWM / AOT (analog out) | — | leave unconnected (UART mode) |

### 6.4 I2C bus
| Signal | Outdoor (ESP8266): SPS30 + BME280 | Indoor (ESP32-C3): BME280 + OLED |
|--------|-----------------------------------|----------------------------------|
| SDA | GPIO4 (D2) | GPIO4 |
| SCL | GPIO5 (D1) | GPIO3 |
| VCC | 5V (SPS30 VDD + 4-pin BME280); I2C lines 3.3V | 3.3V (6-pin BME280 + OLED) |
| GND | GND | GND |
| Addresses | SPS30 `0x69`, BME280 `0x76`/`0x77` | BME280 `0x76`/`0x77`, OLED `0x3C` |

> Outdoor bus pull-ups to **3.3V**: the SPS30 and the GY-BME280's level-shifted lines all read a 3.3V high cleanly.

> **Extended I2C run (outdoor, controller outside the shield).** If the ESP8266 is mounted *outside* the Stevenson shield (to keep its heat off the BME280), the SPS30 + BME280 I2C bus runs the full cable length to the MCU. I2C is a short-range, on-board bus — size the cable accordingly:
> - **≤ ~30 cm:** no special measures.
> - **~30 cm – 1 m:** use stronger pull-ups (**2.2–3.3 kΩ**), drop the clock (`i2c: frequency: 50kHz`), and **twist SDA/SCL with GND** in the cable.
> - **> 1 m:** expect lock-ups/NaNs; relocate the MCU closer or change bus strategy.
> Keep the 5V/GND and I2C pairs in one cable, with the I2C lines twisted against ground.
>
> **Confirmed failure mode (this build).** The BME280 reads its `dig_*` calibration coefficients **once at boot**. On a marginal extended bus a single corrupted byte in that read zeros the `dig_P` set → **pressure reports `nan` while temperature/humidity stay valid** (they use separate coefficients). A reboot reloads cleanly — but on a sealed field node that recovery isn't available, and every brownout (e.g. SPS30 fan inrush) re-rolls the dice. **Mitigation:** strengthen pull-ups to **2.2–3.3 kΩ**, drop the clock to **`frequency: 10kHz`**, twist SDA/SCL against GND, and keep the run short.

**BME280 CSB / SDO pins (bare 6-pin indoor breakout).** The chip picks its interface and address from these two pins at power-up:

| Pin | Tie to | Effect |
|-----|--------|--------|
| **CSB** (chip-select, active-low) | **VCC (3.3V)** | selects **I2C** (pulling it low would select SPI) |
| **SDO** (addr select in I2C) | **GND** → `0x76`  /  **VCC** → `0x77` | sets the I2C address LSB |

So the indoor BME280 must have **CSB → 3.3V** and **SDO → GND (0x76)** or **→ 3.3V (0x77)** — pick one and match it in firmware. A truly bare Bosch module floats these; don't rely on defaults, tie them explicitly (some breakouts add onboard CSB-high/SDO-low resistors → I2C @ 0x76, but verify the silk). On the indoor bus the OLED is at `0x3C`, so either BME address is fine. The **5V 4-pin outdoor "GY-BME280" has no CSB/SDO header** — it hardwires CSB high (I2C) and a fixed address (usually `0x76`) onboard; with the SPS30 at `0x69` there's no clash.

### 6.4a BME280 spatial orientation & placement

The BME280's temperature **and** humidity accuracy depend heavily on *where* and *how* it sits — humidity is derived from temperature, so a thermal error corrupts both. Bosch's mounting guidance plus this build's two enclosures imply:

- **Keep it away from self-heating sources.** Datasheet self-heating is <0.1 °C in still air, but in a closed box next to the regulator/LDO, ESP Wi-Fi radio, PM-sensor fan motor, or the MH-Z19B IR lamp, real offsets of **+1–2 °C** are normal (reads high → humidity reads low). Put the BME280 at a **corner/edge**, on the **coolest** side, physically separated from those parts. A short pigtail to move it off the main PCB helps.
- **Give it ambient airflow, not a sealed pocket.** Mount it near a vent so air actually exchanges over the sensor lid. Bosch notes fastest response comes from airflow **directed straight along the z-axis onto the sensor lid** (the metal-can face with the vent hole) — orient that face toward the airflow/vent, not buried against a wall.
- **Sensor lid / vent-hole faces DOWN outdoors.** In the radiation shield, point the BME280's vent face **downward** (or at least not upward): keeps rain/condensation/dust from settling on or entering the port, and lets any condensate drain away. The sensor must stay in a **non-condensing** environment and be protected from direct liquid — but never seal it airtight (it still needs the vent for pressure + RH).
- **Distance the PM-fan exhaust.** The SPS30 fan moves (and slightly warms) air; don't place the BME280 directly in its outlet stream or you measure exhaust, not ambient.
- **Indoor:** away from direct breath, the OLED, and the CO2 lamp; near the box's vents. Same rule — coolest corner, lid toward the vent.
- **Calibrate out the residue.** After siting it, apply a fixed **temperature offset** in firmware (ESPHome `offset:` on the `bme280_i2c` sensor) against a reference; an over-reading T also biases RH, so correct T first.

### 6.5 Variant A — full ESP8266 (outdoor) GPIO map
| GPIO | Use | Note |
|------|-----|------|
| GPIO4 / GPIO5 | I2C SDA / SCL → SPS30 + BME280 | shared bus, 3.3V |
| GPIO1 (TX0) / GPIO3 (RX0) | **free** — default USB serial logging/flashing | no UART sensor anymore; `logger` can stay on UART0 |
| GPIO2 | free (or optional TX1 debug) | idles high → boot-safe |
| GPIO12 | *future* anemometer pulse | interrupt-capable |
| A0 | *future* wind vane | needs external divider (A0 max 1.0V) |
| GPIO0 / GPIO15 | leave at boot levels | pull-up / pull-down |

> Net effect of SPS30-over-I2C: the UART0 juggling the SDS011 forced (`logger: hardware_uart: UART1`) is **gone** — the outdoor node is just I2C + Wi-Fi.

### 6.6 Variant B — full ESP32-C3 (indoor) GPIO map
| GPIO | Use |
|------|-----|
| GPIO21 / GPIO20 | UART0 TX/RX → PMS6003 (RXD/TXD) |
| GPIO5 / GPIO6 | UART1 TX/RX → MH-Z19B (RXD/TXD) |
| GPIO4 / GPIO3 | I2C SDA / SCL (BME280 + OLED) |
| GPIO10 | PMS6003 SET (optional) |
| GPIO8 | onboard LED (status), on most C3 minis |
| — | logging over native USB-Serial-JTAG (GPIO18/19); no UART consumed |

> Avoid on C3: GPIO2/8/9 (strapping), GPIO18/19 (USB-Serial-JTAG), GPIO11–17 (flash, usually not exposed). The GPIO matrix lets you remap any UART in YAML if a pin conflicts on your specific mini board.
>
> **ESP32-C6 alternative pin map:** PMS6003 → UART1 GPIO4(RX)/GPIO5(TX); MH-Z19B → 2nd UART GPIO2(RX)/GPIO3(TX); I2C SDA/SCL → GPIO6/GPIO7; PMS SET → GPIO10. Avoid C6 strapping GPIO8/9/15, USB-JTAG GPIO12/13, USB GPIO19/20.

### 6.7 Wiring schematic — Variant A (Outdoor, ESP8266)

```
                 5V USB PSU (>=1A)
                      | 5V
        +-------------+----------------+----------------+
        |             |                |                |
   [AMS1117-3.3]   1000uF           5V (VDD)         5V (Vin)
        | 3.3V      (bulk)             |                |
        |  (skip if dev board          |                |
        |   has its own LDO)           |                |
        v                              |                |
   +----------------+             +-----------+    +-----------+
   |  ESP8266 ESP-12|             |  SPS30    |    | BME280    |
   |          (3V3) |             |  (PM)     |    | 5V 4-pin  |
   |                |             |           |    | (GY-BME280)|
   |  GPIO4 (SDA) o-+-------------o SDA-------+--->o SDA       |
   |  GPIO5 (SCL) o-+-------------o SCL-------+--->o SCL       |
   |                |    (shared I2C bus, 3.3V pull-ups)  |
   |  GPIO1 (TX0) o-+--> USB serial log/flash (UART0 free)
   |  GPIO3 (RX0) o-+<-- USB serial
   |                |             SEL o--- GND  VCC o<-- 5V
   |  GND         o-+----- common GND -----+--------o GND
   |                |                  |                |
   |  GPIO12      o-+ (future: anemometer pulse)        |
   |  A0          o-+ (future: wind vane, via divider)  |
   +----------------+                                   |
                       all GND --------------------------+

Notes:
 - SPS30 is I2C only in ESPHome (`sps30`); SEL tied to GND (low at power-up) selects I2C.
   Address 0x69 (no clash with BME280 0x76/0x77).
 - SPS30 VDD = 5V, but SDA/SCL are 3.3V-LVTTL compatible -> on the 3.3V bus, no shifter.
 - GY-BME280 (5V) has onboard regulator + I2C level shifting -> 3.3V SDA/SCL is safe;
   power its VCC from 5V.
 - No UART sensor: logger stays on UART0 (USB), GPIO1/3 used only for log/flash.
 - Boot-strap: GPIO0 pull-up, GPIO2 pull-up, GPIO15 pull-down.
```

### 6.8 Wiring schematic — Variant B (Indoor, ESP32-C3)

Power + UART sensors:

```
   5V USB PSU (>=1A) --+--- 5V rail -------+----------------+
                       |                   |                |
                 [1000uF bulk]             | 5V             | 5V
                       |                   v                v
   ESP32-C3 mini       |            +-------------+   +-------------+
   (onboard LDO->3V3)  |            |  PMS6003    |   |  MH-Z19B    |
        |              +----------->| Vin   (PM)  |   | Vin   (CO2) |
        |                           |             |   |             |
   GPIO21 (TX) -------------------->| RXD         |   |             |
   GPIO20 (RX) <--------------------| TXD         |   |             |
   GPIO10      ------------------->-| SET (opt)   |   |             |
   GPIO5 (TX) ----------------------------------------| RXD         |
   GPIO6 (RX) <--------------------------------------| TXD          |
        |                           | GND         |   | GND         |
        |                           +------+------+   +------+------+
   common GND -----------------------------+----------------+
```

Shared I2C bus (3.3V) — BME280 and OLED hang off the same two lines in parallel:

```
   ESP32-C3
   GPIO4 (SDA) ----+-------------------+
   GPIO3 (SCL) --+-)---------------+   |
   3V3 --------+ | |               |   |
               | | |               |   |
            +--v-v-v--+        +---v---v-v--+
            | BME280  |        |  SSD1306   |
            | 6-pin   |        |  OLED      |
            | Vin/SDA |        | Vin/SDA    |
            | SCL/GND |        | SCL/GND    |
            +----+----+        +-----+------+
                 |                   |
   common GND ---+-------------------+
```

Notes:
 - Two HARDWARE UARTs: UART0 = PMS6003 (TX=GPIO21/RX=GPIO20), UART1 = MH-Z19B (TX=GPIO5/RX=GPIO6).
 - Serial is cross-wired: MCU TX -> sensor RXD, MCU RX <- sensor TXD.
 - PMS6003 RESET tied to 3.3V; SET on GPIO10 lets firmware sleep the fan (duty-cycle).
 - I2C bus (GPIO4/3) shared by BME280 (3.3V 6-pin) + SSD1306 OLED, both powered at 3.3V.
 - MH-Z19B powered from 5V (Vin 3.6-5.5V); its TX/RX are 3.3V TTL -> wire directly, no shifter.
 - Logging over native USB-Serial-JTAG -> no UART consumed.
 - Confirm GPIO3/4/5/6/10/20/21 are free on YOUR C3 mini; remap in YAML if needed
   (avoid strapping GPIO2/8/9, USB-Serial-JTAG GPIO18/19, flash GPIO11-17).
 - C6 alternative: see §6.6 for its pin map.

## 7. Firmware approach (so HW choices stay buildable)

- **ESPHome** on both. Native **API** → Home Assistant; **`http_request` + lambda** POSTs → sensor.community + madavi.de (mirrors the reference gist). New APIs = new lambda blocks, no hardware change.
- Components: `sps30` (I2C) / `pmsx003` (UART), `mhz19`, `bme280_i2c`, `ssd1306_i2c`.
- **Outdoor logging:** no UART sensor → `logger` stays on the default UART0/USB; the SPS30 shares the I2C bus with the BME280.
- **Indoor:** two `uart:` buses; logging over native USB.
- Duty-cycle PM: indoor PMS6003 via its **SET** pin; the SPS30 has a long-life auto-cleaning fan, so duty-cycling matters less, but ESPHome's `idle_interval` (sleep) is available if desired. Coordinate `update_interval` with the upload cadence sensor.community expects (~145 s).

## 8. Enclosure (brief)

- **Outdoor:** radiation/Stevenson shield; keep electronics dry. **BME280 placement/orientation: see §6.4a** — coolest corner, vent-lid face down/sideways, away from the SPS30 exhaust and the LDO/Wi-Fi heat. **SPS30 mounting: see §8.1.**
- **Indoor:** vented box, OLED on front, away from direct breath/HVAC drafts for representative CO2. **BME280: see §6.4a** — coolest corner near a vent, away from the MH-Z19B lamp, OLED, and regulator.

### 8.1 SPS30 mounting in the outdoor shield (Sensirion mechanical rules)

The SPS30 has a **separate air inlet and outlet** (not one shared tube like the SDS011), so "holes facing down" is too coarse — follow Sensirion's geometry rules:

- **Inlet must sit *above* the outlet.** Gravity must not let dusty/moist outlet air fall back into the inlet. Identify inlet vs outlet on the datasheet mechanical drawing (outlet is on the **connector** side, inlet opposite); mount the sensor so the **connector/outlet end points down** (this also drains the cable downward) and the **inlet is higher**. Openings face **sideways / tilted down — never straight up** (debris falls in) and never buried against a mount.
- **~10 cm clear space** in front of **both** inlet and outlet. A 41 mm sensor in a small cup easily violates this — don't press either opening against the shield wall or the mounting stem.
- **Don't sit the sensor directly over/against a shield vent hole**, and keep it out of any forced flow **>1 m/s** — Sensirion warns this recirculates hot exhaust and biases readings. A passive Stevenson screen breaks wind up, so this is normally fine; just don't aim the inlet straight at a large hole facing the prevailing wind.
- **Thermal coupling to the BME280:** with the controller mounted *outside* the shield, the SPS30 fan (~0.3–0.4 W + slightly warmed airflow) is now the dominant internal heat source. Keep the BME280 on the **opposite side of the stem** and **not downstream of the SPS30 outlet**; rely on the 360° venting + a firmware temperature offset (§6.4a).
- **Mechanical:** a rigid plastic/printed stem is fine; avoid a metal stem that bridges heat from the externally-mounted controller. Cable (SPS30 5-pin + BME280 I2C) exits through a **gland/strain-relief**, ideally downward.

## 9. Bill of materials (incremental — beyond parts in hand)

| Item | Qty/unit | Notes |
|------|----------|-------|
| AMS1117-3.3 LDO | 1 (outdoor, if bare ESP-12) | dev boards skip |
| 1000 µF / 16V electrolytic | 1 | 5V bulk |
| 100 nF ceramic | 3–4 | decoupling |
| JST / Dupont headers | per sensor | match connectors |
| SPS30 mating cable (JST ZHR-5, 1.5 mm pitch) | 1 (outdoor) | SPS30 ships with a 5-pin pigtail on some SKUs; otherwise source the ZHR-5 lead |
| 5V ≥1A USB PSU | 1 | — |
| Radiation shield / vented enclosure | 1 | — |

## 10. Open questions / to verify before build

1. **MH-Z19B** — well-documented; just confirm Vin=5V and the TX/RX orientation on your specific breakout's silk before powering.
2. ESP32-C3 mini pin map vs. §6.6 (some minis expose fewer GPIOs / differ on strapping & LED) — adjust in YAML if needed.
3. Confirm the SPS30 + BME280 coexist on the ESP8266 I2C bus (GPIO4/5) with 3.3V pull-ups — both should enumerate (0x69 and 0x76/0x77). No UART juggling needed now that PM is I2C.
4. BME280 I2C address per breakout (0x76 vs 0x77) — must not collide with the SPS30's fixed 0x69 (it won't).
4b. **SPS30 SEL pin** confirmed tied to GND *before* first power-up (else it boots into UART mode and is silent on I2C); verify it enumerates at `0x69` on the shared bus.
5. sensor.community registration: separate sensor IDs/pins per PM + BME stream (matches gist's `X-Pin` usage).
6. Anemometer/wind-vane model (defines pulse rate + ADC scaling) — deferred.

## 11. Acceptance criteria (for a later build/test spec)

- [ ] Outdoor node reports PM2.5/PM10 + T/RH/P to HA and sensor.community.
- [ ] Indoor node reports PM + CO2 + T/RH/P to HA; CO2 reads plausibly (~420 ppm outdoors after calibration).
- [ ] OLED shows live indoor values.
- [ ] No brownouts during Wi-Fi TX + PM fan start (scope the 3.3V rail).
- [ ] Upload abstraction lets a new API be added by editing firmware only.
