# Product Requirements Document (PRD)

## Intelligent Plant Disease and Stress Detection

**Domain:** Embedded Systems + Machine Learning (TinyML / Edge AI) + IoT
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a smart plant monitoring system that collects soil and environmental data (soil moisture, temperature, humidity, light) and uses machine learning to predict plant stress, dehydration, and unsuitable growing conditions. An optional camera module adds image-based analysis of leaves for visible disease symptoms.

### 1.2 Problem Statement
Plant stress is usually noticed only after visible damage appears: wilting, yellowing, or spotting. By then, yield or plant health is already affected. Small farmers, gardeners, greenhouse operators, and students lack affordable tools that warn them early about dehydration, poor light, heat or humidity stress, and conditions that favour disease. Commercial agri-sensing solutions are expensive and are rarely designed for small-scale use.

### 1.3 Proposed Solution
An ESP32-based node placed near the plant measures soil moisture, air temperature, humidity, and light intensity at regular intervals. A trained ML model classifies the plant's condition (e.g., Healthy, Water Stress, Heat Stress, Low Light, High Disease Risk) and generates alerts and recommendations. Optionally, an ESP32-CAM captures leaf images and a lightweight CNN flags visible disease symptoms. Data and results are shown on a dashboard.

### 1.4 Scope Clarification: "Disease Detection"
Environmental sensors cannot directly detect a disease. They can detect stress conditions and **disease-favourable conditions** (for example, prolonged high humidity with warm temperatures, which favours fungal infections). Confirming actual disease requires image-based analysis, which is why the camera module is an optional but important component. The PRD treats these as two layers:

1. **Sensor layer (core):** stress and risk prediction from environmental data.
2. **Vision layer (optional):** visible disease classification from leaf images.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Continuously monitor soil moisture, temperature, humidity, and light for a plant or plot.
- Classify plant condition into stress categories using ML.
- Predict dehydration before visible wilting (e.g., expected time until soil moisture drops below a threshold).
- Flag unsuitable growing conditions for the selected plant type.
- Alert the user and provide simple recommendations (water, shade, ventilate, move to light).
- Optionally detect visible leaf disease from camera images.
- Keep core hardware cost low (target under INR 2,500 excluding the camera module).

### 2.2 Non-Goals
- Laboratory-grade disease diagnosis or pathogen identification.
- Automatic pesticide or fertiliser recommendations.
- Large-scale field mapping with drones in v1.0.
- Automatic irrigation control in v1.0 (listed as a future enhancement).

---

## 3. Target Users

| User | Need |
|------|------|
| Home gardeners | Know when and why a plant is struggling |
| Small farmers / nurseries | Low-cost early warning for stress and disease risk |
| Greenhouse operators | Continuous monitoring of microclimate |
| Students / researchers | A complete IoT + ML agriculture project |

---

## 4. Use Cases

1. **Live monitoring:** The user opens the dashboard to view soil moisture, temperature, humidity, and light, along with the plant's current condition.
2. **Dehydration warning:** The system predicts that the soil will become too dry soon and notifies the user before the plant wilts.
3. **Unsuitable conditions alert:** The system flags excessive heat, low light, or prolonged high humidity for the selected plant profile.
4. **Disease risk alert:** The system warns that current conditions favour fungal disease.
5. **Leaf image check (optional):** The camera captures a leaf image and the model reports a suspected disease category with a confidence score.
6. **Trend review:** The user reviews how conditions changed over days or weeks.

---

## 5. System Architecture

```
  Plant / soil environment
   |        |         |          |
 +-v----+ +-v------+ +v-------+ +v------+
 | Soil | | Temp   | | Humid- | | Light |
 | moist| | sensor | |  ity   | | sensor|
 +--+---+ +---+----+ +---+----+ +---+---+
    |         |          |          |
    +---------+----+-----+----------+
                   |
            +------v------+          +----------------+
            |    ESP32    |<---------| ESP32-CAM      |
            | - Sampling  |  (opt.)  | (leaf images)  |
            | - Features  |          +----------------+
            | - ML model  |
            | - Alerts    |
            +------+------+
                   |
          Wi-Fi (MQTT / HTTP)
                   |
            +------v-------+
            | Backend /    |
            | Dashboard    |
            +--------------+
```

### 5.1 Data Flow
1. Sensors are sampled at a fixed interval (e.g., every 1-5 minutes) and averaged to reduce noise.
2. Features are computed, including current values, rolling averages, and rates of change.
3. The ML model classifies the plant condition and, where applicable, estimates time to dehydration.
4. Results are displayed locally (LED/OLED) and published to the dashboard.
5. If the optional camera is used, a leaf image is captured on demand or on schedule and classified by a vision model.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Controller, ML inference, Wi-Fi | Use ADC1 pins for analog sensors (ADC2 is unavailable while Wi-Fi is active) |
| Soil moisture sensor | Measure soil water content | **Capacitive** sensor recommended; resistive probes corrode quickly and drift |
| Temperature and humidity sensor | Air temperature and relative humidity | DHT22, or preferably SHT31 / BME280 for better accuracy and stability |
| Light sensor | Measure light intensity | BH1750 (digital, lux output) is preferred over an LDR, which is hard to calibrate |
| Optional: ESP32-CAM | Leaf image capture | Needs good, consistent lighting and a fixed distance for useful images |
| Power supply | Continuous or battery/solar | Deep sleep between readings for battery operation |
| Enclosure | Protect electronics | Weather-resistant housing; keep sensor probes exposed appropriately |
| Optional: soil temperature probe | Root-zone temperature | DS18B20 waterproof probe |

### 6.1 Deployment Notes
- Place the soil sensor at root depth, with consistent insertion depth and firm soil contact.
- Keep the temperature and humidity sensor shaded and ventilated, away from soil and direct sun.
- Protect the electronics from water and condensation; seal the cable entries.

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall read soil moisture, temperature, humidity, and light at a configurable interval. | Must |
| FR-2 | The system shall average multiple samples per reading to reduce noise. | Must |
| FR-3 | The system shall convert raw soil moisture values to a calibrated percentage using dry and wet calibration points. | Must |
| FR-4 | The system shall classify the plant condition (Healthy, Water Stress, Heat Stress, Low Light, High Disease Risk) using an ML model. | Must |
| FR-5 | The system shall support plant profiles with the ideal ranges for each plant type. | Must |
| FR-6 | The system shall publish readings and predictions to a dashboard over Wi-Fi. | Must |
| FR-7 | The system shall raise an alert when a stress condition persists for a configurable duration. | Must |
| FR-8 | The system shall predict time until soil moisture reaches a critical level. | Should |
| FR-9 | The dashboard shall show live data, historical trends, and plant condition. | Should |
| FR-10 | The system shall provide simple recommendations with each alert. | Should |
| FR-11 | The system shall support a data-collection mode that logs labelled readings. | Should |
| FR-12 | The system shall capture leaf images and classify visible disease symptoms (optional camera). | Could |
| FR-13 | The system shall operate on battery with deep-sleep duty cycling. | Could |
| FR-14 | The system shall send notifications via Telegram, email, or push. | Could |

---

## 8. Machine Learning Requirements

### 8.1 Layer 1: Sensor-Based Stress Classification
- **Task:** classify plant condition from environmental features.
- **Features:** soil moisture, temperature, humidity, light intensity, rolling averages, rate of change of soil moisture, time of day, vapour pressure deficit (VPD, derived from temperature and humidity), and duration of high-humidity periods.
- **Candidate models:** decision tree, Random Forest, gradient boosting, or a small neural network. A simple rule-based baseline (threshold ranges per plant profile) must be built first and used for comparison.
- **Deployment:** on-device using TensorFlow Lite Micro, Edge Impulse, or an exported tree/forest in C++.

### 8.2 Dehydration Prediction
- **Task:** regression or time-series estimate of time until soil moisture falls below the plant's critical threshold.
- **Approach:** linear or regression models on recent drying rate, adjusted for temperature, humidity, and light.

### 8.3 Layer 2 (Optional): Image-Based Disease Detection
- **Task:** classify leaf images as healthy or one of several disease categories.
- **Approach:** transfer learning (e.g., MobileNetV2) on a public dataset such as PlantVillage, then fine-tune on images of the actual target plant captured with the ESP32-CAM.
- **Deployment options:** quantized model on the ESP32-CAM (small input size, e.g., 96x96), or images sent to a PC/cloud for inference.
- **Known limitation:** models trained only on lab-style public images often perform much worse on real-world photos. Fine-tuning on real captured images is required.

### 8.4 Data and Labelling
- Labels for stress states do not come from sensors alone. They must come from **controlled experiments and observation**, for example:
  - **Water stress:** withhold watering for a set period and record the sensor data and visible symptoms.
  - **Low light:** place plants in shade versus full light.
  - **Heat stress:** place plants in a warmer location or enclosure.
  - **Healthy baseline:** well-watered plants in ideal conditions.
- Use fast-growing, hardy plants (e.g., mint, spinach, beans, tomato seedlings) so effects show within days.
- Log observations (photos, notes) with timestamps so labels can be assigned accurately.
- Use time-based train/validation/test splits, with test data from separate runs or separate plants.

### 8.5 Performance Targets

| Metric | Target |
|--------|--------|
| Stress classification accuracy | 85% or higher on held-out data, and better than the rule-based baseline |
| Dehydration warning lead time | At least several hours before visible wilting |
| False alarm rate | Below 10% |
| Image classification accuracy (optional) | 80% or higher on real captured test images of the target plant |
| Soil moisture calibration error | Within 5% of gravimetric or reference measurement |

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Reliability | Continuous operation with watchdog and Wi-Fi reconnection; local buffering during outages |
| Durability | Resists humidity, soil moisture, and splashing; corrosion-resistant sensors |
| Power | Mains-powered v1.0; low-power battery or solar operation as a goal |
| Accuracy | Sensors calibrated before data collection |
| Cost | Core BOM under INR 2,500 (excluding camera) |
| Usability | Setup and calibration achievable in under 20 minutes |
| Maintainability | Modular firmware; plant profiles configurable without reflashing, if possible |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework or ESP-IDF; FreeRTOS tasks |
| Sensor libraries | Adafruit SHT31 / BME280, BH1750 library |
| ML training | Python, scikit-learn, TensorFlow/Keras, or Edge Impulse |
| Deployment | TensorFlow Lite Micro / Edge Impulse / micromlgen |
| Communication | MQTT or HTTP REST |
| Database | InfluxDB or SQLite |
| Dashboard | Grafana, Node-RED, ThingsBoard, or a custom web app |
| Notifications | Telegram Bot API or email |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Hardware setup | Sensor wiring and basic readings | Week 1 |
| 2. Calibration | Soil moisture dry/wet calibration; sensor validation | Week 1-2 |
| 3. Data pipeline | MQTT, database, and live dashboard | Week 2-3 |
| 4. Controlled experiments | Stress scenarios run on real plants with logged labels (start early; plants need days to respond) | Weeks 3-6 |
| 5. Rule-based baseline | Threshold-based classifier per plant profile | Week 4 |
| 6. Model training | ML classifier and dehydration predictor compared to baseline | Weeks 5-6 |
| 7. Edge deployment and alerts | Model on ESP32 with alerts and recommendations | Week 7 |
| 8. Optional vision layer | ESP32-CAM capture and leaf disease classifier | Week 7-8 |
| 9. Testing and documentation | Evaluation, report, and demo | Week 8 |

---

## 12. Success Metrics

- Stress classification accuracy of at least 85% and better than the rule-based baseline.
- Dehydration warnings issued hours before visible wilting in test runs.
- System runs for 7 days continuously without manual intervention.
- Dashboard displays live data with under 5 seconds of delay.
- (Optional) Image classifier reaches at least 80% accuracy on real captured leaf images.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| No ground-truth labels for stress | Model cannot be trained or evaluated | Run controlled experiments and log observations; label by experiment condition |
| Plants respond slowly | Delays data collection | Start experiments early; use fast-responding plants |
| Resistive soil sensor corrosion and drift | Unreliable data | Use capacitive sensors; recalibrate periodically |
| Sensor readings vary with soil type and compaction | Poor transferability | Calibrate per soil; document the soil used |
| DHT22 inaccuracy | Noisy humidity data | Use SHT31/BME280; average readings |
| Sunlight and condensation damage electronics | Failures | Sealed enclosure, shaded sensor housing |
| Public-dataset images differ from real leaf photos | Poor real-world image accuracy | Fine-tune on real ESP32-CAM images |
| ESP32-CAM image quality and lighting variation | Unreliable vision results | Fixed distance, controlled lighting backdrop, image preprocessing |
| ADC2 conflicts with Wi-Fi | Failed analog readings | Use ADC1 pins only |
| Single-plant dataset | Overfitting to one plant | Test on multiple plants and separate runs |

---

## 14. Future Enhancements

- Automatic irrigation with a pump or solenoid valve driven by the model.
- Soil nutrient sensing (NPK, pH, EC).
- Multiple nodes with LoRa for large fields or greenhouses.
- Weather-forecast integration for smarter watering decisions.
- Mobile app with plant profiles and push notifications.
- Solar-powered, battery-operated outdoor node.
- On-device TinyML vision model for fully offline disease detection.
- Crop-specific growth-stage tracking and yield estimation.

---

## 15. Assumptions and Constraints

- Monitoring is per plant or small plot, not entire farms, in v1.0.
- Stress categories are limited to a small, defined set.
- Wi-Fi is available for the dashboard, but local alerts do not depend on it.
- Image-based analysis is optional and may run on a PC or cloud instead of the ESP32.
- Results indicate probable stress or risk and are not a confirmed diagnosis.

---

## 16. References

- PlantVillage dataset (leaf disease images)
- ESP32 and ESP32-CAM technical documentation
- TensorFlow Lite Micro and Edge Impulse documentation
- FAO guidance on crop water requirements
- SHT31, BME280, BH1750, and capacitive soil moisture sensor datasheets
