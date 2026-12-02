# Migration plan: PlatformIO/Arduino -> ESPHome

Status: PLAN ONLY. No ESPHome YAML written yet. Date: 2026-12-01.
Domoticz and Home Assistant are out of scope for now (decision of the user). Control runs locally on the ESP32.

## 1. Current firmware (src/main.ino, include/settings.h)

| Item | Current value |
|---|---|
| Relay | GPIO33, active LOW (LOW = relay on). Boots HIGH (off). |
| BME280 | I2C SDA 25, SCL 32, 100 kHz, address 0x76 |
| Buzzer | GPIO21, `tone(21, 2000, 10)` on each button press |
| Backlight | GPIO15, LOW = on |
| TFT | CLK 18, MOSI 23, MISO 19, CS 5, DC 4, RST 22 |
| Touch | XPT2046 CS 14, polled (TOUCH_IRQ commented out) |
| Touch calibration | min 370/470, max 3700/3600 (settings.h) |
| Setpoint | 10-30 C, step 1 C, initial 30 C, not persisted |
| Control | plain on/off, no hysteresis, evaluated every 60 s |
| Clock | NTP europe.pool.ntp.org, fixed offset +2 h (no DST) |
| Screen | ring (red/blue/green), room-temp circle, up/down buttons, blackout after 10 s |

Defects to fix in the migration:
- Blocking `initWiFi()` loop: no WiFi means no boot.
- `while(1)` on BME280 failure.
- Setpoint lost on reboot.
- Chattering around the setpoint (no hysteresis, no minimum run/off times).
- No DST handling.
- Thinger.io: no library or code present in the current firmware.

## 2. Verified against esphome.io (consulted 2026-12-01)

- Display: `ili9xxx` is "redundant", replaced by `mipi_spi` (model `ILI9341`, 320x240). Use `rotation`, not `transform`, for predefined models. https://esphome.io/components/display/ili9xxx/ , https://esphome.io/components/display/mipi_spi/
- Touch: `xpt2046` with `cs_pin`, `interrupt_pin`, `update_interval`, `threshold`, `transform`, `calibration`. https://esphome.io/components/touchscreen/xpt2046/
- Thermostat: `heat_deadband` / `heat_overrun` default 0.5 C. `min_heating_off_time`, `min_heating_run_time` required with `heat_action`; `min_idle_time` required. `startup_delay` available. `on_boot_restore_from`: `memory` (default) or `default_preset`. https://esphome.io/components/climate/thermostat/
- BME280: `bme280_i2c`, `address` default 0x77 (we need 0x76), `iir_filter`, `update_interval` default 60 s. https://esphome.io/components/sensor/bme280/
- Buzzer: `rtttl` needs a PASSIVE buzzer and a `ledc` output. https://esphome.io/components/rtttl/ , https://esphome.io/components/output/ledc/
- LVGL v9 supported. `buffer_size` is a percentage of the display buffer (100% = 153600 bytes at 320x240 RGB565); falls back to 12% if allocation fails, and not if set explicitly. https://esphome.io/components/lvgl/

## 3. UNVERIFIED

- LVGL memory/performance at 320x240 on DevKitC WROOM without PSRAM. Needs a compile and a device test. Start with `buffer_size` 25%.
- Whether the AZ-Touch buzzer is passive (rtttl requires it). Test: if it sounds when fed 3.3 V it is active.
- Native sensor-failsafe in `climate: thermostat`: not found in the docs. To be implemented with an automation (sensor timeout -> relay OFF).
- Known bug "enabling climate in idle with relay ON may not turn it off" (from CLAUDE.md): not found in the docs. Keep the defensive `on_boot` relay OFF.
- Touch T_IRQ: GPIO27 vs GPIO2. Check schematic V01-03-01 or test both.
- Backlight polarity: current firmware is LOW = on, so `inverted: true` is expected. Confirm on hardware.
- ESPHome pulling PlatformIO internally and VS Code workflow (answered from general knowledge, not from the docs consulted).

## 4. Steps

1. Tooling: install ESPHome CLI in an isolated venv (not found on this machine). Check `esphome version`.
2. Skeleton `esphome/thermostat.yaml`: board esp32dev, I2C 25/32, SPI 18/23/19, relay GPIO33 (inverted, `restore_mode: ALWAYS_OFF`), `on_boot` forcing relay OFF. Validate with `esphome config`.
3. Sensor: `bme280_i2c` 0x76, `iir_filter`, self-heating offset (to calibrate against a reference thermometer), failsafe automation.
4. Control: `climate: thermostat`, heat only, deadband/overrun 0.5 C, min times (initial: run 5 min, off 5 min, idle 30 s), `startup_delay`, presets, setpoint restored from memory. Local, no API/WiFi dependency.
5. Display and touch: `mipi_spi` ILI9341 + `xpt2046` + `ledc` backlight (with dimming). Resolve T_IRQ.
6. LVGL UI (user chose "improved UI"): big setpoint, current temp, heating state, up/down buttons, backlight blackout on idle. Compile and measure RAM.
7. Buzzer: `rtttl` on GPIO21 via `ledc`, short beep on press.
8. Time and schedules: `time` (SNTP, Europe/Madrid with DST) + presets, on device.
9. Compile: `esphome compile`. Bench test with the 10 A relay NOT wired to the boiler.
10. Installation: replace the relay with a signal relay or optocoupler/MOSFET after measuring loop polarity and short-circuit current. Electrician for the 230 V side.

## 5. Decisions taken by the user

- Keep the current 10 A relay for bench work until a signal relay replaces it (never on the 21.7 V loop).
- UI: improved, with LVGL.
- Buzzer: keep.
- Domoticz: dropped. Home Assistant / MQTT: undecided, not needed for control.

## 6. Open

- Is Home Assistant or an MQTT broker going to run 24/7? (optional, not blocking)
- Loop measurements (polarity, short-circuit mA) pending.

## 7. Progress log

- 2026-12-01: step 1-2 done (ESPHome 2026.6.5 in ~/.venvs/esphome; esphome/thermostat.yaml skeleton, config + compile OK).
- 2026-12-02: step 3 done (config + compile OK, not flashed).
  - Self-heating: constant offset as a runtime-adjustable `number` (restore_value), placeholder -1.0 C, MUST be calibrated. Not dependent on backlight level yet.
  - Sensor failsafe (policy chosen by the assistant as the conservative default, pending user confirmation): no valid reading (NaN at boot after 2 min, or stale >5 min via `timeout` filter) -> relay OFF + climate mode OFF; auto-return to HEAT when readings are valid again. Checked every 30 s.
  - Sources: https://esphome.io/components/sensor/ (timeout, offset filters), https://esphome.io/components/number/template/
  - UNVERIFIED: how `climate: thermostat` itself reacts to a NaN sensor value (hence the explicit relay OFF), and runtime behaviour of the failsafe (only compiled, not simulated).
- 2026-12-02: sensor failsafe policy CONFIRMED by the user (relay OFF, automatic return to HEAT). API encryption (Noise) added after a security review finding; key in esphome/secrets.yaml (gitignored).
- 2026-12-02: step 5 (config + compile OK, not flashed). Backlight = `monochromatic` light over `ledc` (the `mipi_spi` brightness light is only for displays with the 0x51 brightness command, not ours). Touch `on_touch` runs a script: 100% brightness, dim to 15% after 10 s. Touch polled (no interrupt_pin).
  - Sources: https://esphome.io/components/display/mipi_spi/ (LCD Backlights), https://esphome.io/components/touchscreen/ , https://esphome.io/components/light/monochromatic/
  - UNVERIFIED on hardware: T_IRQ pin (27 vs 2), backlight polarity, `rotation: 90`, `color_order`/`invert_colors` of the panel, and that the old TFT_eSPI touch calibration values (370/470/3700/3600) carry over to ESPHome's `calibration` (different semantics, expect to recalibrate with the touchscreen calibration procedure).
- 2026-12-02: step 6 (LVGL UI, existing design kept: ring + room circle + up/down buttons). Config + compile OK, not flashed. Static RAM 15.5 %, flash 71.0 % of the app partition (1303403 of 1835008 bytes; the built-in montserrat_48 and symbols account for most of the +20 pts).
  - Layout: ring (centre 120,120, border 10 px) with setpoint in montserrat_48 + "°C"; room-temp circle bottom-left; round up/down buttons right (step 0.5 C, clamped 10-30 C); clock top-left; status text top-right (HEATING / IDLE / OFF / SENSOR FAULT).
  - Ring colour: grey = off or sensor fault, red = heating, blue = room > setpoint + 0.5 C, green = otherwise (old firmware compared integer temperatures; heating state now comes from the climate action, not room < setpoint).
  - All labels refresh from one `ui_refresh` script (every 1 s and right after a button press).
  - Setpoint variable verified in the installed ESPHome source (thermostat_climate.cpp): single-point heat uses `target_temperature`, not `target_temperature_low`.
  - `rotation` must be set in the `lvgl:` block, not in `display:` (config validator error). Display uses `auto_clear_enabled: false`, `update_interval: never`.
  - Sources: https://esphome.io/components/lvgl/ , https://esphome.io/components/lvgl/widgets/ , https://esphome.io/components/climate/
  - UNVERIFIED: LVGL runtime heap with a 25 % draw buffer on this no-PSRAM board (static RAM does not include it), UI rendering/geometry (all coordinates are ported from the old firmware and untested), touch hit areas, whether a touch while dimmed should only wake the screen (currently it also presses the button).
- 2026-12-02: step 7 + wake-only touch (config + compile OK, not flashed; flash 71.2 %).
  - Buzzer: `rtttl` on GPIO21 (ledc), short beep ("beep:d=16,o=6,b=200:c") on each setpoint up/down press that is applied.
  - Wake-only touch (user decision): globals `screen_awake` / `ignore_click`. `on_touch` records `ignore_click = !screen_awake` BEFORE running `backlight_wake`; the buttons' `on_click` is skipped when `ignore_click` is set. Boot also runs `backlight_wake` to start the dim timer.
  - Source: https://esphome.io/components/rtttl/
  - UNVERIFIED: that `on_touch` fires once per touch start (not repeatedly while held) and runs before LVGL's click on release; that the buzzer is passive (if it sounds with a steady 3.3 V it is active and rtttl will only give a plain on/off beep, no pitch); beep volume (`gain` not tuned).
- 2026-12-02: step 8 schedule (config + compile OK, not flashed; flash 71.4 %).
  - Presets (user): Casa = standard `Home` 21 C, Noche = standard `Sleep` 17 C, every day (Mon-Sun). Both set `mode: HEAT`.
  - Switch times are DEFAULTS chosen by the assistant, NOT confirmed by the user: Home from 06:30, Sleep from 22:30 (substitutions at the top of thermostat.yaml). To be confirmed.
  - Mechanism: `time` `on_time` crons at both times + `on_time_sync` call script `apply_schedule` (skipped during sensor failsafe; does nothing until SNTP has a valid time). Verified in the installed source (thermostat_climate.cpp, change_preset_internal_): changing preset resets the target to the preset value and applies the preset mode, so a manual setpoint change lasts only until the next scheduled change (behaviour chosen by the assistant, to be confirmed).
  - Boot: `on_boot_restore_from` changed from `memory` to `default_preset` (Home, HEAT). Reason: a sensor failsafe sets mode OFF, and the UI has no control to leave OFF, so a restored OFF would have kept heating disabled after a reboot (design bug in step 3, now fixed). Cost: a manual setpoint is not kept across reboots.
  - Status text now shows the preset (e.g. "HEATING - NIGHT").
  - UNVERIFIED: runtime behaviour. No RTC on the board: without WiFi/SNTP after a power cut the schedule cannot run and the device stays on Home (21 C) until the time syncs.
  - Source: https://esphome.io/components/climate/thermostat/ (presets), https://esphome.io/components/time/ is NOT yet read (cron syntax used from knowledge; config validator accepted it).
- 2026-12-02 (bench, first flash, relay NOT connected to the boiler): firmware flashed by USB.
  - PASSED: clean boot (no panic/WDT), I2C finds BME280 at 0x76, relay restore mode OFF, preset HOME applied at boot, LVGL starts at 320x240 rotation 90, touch events reach `on_touch` (backlight_wake restarts), room temperature shown on screen (21.2 C, confirmed by the user).
  - Notes: WiFi fails with the placeholder SSID (expected; control keeps running). First LVGL operation takes ~175 ms (warning only). Sensor values are not logged at DEBUG level, so they cannot be seen in the log.
  - Added (compiled, NOT yet flashed): a status log line every 30 s (room, setpoint, action, mode, relay, failsafe, offset).
  - Still to verify from doc/bench-checklist.md: relay behaviour/timers, offset calibration, failsafe, display colours/layout, touch calibration, buzzer, schedule, no-network, 24 h memory.
- 2026-12-02 (bench, WiFi + OTA working): touch fixed.
  - Cause (measured with a temporary `on_update` log): LVGL rotates touch coordinates itself and expects the native portrait frame (240x320); the touchscreen scales raw values with the display size read at touch setup (240x320), but the XPT2046 axes were crossed relative to that frame, so presses landed on the wrong side. Source: esphome/components/lvgl/lvgl_esphome.cpp (`rotate_coordinates`, `LVTouchListener`) and touchscreen/touchscreen.cpp, read from the installed package.
  - Fix: touchscreen `transform: swap_xy: true, mirror_x: true`, calibration x 250-3900 / y 370-3700 (applied after the swap). Verified: press on the down button landed in its zone (landscape 271,206) and lowered the setpoint 15.0 -> 14.5, with a beep. Limits not yet checked at the four corners; the temporary log was removed afterwards.
  - Also verified from the log: schedule switched to SLEEP at 22:30; backlight dims 100 % -> 15 % after 10 s; rtttl plays on each applied press; WiFi connects, SNTP syncs (about 27 s after WiFi); OTA works (<device-ip>, `thermostat.local`).
  - Lesson: `esphome run` through `!` keeps the serial port busy (VS Code serial monitor too). Use OTA now.
- 2026-12-02 CORRECTION of the touch fix above (it was wrong): the `swap_xy + mirror_x` transform was derived from two presses that I assumed were on the up/down buttons. A controlled test (presses on top-left under the clock, bottom-right (down), top-right (up), in that order) showed that the driver X channel is the screen VERTICAL (high at top) and the driver Y channel is the screen HORIZONTAL (high at left). In LVGL's native frame that is `swap_xy: false, mirror_x: false, mirror_y: true`, calibration x 250-3900 (driver X), y 370-3860 (driver Y). Predicted landscape positions for the three test presses: (44,46), (263,194), (267,44). Compiled, NOT yet flashed/verified; the temporary `on_update` log is back in to verify and must be removed afterwards.
  - Lesson: calibrate touch from presses on KNOWN spots, never from assumed ones.
  - Incident: a scripted text replacement on thermostat.yaml went wrong (empty slice, inserted the new block between every character, 8 MB file). The file was not in git; it was recovered exactly by removing the inserted block. Commit thermostat.yaml to git so a bad edit can be reverted.
- 2026-12-02: touch VERIFIED by the user on the device after the corrected transform ("ahora si esta correcto"): up/down buttons respond where they are drawn. Temporary `on_update` diagnostic removed (compiled, to be uploaded by OTA). Boot over OTA also showed: SNTP synced, schedule applied SLEEP (17 C).
- 2026-12-02: date added next to the clock (label `lbl_date` at x=58,y=5): "Mie 02/12/2026" (DD/MM/YYYY plus weekday abbreviation, Spanish, no accents because the built-in LVGL font is ASCII only; `day_of_week` is 1-7 with Sunday = 1, checked in esphome/core/time.h). Shows "--/--/----" until SNTP syncs. Compiled OK (flash 71.4 %), NOT yet uploaded. UNVERIFIED: that the date does not collide with the status text ("HEATING - NIGHT") on the real screen.
- 2026-12-02: outdoor weather on the display (user request). Compiled OK, NOT yet flashed. Flash 79.2 % (+7.8 pts for HTTPS + certificate bundle), static RAM 15.9 %.
  - Source: Open-Meteo forecast API (no API key). Location looked up with its geocoding API; coordinates and place name are now kept in `secrets.yaml`, not in git. Request: `current=temperature_2m` + `daily=temperature_2m_max,min`, `forecast_days=1`. Free for non-commercial use (personal home automation counts), < 10 000 calls/day (we do 48/day), CC-BY 4.0 attribution: "Weather data by Open-Meteo.com". Open-Meteo keeps logs (IP, coordinates) 90 days, no third-party sharing. Pages: https://open-meteo.com/en/docs , https://open-meteo.com/en/terms , https://geocoding-api.open-meteo.com/v1/search?name=<town>&country=<CC>
  - ESPHome `http_request` (https://esphome.io/components/http_request/): requests run on the main loop; an HTTPS connection uses ~40 kB heap on ESP32. Mitigation: one request every 30 min (first 30 s after boot), `timeout: 6s`, skipped without WiFi, display only (never used for control), values older than 3 h shown as "--".
  - The online docs list a per-action `timeout` that the installed ESPHome 2026.6.5 rejects (checked in esphome/components/http_request/__init__.py); only the component-level timeout is used.
  - UI: right column between the up/down buttons: place name (from secrets), temperature now (montserrat_24), today's min/max (montserrat_12).
  - The 30 s status log line now also prints `heap` (free) and `maxblk` (largest free block). UNVERIFIED: whether ~40 kB contiguous is available with LVGL (25 % buffer) running. If `maxblk` drops below ~50 kB during a request or the request fails with memory errors, reduce `buffer_size` of LVGL to 12 % or drop the feature.
  - UNVERIFIED on device: HTTPS handshake time and whether it freezes the UI/touch noticeably, JSON parsing, layout of the new labels.
- 2026-12-02: personal location moved out of the repository: `weather_latitude`, `weather_longitude` and `weather_place` are substitutions read with `!secret` from the git-ignored `esphome/secrets.yaml` (the URL and the screen label use them). Documentation made generic.
