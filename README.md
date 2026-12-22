# ESP8266 Alarm Clock (ESPHome)

A minimal bedside alarm clock powered by a Wemos D1 Mini and ESPHome. Alarm time and on/off state are controlled entirely in Home Assistant, with a single physical button to silence the alarm.

## Hardware
- **Board:** Wemos D1 Mini (ESP8266)
- **Display:** TM1637 4-digit 7-segment display
- **Buzzer:** 3.3V active piezo buzzer module (3-pin)
- **Button:** Momentary normally-open (NO) push button

## Wiring (D1 Mini)

| Component Pin | D1 Mini Pin | Notes |
| :--- | :--- | :--- |
| TM1637 `VCC` | `5V` (or `3V3`) | |
| TM1637 `GND` | `GND` | |
| TM1637 `CLK` | `D1` | GPIO5 |
| TM1637 `DIO` | `D2` | GPIO4 |
| Buzzer `VCC` | `3V3` | |
| Buzzer `GND` | `GND` | |
| Buzzer `I/O` | `D5` | GPIO14 |
| Button (leg 1) | `D6` | GPIO12 (internal pullup) |
| Button (leg 2) | `GND` | |

## Setup
1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your Wi-Fi credentials.
2. Flash `bedside-alarm-clock.yaml` using ESPHome.
   ```bash
   esphome run bedside-alarm-clock.yaml
   ```
3. Add the discovered device in **Home Assistant** under **Settings > Devices & Services**.

*(Tip: If your 3-pin buzzer stays on continuously, uncomment `inverted: true` under `output:` in `bedside-alarm-clock.yaml`.)*

## Home Assistant Dashboard Card

```yaml
type: entities
title: Bedside Alarm Clock
entities:
  - entity: time.bedside_alarm_clock_alarm_time
    name: Alarm Time
  - entity: switch.bedside_alarm_clock_alarm_enabled
    name: Alarm Enabled
  - entity: switch.bedside_alarm_clock_alarm_ringing
    name: Ringing (Tap to Stop)
```
