# Product Requirements Document (PRD)

## Human Activity Recognition Using Wearable Sensors

**Domain:** Embedded Systems + Machine Learning (TinyML / Edge AI)
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a wearable device that recognises human physical activities (walking, running, sitting, standing, lying, and falling) using motion data from an accelerometer and gyroscope and an ML classifier running on an ESP32.

### 1.2 Problem Statement
Knowing what a person is doing is useful for fitness tracking, elderly care, rehabilitation, and workplace safety. Falls in particular are a serious risk for older adults, where a delayed response can worsen outcomes. Commercial wearables are expensive, closed, and rarely customisable, and many require a phone or cloud connection. Students and researchers need an open, low-cost platform to build and test activity recognition.

### 1.3 Proposed Solution
A small wearable node built around an ESP32 and an MPU6050 (3-axis accelerometer + 3-axis gyroscope) continuously samples motion data. The data is split into short windows, features are extracted (or raw windows are fed to a neural network), and an on-device model classifies the current activity. Detected activities and fall events are shown locally and sent to a phone or dashboard over BLE or Wi-Fi, with an alert on a suspected fall.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Sample motion data continuously at a fixed rate (target 50 Hz).
- Recognise at least these activities: **Walking, Running, Sitting, Standing, Lying, Falling**.
- Run inference on the ESP32 so it works without internet.
- Detect fall events and trigger a local and remote alert.
- Display the current activity and log activity history.
- Keep hardware cost low (target under INR 1,500 excluding the enclosure and battery).

### 2.2 Non-Goals
- Medical-grade fall detection or any certified clinical use.
- Recognition of fine-grained activities (e.g., specific exercises, cooking, typing) in v1.0.
- Multi-person or camera-based activity recognition.
- Continuous health diagnosis (heart rate, gait pathology).

---

## 3. Target Users

| User | Need |
|------|------|
| Fitness users | Track walking, running, and sedentary time |
| Elderly individuals and caregivers | Fall alerts and activity monitoring |
| Rehabilitation and sports researchers | Open platform for movement data |
| Students / researchers | A complete wearable TinyML project |

---

## 4. Use Cases

1. **Live activity display:** The wearer or caregiver sees the current activity in real time.
2. **Fall alert:** On a suspected fall, the device buzzes and sends an alert to a phone or dashboard; the wearer can cancel a false alarm.
3. **Activity summary:** The user views a daily summary (time spent walking, running, sitting, etc.).
4. **Data collection:** A developer records labelled motion data for new users or new activities.
5. **Sedentary reminder (optional):** The system reminds the user to move after long inactivity.

---

## 5. System Architecture

```
        Wearable node
  +-------------------------+
  |  MPU6050 (IMU)          |
  |  accel + gyro           |
  +-----------+-------------+
              | I2C
       +------v-------+
       |    ESP32     |
       | - Sampling   |
       | - Windowing  |
       | - Features   |
       | - ML model   |
       | - Fall logic |
       +---+-------+--+
           |       |
   +-------v--+  +-v--------------------+
   | Buzzer / |  | BLE / Wi-Fi          |
   | LED /    |  | (phone app / MQTT)   |
   | OLED     |  +-----------+----------+
   +----------+              |
                      +------v-------+
                      | App /        |
                      | Dashboard    |
                      +--------------+
```

### 5.1 Data Flow
1. The ESP32 reads accelerometer and gyroscope values from the MPU6050 at a fixed rate using timer-driven sampling.
2. Data is filtered and buffered into overlapping windows (e.g., 2-3 seconds with 50% overlap).
3. Features are computed (or the raw window is passed to a neural network).
4. The model outputs an activity label with a confidence score.
5. A smoothing step (e.g., majority vote over the last few windows) reduces flicker.
6. A fall-detection stage checks for a fall signature followed by inactivity.
7. Results are shown locally and transmitted to the app or dashboard.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit (or a compact ESP32 board) | Controller, ML inference, BLE/Wi-Fi | Smaller boards (e.g., ESP32-C3 or XIAO ESP32) suit wearables |
| MPU6050 | 3-axis accelerometer + 3-axis gyroscope | Set accel range to at least ±8 g (falls can exceed ±2 g) and gyro to ±500 °/s or more; use I2C at 400 kHz |
| Buzzer and LED | Local alert and status | Optional vibration motor for a silent alert |
| Push button | Cancel false fall alarms; mark events during data collection | Required for the alert-cancel flow |
| LiPo battery + charger module (TP4056) | Portable power | Use a protected cell and a proper charging circuit |
| Optional: OLED display | Show current activity | Small I2C display |
| Enclosure and strap | Wearable housing | Fixed, snug mounting is essential; the IMU must not move independently of the body |

### 6.1 Sensor Placement
- Choose one primary placement and keep it fixed for training and deployment (waist/belt, chest, or wrist).
- **Waist or chest** gives better posture and fall detection. **Wrist** is more convenient but noisier and makes sitting vs. standing harder to distinguish.
- Always document the orientation and mounting method; changing placement requires retraining or recalibration.

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall sample the IMU at a minimum of 50 Hz with consistent timing. | Must |
| FR-2 | The system shall window the data (e.g., 2-3 s windows with 50% overlap). | Must |
| FR-3 | The system shall extract features or feed raw windows into an on-device classifier. | Must |
| FR-4 | The system shall classify Walking, Running, Sitting, Standing, Lying, and Falling. | Must |
| FR-5 | The system shall smooth predictions across consecutive windows. | Must |
| FR-6 | The system shall detect falls and trigger a local alert (buzzer/LED). | Must |
| FR-7 | The system shall allow the wearer to cancel a fall alert within a configurable period (e.g., 10-15 s) before it is sent remotely. | Must |
| FR-8 | The system shall transmit the activity and fall events to a phone or dashboard via BLE or Wi-Fi. | Should |
| FR-9 | The system shall log activity history and show daily summaries. | Should |
| FR-10 | The system shall provide a data-collection mode that streams labelled raw IMU data to a PC. | Should |
| FR-11 | The system shall perform a short calibration (gyro bias, rest orientation) at startup. | Should |
| FR-12 | The system shall send fall alerts via SMS, Telegram, or push notification. | Could |
| FR-13 | The system shall support low-power operation with sleep and wake-on-motion. | Could |
| FR-14 | The system shall support OTA firmware updates. | Could |

---

## 8. Machine Learning Requirements

### 8.1 Approach
- **Baseline:** hand-crafted features (mean, standard deviation, min/max, RMS, signal magnitude area, energy, zero-crossing rate, dominant frequency from FFT, correlation between axes) with a Random Forest, SVM, or decision tree.
- **Deep learning option:** a small 1D-CNN or CNN-LSTM on raw 3-axis (or 6-axis) windows, quantized to int8.
- **Rule: ** compare any neural network against the feature-based baseline; use the simpler model if it performs comparably.
- **Fall detection:** combine the classifier with a rule-based check for the typical fall pattern, i.e., a free-fall dip, a high-impact spike, then a period of inactivity or a lying posture. Combining both usually reduces false alarms.

### 8.2 Data
- **Own data collection:** record multiple volunteers (aim for at least 8-10) performing each activity for several minutes, with variation in speed, posture, and surface.
- **Falls:** simulate falls **safely** onto a thick crash mat or mattress (forward, backward, sideways, and slump), with volunteer consent and supervision. Never ask volunteers to risk injury.
- **Public datasets for pre-training and validation:** UCI HAR, WISDM, MobiAct, SisFall (includes falls and activities of daily living). Note that sensor placement and sampling rates differ from your hardware.
- **Look-alike activities:** include activities easily confused with falls, such as sitting down quickly, jumping, stumbling, and lying down intentionally, so the model learns to separate them.
- **Splitting:** split by **subject** (e.g., leave-one-subject-out), not randomly by window. Random splits leak the same person's data into both train and test sets and give misleadingly high accuracy.
- Log consent, subject IDs, and placement for every recording.

### 8.3 Model Constraints
- Model size under 100 KB; inference under 50 ms per window.
- Deployment via TensorFlow Lite Micro, Edge Impulse, or an exported tree/forest in C++.

### 8.4 Performance Targets

| Metric | Target |
|--------|--------|
| Overall activity accuracy (unseen subjects) | 90% or higher for walking, running, sitting, standing, lying |
| Fall detection sensitivity (recall) | 90% or higher on simulated falls |
| Fall false-alarm rate | Fewer than 1 false alarm per day of normal wear during testing |
| Sitting vs. standing accuracy | Reported separately; this pair is the hardest to separate from motion alone |
| Inference latency | Under 50 ms per window |
| Alert latency (fall to local alert) | Under 3 seconds |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Battery life | At least 8 hours of continuous use in v1.0; longer with low-power modes |
| Comfort and wearability | Lightweight, secure, and comfortable to wear |
| Reliability | Watchdog enabled; BLE/Wi-Fi reconnection; local alerts work offline |
| Privacy | Motion data stays under the user's control; no identifiable data is sent without consent; use encrypted transport where possible |
| Safety | Protected LiPo battery, insulated wiring, no sharp edges; falls are simulated only on safe mats |
| Cost | Total BOM under INR 1,500 (excluding enclosure and battery) |
| Maintainability | Modular firmware and reproducible training notebooks |
| Disclaimer | The device is a prototype and must not be relied on as a medical or life-safety device |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework or ESP-IDF with FreeRTOS; MPU6050 library |
| Signal processing | Moving average / low-pass filter, arduinoFFT or ESP-DSP |
| ML training | Python, NumPy, pandas, scikit-learn, TensorFlow/Keras, or Edge Impulse |
| Deployment | TensorFlow Lite Micro / Edge Impulse / micromlgen |
| Communication | BLE (e.g., Nordic UART style service) or MQTT over Wi-Fi |
| Mobile / dashboard | Simple Android app (e.g., MIT App Inventor / Flutter), or Node-RED / Grafana |
| Notifications | Telegram Bot API, SMS gateway, or push |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Hardware setup | IMU interfacing, stable sampling, wearable prototype | Week 1 |
| 2. Data-collection tool | Firmware and PC script to record labelled data | Week 1-2 |
| 3. Data collection | Multi-subject dataset including safe simulated falls | Weeks 2-4 |
| 4. Feature engineering and baseline | Feature-based classifier and evaluation | Week 4 |
| 5. Model development | Neural network comparison; fall-detection logic | Weeks 4-5 |
| 6. Edge deployment | Model running on ESP32 with local alerts | Week 6 |
| 7. Connectivity | BLE/Wi-Fi link to app or dashboard; alert cancel flow | Week 7 |
| 8. Testing and documentation | Subject-wise evaluation, false-alarm testing, report, demo | Week 8 |

---

## 12. Success Metrics

- At least 90% activity accuracy on subjects not seen during training.
- At least 90% recall on simulated falls with a low false-alarm rate in daily-wear testing.
- Fall alert triggered within 3 seconds.
- Device runs at least 8 hours on a single charge.
- End-to-end operation (sensing, inference, alert) works without a PC attached.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Models overfit to specific people | Poor accuracy for new users | Leave-one-subject-out evaluation; collect data from many volunteers |
| Real falls are rare and hard to collect | Weak fall model | Simulated falls on safe mats; use public datasets such as SisFall for pre-training |
| False fall alarms from sitting down hard, stumbles, or jumping | Annoying alerts; user stops trusting the device | Include look-alike activities in training; add post-impact inactivity check and a cancel button |
| Sitting vs. standing hard to separate (especially on the wrist) | Lower accuracy | Use waist/chest placement; use gyro and orientation features; report separately |
| Sensor placement or orientation changes | Accuracy drops | Fixed strap, startup calibration, retrain per placement |
| Inconsistent sampling rate | Corrupted features | Timer-driven sampling; use FIFO buffer of the MPU6050 |
| Accelerometer range too low | Clipped fall impacts | Set range to ±8 g or ±16 g |
| IMU drift and noise | Incorrect orientation features | Use accelerometer/gyro filtering, avoid relying on integrated gyro angles |
| Injury during fall simulation | Harm to volunteers | Crash mats, supervision, informed consent, and no risky falls |
| Privacy of human movement data | Ethical and legal concerns | Informed consent, anonymised subject IDs, secure storage |
| Battery safety | Fire or damage risk | Protected LiPo cell, proper charger module, secure enclosure |

---

## 14. Future Enhancements

- Add more activities (stairs up/down, cycling, jumping, exercise recognition).
- Personalisation with on-device adaptation to the wearer's gait.
- Add heart-rate or SpO2 sensing for richer context.
- Smartphone companion app with history and caregiver sharing.
- GPS and GSM module for outdoor fall alerts.
- Ultra-low-power operation using wake-on-motion and deep sleep.
- Multi-sensor setup (wrist + waist) for improved accuracy.
- Gait analysis and step counting.

---

## 15. Assumptions and Constraints

- The device is worn in a single, fixed placement.
- Activity classes are limited to a defined set in v1.0.
- Volunteers give informed consent, and falls are only simulated safely.
- Training and evaluation use data from the same sensor placement as deployment.
- This is a research and educational prototype, not a medical device.

---

## 16. References

- UCI HAR (Human Activity Recognition Using Smartphones) dataset
- WISDM activity recognition dataset
- SisFall dataset (falls and activities of daily living)
- MobiAct dataset
- MPU6050 datasheet and register map
- TensorFlow Lite Micro and Edge Impulse documentation
