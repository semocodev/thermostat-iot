# thermostat-iot: migration to ESPHome

Wall thermostat: AZ-Touch MOD (ILI9341 + XPT2046) + ESP32 DevKitC + BME/BMP280.
Currently PlatformIO firmware + Thinger.io. Target: ESPHome with `climate: thermostat`
running the control loop LOCALLY on the ESP32 (Home Assistant optional).

## Workflow rules
- Plan mode first. Read `src/`, `platformio.ini`, `include/` and write a migration plan before editing anything.
- Do not assume: verify against current ESPHome docs (esphome.io) and cite what you used. Mark anything unverified as UNVERIFIED.
- Present options with tradeoffs for any real decision; the user decides. No silent shortcuts.
- Verify every change: `esphome config <file>` then `esphome compile <file>`. Do not flash with the relay output wired to the boiler.
- Keep this file short. Put detailed notes in `doc/`.

## Hardware facts (from community configs; confirm against the AZ-Touch MOD schematic V01-03-01)
- SPI: CLK 18, MOSI 23, MISO 19. TFT: CS 5, DC 4, RESET 22. Touch XPT2046: CS 14.
- Backlight: GPIO15, PWM (`ledc`), a working example uses `inverted: true`.
- CONFLICT: touch T_IRQ is GPIO27 in one source and GPIO2 in the AZ-Delivery blog. Check the schematic or test both.
- GPIO22 is TFT RESET and also the ESP32 default I2C SCL. The BME280 MUST use other I2C pins (take them from the current firmware; do not use defaults).
- GPIO15 and GPIO2 are strapping pins (ESPHome will warn).
- ESPHome `ili9xxx` is documented as redundant in favour of the MIPI SPI display driver. Check the current docs for the right platform before writing display YAML. Do not copy 2021-22 forum configs blindly.
- Board is DevKitC-V4 WROOM: no PSRAM. LVGL memory at 320x240 is UNVERIFIED; start with a simple UI.

## Control requirements
- Use `climate: thermostat` (deadband/overrun default 0.5 C, `min_heating_off_time`, `min_heating_run_time`, `min_idle_time`).
- Force the relay OFF on boot (`on_boot`). Known component bug: enabling climate in idle with the relay ON may not turn it off.
- Fail-safe: control and setpoint must keep working with no WiFi/API. Define behaviour on sensor failure.
- Compensate BME280 self-heating (ESP32 + backlight); consider dimming the backlight.
- Schedules: prefer on-device (`time` + presets) over HA-only.

## Installation facts (real house)
- Boiler: Warmhaus Saltoki EWA24 KW-ES (2021), 230 V, has a room-thermostat terminal (factory bridge) and an OpenTherm connection. OpenTherm is out of scope for now.
- The two wall wires carry ~21.7 V DC measured with the old thermostat disconnected. Polarity and short-circuit current (mA) NOT yet measured. Treat as a low-voltage signal loop, not a dry contact.
- The 10 A / 230 V relay module in the old design is NOT suitable for this loop (minimum switching current). Use a signal relay or an optocoupler/MOSFET with the right polarity, isolated from the ESP32 supply.
- Power: 12 V DC from a small encapsulated AC/DC module in the electrical junction box ~50 cm away (live and neutral present). The AZ-Touch accepts 9-35 V. The 230 V side is for an electrician.
- Old thermostat (Solver, 2xAAA) can be plugged back in as fallback.
- Do not draw power from the 21.7 V loop (available current unknown).

## Open questions for the user
- Relay GPIO and BME280 pins in the current firmware.
- Is Home Assistant or an MQTT broker running 24/7?
