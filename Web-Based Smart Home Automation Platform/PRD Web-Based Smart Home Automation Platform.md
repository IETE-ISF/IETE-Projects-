# PRD: Web-Based Smart Home Automation Platform

Product Requirements Document · v1.0 · 5 November 2026

## 1. Overview

A web platform that lets users monitor and control household appliances, schedule operations, and view energy consumption. An ESP32 node acts as the hardware backend: it switches relays, reads sensors, and syncs state with a cloud server over MQTT/WebSocket. The web dashboard is the single control surface.

## 2. Problem Statement

Commercial smart-home products are expensive, locked to proprietary apps, and give little visibility into per-appliance energy use. Hobbyist builds usually stop at "toggle a relay from a phone" with no scheduling, no history, and no automation logic. This product delivers a complete, low-cost, self-hostable alternative.

## 3. Goals and Non-Goals

**Goals**

- Remote ON/OFF control of at least 4 appliances with under 1 second perceived latency on the same network and under 3 seconds over the internet.
- Time-based and sensor-based automation (for example PIR motion turns on a light; temperature above threshold turns on a fan).
- Live and historical energy consumption view per appliance.
- Secure login and per-device authorization.

**Non-Goals (v1)**

- Voice assistant integration (Alexa/Google).
- Mains-level certified metering accuracy.
- Multi-home or multi-tenant support.

## 4. Target Users

| Persona | Need |
| --- | --- |
| Home owner | Control appliances remotely, avoid leaving things on |
| Family member | Simple toggle UI, no technical setup |
| Admin (builder) | Add devices, set rules, view logs |

## 5. Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| F1 | User registration, login, JWT session | Must |
| F2 | Dashboard shows each appliance with live ON/OFF state | Must |
| F3 | Toggle any appliance from the dashboard; state confirmed by device ack | Must |
| F4 | Create schedules (one-time, daily, weekly) per appliance | Must |
| F5 | PIR-based rule: motion triggers an action for a configurable timeout | Must |
| F6 | Temperature rule: threshold above/below triggers an action with hysteresis | Should |
| F7 | Current sensing per channel, with estimated kWh and cost | Must |
| F8 | Energy charts: hourly, daily, monthly | Should |
| F9 | Device online/offline indicator via heartbeat | Must |
| F10 | Activity log (who/what changed a state, and when) | Should |
| F11 | Manual override physical switch input on ESP32 | Could |
| F12 | Email or push alert for abnormal consumption | Could |

## 6. Non-Functional Requirements

- **Reliability:** ESP32 must keep running stored schedules and rules if Wi-Fi or the server is down, then resync on reconnect.
- **Security:** TLS for all traffic, hashed passwords, per-device token, no hardcoded credentials in firmware.
- **Safety:** Mains wiring isolated using opto-isolated relay modules, fuses on each load, enclosed terminals.
- **Performance:** Dashboard loads in under 2 seconds; telemetry interval 5 to 10 seconds.
- **Maintainability:** OTA firmware update support.

## 7. System Architecture

1. **Device layer:** ESP32 reads PIR, temperature sensor, and current sensor; drives relays.
2. **Transport:** MQTT broker (Mosquitto or HiveMQ Cloud) with TLS.
3. **Backend:** Node.js or FastAPI service that subscribes to MQTT, stores data, exposes REST and WebSocket APIs.
4. **Database:** PostgreSQL or SQLite for users, devices, schedules, rules; time-series table (or InfluxDB) for telemetry.
5. **Frontend:** React dashboard with live updates via WebSocket.

**MQTT topics**

- `home/{deviceId}/cmd/relay{n}` payload `ON|OFF`
- `home/{deviceId}/state/relay{n}`
- `home/{deviceId}/telemetry` JSON with temperature, motion, current, timestamp
- `home/{deviceId}/status` online/offline (Last Will and Testament)

## 8. Hardware Requirements

| Component | Purpose |
| --- | --- |
| ESP32 DevKit | Controller with Wi-Fi |
| 4-channel opto-isolated relay module | Appliance switching |
| PIR sensor (HC-SR501) | Motion detection |
| DS18B20 or DHT22 | Temperature sensing |
| ACS712 or SCT-013 current sensor | Load current measurement |
| 5V power supply, fuses, enclosure | Power and safety |

## 9. Data Model (summary)

- **User:** id, email, password\_hash, role
- **Device:** id, name, token, last\_seen
- **Appliance:** id, device\_id, channel, label, rated\_watts
- **Schedule:** id, appliance\_id, cron/time, action, enabled
- **Rule:** id, trigger (sensor, operator, value), action, cooldown
- **Telemetry:** device\_id, ts, temperature, motion, current\_a

## 10. Key Screens

1. Login and signup
2. Home dashboard (appliance cards, room temperature, motion status)
3. Schedules and automation rules editor
4. Energy analytics (charts, cost estimate)
5. Device management and activity log

## 11. Milestones

| Phase | Scope | Duration |
| --- | --- | --- |
| 1 | Relay control over MQTT, minimal dashboard | Week 1-2 |
| 2 | Auth, database, device state sync | Week 3 |
| 3 | Schedules and sensor rules (on-device execution) | Week 4-5 |
| 4 | Current sensing and energy analytics | Week 6 |
| 5 | Hardening, OTA, enclosure, documentation | Week 7-8 |

## 12. Success Metrics

- Command-to-actuation latency under 1 second on LAN.
- 99% of scheduled actions fire within 2 seconds of the set time.
- Energy estimate within 10% of a reference plug-in meter.
- 72-hour continuous run with no crash or manual reset.

## 13. Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Mains electrical hazard | Isolated relays, fuses, enclosure, test with low-voltage loads first |
| Wi-Fi drops | Local schedule storage, auto-reconnect, LWT status |
| Noisy current readings | Averaging, calibration against a known load |
| Credential leakage | Provisioning via config portal, tokens stored in NVS |

## 14. Future Scope

Voice assistants, geofencing, solar/battery integration, mobile app (React Native), multi-room support.
