# Product Requirements Document (PRD)

## Intelligent Waste Classification System

**Domain:** Embedded Systems + Machine Learning (TinyML / Edge AI)
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a smart waste segregation system that identifies the type of waste placed in it using multiple sensors and an on-device ML classifier, and automatically routes it into the correct bin using a servo-driven sorting mechanism.

### 1.2 Problem Statement
Improper waste segregation at the source is one of the biggest obstacles to effective recycling. People often put wet, dry, and metal waste into the same bin, which contaminates recyclables and increases the load on landfills. Manual segregation later is slow, costly, and unhygienic, and automated industrial sorters are too expensive for campuses, housing societies, and small institutions.

### 1.3 Proposed Solution
An ESP32-based sorting unit detects when an item is dropped in, reads an inductive sensor (metal), a moisture sensor (wet/dry), and an IR sensor (presence and surface reflectance), and feeds the combined features into an ML model that classifies the waste. A servo motor then tilts or rotates a flap/chute to direct the item into the correct compartment. Statistics are shown locally and sent to a dashboard.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Automatically detect when waste is inserted.
- Classify waste into at least three categories: **Metal**, **Wet/Organic**, and **Dry (plastic/paper/others)**.
- Sort the item into the correct bin using a servo motor without human intervention.
- Run classification on-device so the system works offline.
- Log sorted-item counts and bin fill status to a dashboard.
- Keep total hardware cost low (target under INR 3,500 excluding the enclosure).

### 2.2 Non-Goals
- Sorting hazardous, medical, or electronic waste.
- Handling multiple items dropped simultaneously.
- Identifying specific plastic types (PET, HDPE, etc.) in v1.0.
- Industrial-scale throughput.

---

## 3. Target Users

| User | Need |
|------|------|
| College campuses and offices | Cleaner segregation at the point of disposal |
| Housing societies | Low-cost automated sorting bins |
| Students / researchers | A demonstrable sensor-fusion TinyML project |
| Municipal / awareness programmes | A working demo to promote waste segregation |

---

## 4. Use Cases

1. **Dispose of waste:** The user drops an item into the input chute; the system classifies and sorts it automatically.
2. **Fault/uncertain item:** If the model confidence is low, the item goes to a default "Dry/Other" bin and is logged as uncertain.
3. **Bin monitoring:** The operator checks the dashboard to see how many items of each type have been sorted and which bins are full.
4. **Data collection:** The developer records labelled sensor readings for each waste type to train or retrain the model.

---

## 5. System Architecture

```
   Item dropped in chute
            |
   +--------v---------+
   |   IR sensor      |-- detects item presence / reflectance
   +--------+---------+
            |
   +--------v---------+   +-----------------+   +-----------------+
   | Inductive sensor |   | Moisture sensor |   |  (Optional)     |
   | (metal)          |   | (wet / dry)     |   |  extra sensors  |
   +--------+---------+   +--------+--------+   +--------+--------+
            |                      |                     |
            +----------+-----------+---------------------+
                       |
                +------v------+
                |    ESP32    |
                | - Sampling  |
                | - Features  |
                | - ML model  |
                | - Control   |
                +---+-----+---+
                    |     |
         +----------v-+  +v--------------------+
         | Servo motor|  | Wi-Fi (MQTT / HTTP) |
         | (sorter)   |  +----------+----------+
         +-----+------+             |
               |             +------v-------+
      +--------v--------+    |  Dashboard   |
      | Metal | Wet | Dry|    +--------------+
      +-----------------+
```

### 5.1 Processing Flow
1. IR sensor detects an item at the sensing platform.
2. System waits for the item to settle (debounce delay), then samples all sensors over a short window.
3. Features are extracted and passed to the ML model.
4. The model outputs a class and confidence score.
5. The ESP32 positions the servo to direct the item to the matching bin.
6. The servo resets to neutral; the event is logged and published.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Controller, ML inference, Wi-Fi | Dual-core, 240 MHz |
| IR obstacle/reflective sensor | Detect item presence; measure surface reflectance | Use an analog-output reflective sensor (e.g., TCRT5000) for useful reflectance data |
| Inductive proximity sensor (e.g., LJ12A3-4-Z/BX) | Detect metal objects | Most run at 6-36V and output 5-12V. **A voltage divider or level shifter is required** for the 3.3V ESP32 GPIO. |
| Moisture sensor | Distinguish wet/organic from dry waste | A **capacitive** sensor is recommended over the resistive type, which corrodes quickly |
| Servo motor (SG90 / MG995) | Move the sorting flap or rotating chute | Power from a separate 5V supply, not the ESP32 pin |
| Bins / compartments | Physical separation of waste types | 3 compartments in v1.0 |
| Power supply | 5V 2A for ESP32 and servo | Common ground between supplies |
| Indicators | Status feedback | LEDs, buzzer, optional OLED/LCD |
| Optional: ultrasonic sensors | Bin fill-level monitoring | HC-SR04 in each bin |

### 6.1 Mechanical Design Notes
- Sensing platform should be small, with a tilting or sliding base so items settle consistently.
- Sensor placement must be fixed and repeatable so readings stay consistent between items.
- The sorting flap or rotating chute must have enough torque to move typical items; use a metal-gear servo if needed.

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall detect item insertion using the IR sensor. | Must |
| FR-2 | The system shall read the inductive, moisture, and IR reflectance sensors after a settling delay. | Must |
| FR-3 | The system shall average multiple samples per sensor to reduce noise. | Must |
| FR-4 | The system shall classify the item into Metal, Wet/Organic, or Dry using an on-device model. | Must |
| FR-5 | The system shall drive the servo to the correct bin position and return to neutral. | Must |
| FR-6 | The system shall ignore new insertions while a sort cycle is in progress. | Must |
| FR-7 | The system shall route low-confidence items to a default bin and flag them. | Must |
| FR-8 | The system shall display the detected class locally via LED or display. | Should |
| FR-9 | The system shall publish counts per category and events to a dashboard over Wi-Fi. | Should |
| FR-10 | The system shall support a data-collection mode that outputs labelled sensor readings over serial. | Should |
| FR-11 | The system shall monitor bin fill levels and alert when a bin is full. | Could |
| FR-12 | The system shall support OTA firmware/model updates. | Could |

---

## 8. Machine Learning Requirements

### 8.1 Approach
Sensor-fusion classification using a lightweight model (decision tree, Random Forest, or small dense neural network) on a compact feature vector.

### 8.2 Features
- Inductive sensor state (binary) or averaged reading
- Moisture sensor value (mean and variation over the sampling window)
- IR reflectance value (mean and variation)
- Optional: time-based features such as the moisture rise rate after contact

### 8.3 Data
- Build a dataset of real items for each class, e.g.:
  - **Metal:** cans, coins, nuts/bolts, foil-backed items
  - **Wet/Organic:** fruit peels, vegetable scraps, tissues with moisture, leaves
  - **Dry:** plastic bottles/wrappers, paper, cardboard, dry leaves
- Collect at least 50 distinct items per class with multiple readings and orientations per item.
- Split train/validation/test by item (not by reading) to avoid leakage.

### 8.4 Model Constraints
- Deploy with TensorFlow Lite Micro, Edge Impulse, or an exported decision-tree/forest in plain C++.
- Model size under 50 KB; inference time under 50 ms.

### 8.5 Performance Targets

| Metric | Target |
|--------|--------|
| Overall classification accuracy | 85% or higher on unseen items |
| Metal detection accuracy | 95% or higher |
| End-to-end sort time per item | Under 5 seconds |
| Misrouting rate (wrong bin) | Below 10% |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | Reliable sorting of one item at a time with consistent sensor timing |
| Reliability | Servo and sensor routines must not hang; watchdog enabled |
| Power | Runs from a 5V adapter; servo powered separately to avoid brownouts |
| Cost | Total BOM under INR 3,500 (excluding enclosure) |
| Hygiene | Sensors and platform easy to wipe and clean |
| Safety | Servo and moving parts enclosed; no exposed mains wiring |
| Maintainability | Modular firmware; documented calibration procedure |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework or ESP-IDF with FreeRTOS tasks |
| Servo control | ESP32Servo library |
| ML training | Python, scikit-learn, TensorFlow/Keras, or Edge Impulse |
| Deployment | TensorFlow Lite Micro / Edge Impulse C++ library / micromlgen |
| Communication | MQTT or HTTP REST |
| Dashboard | Node-RED, Grafana, ThingsBoard, or a custom web page |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Setup | Sensor interfacing, voltage level conversion, servo test | Week 1 |
| 2. Mechanical build | Chute, sensing platform, sorting flap, bins | Week 2 |
| 3. Data collection | Labelled dataset across all waste classes | Weeks 3-4 |
| 4. Model training | Trained and evaluated classifier | Week 4 |
| 5. Integration | Model on ESP32 driving the sorting mechanism | Week 5 |
| 6. Connectivity | MQTT pipeline and dashboard | Week 6 |
| 7. Testing | Accuracy, misrouting, and reliability testing | Week 7 |
| 8. Documentation and demo | Report, demo video, presentation | Week 8 |

---

## 12. Success Metrics

- Overall accuracy of at least 85% on previously unseen items.
- Metal items detected correctly at least 95% of the time.
- Complete sort cycle (drop to bin) in under 5 seconds.
- System runs 100 consecutive sort cycles without a jam or crash.
- Dashboard shows accurate per-category counts.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Inductive sensor detects only metals | Cannot separate plastic, paper, glass | Scope v1.0 to Metal / Wet / Dry; add camera or other sensors later |
| Low-dimensional sensor data (only 3 features) | Limited accuracy for dry-waste subtypes | Capture time-series features; add reflectance data; consider an ESP32-CAM as an upgrade |
| Moisture sensor affected by item shape and contact quality | Inconsistent wet/dry readings | Fixed contact pad, settling delay, averaging, calibration routine |
| Inductive sensor outputs 5-12V | Can damage ESP32 GPIO | Use a voltage divider/level shifter or opto-isolator |
| Servo brownout when ESP32 shares a supply | Resets and unreliable sorting | Separate servo supply with common ground and a bulk capacitor |
| Items jam in the chute | Failed sorting | Smooth surfaces, adequate chute angle, timeout and retry logic |
| Resistive moisture probe corrosion | Drifting readings | Use a capacitive moisture sensor |

---

## 14. Future Enhancements

- Add an ESP32-CAM with a CNN for visual classification (plastic, paper, glass, cardboard).
- Add a load cell to use item weight as an extra feature.
- Add more bins and a rotating sorting carousel.
- Bin fill-level monitoring with alerts to collection staff.
- Gamification: user feedback display or reward points for correct segregation.
- Solar-powered outdoor version.

---

## 15. Assumptions and Constraints

- Items are small to medium (e.g., cans, bottles, wrappers, fruit peels) and dropped one at a time.
- The system targets three categories in v1.0.
- Wi-Fi is available for the dashboard, but sorting does not depend on it.
- All inference runs on the ESP32.

---

## 16. References

- ESP32 Technical Reference Manual
- TensorFlow Lite Micro and Edge Impulse documentation
- TrashNet dataset (for future camera-based extension)
- Solid Waste Management Rules, India (for segregation categories)
