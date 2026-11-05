# Product Requirements Document (PRD)

## Predictive Maintenance System Using Vibration Analysis

**Domain:** Embedded Systems + Machine Learning (TinyML / Edge AI)
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a low-cost predictive maintenance system that monitors the vibration and temperature of an electric motor and uses machine learning to detect abnormal behaviour and identify potential mechanical failures before they cause downtime.

### 1.2 Problem Statement
Motors in workshops, labs, and small industries are usually run until they fail or are serviced on a fixed schedule. Unplanned failures cause downtime and repair costs, while schedule-based servicing wastes effort on healthy machines. Commercial condition-monitoring systems are expensive and out of reach for small setups and student projects.

### 1.3 Proposed Solution
An ESP32-based sensing node is mounted on a motor. It samples vibration and temperature data, extracts features, and runs an ML model to classify the motor's health state (normal, imbalance, bearing fault, etc.) and detect anomalies. Results are shown locally and sent to a dashboard, with alerts raised when a fault is suspected.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Continuously monitor motor vibration and temperature in real time.
- Detect abnormal vibration patterns using an ML model.
- Classify at least three motor conditions: Normal, Imbalance, and Bearing/Loose-mount fault.
- Run inference on the ESP32 (edge) so the system works without an internet connection.
- Provide visual and remote alerts when an anomaly is detected.
- Keep total hardware cost low (target under INR 3,000 excluding the motor).

### 2.2 Non-Goals
- Certified industrial-grade diagnostics (ISO 10816 compliance certification).
- Monitoring of high-power motors (above a few hundred watts) or hazardous environments.
- Remaining Useful Life (RUL) prediction in v1.0 (listed as a future enhancement).
- Multi-motor fleet management in v1.0.

---

## 3. Target Users

| User | Need |
|------|------|
| Students / researchers | A demonstrable TinyML project with a real dataset and results |
| Workshop / lab technicians | Early warning of motor faults to avoid sudden breakdowns |
| Small manufacturers | Affordable condition monitoring for non-critical machines |

---

## 4. Use Cases

1. **Live monitoring:** The user opens the dashboard to view current vibration level, temperature, and motor health status.
2. **Fault alert:** The system detects abnormal vibration and notifies the user via LED/buzzer and a remote notification.
3. **Data collection:** The user records labelled data for each motor condition to train or retrain the model.
4. **Trend review:** The user reviews historical data to see gradual degradation over time.

---

## 5. System Architecture

```
 +-----------+    +-------------+
 | Vibration |    | Temperature |
 |  Sensor   |    |   Sensor    |
 +-----+-----+    +------+------+
       |                 |
       +--------+--------+
                |
         +------v------+
         |    ESP32    |
         | - Sampling  |
         | - Filtering |
         | - Features  |
         | - ML model  |
         +--+-------+--+
            |       |
   +--------v--+  +-v-----------------+
   | Local     |  | Wi-Fi (MQTT/HTTP) |
   | LED/Buzzer|  +---------+---------+
   | / Display |            |
   +-----------+     +------v-------+
                     | Cloud/Broker |
                     |  + Dashboard |
                     +--------------+
```

### 5.1 Data Flow
1. Sensors are sampled at a fixed rate.
2. Raw data is buffered into fixed-size windows.
3. Signal processing extracts time- and frequency-domain features.
4. The ML model classifies each window.
5. Results are displayed locally and published to the dashboard.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Main controller, Wi-Fi, ML inference | Dual-core, 240 MHz |
| Vibration sensor | Measure motor vibration | MPU6050 / ADXL345 accelerometer recommended (provides 3-axis data needed for frequency analysis). A SW-420 module only gives threshold detection and is not suitable for ML. |
| Temperature sensor | Monitor motor/casing temperature | DS18B20 or LM35 (or MPU6050 on-chip sensor as a secondary reading) |
| DC/AC motor | Machine under test | Small DC motor or fan motor with a way to add test weights |
| Power supply | 5V/3.3V supply for ESP32 and sensors | Separate motor supply recommended |
| Indicators | Local status | LEDs, buzzer, optional OLED display |
| Mounting | Mechanical coupling of sensor | Rigid mount on the motor body to ensure good signal quality |

### 6.1 Fault Simulation Setup
- **Imbalance:** attach a small weight (nut/clay) to the rotor or fan blade.
- **Bearing/looseness:** loosen mounting screws or introduce shaft misalignment.
- **Overheating:** block ventilation or run under extra load (monitored safely).

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall sample vibration data at a minimum of 1 kHz. | Must |
| FR-2 | The system shall read motor temperature at least once per second. | Must |
| FR-3 | The system shall buffer data into fixed-length windows (e.g., 256 or 512 samples). | Must |
| FR-4 | The system shall extract features: RMS, peak, crest factor, kurtosis, standard deviation, and FFT-based dominant frequencies/band energies. | Must |
| FR-5 | The system shall run an ML model on-device to classify the motor state. | Must |
| FR-6 | The system shall provide a local indication (LED/buzzer) of the health state. | Must |
| FR-7 | The system shall transmit sensor readings and predictions to a dashboard over Wi-Fi (MQTT or HTTP). | Must |
| FR-8 | The system shall raise an alert when an anomaly persists for N consecutive windows (to avoid false alarms). | Must |
| FR-9 | The system shall support a data-collection mode that streams labelled raw data to a PC for training. | Should |
| FR-10 | The system shall display live and historical vibration and temperature trends on the dashboard. | Should |
| FR-11 | The system shall support OTA model/firmware updates. | Could |
| FR-12 | The system shall send push/email/Telegram notifications on critical faults. | Could |

---

## 8. Machine Learning Requirements

### 8.1 Approach
- **Anomaly detection (unsupervised):** train on normal-condition data only (e.g., autoencoder or Isolation Forest) to flag unknown deviations.
- **Fault classification (supervised):** classify known conditions using Random Forest, SVM, or a small 1D-CNN / dense neural network.

### 8.2 Data
- Collect labelled data for each condition: Normal, Imbalance, Bearing/Loose-mount fault.
- Vary motor speeds and loads to improve generalisation.
- Target at least 30 minutes of data per class, split into train/validation/test sets (e.g., 70/15/15), with test data from separate runs to avoid leakage.

### 8.3 Model Constraints
- Quantize the model (int8) and deploy with TensorFlow Lite Micro or Edge Impulse.
- Model size under 100 KB; inference time under 100 ms per window.

### 8.4 Performance Targets

| Metric | Target |
|--------|--------|
| Classification accuracy | 90% or higher on the held-out test set |
| False alarm rate | Below 5% in normal operation |
| Fault detection latency | Under 5 seconds from fault onset |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | Continuous operation with real-time processing (no dropped sample windows) |
| Reliability | Automatic Wi-Fi reconnection; local alerts work even without network |
| Power | Operates from a 5V USB supply; low-power mode as a future enhancement |
| Cost | Total BOM under INR 3,000 (excluding motor) |
| Usability | Setup and calibration achievable in under 15 minutes |
| Maintainability | Modular, documented firmware; reproducible training notebooks |
| Safety | Moving parts guarded; electrical isolation between motor supply and ESP32 |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework or ESP-IDF, FreeRTOS tasks |
| Signal processing | arduinoFFT / ESP-DSP |
| ML training | Python, scikit-learn, TensorFlow/Keras, or Edge Impulse |
| Deployment | TensorFlow Lite Micro / Edge Impulse C++ library |
| Communication | MQTT (Mosquitto/HiveMQ) or HTTP REST |
| Dashboard | Grafana / Node-RED / ThingsBoard, or a custom web app |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Setup | Hardware assembly, sensor interfacing, stable sampling | Week 1 |
| 2. Data collection | Labelled datasets for all motor conditions | Weeks 2-3 |
| 3. Feature engineering and model training | Trained, evaluated model | Weeks 3-4 |
| 4. Edge deployment | Model running on ESP32 with local alerts | Week 5 |
| 5. Connectivity and dashboard | MQTT pipeline and live dashboard | Week 6 |
| 6. Testing and validation | Accuracy, latency, and false-alarm testing | Week 7 |
| 7. Documentation and demo | Report, demo video, final presentation | Week 8 |

---

## 12. Success Metrics

- Model achieves at least 90% accuracy on unseen test data.
- Faults introduced on the test rig are detected within 5 seconds.
- Fewer than 5% false alarms over a 1-hour normal run.
- Dashboard displays real-time data with under 2 seconds of latency.
- Complete system operates end-to-end without a PC attached.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Low-quality vibration sensor (e.g., SW-420) | Cannot support ML | Use a 3-axis accelerometer (MPU6050/ADXL345) |
| Limited ESP32 sampling rate / jitter | Poor frequency resolution | Use timer-driven sampling, I2C fast mode or SPI sensor |
| Small or imbalanced dataset | Overfitting | Collect across speeds/loads, use augmentation, cross-validate |
| Model too large for ESP32 | Deployment failure | Quantization, feature-based small models |
| Noise from mounting and environment | False alarms | Rigid mounting, filtering, require persistence over N windows |
| Simulated faults differ from real faults | Reduced real-world validity | Document limitation; validate on a second motor if possible |

---

## 14. Future Enhancements

- Remaining Useful Life (RUL) estimation using trend analysis.
- Current-signature analysis with a current sensor (e.g., ACS712).
- Multi-node deployment with a central fleet dashboard.
- Federated or on-device incremental learning.
- Battery-powered node with deep-sleep duty cycling.
- Mobile app with push notifications.

---

## 15. Assumptions and Constraints

- The project uses a small laboratory motor, not heavy industrial equipment.
- Faults are simulated in a controlled setup.
- Wi-Fi access is available for the dashboard, but local operation does not depend on it.
- The ESP32 is the sole processing unit for inference.

---

## 16. References

- ISO 10816 / ISO 20816: mechanical vibration evaluation standards
- Case Western Reserve University Bearing Dataset (public benchmark for validation)
- TensorFlow Lite Micro and Edge Impulse documentation
- ESP32 Technical Reference Manual
