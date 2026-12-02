# **Thermostat** DIY (based on AZ-Touch Mod & ESP32 DevKit)

![version](https://img.shields.io/badge/version-0.1.0-blue)

ESP32 wall thermostat with an ILI9341 touchscreen. The control loop runs **locally** on the ESP32 with
[ESPHome](https://esphome.io) (`climate: thermostat`): it keeps working with no WiFi, no Home Assistant and
no cloud. Version 0.1.0 is the first ESPHome release; it replaces the previous PlatformIO/Arduino firmware
(kept in `src/` and `include/` for reference).

<img src="doc/photo1.jpg" alt="Thermostat photo 1" style="margin-right: 10px;" width="300" />
<img src="doc/photo2.jpg" alt="Thermostat photo 2" style="margin-right: 10px;" width="300" />
<img src="doc/photo3.jpg" alt="Thermostat photo 3" style="margin-right: 10px;" width="300" />

> **Status: bench-tested only (0.1.0).** The firmware has been flashed and tested on the bench with the relay
> **not** connected to a boiler. Read [Safety](#safety) before wiring it to anything.

## Features

- Heating control with `climate: thermostat`: 0.5 °C deadband and overrun, minimum run time 5 min, minimum
  off time 5 min, minimum idle time 30 s, start-up delay (protects the boiler after a power cut).
- Setpoint 10–30 °C in 0.5 °C steps, set from the touchscreen (▲ / ▼ buttons, beep on each press).
- Two on-device presets, every day of the week: **Home** 21 °C and **Night** 17 °C. Default switch times
  06:30 and 22:30 (see [Configuration](#configuration)).
- Sensor failsafe: with no valid temperature the relay is forced OFF; it goes back to heating by itself when
  readings return.
- Relay forced OFF on every boot.
- LVGL touchscreen UI: colour ring, setpoint, room temperature, clock, date, heating state and outdoor
  forecast.
- Backlight at full brightness on touch, dimmed to 15 % after 10 s. The first touch on a dimmed screen only
  wakes it (it does not change the setpoint).
- Outdoor temperature forecast for a configurable location from Open-Meteo, **display only**.
- Encrypted ESPHome API, password-protected OTA updates, time via SNTP (Europe/Madrid, with daylight saving).

## Hardware

- [AZ-Touch MOD](https://www.az-delivery.de/products/az-touch-wandgehauseset-mit-2-8-zoll-touchscreen-fur-esp8266-und-esp32) (2.8" ILI9341 320x240 + XPT2046 resistive touch)
- [ESP32 DevKitC V4](https://www.espressif.com/en/products/devkits/esp32-devkitc) (WROOM, **no PSRAM**)
- [BME280 sensor](https://randomnerdtutorials.com/bme280-sensor-arduino-pressure-temperature-humidity/) (I2C 0x76)
- Passive buzzer
- Relay module (10 A / 230 V in the bench setup, see [Safety](#safety))

Schematic: [AZ-Touch MOD V01-03-01 (PDF)](https://www.hwhardsoft.de/app/download/11868165697/AZ-Touch+MOD+schematic+V01-03-01.pdf)

### Pin map

| Function | GPIO | Notes |
|---|---|---|
| SPI CLK / MOSI / MISO | 18 / 23 / 19 | shared by display and touch |
| TFT CS / DC / RESET | 5 / 4 / 22 | GPIO5 is a strapping pin |
| Touch XPT2046 CS | 14 | polled; T_IRQ not used (GPIO27 vs GPIO2 unresolved, see below) |
| Backlight (PWM, `ledc`) | 15 | `inverted: true`; GPIO15 is a strapping pin |
| Buzzer (`ledc`, `rtttl`) | 21 | needs a **passive** buzzer |
| Relay | 33 | `inverted: true` (LOW = relay on) |
| BME280 I2C SDA / SCL | 25 / 32 | not the default pins: GPIO22 is the TFT reset |

## Safety

- **The 10 A / 230 V relay module is NOT suitable for the boiler's room-thermostat loop** of the real
  installation: the two wall wires carry about 21.7 V DC (measured with the old thermostat disconnected) and
  the available current is unknown. Treat it as a low-voltage signal loop, not as a dry contact. A signal
  relay or an optocoupler/MOSFET with the right polarity, isolated from the ESP32 supply, is needed.
  Polarity and short-circuit current have **not** been measured yet.
- Do not flash with the relay output wired to the boiler. Bench test with a multimeter in continuity mode.
- Do not power the thermostat from the thermostat loop. Power it from a separate 12 V DC supply (the
  AZ-Touch accepts 9–35 V).
- Anything on the 230 V side must be done by an electrician.
- Keep the old thermostat available as a fallback.

## Repository layout

| Path | Content |
|---|---|
| `esphome/thermostat.yaml` | the firmware (single ESPHome configuration) |
| `esphome/secrets.yaml` | **not in git**: WiFi, AP, OTA passwords and API key (see below) |
| `doc/migration-plan.md` | migration plan, sources consulted, UNVERIFIED items and progress log |
| `doc/bench-checklist.md` | bench test checklist (relay, sensor, touch, schedule, no-network) |
| `CHANGELOG.md` | release notes |
| `src/`, `include/`, `platformio.ini` | previous PlatformIO/Arduino firmware (legacy, not used) |

## Getting started

Requirements: Python 3 and a USB cable for the first flash. ESPHome 2026.6.5 was used.

```bash
python3 -m venv ~/.venvs/esphome
~/.venvs/esphome/bin/pip install esphome
```

1. Create `esphome/secrets.yaml` (it is in `.gitignore`):

   ```yaml
   wifi_ssid: "your-2.4GHz-network"
   wifi_password: "..."
   ap_password: "..."
   ota_password: "..."
   api_encryption_key: "<output of: openssl rand -base64 32>"
   weather_latitude: "00.00000"     # your location, for the outdoor forecast
   weather_longitude: "-0.00000"
   weather_place: "Town"            # label shown on the screen, ASCII only
   ```

   The ESP32 only supports 2.4 GHz networks. To look up the coordinates of a town you can use the Open-Meteo
   geocoding API: `https://geocoding-api.open-meteo.com/v1/search?name=<town>&country=<country code>`.

2. Validate and compile:

   ```bash
   cd esphome
   ~/.venvs/esphome/bin/esphome config thermostat.yaml
   ~/.venvs/esphome/bin/esphome compile thermostat.yaml
   ```

3. First flash over USB (relay **not** connected to the boiler). Close any serial monitor first (VS Code,
   PlatformIO...): it keeps the port busy and resets the board when opened.

   ```bash
   ~/.venvs/esphome/bin/esphome run thermostat.yaml --device /dev/ttyUSB0
   ```

4. Later updates over WiFi (OTA), no cable needed:

   ```bash
   ~/.venvs/esphome/bin/esphome run thermostat.yaml --device <ip-or-thermostat.local>
   ```

Follow [doc/bench-checklist.md](doc/bench-checklist.md) before connecting anything real.

## Configuration

Everything is in `esphome/thermostat.yaml`.

| What | Where | Default |
|---|---|---|
| Switch times Home / Night | `substitutions` at the top | 06:30 / 22:30 (assumed, not confirmed) |
| Preset temperatures | `climate` > `preset` | Home 21 °C, Night 17 °C |
| Boiler protection timers | `climate` | run 300 s, off 300 s, idle 30 s |
| Deadband / overrun | `climate` | 0.5 °C / 0.5 °C |
| Setpoint range and step | `climate` > `visual`, `setpoint_up/down` | 10–30 °C, 0.5 °C |
| Self-heating compensation | entity **Temperature Offset** (`number`, kept in flash) | **-1.0 °C, placeholder: calibrate it** |
| Backlight dim level / delay | script `backlight_wake` | 15 % after 10 s |
| Weather location | `secrets.yaml`: `weather_latitude`, `weather_longitude`, `weather_place` | none, set your own (personal data, not in git) |

**Calibrating the offset.** Leave the unit running for 30 minutes or more (the board and the backlight heat
the sensor), compare with a reference thermometer and set **Temperature Offset** until both agree.

## How it works

- **Boot:** the relay is forced OFF, the climate starts in HEAT with the Home preset (it does not restore the
  last mode, so a restored OFF after a sensor failure cannot keep heating disabled), and the schedule picks
  the right preset as soon as SNTP has a valid time. There is no battery-backed clock: without WiFi after a
  power cut the unit stays on Home (21 °C) until the time is known.
- **Control:** local, independent of WiFi, the API or the weather data.
- **Failsafe:** every 30 s the temperature is checked. No valid reading (never received, or stale for 5 min)
  turns the relay OFF and the climate OFF; valid readings bring it back to HEAT. The screen shows
  `SENSOR FAULT`.
- **Manual setpoint:** a change with ▲ / ▼ lasts until the next scheduled change, which resets the setpoint
  to the preset value. It is not kept across reboots.
- **Touch:** LVGL rotates the touch coordinates itself and expects the native portrait frame of the panel; the
  XPT2046 axes are crossed relative to it, so the config uses `transform: mirror_y: true` and calibration
  x 250–3900 / y 370–3860.

### Screen

Ring colour: grey = off or sensor fault, red = heating, blue = room above setpoint (+0.5 °C), green = on target.
Top row: time, date (`Mie 02/12/2026`, no accents because the built-in LVGL font is ASCII only), state
(`IDLE - NIGHT`, `HEATING - HOME`...). Right column: outdoor forecast between the ▲ / ▼ buttons.

### Outdoor weather

Data from [Open-Meteo](https://open-meteo.com) (no API key; free for non-commercial use, CC-BY 4.0):
"Weather data by Open-Meteo.com". One request every 30 minutes (first one 30 s after boot), values older than
3 hours are shown as `--`.

- An HTTPS request blocks ESPHome's main loop: the screen and touch freeze for about **4.3 s** every 30 minutes
  (measured). Heating control is not affected by a pause of that length.
- Memory with LVGL running: ~136 kB free heap and a 110 kB largest block before and after the request (no
  leak seen in the first minutes). Each HTTPS connection needs ~40 kB.
- Open-Meteo logs IP addresses and coordinates for 90 days (no third-party sharing). Only the coordinates of
  the town are sent.

## Verified on the bench and still unverified

Verified on the device (relay not connected to a boiler): boot, BME280 at 0x76, room temperature, relay OFF at
boot, WiFi + SNTP, OTA, touch buttons (correct zones, beep), backlight dimming, schedule switch to Night at
22:30, outdoor forecast request.

**Not verified yet:**

- Relay timing (start-up delay, 5 min minimum run/off times) and the relay polarity against a real module.
- Sensor failsafe at runtime (disconnect the BME280).
- Temperature offset calibration (placeholder -1.0 °C) and the Home/Night switch times (assumed).
- Whether the buzzer is passive (an active buzzer gives a flat tone).
- Touch calibration limits at the four corners, and the new date/weather labels against the status text.
- T_IRQ pin (GPIO27 vs GPIO2): the touch works polled, without it.
- Behaviour over 24 h and with no network (heap, resets).
- OpenTherm is out of scope for now. The AP fallback (`thermostat-fallback`) is configured but has no captive
  portal, so it is not usable for configuration.

See [doc/migration-plan.md](doc/migration-plan.md) for the sources consulted and the full progress log.

## Legacy firmware

The first version (PlatformIO, Arduino, TFT_eSPI, BME280, NTP) is still in `src/`, `include/` and
`platformio.ini` for reference; it is not used by the ESPHome firmware. It had no hysteresis (the relay
chattered around the setpoint), lost the setpoint at every reboot, and blocked at boot with no WiFi.

## More info

- [Related projects](https://www.hwhardsoft.de/english/projects/arduitouch-esp/)
- [ESPHome](https://esphome.io)
- Weather data by [Open-Meteo.com](https://open-meteo.com)
