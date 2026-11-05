# Product Requirements Document (PRD)

## Secure IoT Communication Using Encryption

**Domain:** Embedded Systems + Cybersecurity
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a system that implements **authenticated encryption** between two ESP32 devices and **demonstrates** how encryption protects sensor data from eavesdropping, tampering, and replay. One ESP32 acts as a sensor node (sender) and the other as a receiver/gateway, with OLED displays on both to show what each side sees.

### 1.2 Problem Statement
Many IoT devices send sensor data in plain text over Wi-Fi or other wireless links. Anyone on the same network, or within radio range, can read it, alter it, or replay old messages. Encryption alone is not enough either: encrypted data that is not **authenticated** can still be modified, and badly implemented encryption (reused nonces, hard-coded keys, ECB mode) can give a false sense of security. Students and developers need a clear, working, and measurable example of how to do this correctly on constrained hardware.

### 1.3 Proposed Solution
A pair of ESP32 devices exchange sensor readings using **AES-128/256 in GCM mode (AES-GCM)**, which provides confidentiality and integrity together. Session keys are derived from a secure key setup (a pre-shared key at minimum; ephemeral ECDH with key derivation as an advanced option). Messages carry a counter or sequence number to block replay attacks. A demonstration mode shows the **same data in three views**: plain text on the sender, ciphertext as seen by an eavesdropper on the network, and verified plain text on the receiver. Attack demonstrations (sniffing, tampering, replay) show that the protection works.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Implement authenticated encryption (AES-GCM) for sensor data between two ESP32 devices.
- Ensure confidentiality (no readable data on the wire), integrity (tampering is detected), authenticity (only a device with the key can produce valid messages), and replay protection.
- Handle keys and nonces correctly, with no hard-coded keys in the final design.
- Provide a clear side-by-side demonstration of unencrypted versus encrypted communication.
- Show results on OLED displays (sender data, receiver data, and security status).
- Measure the performance cost of encryption (latency, overhead, and throughput).
- Keep hardware cost low (target under INR 2,500).

### 2.2 Non-Goals
- Designing a new cryptographic algorithm or protocol (use standard, vetted primitives only).
- Building a full public-key infrastructure (PKI) or certificate authority in v1.0.
- Protecting against an attacker with unrestricted physical access to the ESP32 hardware (beyond the key-storage protections listed).
- Certified or production-grade security.

---

## 3. Target Users

| User | Need |
|------|------|
| Students / educators | A hands-on demonstration of applied cryptography on embedded devices |
| IoT developers | A reference for secure sensor-to-gateway communication |
| Hobbyists | A practical example of protecting home IoT data |
| Security learners | A safe testbed for sniffing, tampering, and replay attacks |

---

## 4. Use Cases

1. **Secure sensor reporting:** The sensor node reads temperature/humidity (or similar), encrypts the reading, and sends it. The receiver decrypts, verifies, and displays it.
2. **Eavesdropper demonstration:** A third device or laptop captures the traffic. In unencrypted mode it reads the values directly; in encrypted mode it sees only random-looking bytes.
3. **Tamper detection:** A modified message (even one flipped bit) fails authentication on the receiver and is rejected.
4. **Replay detection:** A captured valid message is re-sent later and the receiver rejects it.
5. **Key setup or rotation:** The devices establish or refresh session keys.
6. **Performance comparison:** The user compares latency and overhead with encryption on and off.

---

## 5. System Architecture

```
  +--------------------------+                     +---------------------------+
  |  ESP32 #1: Sensor node   |                     |  ESP32 #2: Receiver       |
  |                          |                     |                           |
  |  Sensor -> Reading       |                     |  Receive -> Verify tag    |
  |  Build message:          |    Wi-Fi link       |  Check counter (replay)   |
  |   [header | counter |    |  (ESP-NOW, UDP,     |  Decrypt (AES-GCM)        |
  |    ciphertext | tag]     +-------------------->|  Show / forward data      |
  |  Encrypt (AES-GCM)       |   or MQTT/TCP       |                           |
  |                          |                     |                           |
  |  OLED: plaintext reading |         ^           |  OLED: decrypted reading  |
  |  + "encrypted/sent"      |         |           |  + "verified / rejected"  |
  +--------------------------+         |           +---------------------------+
                                       |
                           +-----------+------------+
                           | Eavesdropper (laptop   |
                           | with sniffer, lab-only)|
                           | sees ciphertext only   |
                           +------------------------+
```

### 5.1 Message Format (Example)

| Field | Size | Purpose |
|-------|------|---------|
| Version / type | 1 byte | Protocol version and message type |
| Sender ID | 1-2 bytes | Identifies the device |
| Counter / sequence number | 4 bytes | Replay protection and nonce construction |
| Nonce / IV | 12 bytes | Unique per message (96-bit for GCM) |
| Ciphertext | Variable | Encrypted sensor payload |
| Authentication tag | 16 bytes | Integrity and authenticity check |

The header fields (version, sender ID, counter) are sent in clear but **authenticated** as Additional Authenticated Data (AAD), so tampering with them is also detected.

### 5.2 Processing Flow
1. **Sender:** read the sensor, increment the counter, build the nonce, encrypt the payload with AES-GCM, and send the packet with the tag.
2. **Receiver:** check the format, verify the tag while decrypting, check that the counter is newer than the last accepted one, and then accept and display the data.
3. If verification fails or the counter is stale, the receiver discards the message, shows a warning, and logs the event.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| 2 x ESP32 DevKit | Sender and receiver | Hardware AES and SHA acceleration, and a hardware random number generator (when Wi-Fi or Bluetooth is enabled) |
| 2 x OLED display (SSD1306, 0.96" I2C) | Show readings and security status on each device | Sender shows plaintext; receiver shows verified data |
| Sensor(s) | Source of data | DHT22 / BME280 / SHT31 (temperature, humidity), or an LDR / BH1750 |
| Optional: third ESP32 or a laptop with a Wi-Fi sniffer | Eavesdropper for the demonstration | Use only on your own lab network |
| Optional: push button(s) | Switch between plaintext and encrypted mode; trigger an attack demo | Useful for live demonstrations |
| Optional: LEDs / buzzer | Indicate verification success or failure | |
| Wi-Fi router (or ESP-NOW) | Communication link | ESP-NOW needs no router |
| Power supply | USB or battery | |

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The sender shall read sensor data at a configurable interval. | Must |
| FR-2 | The sender shall encrypt and authenticate each message using AES-GCM (128-bit minimum; 256-bit preferred). | Must |
| FR-3 | The system shall generate a unique nonce for every message under a given key. | Must |
| FR-4 | The receiver shall verify the authentication tag and discard any message that fails. | Must |
| FR-5 | The system shall include a monotonically increasing counter and reject messages with a counter that is old or repeated. | Must |
| FR-6 | The system shall authenticate header fields as AAD. | Must |
| FR-7 | The system shall not use hard-coded keys in the final firmware; keys shall be provisioned at setup and stored securely. | Must |
| FR-8 | The sender OLED shall show the plaintext reading and the status of sending; the receiver OLED shall show the verified reading and the status (verified or rejected). | Must |
| FR-9 | The system shall provide an unencrypted demonstration mode to compare against the encrypted mode. | Must |
| FR-10 | The system shall log security events (tag failures, replay rejections) on the receiver. | Should |
| FR-11 | The system shall derive session keys from the master key (or from a key exchange) using a key derivation function. | Should |
| FR-12 | The system shall support periodic key rotation or re-keying. | Should |
| FR-13 | The system shall perform an ephemeral ECDH key exchange (e.g., X25519 or P-256) with authentication of the peers, to give forward secrecy. | Could |
| FR-14 | The system shall measure and display encryption and decryption time, packet overhead, and round-trip latency. | Should |
| FR-15 | The system shall forward verified data to a dashboard over MQTT/TLS. | Could |
| FR-16 | The system shall provide a built-in attack demo mode (tamper and replay simulations). | Could |

---

## 8. Security Requirements

| Area | Requirement |
|------|-------------|
| Algorithm choice | AES-GCM (or ChaCha20-Poly1305). **Do not use ECB mode, and do not use CBC or CTR without a separate MAC.** |
| Nonce handling | Never reuse a nonce with the same key; reuse breaks GCM security. Use a persistent counter-based nonce (saved so it survives reboots) or a per-session random prefix plus a counter. |
| Key size | 128-bit minimum; 256-bit preferred |
| Key storage | Store keys in encrypted NVS or protected flash; enable ESP32 flash encryption and secure boot in the hardened build; never commit keys to source control |
| Key provisioning | Provision unique keys per device pair at setup; avoid one global key shared across all devices |
| Key derivation | Derive separate encryption and authentication/session keys from the master secret using HKDF or similar; do not use the raw master key directly |
| Random numbers | Use the ESP32 hardware RNG (`esp_random()`) with Wi-Fi or Bluetooth enabled, or mbedTLS DRBG; never use `rand()` |
| Replay protection | Accept only counters greater than the last valid one (or within a small sliding window); persist the last counter across reboots |
| Integrity | Constant-time tag verification (provided by mbedTLS); discard failed messages without leaking the reason in detail |
| Authenticated key exchange | If ECDH is used, authenticate the peers (pre-shared key, pinned public keys, or signatures); an unauthenticated exchange is vulnerable to man-in-the-middle |
| Library use | Use mbedTLS or ESP-IDF crypto APIs with hardware acceleration; do not write your own cryptographic primitives |
| Error handling | Do not reveal key material, plaintext, or detailed failure reasons in logs or on the wire |

### 8.1 Threat Model

| Threat | Mitigation |
|--------|------------|
| Eavesdropping on the wireless link | AES-GCM encryption |
| Modifying messages in transit | GCM authentication tag; AAD covers headers |
| Replaying captured messages | Counter and replay window |
| Forging messages without the key | Authentication tag requires the key |
| Nonce reuse leading to key or plaintext compromise | Counter-based unique nonces persisted across reboots |
| Key extraction from flash | Flash encryption, secure boot, and no hard-coded keys |
| Man-in-the-middle on key exchange | Authenticated key exchange (PSK or pinned public keys) |
| Traffic analysis (message size and timing) | Out of scope for v1.0; noted as a limitation (optionally pad messages) |
| Physical compromise of a device | Out of scope for v1.0, except for the protections listed above |

---

## 9. Demonstration Plan

| Demo | What it shows | How |
|------|---------------|-----|
| 1. Plaintext baseline | Unencrypted data is readable by anyone | Switch to plaintext mode; the sniffer shows temperature values directly |
| 2. Encrypted mode | Eavesdropper sees only random-looking bytes | Switch to encrypted mode; the sniffer shows ciphertext; the receiver OLED shows the correct values |
| 3. Tampering | Integrity protection | Flip a bit in a captured packet and re-inject it (lab only); the receiver rejects it and shows a warning |
| 4. Replay | Replay protection | Resend a previously captured valid packet; the receiver rejects it because the counter is old |
| 5. Wrong key | Authentication | A third device with a wrong key sends forged packets; the receiver rejects them |
| 6. Performance | Cost of security | Display encryption time, per-message overhead, and latency versus plaintext mode |

All attack demonstrations are performed only on the team's own devices and an isolated lab network.

---

## 10. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | Encryption and decryption of a typical payload under 5 ms; end-to-end latency under 100 ms on the local link |
| Overhead | Added bytes per message (nonce, counter, tag) documented and kept small |
| Reliability | Continuous operation; automatic reconnection; counters and keys persist across resets |
| Usability | OLED clearly shows plaintext, status, and verification results; mode switching by button |
| Maintainability | Modular firmware with a separate crypto layer; documented message format |
| Cost | Total BOM under INR 2,500 |
| Safety and ethics | Attack demonstrations only on self-owned devices in an isolated lab |

---

## 11. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework or ESP-IDF |
| Crypto | mbedTLS (AES-GCM, HKDF, ECDH, SHA-256) with hardware acceleration via ESP-IDF |
| Transport | ESP-NOW, UDP/TCP over Wi-Fi, or MQTT (optionally over TLS) |
| Display | Adafruit SSD1306 / U8g2 library |
| Sensors | Adafruit DHT / BME280 libraries |
| Storage | NVS (encrypted) for keys and counters |
| Analysis (demo) | Wireshark (monitor mode or on the network path), Scapy for crafting tamper/replay packets |
| Dashboard (optional) | Node-RED or Grafana via MQTT |

---

## 12. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Hardware setup | Sensor and OLED working on both ESP32 boards | Week 1 |
| 2. Plaintext link | Working unencrypted communication (the demo baseline) | Week 1 |
| 3. Encrypted link | AES-GCM with a pre-shared key, a message format, and counters | Week 2 |
| 4. Security hardening | Nonce persistence, replay window, key derivation, and secure key storage | Week 3 |
| 5. Test vectors and validation | AES-GCM verified against known test vectors; unit tests | Week 3 |
| 6. Attack demonstrations | Sniffing, tampering, and replay demonstrations with captured evidence | Week 4 |
| 7. Authenticated key exchange (optional) | ECDH with PSK or pinned keys and session keys | Week 5 |
| 8. Performance measurement | Latency, overhead, and throughput comparison | Week 6 |
| 9. Documentation and demo | Report, demo video, and presentation | Week 6-7 |

---

## 13. Success Metrics

- 100% of tampered messages rejected in testing.
- 100% of replayed messages rejected in testing.
- No readable sensor data visible in captured encrypted traffic.
- AES-GCM output matches published test vectors.
- Encryption overhead per message documented and under 5 ms.
- The system runs for 24 hours continuously with counters and keys intact across resets.

---

## 14. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Nonce reuse after a reboot (counter reset) | Breaks GCM confidentiality and authenticity | Persist the counter in NVS before use; add a random per-boot prefix; re-key on reboot if the counter cannot be restored |
| Using ECB or unauthenticated CBC out of convenience | Visible patterns and undetected tampering | Use AES-GCM only; code review the crypto layer |
| Hard-coded keys in firmware or repositories | Key exposure | Provision keys at setup; use encrypted NVS; keep keys out of source control |
| Unauthenticated key exchange | Man-in-the-middle attack | Use PSK or pinned public keys to authenticate the exchange |
| Weak randomness | Predictable keys or nonces | Use the hardware RNG with the radio enabled, or mbedTLS DRBG |
| Clock-based freshness without a trusted clock | Replay window errors | Use counters instead of timestamps for replay protection |
| Wi-Fi packet loss or reordering | False replay rejections | Use a small sliding window and handle out-of-order messages |
| Misleading "secure" claims | Overconfidence | State the threat model and limitations in the report (e.g., traffic analysis and physical attacks out of scope) |
| Attack demo affecting other networks | Legal and ethical harm | Use an isolated lab network and your own devices only |
| Performance cost too high on constrained devices | Latency or battery issues | Use hardware AES acceleration; measure and report the cost |
| Key rotation complexity | Desynchronised devices | Define a clear re-keying protocol with a fallback |

---

## 15. Future Enhancements

- Full TLS 1.2/1.3 (with PSK or certificates) or DTLS, with a comparison against the custom AES-GCM protocol.
- Ephemeral key exchange for forward secrecy and automatic key rotation.
- Device identity with per-device certificates and a simple provisioning server.
- Secure OTA firmware updates with signature verification.
- Secure element (e.g., ATECC608) for key storage and signing.
- Multi-node networks with group keys or per-device keys at a gateway.
- Message padding to reduce traffic-analysis leakage.
- Secure cloud forwarding through MQTT over TLS with mutual authentication.
- Post-quantum research extension for comparison.

---

## 16. Assumptions and Constraints

- Two ESP32 devices and a single link in v1.0.
- Keys are provisioned physically or over a trusted channel at setup.
- The attacker model is a network eavesdropper and active network attacker, not an attacker with full physical control of the device.
- Standard, vetted cryptographic libraries are used without custom primitives.
- The project is an educational prototype and has not been independently security-audited.

---

## 17. References

- NIST SP 800-38D: Recommendation for GCM and GMAC
- RFC 5869: HKDF, HMAC-based Key Derivation Function
- RFC 7748: X25519 and X448 elliptic curves
- ESP-IDF documentation: mbedTLS, hardware crypto acceleration, flash encryption, NVS encryption
- OWASP IoT Top 10
- AES-GCM known-answer test vectors (NIST CAVP)