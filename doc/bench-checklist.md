# Bench test checklist (plan step 9)

First flash of `esphome/thermostat.yaml`. Everything here is UNVERIFIED on hardware until ticked.

## 0. Safety rules
- The relay output is NOT connected to the boiler loop. Bench only: a multimeter in continuity mode (or an LED + resistor on a separate low-voltage supply) on the relay contacts.
- Power the board from the USB cable or a bench 12 V supply only. Nothing from the 230 V junction box and nothing from the 21.7 V loop.
- The old design's 10 A / 230 V relay module is NOT suitable for the real loop (plan step 10).

## 1. Before flashing
- [ ] Fill `esphome/secrets.yaml` (`wifi_ssid`, `wifi_password`, `ap_password`, `ota_password`). They are `CHANGEME` placeholders. `api_encryption_key` is already generated.
- [ ] Disconnect the relay output from anything else. Contacts only to the meter.
- [ ] `~/.venvs/esphome/bin/esphome config esphome/thermostat.yaml` is valid and `compile` succeeds.
- [ ] Check the AZ-Touch MOD schematic V01-03-01 for: T_IRQ pin (27 or 2), backlight polarity, buzzer type.
- [ ] Read the relay logic in the schematic or on the module: the current firmware drives GPIO33 LOW = relay on, and the YAML has `inverted: true`.

## 2. Flash (USB, first time)
- [ ] `~/.venvs/esphome/bin/esphome run esphome/thermostat.yaml` and select the serial port. The user may need to be in the `dialout` group.
- [ ] Watch the log: boot, WiFi, SNTP sync, no `failed` components. A "LVGL failed" or out-of-memory line means the draw buffer (`buffer_size: 25%`) did not fit.

## 3. Checks, in this order
Relay first, because it is the dangerous part.
- [ ] Relay is OFF immediately after every boot (power-cycle 5 times, also pull the power during a heating phase).
- [ ] Relay does not flap while the board boots.
- [ ] Setpoint above room temperature: relay turns on only after `min_heating_off_time`/`startup_delay` (up to 5 min after boot, by design). Relay stays on at least 5 min (`min_heating_run_time`), then off when room > setpoint + 0.5 C.
- [ ] Heating state matches the ring (red) and the status text.

Sensor:
- [ ] BME280 answers at 0x76 (log shows temperature).
- [ ] Compare with a reference thermometer after 30+ min with the backlight on. Set the "Temperature Offset" number (placeholder is -1.0) so the reading matches. Repeat with the backlight dimmed.
- [ ] Failsafe: disconnect the BME280 while running. Within about 5 min plus the 30 s check the relay goes OFF and the status shows SENSOR FAULT. Reconnect: it returns to HEAT by itself.
- [ ] Failsafe at boot: boot with the BME280 disconnected. After 2 min the relay is OFF and SENSOR FAULT shows.
- [ ] Reboot after a failsafe with the sensor back: the unit boots in HEAT (not stuck in OFF).

Display and touch:
- [ ] Image is upright (`rotation: 90` in the `lvgl:` block), colours are right (if red and blue are swapped, try `color_order` / `invert_colors` in `display:`).
- [ ] Backlight: full on at boot and dims to 15 % after 10 s. If it is the other way round, flip `inverted` on the `ledc` output.
- [ ] Touch position is accurate at the four corners. If not, recalibrate `calibration:` (the old TFT_eSPI values 370/470/3700/3600 are only a starting point) and `transform:` (`swap_xy`, `mirror_x`, `mirror_y`).
- [ ] Touching while dimmed only wakes the screen and does not change the setpoint. Touching while awake changes it by 0.5 C per press, limited to 10-30 C.
- [ ] A held touch does not change the setpoint repeatedly (verifies that `on_touch` fires once per touch).
- [ ] Layout: nothing overlaps (setpoint, "°C", room circle, buttons, clock, status text).
- [ ] Buzzer: short beep per applied press. If the tone is absent but there is a click or constant sound, the buzzer is active (not passive).

Schedule and no-network:
- [ ] Set the clock reference: compare the on-screen clock with a trusted clock (Europe/Madrid, DST included).
- [ ] Preset changes to Sleep at 22:30 and to Home at 06:30 (or change the `substitutions` times to a few minutes ahead to test quickly). Status text shows HOME or NIGHT.
- [ ] A manual setpoint change is reset at the next scheduled change.
- [ ] Unplug the router: setpoint buttons and relay control still work. Boot with no WiFi: the unit still boots and controls, on Home (21 C) until the time syncs.

Memory:
- [ ] Leave it running 24 h. Check the log for heap warnings or resets (LVGL heap on the no-PSRAM board is UNVERIFIED).

## 4. Record results
Write what passed, what failed and any fixed values (offset, calibration, pins) in `doc/migration-plan.md` under the progress log.

## 5. Before step 10 (real installation)
- [ ] Measure the two wall wires with the old thermostat disconnected: polarity and short-circuit current (mA). Not done yet.
- [ ] Choose the signal relay or optocoupler/MOSFET with the measured values.
- [ ] 230 V side and wiring in the junction box: electrician.
- [ ] Old Solver thermostat kept as a fallback.
