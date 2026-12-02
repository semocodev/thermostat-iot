# Changelog

All notable changes to this project are documented here. Versions follow [Semantic Versioning](https://semver.org).

## [0.1.0] - 2026-12-02

First ESPHome release. Bench-tested only (relay not connected to a boiler).

### Added
- ESPHome firmware (`esphome/thermostat.yaml`) replacing the PlatformIO/Arduino one: ESP32 DevKitC, AZ-Touch
  MOD (ILI9341 via `mipi_spi`, XPT2046 touch), BME280 on I2C 25/32 at 0x76, ESP-IDF framework.
- Local control with `climate: thermostat` (heat only): 0.5 °C deadband and overrun, 5 min minimum run and off
  times, 30 s minimum idle time, start-up delay, setpoint 10-30 °C in 0.5 °C steps.
- Presets Home 21 °C and Night 17 °C with an on-device schedule (default 06:30 and 22:30, every day).
- Sensor failsafe (relay and climate OFF with no valid reading, automatic return to HEAT) and relay forced OFF at boot.
- LVGL touchscreen UI: colour ring, setpoint, room temperature, clock, date with weekday, heating state, up/down
  buttons with a beep, backlight dimming and wake-only first touch.
- Outdoor forecast from Open-Meteo for a configurable location (coordinates and name kept in `secrets.yaml`), display only.
- Self-heating temperature offset entity (placeholder -1.0 °C, to be calibrated).
- Encrypted API, OTA with password, SNTP with Europe/Madrid time.
- Documentation: README, `doc/migration-plan.md`, `doc/bench-checklist.md`.

### Known limitations
- The screen and touch freeze for about 4.3 s every 30 minutes during the weather request.
- No battery-backed clock: after a power cut without WiFi the schedule cannot run.
- See the README for everything that is still unverified.

[0.1.0]: https://github.com/semocodev/thermostat-iot/releases/tag/v0.1.0
