# Product Requirements Document (PRD)

## Linux-Based Embedded Device Monitoring System

**Domain:** Embedded Systems + Computer Architecture + Linux
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a monitoring system in which one or more **ESP32 sensor nodes** send data and health information to a **Linux host** (a Linux laptop or, if available, a Raspberry Pi) over **serial (USB)** or **MQTT (Wi-Fi)**. The Linux host collects, stores, visualises, and alerts on both the sensor data and the status of the devices, using standard Linux tools and services.

### 1.2 Problem Statement
Deployed embedded devices often fail silently: a node loses Wi-Fi, a USB cable is unplugged, firmware crashes and reboots repeatedly, or memory slowly runs out. Without monitoring, the first sign of a problem is missing data. At the same time, embedded developers need to learn the Linux side of an embedded system: device files, permissions, services, logs, message brokers, and process supervision. A small, well-built monitoring system teaches both.

### 1.3 Proposed Solution
- **ESP32 node(s)** publish sensor readings and a **health report** (uptime, free heap, Wi-Fi signal strength, reset reason, firmware version, reconnect count, and message counter) at regular intervals.
- Two transport options are implemented and compared: **USB serial** (`/dev/ttyUSB*`) and **MQTT** through a Mosquitto broker.
- A **Linux bridge service**, run as a systemd service, receives the data, validates it, stores it in a time-series database, and exposes it to a dashboard.
- **Linux tools** are used for operations and debugging: `systemd`, `journalctl`, `udev`, `dmesg`, `mosquitto_sub`, `picocom`/`screen`, `tcpdump`, `htop`, and `logrotate`.
- **Alerts** are raised when a node goes offline, reboots repeatedly, reports abnormal values, or the host itself is unhealthy.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Collect sensor data and device health from ESP32 nodes on a Linux host.
- Support both serial and MQTT transport, and compare them.
- Detect offline nodes, reboot loops, weak Wi-Fi, low memory, and abnormal sensor values.
- Run the host-side services reliably and automatically (start at boot, restart on failure).
- Store history and provide a dashboard with live and historical views.
- Provide alerts (Telegram, email, or a log-based alert).
- Monitor the Linux host's own health (CPU, memory, temperature, disk).
- Teach practical Linux skills: device naming, permissions, services, logs, and networking.
- Keep hardware cost low (target under INR 1,500 beyond the laptop).

### 2.2 Non-Goals
- Large-scale fleet management for hundreds of devices.
- Building a custom Linux kernel driver or Yocto image in v1.0.
- Cloud hosting; the system runs locally.
- Over-the-air firmware updates (covered by a separate project).

---

## 3. Target Users

| User | Need |
|------|------|
| Embedded and IoT students | Learn how Linux hosts and monitors embedded nodes |
| Lab and workshop owners | Know whether sensor nodes are working and healthy |
| Developers | A debugging and observability setup for ESP32 projects |

---

## 4. Use Cases

1. **Live monitoring:** The user opens a dashboard showing sensor values and the status of each node.
2. **Offline detection:** A node loses power or Wi-Fi; the system marks it offline and alerts the user within a defined time.
3. **Reboot loop detection:** A node repeatedly resets; the reset reason and counter reveal a crash loop.
4. **Serial mode:** A node connected by USB appears with a stable device name and its data is read by the bridge service; unplugging it is detected.
5. **Service recovery:** The bridge service crashes or the host reboots; systemd restarts it and monitoring resumes without manual action.
6. **Log analysis:** The user inspects logs with `journalctl` and the stored history to diagnose a problem.
7. **Transport comparison:** The user compares serial and MQTT for latency, reliability, and effort.

---

## 5. System Architecture

```
  ESP32 node(s)                                     Linux host (laptop / Raspberry Pi)
 +--------------------+                    +--------------------------------------------+
 | Sensors            |   USB serial       | udev rule -> /dev/esp32-node1              |
 | Health reporter    |------------------->| Bridge service (systemd, Python)           |
 | (uptime, heap,     |                    |   - Parse and validate JSON                |
 |  RSSI, reset cause,|   MQTT over Wi-Fi  |   - Heartbeat / offline logic              |
 |  fw version, seq)  |------------------->| Mosquitto broker (systemd)                 |
 +--------------------+                    |   - Last Will, retained status             |
                                           |        |                                   |
                                           |        v                                   |
                                           | Time-series DB (InfluxDB / SQLite)         |
                                           |        |                                   |
                                           |        v                                   |
                                           | Dashboard (Grafana) + Alerting             |
                                           |                                            |
                                           | Host health: CPU, RAM, temp, disk          |
                                           |  (e.g., node_exporter / psutil)            |
                                           | Linux tools: journalctl, dmesg, tcpdump... |
                                           +--------------------------------------------+
```

### 5.1 Message Design (Example)

**Sensor message (JSON, one line per message):**
```
{"node":"esp32-01","seq":1234,"type":"sensor","temp_c":27.4,"hum_pct":61.2}
```

**Health message:**
```
{"node":"esp32-01","seq":1235,"type":"health","uptime_s":86400,"free_heap":182000,
 "min_free_heap":150000,"rssi_dbm":-62,"reset_reason":"poweron","fw":"1.0.3","wifi_reconnects":2}
```

Messages carry a **sequence number** so the host can detect lost messages, and the host adds its own **receive timestamp** because the ESP32 may not have a trusted clock.

### 5.2 MQTT Topic Design (Example)

| Topic | Purpose |
|-------|---------|
| `lab/esp32-01/sensor` | Sensor readings |
| `lab/esp32-01/health` | Health reports |
| `lab/esp32-01/status` | `online` / `offline` (retained), with a Last Will and Testament set to `offline` |
| `lab/esp32-01/cmd` | Optional commands to the node (e.g., change the reporting interval) |

### 5.3 Transport Options

| Aspect | USB serial | MQTT over Wi-Fi |
|--------|-----------|-----------------|
| Link | Cable to host | Wi-Fi network and a broker |
| Number of nodes | Limited by USB ports | Many nodes on one broker |
| Reliability | Simple, but the cable can be unplugged; no built-in delivery guarantee | QoS levels, retained messages, and Last Will for offline detection |
| Latency | Very low | Low, but depends on the Wi-Fi |
| Power | The host powers the node | Node needs its own power |
| Linux concepts taught | udev, tty settings, permissions, `dmesg` | Brokers, topics, QoS, and networking |

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit (1 to 3 nodes) | Sensor nodes | One node can run serial and MQTT modes in turn |
| Sensors (e.g., DHT22/BME280, LDR, MPU6050) | Data source | Choose readings that are easy to verify |
| Linux laptop (Ubuntu/Debian or similar) | Host | A Raspberry Pi is an optional second host to test the same setup on a small embedded Linux board |
| USB cables | Serial transport and power | Use data-capable cables |
| Wi-Fi network | MQTT transport | A dedicated lab SSID is preferable |
| Optional: Raspberry Pi | Embedded Linux host | Demonstrates deployment on a low-power device |

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Each ESP32 node shall send sensor readings at a configurable interval. | Must |
| FR-2 | Each node shall send health reports containing uptime, free heap, minimum free heap, Wi-Fi RSSI, reset reason, firmware version, and reconnect count. | Must |
| FR-3 | Each message shall include a node ID and a sequence number. | Must |
| FR-4 | The node shall support serial transport (JSON lines) and MQTT transport, selectable by configuration. | Must |
| FR-5 | In MQTT mode, the node shall set a Last Will and Testament and publish a retained online status. | Must |
| FR-6 | The Linux bridge shall parse, validate, and reject malformed messages without crashing. | Must |
| FR-7 | The bridge shall store all readings and health reports in a time-series database with host timestamps. | Must |
| FR-8 | The bridge shall detect missing messages using sequence numbers and report the loss rate. | Should |
| FR-9 | The system shall mark a node offline when heartbeats stop for a configurable time (e.g., three intervals) or the Last Will message arrives. | Must |
| FR-10 | The system shall detect reboot loops using the reset reason and the uptime resets. | Should |
| FR-11 | The system shall raise alerts for offline nodes, low free heap, weak RSSI, and abnormal sensor values. | Must |
| FR-12 | The bridge and broker shall run as systemd services that start at boot and restart automatically on failure. | Must |
| FR-13 | The system shall give each serial node a stable device name using a udev rule. | Should |
| FR-14 | The system shall provide a dashboard with live values, history, node status, and alert history. | Should |
| FR-15 | The system shall monitor host health (CPU load, memory, temperature, and disk use). | Should |
| FR-16 | The system shall rotate and limit its own logs (for example, with `logrotate` or the journal's limits). | Should |
| FR-17 | The system shall support sending commands to the node (e.g., change the interval or request a health report). | Could |
| FR-18 | The system shall support secure operation: MQTT username/password and access control lists; optional TLS. | Should |
| FR-19 | The system shall provide a command-line status tool (a script that summarises the status of all nodes). | Could |
| FR-20 | The system shall be deployable on a Raspberry Pi with the same configuration. | Could |

---

## 8. Linux Skills and Tools Map

| Area | Tools and concepts used |
|------|--------------------------|
| Device handling | `udev` rules, `/dev/ttyUSB*`, `dmesg`, `lsusb`, the `dialout` group for serial access |
| Serial debugging | `picocom`, `screen`, `stty`, `socat` |
| Services | `systemd` unit files (`Restart=always`, `After=network.target`), `systemctl`, `journalctl` |
| Messaging | Mosquitto broker, `mosquitto_pub` and `mosquitto_sub`, topic design, QoS, retained messages, Last Will |
| Networking | `ss`, `ip`, `tcpdump`/Wireshark to inspect MQTT traffic |
| Monitoring | `htop`, `iostat`, `vmstat`, `node_exporter`, and the Raspberry Pi's temperature sensor (`vcgencmd` or `/sys/class/thermal`) |
| Storage and logs | InfluxDB or SQLite, `logrotate`, `journalctl` limits |
| Scheduling | `cron` or systemd timers for housekeeping tasks |
| Security | File permissions, a non-root service user, MQTT authentication and ACLs, and firewall rules (`ufw`/`nftables`) |
| Debugging | `strace`, `lsof`, and log inspection |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Latency | Sensor reading to dashboard in under 2 seconds (MQTT, normal conditions) |
| Reliability | Message loss below 1% on MQTT QoS 0 over a good Wi-Fi link, and zero with QoS 1 in normal operation; no data loss in the host during a broker or bridge restart beyond the interval |
| Availability | The bridge and broker recover automatically within 10 seconds of a crash |
| Offline detection | A node failure is detected and alerted within 30 seconds (configurable) |
| Resource use | The host services use a small fraction of CPU and memory, suitable for a Raspberry Pi |
| Security | No default credentials; the broker is not exposed to the internet; services run as non-root users |
| Maintainability | Configuration files for nodes and services; documented setup steps; scripts to deploy and test |
| Cost | Total BOM under INR 1,500 beyond the laptop |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| ESP32 firmware | Arduino framework or ESP-IDF; PubSubClient or esp-mqtt; ArduinoJson |
| Host OS | Ubuntu/Debian Linux (or Raspberry Pi OS) |
| Broker | Mosquitto |
| Bridge service | Python (`pyserial`, `paho-mqtt`, `psutil`), run under systemd |
| Storage | InfluxDB, or SQLite for a simpler setup |
| Dashboard and alerts | Grafana (with alert rules), or Node-RED; Telegram Bot API or email |
| Host metrics | `node_exporter` with Prometheus, or `psutil` in the bridge |
| Testing and debugging | `mosquitto_sub`, `picocom`, `tcpdump`, `journalctl` |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Node firmware | Sensor and health messages over serial (JSON lines) | Week 1 |
| 2. Linux basics | `udev` rule, serial permissions, and a simple reader script | Week 2 |
| 3. Bridge service | Parser, validation, database storage, and a systemd unit | Week 2-3 |
| 4. MQTT mode | Mosquitto setup, topics, Last Will, and retained status; node MQTT firmware | Week 3-4 |
| 5. Monitoring logic | Offline detection, sequence-number loss rate, and reboot-loop detection | Week 4-5 |
| 6. Dashboard and alerts | Grafana dashboards, alert rules, and notifications | Week 5-6 |
| 7. Host health and hardening | Host metrics, log rotation, MQTT authentication, firewall, and non-root services | Week 6-7 |
| 8. Testing and comparison | Failure tests, serial versus MQTT comparison, optional Raspberry Pi deployment | Week 7-8 |
| 9. Documentation and demo | Setup guide, report, and presentation | Week 8 |

---

## 12. Testing and Validation

| Test | Expected result |
|------|-----------------|
| Normal operation for 24 hours | Continuous data, no crashes, and low message loss |
| Unplug the serial node | Detected as offline and an alert is raised; the node is re-detected when plugged back in with the same device name |
| Turn off the node's Wi-Fi or power (MQTT) | The Last Will or heartbeat timeout marks it offline within the target time |
| Kill the bridge process | systemd restarts it and the data flow resumes |
| Restart the broker | The nodes reconnect and publishing resumes |
| Reboot the host | All services start automatically and monitoring resumes |
| Force a reboot loop on a test node | The reset reason and counters are reported and an alert is raised |
| Fill the node's heap on purpose (test firmware) | A low-memory alert is raised |
| Send malformed JSON | The bridge logs the error and continues |
| Message loss measurement | Sequence-number gaps match the injected loss |
| Log growth over a long run | Log rotation keeps disk usage bounded |
| Unauthorised MQTT client | Connection or publishing is refused |

---

## 13. Success Metrics

- Offline nodes are detected and alerted within 30 seconds in 100% of test cases.
- Services recover automatically from crashes and host reboots in all test cases.
- Message loss is measured and reported for both transports; it is below 1% in normal conditions.
- The dashboard shows live data with under 2 seconds of delay.
- A 24-hour run completes without manual intervention.
- The comparison of serial and MQTT is documented with measured latency and reliability.

---

## 14. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| USB device names change between plug-ins (`ttyUSB0`/`ttyUSB1`) | The bridge reads the wrong device | Use `udev` rules to create stable names based on the serial number or port |
| Permission denied on the serial port | Bridge cannot open the device | Add the service user to the `dialout` group; document the setup |
| ESP32 resets on serial connection (DTR/RTS toggling) | Unexpected restarts on connect | Document and control the DTR/RTS behaviour in the bridge |
| Wi-Fi instability | Gaps in data | QoS 1, automatic reconnection, buffering on the node, and reconnect counters |
| No trusted clock on the ESP32 | Wrong timestamps | Add the receive timestamp on the host, and optionally use NTP on the node |
| Broker or bridge crash | Monitoring stops | systemd `Restart=always`, plus a watchdog or a simple external check |
| Unbounded log or database growth | Disk full | Log rotation, retention policies in the database, and disk-space alerts |
| Insecure MQTT broker | Unauthorised access or data tampering | Authentication, ACLs, optional TLS, no internet exposure |
| Alert fatigue | Alerts ignored | Thresholds with hysteresis, minimum durations, and alert grouping |
| Raspberry Pi differences (ARM, SD card wear) | Deployment issues | Test on the Pi if available; reduce write frequency; use a good SD card |
| Time spent on dashboard tooling instead of the embedded and Linux learning goals | Scope creep | Keep the dashboard simple; prioritise the services, logs, and reliability |

---

## 15. Future Enhancements

- Add a Yocto or Buildroot-based minimal Linux image for the host and compare it with a general distribution.
- Write a Linux kernel module or a character driver for a custom sensor, as a deeper Linux project.
- Containerise the services with Docker and manage them with Docker Compose.
- Add TLS with a private CA for MQTT and mutual authentication of nodes.
- Support many nodes with auto-discovery and device provisioning.
- Add OTA firmware updates and device attestation.
- Export Prometheus metrics and use Alertmanager.
- Add anomaly detection (ML) on the sensor and health data.
- Add a mobile app for alerts.

---

## 16. Assumptions and Constraints

- The monitoring system runs on a local network with a trusted Linux host.
- A Raspberry Pi is optional; the laptop is the default host.
- The node count is small (1 to 5).
- Monitoring is for status and sensor data, not control of critical equipment.

---

## 17. References

- Mosquitto and MQTT 3.1.1/5.0 specifications
- systemd documentation (service units, `journalctl`)
- `udev` rules documentation
- Linux serial programming and `pyserial` documentation
- Grafana, InfluxDB, and Prometheus `node_exporter` documentation
- ESP-IDF and Arduino-ESP32 documentation: Wi-Fi, MQTT, reset reason, and heap functions