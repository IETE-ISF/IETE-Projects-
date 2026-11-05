# Product Requirements Document (PRD)

## Secure OTA Firmware Update System

**Domain:** Embedded Systems + Cybersecurity
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a system that updates ESP32 firmware wirelessly (over-the-air, OTA) while verifying that every update is **authentic** (it comes from the legitimate developer) and **intact** (it has not been corrupted or modified), using digital signatures and cryptographic hashes. The system includes the ESP32 client firmware, a laptop/server that hosts and publishes updates, and a signing and release process.

### 1.2 Problem Statement
OTA updates are essential for fixing bugs and vulnerabilities in deployed devices, but they are also one of the most attractive attack paths. If a device accepts any firmware it is offered, an attacker who can intercept traffic, compromise the update server, or impersonate it can install malicious firmware and take permanent control of the device. Other common failures include:

- Corrupted or incomplete downloads that leave a device unusable ("bricked").
- Downgrade attacks that reinstall an old firmware version with known vulnerabilities.
- Replay of old but valid update metadata.
- Power loss or a faulty release in the middle of an update.
- Checking only a hash that was downloaded from the same untrusted channel, which proves nothing about who made the firmware.

### 1.3 Proposed Solution
A secure, fail-safe OTA pipeline built on these principles:

1. **Authenticity through digital signatures:** each firmware release is signed offline with the developer's private key; the ESP32 holds only the public key and rejects anything not signed correctly.
2. **Integrity through cryptographic hashes:** SHA-256 of the image is verified before the new firmware is activated.
3. **Secure transport:** the update is downloaded over HTTPS with server certificate validation.
4. **Safe installation:** dual OTA partitions keep the working firmware intact until the new one is verified and proven to boot, with automatic rollback if it fails.
5. **Anti-downgrade protection:** version rules prevent installing older, vulnerable firmware.
6. **Signed update manifest:** metadata (version, hash, size, target hardware) is signed too, so an attacker cannot mix, replay, or withhold updates unnoticed.

### 1.4 Hash versus Signature
A hash alone only detects **accidental corruption or changes**. An attacker who can replace the firmware can also replace a hash that sits next to it. Only a **digital signature**, verified against a public key already trusted by the device, proves authenticity. The system uses hashes for integrity and signatures for authenticity, and the report must demonstrate the difference (for example, by showing that a tampered firmware with a recomputed hash is accepted by a hash-only system but rejected by the signed system).

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Update ESP32 firmware wirelessly from a laptop/server over Wi-Fi.
- Verify firmware authenticity (digital signature) and integrity (SHA-256) before it can run.
- Reject unsigned, wrongly signed, modified, corrupted, wrong-target, and downgraded firmware.
- Never leave a device unusable after a failed, interrupted, or malicious update (rollback).
- Provide a repeatable build, sign, and release workflow with secure key handling.
- Provide visible feedback of the update process (OLED/LED/serial and server logs).
- Demonstrate the attacks that the design stops.
- Keep hardware cost low (target under INR 1,000 beyond the laptop and an ESP32 board).

### 2.2 Non-Goals
- A full fleet-management platform for thousands of devices in v1.0.
- Protection against an attacker with full physical access to the device and lab equipment.
- Delta (differential) updates in v1.0.
- Updating a bootloader through OTA in v1.0 (only the application is updated).
- Production-grade, third-party-audited security.

---

## 3. Target Users

| User | Need |
|------|------|
| IoT developers | A reference implementation of secure OTA on ESP32 |
| Product teams with deployed devices | Safe delivery of fixes and features |
| Students / researchers | A hands-on project combining embedded systems and applied cryptography |
| Security learners | A testbed for update-related attacks and defences |

---

## 4. Use Cases

1. **Normal update:** The developer builds a new version, signs it, and publishes it. The device finds the update, downloads it, verifies it, installs it into the inactive partition, reboots, passes its self-test, and confirms the new version.
2. **Tampered firmware:** An attacker modifies the binary (on the server or in transit); the device rejects it and continues with its current firmware.
3. **Unsigned or wrongly signed firmware:** An attacker uploads their own firmware, signed with a different key (or not signed); the device rejects it.
4. **Downgrade attempt:** An attacker offers an older, vulnerable but validly signed version; the device rejects it.
5. **Interrupted update:** Power or the network is lost mid-update; the device keeps running the old firmware and retries later.
6. **Faulty release:** A signed release that crashes at boot is automatically rolled back to the previous firmware.
7. **Man-in-the-middle:** An attacker presents a fake server certificate; the device refuses to connect.
8. **Release audit:** The developer reviews which version each device runs and the history of update attempts.

---

## 5. System Architecture

```
  Developer laptop (offline/trusted)             Update server (laptop / PC)
 +-------------------------------+            +--------------------------------+
 | 1. Build firmware (ESP-IDF)   |            | HTTPS server (TLS)             |
 | 2. Compute SHA-256            |  publish   |  - firmware.bin (signed)       |
 | 3. Sign firmware with PRIVATE |----------->|  - manifest.json (+ signature) |
 |    key (kept offline/secure)  |            |  - device auth / logging       |
 | 4. Create and sign manifest   |            +---------------+----------------+
 +-------------------------------+                            |
                                                     Wi-Fi (HTTPS / TLS)
                                                              |
                                               +--------------v---------------+
                                               |            ESP32             |
                                               | Trusted: PUBLIC key,         |
                                               |          CA cert / pinned    |
                                               |  1. Check manifest signature |
                                               |  2. Check version & target   |
                                               |  3. Download via HTTPS       |
                                               |  4. Verify SHA-256 + signature|
                                               |  5. Write to inactive slot   |
                                               |  6. Reboot, self-test        |
                                               |  7. Confirm or ROLLBACK      |
                                               +--------------+---------------+
                                                              |
                                                  OLED / LED / serial status
```

### 5.1 Flash Partition Layout (Example)

| Partition | Purpose |
|-----------|---------|
| Bootloader | Verifies the application image (secure boot, if enabled) |
| Partition table | Defines the layout |
| NVS | Configuration, version data, update state |
| otadata | Tracks the active OTA slot and rollback state |
| ota_0 (app) | Firmware slot A |
| ota_1 (app) | Firmware slot B |

The device always runs one slot while the update is written to the other, so the working firmware is never overwritten.

### 5.2 Update Flow
1. **Check:** The device periodically (or on a trigger such as an MQTT message) fetches `manifest.json` and its signature over HTTPS.
2. **Verify the manifest:** The signature is checked with the embedded public key. The device rejects the manifest if the signature is invalid, the version is not newer, the target hardware does not match, or the manifest is expired or older than the last one seen.
3. **Download:** The device downloads the firmware in chunks over HTTPS and streams it into the inactive OTA slot, hashing it as it goes.
4. **Verify the image:** The SHA-256 hash is compared with the signed manifest, and the image signature is verified (through ESP-IDF's signed-app verification and/or secure boot).
5. **Activate:** Only after full verification does the device set the new slot as the boot slot and reboot.
6. **Self-test and confirm:** The new firmware runs in a "pending verify" state, performs self-tests (e.g., Wi-Fi connects, sensors respond, can reach the server), and then marks itself valid.
7. **Rollback:** If the new firmware crashes, resets, or fails its self-test before confirming, the bootloader returns to the previous slot.
8. **Report:** The device reports the result and version to the server and shows it on the display.

---

## 6. Hardware and Infrastructure Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 board (4 MB flash or more) | Device under update | Two OTA slots need roughly twice the application size; check the chip revision, because Secure Boot V2 is supported on ESP32 revision 3 and later and on ESP32-S3/C3/S2. Newer variants such as the ESP32-S3 or C3 are recommended. |
| Spare ESP32 board | Used for irreversible eFuse hardening tests | Keep the main development board unlocked |
| Wi-Fi access point | Network link | Dedicated lab network |
| Laptop/PC | Build machine, signing, update server | Can run both build and server in the lab |
| Optional: OLED / LEDs | Show version and update status | Useful for demonstration |
| Optional: push button | Trigger a manual update check | |
| Optional: second laptop/Raspberry Pi | Attacker machine for the MITM and tampering demonstrations | Lab-only |

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The device shall check for updates at a configurable interval and on demand. | Must |
| FR-2 | The device shall download firmware only over HTTPS with server certificate validation (CA-based or pinned certificate). | Must |
| FR-3 | The device shall verify a digital signature on the update manifest and on the firmware image using a public key embedded in the firmware. | Must |
| FR-4 | The device shall compute and verify the SHA-256 hash of the downloaded image before activation. | Must |
| FR-5 | The device shall reject firmware that is unsigned, signed with the wrong key, corrupted, truncated, or targeted at different hardware. | Must |
| FR-6 | The device shall prevent downgrades by enforcing a minimum or monotonically increasing version. | Must |
| FR-7 | The device shall write updates only to the inactive OTA partition and keep the running firmware intact until verification succeeds. | Must |
| FR-8 | The device shall mark a new firmware as valid only after a successful self-test, and roll back automatically on failure. | Must |
| FR-9 | The system shall tolerate power loss or network loss during an update without bricking the device. | Must |
| FR-10 | The signing private key shall never reside on the device or on the update server. | Must |
| FR-11 | The server shall provide a build, sign, and publish workflow (script) that produces the firmware, manifest, hash, and signatures. | Must |
| FR-12 | The device shall display or log update status (checking, downloading, verifying, success, rejected, rolled back). | Should |
| FR-13 | The device shall report its current version and update outcome to the server. | Should |
| FR-14 | The manifest shall include version, hash, size, target chip/hardware ID, minimum required version, and a timestamp or sequence number to defend against replay and freeze attacks. | Should |
| FR-15 | The device shall authenticate to the server (token or mutual TLS) so only registered devices can fetch updates. | Should |
| FR-16 | The device shall only start an update when conditions are safe (e.g., stable power or battery above a threshold, not in a critical operation). | Should |
| FR-17 | The server shall log all update requests and outcomes. | Should |
| FR-18 | The system shall support rotation of the signing key (for example, multiple trusted public keys with revocation). | Could |
| FR-19 | The system shall support staged rollouts (updating a subset of devices first). | Could |
| FR-20 | The system shall support resumable downloads. | Could |
| FR-21 | The system shall be triggered by an MQTT message indicating that a new version is available. | Could |

---

## 8. Security Requirements

### 8.1 Cryptographic Choices

| Area | Requirement |
|------|-------------|
| Signature algorithm | RSA-3072 (Secure Boot V2 on ESP32) or ECDSA P-256 / Ed25519 where supported; use ESP-IDF's native signed-app verification instead of writing custom verification code |
| Hash | SHA-256 (hardware accelerated), already appended to ESP-IDF application images |
| Transport | TLS 1.2 or newer with certificate validation (CA bundle or pinned server certificate); no `skip server cert verification` in any build other than a clearly marked early-development build |
| Libraries | mbedTLS and ESP-IDF OTA APIs; no custom cryptography |

### 8.2 Key Management
- The **private signing key** is generated and kept offline (or in a hardware token), never stored on the ESP32 or on the update server, and never committed to source control.
- The **public key** (or its hash) is embedded in the bootloader/application.
- Back up the signing key securely; losing it means being unable to ship updates to locked devices.
- For Secure Boot V2, ESP32 supports multiple key slots, which allow a key to be revoked; plan the key rotation process.
- Use different keys for development and release builds.

### 8.3 Platform Hardening
- **Secure Boot V2:** ensures the bootloader only runs signed application images, so even if the OTA verification were bypassed, unsigned code would not run.
- **Flash encryption:** protects firmware and stored secrets from being read through a flash dump.
- **Anti-rollback:** use the ESP-IDF anti-rollback feature with a secure version stored in eFuse, together with an application-level version check.
- **Disable debug paths:** JTAG and unneeded download modes disabled in the release configuration.
- **Irreversibility warning:** secure boot, flash encryption, and anti-rollback eFuse settings are **permanent**. Test them only on a spare board after the pipeline works in development mode. Follow the ESP-IDF documentation carefully, and know the difference between development and release modes.

### 8.4 Threat Model

| Threat | Mitigation |
|--------|------------|
| Eavesdropping on the update download | HTTPS/TLS |
| Man-in-the-middle serving malicious firmware | TLS certificate validation plus signature verification (two independent protections) |
| Compromised update server or file replacement | Firmware and manifest signatures verified on the device with a key the server does not hold |
| Modified binary (bit flips, truncation, corruption) | SHA-256 and signature verification |
| Firmware signed with the attacker's own key | Public key embedded in the device; verification fails |
| Downgrade to a vulnerable version | Version checks and eFuse anti-rollback |
| Replay of an old valid manifest | Manifest sequence number/timestamp; the device stores the highest version seen |
| Freeze attack (the server withholds new updates) | Manifest expiry and server-side alerts for devices that have not updated |
| Mix-and-match of manifest and firmware from different releases | Manifest signature binds the hash, version, and target together |
| Firmware for the wrong hardware | Target/hardware ID check in the manifest and image header |
| Interrupted update leaves a bricked device | Dual partitions, verification before switching, and automatic rollback |
| Faulty signed release crashes devices | Self-test, "pending verify" state, and rollback |
| Stolen signing key | Offline key storage, restricted access, rotation and revocation plan |
| Unauthorised devices pulling firmware | Device authentication (token or mutual TLS) |
| Physical attacker with a USB cable | Disabled download mode, secure boot, and flash encryption (limited protection; out of scope beyond this) |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Reliability | 100% of failed or malicious updates leave the device running a working firmware |
| Performance | A typical application image (around 1 MB) downloads, verifies, and activates in under 2 minutes on a local network |
| Resource use | Download and verification fit within the ESP32's RAM, and streaming writes avoid buffering the whole image |
| Usability | One command to build, sign, and publish a release; clear device status output |
| Availability | Normal device operation continues while checking for updates |
| Maintainability | Modular code: separate OTA manager, manifest parser, and verification logic; documented release process |
| Cost | Under INR 1,000 beyond the laptop and an ESP32 board |
| Ethics and safety | Attack demonstrations only on self-owned devices and an isolated lab network |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Device firmware | ESP-IDF (preferred for OTA, secure boot, and flash encryption); `esp_https_ota`, `esp_ota_ops`, app rollback |
| Crypto | mbedTLS, ESP-IDF signature verification |
| Signing and release tools | `espsecure.py` (ESP-IDF), OpenSSL, a Python release script |
| Update server | Python (Flask/FastAPI) or Nginx with HTTPS; Node.js alternative |
| Certificates | A lab CA created with OpenSSL, or `mkcert` for local development |
| Notification (optional) | MQTT broker (Mosquitto) |
| Dashboard (optional) | Simple web page or Node-RED showing device versions and update results |
| Attack simulation (lab-only) | mitmproxy, Scapy, and a modified binary editor to create tampered images |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Baseline OTA | Working HTTP OTA with dual partitions (insecure baseline for comparison) | Week 1 |
| 2. HTTPS | TLS with server certificate validation from a lab CA | Week 2 |
| 3. Hash verification | SHA-256 checking, and a demonstration of why a hash alone is not enough | Week 2 |
| 4. Signature verification | Signing workflow and signed-app verification; unsigned images rejected | Week 3 |
| 5. Manifest and version control | Signed manifest, hardware ID, version rules, and replay protection | Week 4 |
| 6. Rollback and self-test | App rollback, "pending verify" state, and a crash-after-update test | Week 4-5 |
| 7. Failure testing | Power loss, network loss, truncated downloads | Week 5 |
| 8. Server and release tooling | Build, sign, publish script; logging; version reporting | Week 6 |
| 9. Hardening (on a spare board) | Secure Boot V2, flash encryption, and anti-rollback in release mode | Week 7 |
| 10. Attack demonstrations and documentation | Test results, report, demo video, and presentation | Week 8 |

---

## 12. Testing and Validation

| Test | Expected result |
|------|-----------------|
| Valid signed update (newer version) | Installed, self-test passes, marked valid, and the version is reported |
| Modified firmware (one byte changed) | Rejected; the device continues on the current version |
| Modified firmware with a recomputed hash (hash-only baseline versus signed system) | Accepted by the hash-only baseline and rejected by the signed system |
| Firmware signed with a different key | Rejected |
| Unsigned firmware | Rejected |
| Older (downgrade) valid firmware | Rejected |
| Replay of an old manifest | Rejected |
| Firmware built for a different chip or hardware ID | Rejected |
| Fake server certificate / MITM proxy | TLS connection fails and no download happens |
| Truncated or interrupted download | Update aborted; the device remains on the working firmware |
| Power loss during flashing | The device boots the old firmware; the update retries later |
| Signed firmware that crashes at boot | Automatic rollback to the previous version |
| Signed firmware that boots but fails its self-test | Rolled back |
| Unauthorised device requesting an update | Server refuses |
| Attempt to flash unsigned firmware over USB on the hardened spare board | Boot refused |

---

## 13. Success Metrics

- 100% of invalid updates (unsigned, wrong key, modified, downgrade, replay, wrong hardware) rejected in testing.
- 0 bricked devices across at least 20 interrupted or failed update trials.
- 100% of faulty-boot test releases rolled back automatically.
- A valid update completes in under 2 minutes on the lab network.
- The signing private key is never present on the device or the update server.
- The comparison demo clearly shows the hash-only system failing and the signed system succeeding.

---

## 14. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Bricking the board with irreversible eFuse settings | Lost hardware | Use a spare board, follow ESP-IDF documentation, test in development mode first |
| Lost signing key | No further updates on locked devices | Secure, redundant key backup; key rotation plan using multiple key slots |
| Compromised signing key | Attacker can ship valid malicious firmware | Offline key, restricted access, key revocation, and rotation |
| Skipping certificate validation to "make it work" | Opens the MITM attack | Never ship builds with verification disabled; use a lab CA instead |
| Faulty release crashes in the field | Mass failure | Rollback, self-test, and staged rollout |
| Flash too small for two slots | Cannot use OTA | Choose a board with at least 4 MB flash; optimise the application size |
| Partition table errors | Update failures | Test the partition layout early with a baseline OTA |
| Chip revision does not support Secure Boot V2 | Weaker boot-time verification | Check the revision; use an ESP32-S3/C3 or revision 3+ ESP32; use signed-app verification as the minimum |
| Updates over unreliable Wi-Fi | Failed or slow updates | Timeouts, retries, resumable downloads, and verification before activation |
| Time-based checks without a trusted clock | Manifest expiry bugs | Use a sequence/version number rather than depending only on wall-clock time |
| Over-claiming security | Misleading conclusions | Document the threat model and limitations (for example, physical attacks) in the report |
| Attack demonstrations affecting others | Legal and ethical harm | Isolated lab network and own devices only |

---

## 15. Future Enhancements

- Adopt a standard update-security framework (e.g., The Update Framework (TUF) or Uptane concepts) with role-separated keys and metadata.
- Delta updates to reduce download size.
- Fleet management with staged rollouts, device groups, and a web dashboard.
- Hardware security module or secure element for signing and key storage.
- Remote attestation of the running firmware version.
- Bootloader OTA updates.
- Encrypted firmware images (confidentiality of the firmware in transit and at rest).
- Integration with the tamper-detection and secure-communication projects as part of a larger secure IoT platform.
- CI/CD pipeline that builds, tests, signs, and publishes releases automatically.
- SBOM (software bill of materials) and vulnerability scanning of dependencies.

---

## 16. Assumptions and Constraints

- Development and testing happen on an isolated lab network with a self-managed certificate authority.
- The developer controls the signing key and keeps it offline.
- The ESP32 board has enough flash for two application slots.
- Secure boot and flash encryption are validated on a spare board before being relied on.
- The attacker model is a network attacker and a compromised update server, not a well-resourced physical attacker.
- The project is an educational prototype and has not been independently audited.

---

## 17. References

- ESP-IDF documentation: OTA updates, `esp_https_ota`, App Rollback and Anti-Rollback, Secure Boot V2, Flash Encryption, Signed App Verification
- ESP-IDF documentation: partition tables and eFuse management
- NIST SP 800-193: Platform Firmware Resiliency Guidelines
- RFC 9019: A Firmware Update Architecture for the Internet of Things
- RFC 9124: A Manifest Information Model for Firmware Updates in IoT Devices
- The Update Framework (TUF) and Uptane specifications
- OWASP IoT Top 10 and IoT Security Verification Standard