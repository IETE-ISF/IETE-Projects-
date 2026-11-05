# Product Requirements Document (PRD)

## Tamper Detection and Secure Embedded Device

**Domain:** Embedded Systems + Cybersecurity
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for an embedded device that detects **physical tampering** (enclosure opening, movement, impact), **unexpected resets**, and **suspicious device behaviour**, records the evidence securely, and raises local and remote alerts. The ESP32 acts as the secure controller; a magnetic reed switch, a vibration sensor, and a buzzer provide sensing and alerting.

### 1.2 Problem Statement
Software security is of limited use if an attacker can open a device, remove it, or manipulate it physically. IoT devices such as sensor nodes, meters, kiosks, access controllers, and enclosures for valuable equipment are often installed in unattended places. Attackers may open the enclosure to reach debug ports, force resets to bypass protections or cause faults, move the device to a different location, or cut its power. Many small deployments have no way of noticing any of this, and no trustworthy record of what happened.

### 1.3 Proposed Solution
A tamper-aware ESP32 device that continuously monitors:
- **Enclosure integrity** using a magnetic reed switch (cover/door opening).
- **Physical disturbance** using a vibration sensor (shaking, drilling, prying, and impact).
- **Reset and boot behaviour** using the ESP32 reset-reason data and boot counters (power cuts, brownouts, watchdog resets, and repeated reboots).
- **Firmware and behaviour integrity** using checks on the firmware image and runtime anomalies (e.g., missed heartbeats, unexpected configuration changes).

When tampering is detected, the device sounds the buzzer, stores a **latched tamper record** that survives reboots, and sends an alert. A tamper-evident event log and a protected arm/disarm mechanism make it hard to hide or silently cancel an event.

### 1.4 Scope Clarification: Detection, Not Resistance
This project provides **tamper detection and evidence**, not full tamper resistance. A determined attacker with time, tools, and knowledge can eventually defeat simple sensors (for example, a reed switch can be bypassed with an external magnet). The design therefore uses **layered, overlapping sensors**, tamper-evident logging, and hardened firmware, and the report must describe the limitations honestly.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Detect enclosure opening, vibration or movement, and power or reset anomalies.
- Classify reset causes and flag suspicious reset patterns.
- Latch tamper events so they cannot be silently cleared and survive power loss.
- Raise immediate local alarms (buzzer, LED) and remote alerts (Wi-Fi notification).
- Keep a tamper-evident log of security events.
- Harden the ESP32 firmware with secure boot, flash encryption, and disabled debug interfaces.
- Support arming and disarming through authenticated means, with an entry delay.
- Keep hardware cost low (target under INR 1,500).

### 2.2 Non-Goals
- Military- or certification-grade tamper resistance (e.g., FIPS 140-3 Level 3/4, active meshes with zeroisation).
- Protection against a well-resourced attacker with laboratory equipment (fault injection, chip decapping, side-channel analysis).
- Automatic physical countermeasures (e.g., destroying hardware).
- Camera-based monitoring in v1.0.

---

## 3. Target Users

| User | Need |
|------|------|
| IoT deployers | Know when a field device has been opened, moved, or disturbed |
| Equipment cabinet and lab owners | Alerts on unauthorised access to enclosures |
| Students / researchers | A complete embedded security project covering hardware and firmware |
| Security learners | A platform for studying physical attack vectors and mitigations |

---

## 4. Use Cases

1. **Enclosure opened:** Someone opens the cover. The reed switch changes state, the buzzer sounds, a tamper latch is set, and an alert is sent.
2. **Device moved or hit:** The vibration sensor detects sustained shaking or an impact above the threshold; the system raises a pre-alarm or alarm depending on severity.
3. **Power cut or forced reset:** The device resets or loses mains power. On the next boot (or on backup power), it records the reset reason and raises an alert for suspicious causes.
4. **Repeated reboots:** Several unexpected reboots within a short period are flagged as suspicious (possible fault-injection or crash-probing attempt).
5. **Missed heartbeat:** The server notices that the device has stopped sending periodic status messages and alerts the owner.
6. **Authorised maintenance:** An authorised person disarms the device with credentials, opens the enclosure, and re-arms it afterwards without triggering an alarm.
7. **Forensic review:** The owner reviews the event log to see what happened and when.

---

## 5. System Architecture

```
   Enclosure / device under protection
 +-----------------------------------------------------------+
 |                                                           |
 |  Reed switch + magnet  ---+                               |
 |  (cover open/close)       |                               |
 |                           |                               |
 |  Vibration sensor     ----+---->  +------------------+    |
 |  (shock / movement)       |       |      ESP32       |    |
 |                           |       |  - Tamper state  |    |
 |  (Optional) light sensor -+       |    machine       |    |
 |  (Optional) tamper loop   |       |  - Reset-reason  |    |
 |                                   |    analysis      |    |
 |  Backup battery ----------------> |  - Integrity     |    |
 |  (keeps device alive when         |    checks        |    |
 |   mains is cut)                   |  - Secure log    |    |
 |                                   +---+---------+----+    |
 |                                       |         |         |
 |                                 +-----v--+  +---v------+  |
 |                                 | Buzzer |  | LED /    |  |
 |                                 |        |  | OLED     |  |
 |                                 +--------+  +----------+  |
 +-----------------------------------------------------------+
                                       |
                              Wi-Fi (MQTT / HTTP / Telegram)
                                       |
                              +--------v---------+
                              | Server/Dashboard |
                              | - Alerts         |
                              | - Event history  |
                              | - Heartbeat      |
                              |   monitoring     |
                              +------------------+
```

### 5.1 Tamper State Machine

| State | Description | Transitions |
|-------|-------------|-------------|
| **Disarmed** | Maintenance mode; events logged but no alarm | Arm command (authenticated) moves to Armed after an exit delay |
| **Armed** | Normal protected operation | Sensor trigger moves to Pre-alarm (or directly to Alarm for severe events) |
| **Pre-alarm / Entry delay** | Short window for an authorised user to disarm | Valid disarm returns to Disarmed; timeout moves to Alarm |
| **Alarm** | Buzzer and remote alert active; tamper latch set | Authenticated reset acknowledges and clears the alarm |
| **Tamper-latched** | Device remembers that tampering occurred, even after the alarm is silenced or after a reboot | Cleared only by an authorised administrator action, with the clearing event logged |

### 5.2 Detection Flow
1. Sensor inputs are read through interrupts and wake sources, then debounced and filtered.
2. The tamper manager evaluates the event against the current state and severity rules.
3. On a confirmed event, the system sets the latch, writes a log entry, sounds the buzzer, and sends an alert.
4. At every boot, the system reads the reset reason, checks the tamper latch and the boot counter, and verifies firmware integrity.
5. The device sends periodic heartbeats; the server alerts if they stop.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Controller, security logic, Wi-Fi | Supports secure boot, flash encryption, and eFuse protections; supports deep-sleep wake-up from GPIO |
| Magnetic reed switch + magnet | Detect cover/door opening | Mount the magnet on the lid and the switch on the body; use normally-closed wiring so that a **cut wire** also triggers an alarm |
| Vibration sensor | Detect shock, movement, drilling, or prying | An SW-420 module gives a simple threshold output (adjust the sensitivity potentiometer). An accelerometer such as the MPU6050 gives better, tunable detection and can distinguish a gentle bump from a sustained attack. |
| Buzzer | Local alarm | Active buzzer, driven through a transistor if needed |
| Backup battery (Li-ion/LiPo with charger module) | Keep tamper detection working during a power cut | Without it, an attacker can simply disconnect power |
| Optional: LED / OLED | Status indication | Armed, disarmed, alarm, and latched states |
| Optional: light sensor (LDR/BH1750) | Detect enclosure opening in a second way (light enters the dark box) | Gives a second, independent opening detection that does not depend on a magnet |
| Optional: tamper loop (conductive trace or wire loop) | Detect cutting, drilling, or removal | Monitors continuity on a GPIO |
| Optional: tilt switch / accelerometer | Detect the device being moved or removed from a wall | |
| Optional: keypad or RFID | Authenticated arm/disarm | Or use an authenticated web/app command |
| Enclosure | Protect the device | Hide the sensor positions; consider tamper-evident screws or seals |

### 6.1 Hardware Design Notes
- Use **normally-closed** (supervised) sensor circuits so that wire cutting or disconnection is detected as tampering.
- Place the reed switch and magnet so that casual external magnets are less likely to defeat them, and combine with a second sensor (light or tamper loop).
- Route tamper-sensor wiring inside the protected area, away from the outside.
- Keep debug headers (UART, JTAG) inside the enclosure, and disable them in firmware (see Security Requirements).

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall detect the enclosure being opened using the reed switch (with interrupt/wake-up on state change). | Must |
| FR-2 | The system shall detect vibration or shock events and apply configurable thresholds and duration rules to separate real tampering from minor bumps. | Must |
| FR-3 | The system shall debounce and filter sensor inputs to reduce false alarms. | Must |
| FR-4 | The system shall read and record the ESP32 reset reason at every boot (power-on, brownout, watchdog, software reset, panic, deep-sleep wake). | Must |
| FR-5 | The system shall maintain a persistent boot counter and flag repeated unexpected resets within a time window as suspicious. | Must |
| FR-6 | The system shall implement the armed/disarmed/alarm state machine with entry and exit delays. | Must |
| FR-7 | The system shall sound the buzzer on alarm with distinct patterns for different event types. | Must |
| FR-8 | The system shall latch tamper events in non-volatile storage so they persist across power cycles and cannot be cleared without authorised action. | Must |
| FR-9 | The system shall log every security event (timestamp, event type, sensor values, state, reset reason) in a tamper-evident log. | Must |
| FR-10 | The system shall require authentication to arm, disarm, or clear a tamper latch. | Must |
| FR-11 | The system shall send alerts (MQTT, HTTP, Telegram, or email) on tamper events. | Should |
| FR-12 | The system shall send periodic heartbeats, and the server shall alert if heartbeats stop. | Should |
| FR-13 | The system shall verify the firmware image integrity (hash/signature check) at boot and on a schedule. | Should |
| FR-14 | The system shall continue to operate on backup battery power and detect power loss as an event. | Should |
| FR-15 | The system shall detect sensor wire cuts or disconnects (supervised circuits). | Should |
| FR-16 | The system shall provide a dashboard that displays device state, alerts, and the event history. | Should |
| FR-17 | The system shall support a calibration mode to tune the vibration sensitivity. | Should |
| FR-18 | The system shall detect configuration changes, repeated failed authentication, and unusual network behaviour as suspicious events. | Could |
| FR-19 | The system shall optionally erase or lock sensitive keys when a severe tamper event is detected (configurable). | Could |
| FR-20 | The system shall support signed OTA updates. | Could |

---

## 8. Security Requirements

### 8.1 Firmware and Platform Hardening

| Area | Requirement |
|------|-------------|
| Secure boot | Enable ESP32 secure boot so that only signed firmware runs |
| Flash encryption | Enable flash encryption so stored secrets and logs cannot be read by dumping the flash |
| Debug interfaces | Disable JTAG and, where possible, restrict or disable the UART download mode through eFuse settings in the final build |
| Secrets | No hard-coded credentials; store keys and credentials in encrypted NVS |
| Brownout and watchdog | Keep the brownout detector and watchdogs enabled, and log their resets |
| Authentication | Arm/disarm and clear-latch operations require a credential (PIN, RFID plus PIN, or an authenticated command with replay protection) |
| Rate limiting | Lock out repeated failed disarm attempts and raise an alert |
| Transport security | TLS (or application-level authenticated encryption) for alerts and heartbeats; no plain-text credentials |
| Irreversibility warning | eFuse settings (secure boot, flash encryption, JTAG disable) are **permanent**; the final hardening step must be done only on a dedicated test unit after the firmware is stable |

### 8.2 Tamper-Evident Logging
- Each log entry includes a sequence number, timestamp, event type, and a hash that chains to the previous entry (hash chain), so that deleting or editing entries is detectable.
- Periodically send the latest hash to the server so the server can detect log truncation.
- Never log secrets or credentials.

### 8.3 Reset-Reason Analysis

| Reset reason | Interpretation |
|--------------|----------------|
| Power-on | Normal after intentional power-up, suspicious if unexpected or if the tamper latch is set |
| Brownout | Possible power manipulation or voltage glitching; log and raise the severity if repeated |
| Watchdog (task or interrupt) | Firmware hang, possibly fault or tampering; log and count |
| Panic / exception | Firmware crash, possibly from injected faults; log and count |
| Software reset | Expected after OTA or a commanded restart; suspicious if not commanded |
| Deep-sleep wake | Expected if triggered by a configured source |
| External reset (EN pin) | Possible physical access; always log |

Multiple unexpected resets within a short period raise a **suspicious-behaviour alert**.

### 8.4 Threat Model

| Threat | Detection / Mitigation |
|--------|------------------------|
| Opening the enclosure | Reed switch (normally closed), optional light sensor, optional tamper loop |
| Bypassing the reed switch with an external magnet | A second independent sensor (light or tamper loop), placement of the magnet, and a vibration sensor for the prying action |
| Prying, drilling, or hitting the box | Vibration/accelerometer detection with sustained-event rules |
| Removing the device from its mounting | Tilt or accelerometer detection, vibration, and a heartbeat loss alert |
| Cutting power | Backup battery, power-loss event, and a heartbeat loss alert |
| Cutting sensor wires | Normally-closed supervised circuits |
| Forcing resets or glitching power | Reset-reason logging, brownout detection, and repeated-reset alerts |
| Reading firmware or secrets through debug ports | Disabled JTAG/UART, flash encryption, and secure boot |
| Replacing the firmware | Secure boot, firmware integrity check |
| Deleting or editing logs | Hash-chained logs, and off-device log copies |
| Silently disarming the system | Authenticated arm/disarm, rate limiting, logged operations |
| Network-based attacks on the device | TLS and authenticated commands |
| Sophisticated lab attacks (fault injection, decapping, side-channel) | Out of scope; documented as a limitation |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Detection latency | Enclosure-open and severe-vibration events detected and the alarm raised within 1 second |
| False alarm rate | Fewer than 1 false alarm per day under normal environmental conditions (after calibration) |
| Availability | Tamper detection continues during a mains power cut for at least 8 hours on backup battery (target) |
| Reliability | Watchdog enabled; the tamper latch and logs persist across resets and power loss |
| Power | Efficient operation, using deep sleep with GPIO wake-up on the reed switch and vibration sensor where possible |
| Usability | Clear status indication; arm/disarm in under 15 seconds for an authorised user |
| Cost | Total BOM under INR 1,500 (excluding the enclosure) |
| Maintainability | Modular firmware with a separate tamper-manager module; documented procedures for hardening and recovery |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | ESP-IDF (preferred for secure boot and flash encryption) or Arduino framework, with FreeRTOS tasks |
| Sensor input | GPIO interrupts, deep-sleep wake-up (EXT0/EXT1), and an MPU6050 library if used |
| Reset analysis | `esp_reset_reason()`, RTC memory, and NVS for counters |
| Crypto and integrity | mbedTLS (SHA-256 for log chain and firmware hash; signature verification) |
| Storage | Encrypted NVS for the latch and credentials; LittleFS/SPIFFS for logs |
| Communication | MQTT (TLS), HTTPS, or Telegram Bot API |
| Dashboard | Node-RED, Grafana, ThingsBoard, or a custom web page |
| Heartbeat monitoring | Server-side watchdog timer (e.g., in Node-RED or a small Python service) |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Hardware setup | Reed switch, vibration sensor, and buzzer working; supervised wiring | Week 1 |
| 2. Sensor logic | Debouncing, thresholds, interrupts, and deep-sleep wake-up | Week 2 |
| 3. State machine | Armed, disarmed, pre-alarm, alarm, and latched states | Week 2-3 |
| 4. Reset and boot monitoring | Reset-reason logging, boot counter, and suspicious-pattern rules | Week 3 |
| 5. Secure storage and logging | Encrypted NVS, latch persistence, and hash-chained log | Week 4 |
| 6. Connectivity | Alerts, heartbeat, and dashboard | Week 5 |
| 7. Authentication | Arm/disarm authentication and rate limiting | Week 5 |
| 8. Backup power | Battery operation and power-loss detection | Week 6 |
| 9. Hardening | Firmware integrity check, secure boot, flash encryption, and debug lock-down on a dedicated test unit | Week 7 |
| 10. Testing and documentation | Tamper test matrix, report, and demo | Week 8 |

---

## 12. Testing and Validation

| Test | Expected result |
|------|-----------------|
| Open the enclosure while armed | Alarm raised within 1 s, latch set, alert sent |
| Open the enclosure while disarmed | Event logged, no alarm |
| Cut the reed-switch wire | Detected as tampering (supervised circuit) |
| Hold an external magnet near the reed switch and open the box | Second sensor (light or vibration) still triggers |
| Gentle bump | No alarm (or a pre-alarm only), according to the threshold |
| Sustained shaking, drilling, or prying simulation | Alarm raised |
| Remove mains power | Backup battery keeps the device running; a power-loss event is logged and alerted |
| Force a reset (EN pin, power cycle, watchdog trigger) | The correct reset reason is logged; repeated resets raise a suspicious-behaviour alert |
| Reboot after a tamper event | The tamper latch persists and the alert is repeated |
| Attempt to clear the latch without credentials | Rejected and logged |
| Edit or delete a log entry (on a test copy) | Hash chain verification fails |
| Stop heartbeats (unplug Wi-Fi) | The server raises a missing-heartbeat alert |
| Attempt to flash unsigned firmware on the hardened test unit | Boot refused |
| Attempt to dump flash on the hardened test unit | Contents are unreadable |

---

## 13. Success Metrics

- 100% of enclosure-open events detected while armed, in testing.
- Alarm latency under 1 second for enclosure opening and severe vibration.
- Fewer than 1 false alarm per day after calibration.
- Tamper latch and logs persist across 20 forced reset and power-cycle tests.
- Log tampering detected in 100% of test cases.
- The device keeps detecting tampering for at least 8 hours on backup battery.
- Unsigned firmware is rejected on the hardened test unit.

---

## 14. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Reed switch defeated by an external magnet | Silent bypass | Add a light sensor or tamper loop, use a vibration sensor, and design the magnet placement carefully |
| Attacker cuts power or removes the backup battery | Detection stops | Backup battery inside the enclosure, power-loss events, and server-side heartbeat monitoring |
| SW-420 sensor is a simple threshold device | Poor discrimination between bumps and attacks | Use an MPU6050/ADXL345 accelerometer for finer detection; calibrate sensitivity |
| False alarms from environmental vibration (traffic, machinery, doors) | Alert fatigue | Debouncing, duration-based rules, calibration mode, and a pre-alarm stage |
| Attacker silences the buzzer physically | Local alert lost | Remote alerts and a latched record; make the buzzer inaccessible inside the enclosure |
| Attacker reads credentials or firmware via UART/JTAG | Full compromise | Disable debug interfaces, enable flash encryption and secure boot |
| Irreversible eFuse mistakes (bricking the board) | Lost hardware | Use a dedicated test board, finish and test the firmware first, and follow the ESP-IDF documentation carefully |
| Logs deleted or altered by an attacker | Lost evidence | Hash-chained logs and off-device copies |
| Wi-Fi unavailable at the time of the event | Alert not delivered | Local alarm, latch, and queued alerts that are sent when connectivity returns |
| Heavy reliance on a single sensor type | Bypass | Layered, independent sensors |
| Over-claiming security in the report | Misleading conclusions | State clearly that the device is tamper-evident, not tamper-proof |
| Legal or safety issues with a loud alarm | Disturbance | Configurable alarm duration and volume; test with consideration for others |

---

## 15. Future Enhancements

- Active tamper mesh or PCB-trace shield for tamper-resistant enclosures.
- Accelerometer-based motion classification using ML to separate attacks from benign vibration.
- Camera snapshot on a tamper event.
- GPS/GSM module for location tracking and alerts without Wi-Fi.
- Secure element (e.g., ATECC608) for protected key storage and key zeroisation on tamper.
- Signed OTA updates and remote attestation of firmware state.
- Multiple tamper nodes reporting to a central dashboard.
- Integration with the multi-factor access system and the IoT intrusion detection system as parts of a larger security platform.
- Environmental tamper sensors (temperature extremes, radiation or voltage glitch detection).
- Mobile app with push notifications and a map of devices.

---

## 16. Assumptions and Constraints

- The device is deployed in a semi-trusted location where an attacker may gain brief physical access.
- The attacker is assumed to be opportunistic, not a well-funded laboratory adversary.
- A backup battery is present inside the enclosure.
- Wi-Fi is available for remote alerts, but local alarms and the tamper latch do not depend on it.
- Irreversible eFuse hardening is applied only to dedicated test units after the firmware is stable.
- The project is an educational prototype and has not been security-certified.

---

## 17. References

- ESP-IDF documentation: Secure Boot, Flash Encryption, eFuses, Reset Reason (`esp_reset_reason`), NVS Encryption
- ESP32 Technical Reference Manual: deep sleep and wake-up sources
- MPU6050, ADXL345, SW-420, and reed switch datasheets
- NIST FIPS 140-3: security requirements for cryptographic modules (for background on tamper evidence and resistance concepts)
- OWASP IoT Security Verification Standard and IoT Top 10
- NIST SP 800-193: Platform Firmware Resiliency Guidelines