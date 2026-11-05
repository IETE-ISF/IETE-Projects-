# Product Requirements Document (PRD)

## IoT Intrusion Detection System

**Domain:** Embedded Systems + Cybersecurity
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for an Intrusion Detection System (IDS) for small Wi-Fi-based IoT networks. The system monitors network activity around ESP32-based IoT devices, detects suspicious communication patterns, unauthorised devices, and unusual connection attempts, and alerts the network owner.

### 1.2 Problem Statement
IoT devices are a common target for attackers because they are often deployed with default credentials, weak or no encryption, and no security monitoring. Enterprise IDS products are costly, complex, and not designed for small networks such as homes, labs, and campuses. Owners of small IoT deployments usually have no way to know when an unknown device joins their network, when a device starts behaving abnormally, or when someone is scanning or attacking their devices.

### 1.3 Proposed Solution
A two-part system:

1. **ESP32 Wi-Fi sensor node:** passively monitors 802.11 traffic in promiscuous mode on the network's channel, collecting frame metadata (MAC addresses, frame types, signal strength, and rates) and detecting wireless-layer events such as deauthentication floods and unknown devices.
2. **Laptop analysis engine:** receives data from the sensor and also analyses network-layer traffic (captured via the laptop acting as a gateway/monitoring point or from router logs). It applies rule-based detection and ML-based anomaly detection, then shows alerts on a dashboard and sends notifications.

A small testbed of ESP32 IoT devices (e.g., sensors publishing over MQTT) provides realistic normal traffic, and simulated attacks (run only on this isolated, self-owned network) provide test cases.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Maintain an inventory of devices on the network and detect **unauthorised or unknown devices**.
- Detect **wireless-layer attacks**, such as deauthentication floods and rogue access points.
- Detect **network-layer attacks and scans**, such as port scans, SYN floods, ARP spoofing, and MQTT/HTTP flooding.
- Detect **behavioural anomalies** in legitimate devices (e.g., a sensor suddenly contacting an unknown external server or sending far more traffic than usual).
- Provide real-time alerts and a dashboard with an event log.
- Use ML to detect anomalies beyond fixed rules and compare it against a rule-based baseline.
- Keep hardware cost low (target under INR 2,000 beyond the router and laptop).

### 2.2 Non-Goals
- Replacing a commercial firewall, IPS, or enterprise security suite.
- Automatic blocking or active response (IPS) in v1.0; the system only detects and alerts.
- Decrypting encrypted traffic or inspecting payload content of encrypted connections.
- Monitoring networks that the user does not own or have explicit permission to monitor.
- Detecting sophisticated, targeted, or zero-day attacks with guaranteed accuracy.

---

## 3. Target Users

| User | Need |
|------|------|
| Home and small-office IoT owners | Know when an unknown device joins or an attack occurs |
| College labs and hostels | Monitor shared IoT/Wi-Fi infrastructure |
| Students / researchers | A complete embedded + cybersecurity + ML project |
| IoT developers | Test how their devices behave under attack |

---

## 4. Use Cases

1. **Rogue device detection:** An unknown MAC address joins the network; the system raises an alert with the device details.
2. **Deauthentication attack detection:** The sensor observes a burst of deauthentication frames and alerts that someone may be disconnecting devices.
3. **Port scan detection:** The analysis engine detects a host probing many ports on IoT devices.
4. **Flood detection:** A device or attacker sends an abnormal volume of connection or MQTT requests.
5. **Device behaviour anomaly:** A normally quiet sensor begins sending large amounts of data or contacts a new destination.
6. **Security review:** The owner reviews the event log, device list, and alert history on the dashboard.

---

## 5. System Architecture

```
        IoT network (self-owned, isolated lab network)

  +-----------+   +-----------+   +-----------+
  | ESP32 IoT |   | ESP32 IoT |   | Other     |
  | device A  |   | device B  |   | devices   |
  +-----+-----+   +-----+-----+   +-----+-----+
        \               |               /
         \              |              /
          +-------------+-------------+
                        |
                 +------v------+                 Attack simulator
                 | Wi-Fi router|<----------------(separate laptop/VM,
                 +------+------+                  lab-only)
                        |
        +---------------+-------------------+
        |                                   |
 +------v-------------+            +--------v----------------+
 | ESP32 IDS sensor   |  Wi-Fi/    | Laptop analysis engine  |
 | - Promiscuous mode |  Serial    | - Packet capture        |
 | - Frame metadata   +----------->| - Feature extraction    |
 | - Deauth/rogue     |  (MQTT/    | - Rule engine           |
 |   detection        |  UDP)      | - ML anomaly detection  |
 +--------------------+            | - Alerting + dashboard  |
                                   +-------------------------+
```

### 5.1 Data Flow
1. The ESP32 sensor listens in promiscuous mode on the router's channel and records frame metadata (source/destination MAC, frame type/subtype, RSSI, length, timestamp).
2. The sensor performs lightweight on-device checks (e.g., counts deauthentication frames per second, flags unknown MACs against a whitelist) and forwards summaries to the laptop.
3. The laptop captures network-layer traffic (via a monitoring position such as acting as the gateway/hotspot, a router with port mirroring, or router logs) and extracts per-device and per-flow features.
4. The rule engine and ML model evaluate the features and generate alerts.
5. Alerts and statistics are stored and shown on a dashboard, with optional notifications.

### 5.2 Monitoring Position Note
A device on a normal Wi-Fi network cannot see other devices' traffic by default. The design therefore uses one or more of: (a) the laptop acting as the gateway or hotspot so traffic passes through it, (b) a router that supports port mirroring or detailed logs, and (c) the ESP32 promiscuous sniffer for wireless-layer visibility. The chosen approach must be documented in the project report.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit (IDS sensor) | Passive 802.11 monitoring in promiscuous mode | Monitors one channel at a time; set it to the router's channel, or use channel hopping with reduced coverage |
| ESP32 devices (2-4) as IoT endpoints | Generate realistic normal traffic | E.g., sensor nodes publishing over MQTT/HTTP |
| Wi-Fi router | Network infrastructure | Preferably one that supports custom firmware, logging, or port mirroring; use a dedicated lab SSID |
| Laptop | Packet capture, analysis, ML, dashboard | Wireshark/tshark, Python, and optionally Zeek or Suricata |
| Optional: second laptop or Raspberry Pi / VM | Attack simulation | Used only in the isolated lab network |
| Optional: Wi-Fi adapter with monitor mode | Better wireless capture for validation | Used to cross-check the ESP32 sensor |
| Optional: OLED / LED / buzzer | Local alert indication | Simple status display on the sensor |

### 6.1 Lab Setup Requirements
- Use a **dedicated, isolated test network** with no connection to production networks.
- Document all devices, MAC addresses, and the baseline configuration.

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The sensor shall capture 802.11 frame metadata in promiscuous mode on the configured channel. | Must |
| FR-2 | The system shall maintain a device inventory (MAC, first seen, last seen, vendor via OUI lookup) and a whitelist of authorised devices. | Must |
| FR-3 | The system shall alert when an unknown device appears. | Must |
| FR-4 | The system shall detect deauthentication/disassociation floods. | Must |
| FR-5 | The system shall detect port scans, SYN floods, and abnormal connection-rate spikes. | Must |
| FR-6 | The system shall detect ARP spoofing (a MAC claiming multiple IPs or IP-MAC mapping changes). | Should |
| FR-7 | The system shall build a baseline of normal behaviour per device (traffic volume, destinations, protocols, timing). | Must |
| FR-8 | The system shall detect deviations from the baseline using an ML model. | Must |
| FR-9 | The system shall assign each alert a severity and a description with the evidence. | Must |
| FR-10 | The system shall provide a dashboard showing devices, traffic statistics, alerts, and a timeline. | Should |
| FR-11 | The system shall send notifications (Telegram, email, or push) for high-severity alerts. | Should |
| FR-12 | The system shall store logs and captured features for later analysis. | Should |
| FR-13 | The system shall detect rogue access points (an unknown AP using the lab SSID). | Could |
| FR-14 | The system shall provide a data-collection mode to label traffic as normal or attack for training. | Should |
| FR-15 | The sensor shall detect MQTT-specific anomalies (unusual topics, unauthorised publishers, flooding). | Could |

---

## 8. Detection and Machine Learning Requirements

### 8.1 Layer 1: Rule-Based Detection (Baseline)
Threshold and signature-style rules such as:
- Deauthentication frames per second above a threshold.
- A new MAC not on the whitelist.
- More than N distinct destination ports from one source within T seconds (port scan).
- SYN-to-SYN/ACK ratio and connection-rate thresholds (SYN flood).
- IP-MAC mapping conflicts (ARP spoofing).

### 8.2 Layer 2: ML-Based Anomaly Detection
- **Features (per device or per time window):** packet and byte counts, packet-size statistics, inter-arrival times, number of distinct destination IPs/ports, protocol mix, TCP flag ratios, connection rate, and frame-type counts from the sensor.
- **Unsupervised models (anomalies):** Isolation Forest, One-Class SVM, or autoencoder trained on normal traffic.
- **Supervised models (known attack types):** Random Forest or gradient boosting trained on labelled normal/attack windows.
- **Comparison:** the ML approach must be evaluated against the rule-based baseline.

### 8.3 Data
- **Own data:** capture normal traffic from the testbed for several days, then record labelled attack runs.
- **Public datasets for training and validation:** IoT-23, CIC-IoT-2023, TON_IoT, N-BaIoT, and UNSW-NB15. Note that these differ from the lab setup, so results on them should be clearly labelled and validated again on the lab data.
- **Splitting:** use time-based or session-based splits, with attack runs in the test set that the model did not see, to avoid leakage.
- **Class imbalance:** attacks are rare in real traffic; use appropriate metrics (precision, recall, F1, false-positive rate) instead of accuracy alone.

### 8.4 Attack Simulation (Lab-Only)
Attacks are generated only against devices and networks that the project team owns, inside an isolated test network:
- Port scanning (e.g., Nmap)
- SYN/UDP flooding (e.g., hping3)
- ARP spoofing (e.g., Ettercap/Bettercap) between lab devices
- Deauthentication frames against a lab device only, in a shielded or isolated setup and in compliance with local law
- MQTT flooding or unauthorised publishing to a lab broker
- Rogue device joining the lab SSID

### 8.5 Performance Targets

| Metric | Target |
|--------|--------|
| Unknown-device detection | 100% of non-whitelisted devices detected within 30 seconds of joining |
| Deauthentication flood detection | At least 95% of simulated floods detected |
| Scan/flood detection recall | At least 90% on simulated attacks |
| False-positive rate | Below 5% during normal operation (e.g., under 1 false alert per hour) |
| Detection latency | Under 10 seconds from attack start for rule-based detection |
| ML vs. baseline | ML approach should improve recall or reduce false positives compared with rules alone |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | Handle typical small-network traffic without dropping frames or packets |
| Reliability | Sensor and analysis engine run continuously; automatic reconnection and watchdog |
| Security | Secure the dashboard (authentication), protect stored logs, use authenticated and encrypted channels between sensor and laptop where possible |
| Privacy | Capture only the metadata and features needed; do not store payloads; monitor only networks the team owns or is authorised to monitor |
| Legal and ethical | Run attack simulations only in an isolated, self-owned lab; comply with local laws on wireless interference and interception |
| Cost | Beyond router and laptop, BOM under INR 2,000 |
| Usability | Setup within 30 minutes; clear alert descriptions |
| Maintainability | Modular detection rules and reproducible training pipeline |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Sensor firmware | Arduino framework or ESP-IDF; ESP32 Wi-Fi promiscuous mode API |
| Sensor-to-laptop link | MQTT, UDP, or serial |
| Packet capture | Wireshark/tshark, tcpdump, Scapy |
| Network analysis | Python (Scapy, pandas), optionally Zeek or Suricata |
| ML | scikit-learn, TensorFlow/Keras |
| Backend and storage | Python (FastAPI/Flask), SQLite or Elasticsearch |
| Dashboard | Grafana, Kibana, or a custom web app |
| Notifications | Telegram Bot API or email |
| Attack simulation (lab-only) | Nmap, hping3, Bettercap, MQTT client tools |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Lab setup | Isolated network, ESP32 IoT endpoints running normal traffic | Week 1 |
| 2. Sensor firmware | Promiscuous-mode capture, device inventory, deauth counter | Week 2 |
| 3. Capture and analysis pipeline | Laptop capture, feature extraction, storage | Week 3 |
| 4. Rule-based detection | Rules for unknown devices, scans, floods, ARP spoofing | Week 4 |
| 5. Baseline data collection | Several days of normal traffic | Weeks 3-5 |
| 6. Attack data collection | Labelled attack runs in the lab | Week 5 |
| 7. ML development | Anomaly and classification models, comparison to rules | Weeks 5-6 |
| 8. Dashboard and alerts | Dashboard, notifications | Week 7 |
| 9. Testing and documentation | Evaluation, false-positive analysis, report, demo | Week 8 |

---

## 12. Success Metrics

- All unauthorised devices in test runs are detected within 30 seconds.
- At least 90% of simulated attacks are detected with fewer than 1 false alert per hour.
- The ML model improves on the rule-based baseline in recall or false-positive rate.
- The system runs for 72 hours continuously without a crash.
- The dashboard shows alerts with clear evidence and low latency.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Encrypted Wi-Fi (WPA2/WPA3) hides payloads | Limited visibility for the sniffer | Use metadata and behavioural features rather than content; place the laptop on the traffic path for network-layer analysis |
| ESP32 monitors only one channel at a time and has limited capture throughput | Missed frames | Fix the sensor to the router's channel; document the limitation; cross-check with a monitor-mode adapter |
| Sensor cannot see other devices' traffic on a normal Wi-Fi connection | No network-layer visibility | Use the laptop as the gateway/hotspot, port mirroring, or router logs |
| Too few attack samples | Weak supervised models | Use unsupervised detection plus public datasets; generate varied attack runs |
| High false-positive rate | Alert fatigue | Baselines per device, thresholds tuned on normal data, and alert aggregation |
| Public dataset differs from the lab network | Poor transfer | Validate and fine-tune on lab data; label public-dataset results clearly |
| Attack testing affects other networks or devices | Legal and ethical harm | Strictly isolated lab, own devices only, no interference with others |
| Router lacks logging or mirroring | Limited data | Use a laptop hotspot, a Raspberry Pi gateway, or OpenWrt-capable router |
| MAC address randomisation on modern phones | False "unknown device" alerts | Whitelist by device type/behaviour; document the limitation |
| Evasive or slow attacks | Missed detections | State detection limits honestly in the report |

---

## 14. Future Enhancements

- Active response: automatically block or quarantine suspicious devices (IPS).
- Device fingerprinting and classification from traffic behaviour.
- Multiple sensors for wider channel and area coverage.
- Integration with Zeek/Suricata signatures and threat-intelligence feeds.
- TLS/MQTT security auditing (checking for plain-text MQTT and default credentials).
- Federated learning across several sensor nodes.
- On-device TinyML anomaly detection on the ESP32 itself.
- A mobile app for alerts and device approval.

---

## 15. Assumptions and Constraints

- The system monitors only a network that the team owns, in an isolated lab.
- Detection is based on metadata and behaviour, not decrypted payloads.
- The ESP32 acts as a wireless-layer sensor, while the heavy analysis runs on the laptop.
- The system detects and alerts but does not block.
- Results apply to the lab setup and should not be presented as a guarantee for real-world networks.

---

## 16. References

- IoT-23, CIC-IoT-2023, TON_IoT, N-BaIoT, and UNSW-NB15 datasets
- ESP-IDF documentation: Wi-Fi promiscuous mode
- IEEE 802.11 frame types and management-frame specifications
- Wireshark, Scapy, Zeek, and Suricata documentation
- OWASP IoT Top 10
- MQTT 3.1.1 / 5.0 specification