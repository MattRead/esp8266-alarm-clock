# ESP8266 Alarm Clock (ESPHome)

A minimal bedside alarm clock powered by a NodeMCU v2 (ESP8266) and ESPHome. Alarm time, snooze duration, and on/off state are controlled in Home Assistant, with one physical button to snooze/stop the alarm and a second button to cycle display brightness.

## Hardware
- **Board:** NodeMCU v2 (ESP8266)
- **Display:** TM1637 4-digit 7-segment display (12-hour format, no leading zero, blinking `.` colon)
- **Buzzer:** 3.3V active piezo buzzer module (3-pin, low-level trigger)
- **Buttons:** 2× Momentary normally-open (NO) push buttons (Snooze/Stop & Brightness)

## Wiring (NodeMCU v2)

| Component Pin | NodeMCU v2 Pin | Notes |
| :--- | :--- | :--- |
| TM1637 `VCC` | `VIN` (`5V`) or `3V3` | |
| TM1637 `GND` | `GND` | |
| TM1637 `CLK` | `D1` | GPIO5 |
| TM1637 `DIO` | `D2` | GPIO4 |
| Buzzer `VCC` | `3V3` | Keep on `3V3` when using `inverted: true` |
| Buzzer `GND` | `GND` | |
| Buzzer `I/O` | `D5` | GPIO14 |
| Snooze/Stop Button (leg 1) | `D6` | GPIO12 (internal pullup) |
| Snooze/Stop Button (leg 2) | `GND` | |
| Brightness Button (leg 1) | `D7` | GPIO13 (internal pullup) |
| Brightness Button (leg 2) | `GND` | |

## Button Controls
- **Snooze/Stop Button (`D6`):**
  - **Short press (< 1s):** Snoozes the ringing alarm for the configured `Snooze Duration` (default 9 minutes) and starts the snooze countdown sensors.
  - **Long press (1.5s+):** Stops the buzzer, cancels any active snooze (clearing the snooze sensors), and plays a quick double-chirp confirmation.
- **Brightness Button (`D7`):** Cycles display intensity (`0` → `2` → `5` → `7`).

## Home Assistant Entities
- `time.bedside_alarm_clock_alarm_time` — Default `07:30:00`, persisted across reboots
- `number.bedside_alarm_clock_snooze_duration` — Configurable snooze length (1–30 min, default 9 min, persisted across reboots)
- `switch.bedside_alarm_clock_alarm_enabled` — Enable/disable the alarm schedule
- `switch.bedside_alarm_clock_alarm_ringing` — Active ringing state
- `binary_sensor.bedside_alarm_clock_snooze_active` — `on` while snoozing
- `sensor.bedside_alarm_clock_snooze_remaining` — Remaining snooze countdown in seconds

## 1/2" Plywood Enclosure Reference
- **Interior cavity:** 130 mm (W) × 70 mm (H) × 60 mm (D)
- **Exterior (12.7 mm plywood):** 155.4 mm × 95.4 mm × 85.4 mm
- **Cutouts:** Front TM1637 display only (no LEDs); top buttons (`D6`, `D7`); rear micro-USB notch and buzzer vents.

## Setup
1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your Wi-Fi credentials and Home Assistant API encryption key.
   *(Generate a random 32-byte base64 key with: `openssl rand -base64 32`)*
2. Flash `bedside-alarm-clock.yaml` using ESPHome.
   ```bash
   esphome run bedside-alarm-clock.yaml
   ```
3. Add the discovered device in **Home Assistant** under **Settings > Devices & Services** and enter your `api_key` when prompted.

## Home Assistant Dashboard Card

```yaml
type: entities
title: Bedside Alarm Clock
entities:
  - entity: time.bedside_alarm_clock_alarm_time
    name: Alarm Time
  - entity: number.bedside_alarm_clock_snooze_duration
    name: Snooze Duration (min)
  - entity: switch.bedside_alarm_clock_alarm_enabled
    name: Alarm Enabled
  - entity: switch.bedside_alarm_clock_alarm_ringing
    name: Ringing (Tap to Stop)
  - entity: binary_sensor.bedside_alarm_clock_snooze_active
    name: Snooze Active
  - entity: sensor.bedside_alarm_clock_snooze_remaining
    name: Snooze Remaining
```
