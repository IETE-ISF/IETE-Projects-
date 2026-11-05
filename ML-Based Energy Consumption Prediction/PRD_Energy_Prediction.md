# Product Requirements Document (PRD)

## ML-Based Energy Consumption Prediction

**Domain:** Embedded Systems + Machine Learning (TinyML / Edge AI) + IoT
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a smart energy monitoring system that measures electrical voltage and current, computes power and energy consumption, and uses machine learning to forecast future usage, detect unusual consumption patterns, and highlight potential energy wastage.

### 1.2 Problem Statement
Most households, labs, and small offices only see their consumption as a monthly bill, with no insight into when energy is used, which patterns are abnormal, or where it is wasted. Commercial smart meters and energy analytics platforms are expensive and often closed. Users need an affordable system that not only displays current usage but also tells them what to expect and what looks wrong.

### 1.3 Proposed Solution
An ESP32-based meter samples a current sensor and a voltage sensor, calculates RMS voltage, RMS current, real power, power factor, and cumulative energy (kWh), and logs the data. ML models then:
- **Forecast** short-term and daily energy consumption.
- **Detect anomalies** such as sudden spikes, abnormal night-time loads, or deviations from usual behaviour.
- **Flag wastage**, for example loads left on during unoccupied hours.

Results are shown on a dashboard with alerts and recommendations.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Measure voltage, current, real power, power factor, and energy accurately.
- Log consumption data continuously with timestamps.
- Predict future energy usage (next hour and next day).
- Detect anomalous consumption patterns in near real time.
- Identify potential wastage and present it clearly to the user.
- Provide a live dashboard and alert notifications.
- Keep hardware cost low (target under INR 2,500 excluding the enclosure).

### 2.2 Non-Goals
- Certified, billing-grade metering accuracy.
- Three-phase or high-current industrial monitoring in v1.0.
- Individual appliance identification (NILM) in v1.0, listed as a future enhancement.
- Controlling or switching appliances automatically in v1.0.

---

## 3. Target Users

| User | Need |
|------|------|
| Households | Understand usage and cut electricity bills |
| Labs, hostels, small offices | Detect wastage and abnormal loads |
| Students / researchers | A complete IoT + ML energy analytics project |
| Facility managers | Low-cost monitoring of single circuits or sub-meters |

---

## 4. Use Cases

1. **Live monitoring:** The user views current voltage, current, power, and cumulative energy on the dashboard.
2. **Consumption forecast:** The user checks the predicted usage for the next hour, day, or billing period and the estimated cost.
3. **Anomaly alert:** The system notifies the user about an unusual spike or an abnormal load pattern.
4. **Wastage report:** The user reviews a report highlighting idle loads and off-hours consumption.
5. **Historical analysis:** The user compares usage across days, weeks, and months.

---

## 5. System Architecture

```
  Mains load (monitored circuit)
        |                |
 +------v------+  +------v-------+
 |   Current   |  |   Voltage    |
 |   sensor    |  |   sensor     |
 +------+------+  +------+-------+
        |                |
        +-------+--------+
                |
         +------v-------+
         |    ESP32     |
         | - Sampling   |
         | - RMS/Power  |
         | - Energy     |
         | - Edge       |
         |   anomaly    |
         +------+-------+
                |
        Wi-Fi (MQTT / HTTP)
                |
         +------v-----------+
         | Backend / Cloud  |
         | - Database       |
         | - Forecast model |
         | - Anomaly model  |
         +------+-----------+
                |
         +------v-------+
         |  Dashboard   |
         |  + Alerts    |
         +--------------+
```

### 5.1 Data Flow
1. The ESP32 samples voltage and current waveforms at a fixed rate, ideally at the same time.
2. RMS values, real power, apparent power, power factor, and energy are calculated per interval.
3. Summaries (e.g., per-minute) are sent to the backend and stored in a time-series database.
4. The forecasting and anomaly models process the data.
5. The dashboard shows live values, forecasts, anomalies, and wastage insights.

### 5.2 Compute Split
- **On the ESP32:** sampling, power calculations, and a lightweight anomaly check (e.g., threshold or small statistical/ML model).
- **On the backend or PC:** model training and time-series forecasting, since forecasting models are heavier and benefit from long history.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Sampling, calculations, Wi-Fi | Use ADC1 pins only; ADC2 is unavailable while Wi-Fi is active |
| Current sensor | Measure load current | A non-invasive CT sensor (SCT-013) with a burden resistor and bias circuit is the safest option. ACS712 is easier to wire but is noisy and less accurate at low currents. |
| Voltage sensor | Measure AC mains voltage | ZMPT101B isolated voltage transformer module |
| Bias / signal conditioning | Centre AC signals at mid-supply for the ADC | Resistor divider (e.g., 2 x 10k) plus a capacitor |
| Optional ADC (ADS1115) | Higher resolution and linearity | Recommended, since the ESP32's internal ADC is non-linear |
| Display (optional) | Local readout | OLED / LCD |
| Power supply | 5V isolated adapter | Isolated supply for the ESP32 |
| Enclosure | Safe housing | Insulated, with no exposed mains terminals |
| Reference meter | Calibration | A commercial energy meter or a clamp meter |

### 6.1 Safety Requirements
- Mains voltage is dangerous. All mains wiring must be fully insulated and enclosed.
- Use isolated sensors (CT sensor and ZMPT101B), not direct connections to mains.
- Use a fuse or MCB on the monitored line.
- Do not touch or modify the circuit while it is energised. Initial development should use a low-power test load (e.g., a lamp or a fan).
- Use an isolated, certified 5V power adapter for the ESP32.

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall sample voltage and current at a minimum of 1 kHz per channel (at least 20 samples per 50 Hz cycle). | Must |
| FR-2 | The system shall calculate RMS voltage, RMS current, real power, apparent power, and power factor. | Must |
| FR-3 | The system shall accumulate energy in kWh and persist it across restarts. | Must |
| FR-4 | The system shall timestamp readings using NTP and buffer data when Wi-Fi is down. | Must |
| FR-5 | The system shall publish readings at a configurable interval (default one per minute) to a backend. | Must |
| FR-6 | The system shall store historical data in a time-series database. | Must |
| FR-7 | The system shall forecast energy consumption for the next hour and next day. | Must |
| FR-8 | The system shall detect anomalous consumption and generate an alert. | Must |
| FR-9 | The system shall identify wastage patterns (e.g., high idle or off-hours consumption) and report them. | Should |
| FR-10 | The dashboard shall show live values, historical trends, forecasts, and anomaly markers. | Should |
| FR-11 | The system shall estimate cost using a user-configurable tariff. | Should |
| FR-12 | The system shall support a calibration routine for voltage and current scaling factors. | Should |
| FR-13 | The system shall send notifications via Telegram, email, or push. | Could |
| FR-14 | The system shall support OTA firmware updates. | Could |

---

## 8. Machine Learning Requirements

### 8.1 Forecasting
- **Goal:** predict consumption (kWh) for the next hour and next day.
- **Candidate models:** baseline (moving average / seasonal naive), linear regression, Random Forest or Gradient Boosting on lag and calendar features, ARIMA/SARIMA, Prophet, and LSTM.
- **Features:** past consumption (lags), hour of day, day of week, weekend/holiday flag, rolling averages, and optionally temperature.
- **Rule:** every ML model must be compared against the simple baseline to show it adds value.

### 8.2 Anomaly Detection
- **Goal:** flag unusual patterns such as sudden spikes, unexpected loads at night, or abnormal power factor.
- **Candidate methods:** Z-score or rolling statistics, Isolation Forest, One-Class SVM, autoencoder, and forecast-residual thresholds.
- **Edge option:** a lightweight check on the ESP32, with deeper analysis on the backend.

### 8.3 Wastage Detection
- Rule-and-ML based identification of:
  - Standby or idle load during unoccupied hours
  - Loads running longer than usual
  - Consumption above the user's typical baseline for the same time of day
- Output as a ranked list with an estimated energy and cost impact.

### 8.4 Data
- Collect at least 2-4 weeks of data to capture daily and weekly cycles; more is better.
- If real data is limited, use public datasets (e.g., UCI Household Electric Power Consumption) for initial training and validation, clearly marked as such.
- Use time-based train/validation/test splits (never random shuffling) to avoid leakage.
- Inject known anomalies (e.g., connect an extra load) to evaluate detection.

### 8.5 Performance Targets

| Metric | Target |
|--------|--------|
| Measurement accuracy (power, energy) | Within 5% of a reference meter |
| Next-hour forecast error (MAPE) | Below 15%, and better than the baseline |
| Next-day forecast error (MAPE) | Below 20%, and better than the baseline |
| Anomaly detection recall on injected anomalies | 90% or higher |
| False alarm rate | Below 5% |
| Alert latency | Under 1 minute from anomaly onset |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Accuracy | Calibrated against a reference meter before evaluation |
| Reliability | Continuous 24/7 operation with watchdog, Wi-Fi reconnection, and local buffering |
| Data integrity | No data loss during short network outages |
| Security | Authenticated MQTT/HTTP and encrypted transport (TLS) where possible |
| Privacy | User energy data stays under the user's control |
| Cost | Total BOM under INR 2,500 (excluding enclosure) |
| Usability | Calibration and setup achievable in under 30 minutes |
| Safety | Isolated sensing and enclosed wiring |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework or ESP-IDF; EmonLib or custom RMS code |
| Communication | MQTT (Mosquitto/HiveMQ) or HTTP REST |
| Database | InfluxDB, TimescaleDB, or SQLite |
| ML | Python, pandas, scikit-learn, statsmodels, TensorFlow/Keras |
| Backend | Node-RED, FastAPI, or Flask |
| Dashboard | Grafana, ThingsBoard, or a custom web app |
| Notifications | Telegram Bot API, email (SMTP) |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Hardware setup | Sensor circuits, safe enclosure, test load | Week 1 |
| 2. Measurement firmware | RMS, power, power factor, energy calculations | Week 2 |
| 3. Calibration | Readings validated against a reference meter | Week 2-3 |
| 4. Data pipeline | MQTT, database, and live dashboard | Week 3-4 |
| 5. Data collection | Several weeks of consumption data (start early and run in the background) | Weeks 3-7 |
| 6. Model development | Forecasting and anomaly models, baseline comparison | Weeks 5-7 |
| 7. Integration | Alerts, wastage report, and cost estimation | Week 7 |
| 8. Testing and documentation | Accuracy tests, injected-anomaly tests, report, demo | Week 8 |

---

## 12. Success Metrics

- Power and energy readings are within 5% of the reference meter.
- Forecast error is lower than the baseline model for both horizons.
- At least 90% of injected anomalies are detected, with under 5% false alarms.
- The system runs for 7 days continuously without manual intervention.
- Dashboard displays live data with under 5 seconds of delay.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Mains electrical hazard | Injury or equipment damage | Isolated sensors, enclosure, fuse, low-power test loads, supervised testing |
| ESP32 ADC non-linearity and noise | Inaccurate power readings | Use ADS1115, calibration curve, oversampling |
| ADC2 conflicts with Wi-Fi | Failed or noisy readings | Use ADC1 pins only |
| Voltage and current not sampled in sync | Wrong power factor and real power | Sample both channels in the same loop and calibrate phase |
| ACS712 noise at low currents | Poor accuracy | Prefer a CT sensor with a burden resistor |
| Too little data for forecasting | Weak models | Start collecting early; supplement with public datasets (clearly labelled) |
| Short history hides weekly patterns | Poor forecasts | Collect at least 2-4 weeks; use baseline comparison |
| Network outages | Data gaps | Local buffering and resend |

---

## 14. Future Enhancements

- Non-Intrusive Load Monitoring (NILM) to identify individual appliances from the aggregate signal.
- Multi-channel monitoring for several circuits or rooms.
- Automatic control of relays to switch off wasted loads.
- Solar generation and battery integration with net-metering analytics.
- Mobile app with push notifications and savings tips.
- On-device TinyML forecasting using a quantized model.
- Carbon footprint estimation from energy usage.

---

## 15. Assumptions and Constraints

- Monitoring is limited to a single-phase, low-to-moderate current circuit.
- A stable Wi-Fi network is available for the dashboard and cloud services.
- Forecasting models are trained and run on a PC or backend; the ESP32 handles measurement and light anomaly checks.
- The system is intended for awareness and analytics, not billing.

---

## 16. References

- UCI Machine Learning Repository: Individual Household Electric Power Consumption dataset
- ESP32 Technical Reference Manual
- EmonLib / OpenEnergyMonitor documentation
- ZMPT101B and SCT-013 sensor datasheets
- Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*
