# Product Requirements Document (PRD)

## Low-Cost Embedded Logic Analyser

**Domain:** Embedded Systems + Computer Architecture + Linux
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a low-cost, multi-channel **logic analyser** built around an ESP32. The system captures digital signals, measures timing, and decodes **UART, I2C, and SPI** communication, with waveforms and decoded data visualised on a laptop. An Arduino serves as a test-signal source and target device, so the analyser can be validated against signals with known timing.

### 1.2 Problem Statement
Debugging embedded communication problems (wrong baud rate, missing I2C acknowledgements, incorrect SPI mode, timing violations) is very hard without seeing the actual signals. Commercial logic analysers are affordable, but many students do not own one, and building one teaches how digital capture, sampling theory, triggering, buffering, and protocol decoding work. An ESP32 has fast GPIO, DMA-capable parallel I/O, and enough RAM to build a useful multi-megahertz capture device.

### 1.3 Proposed Solution
An ESP32 firmware that samples up to 8 digital channels at a configurable sample rate into RAM using hardware-assisted parallel capture (for example, I2S parallel input with DMA, which gives gapless sampling), supports triggers and pre-trigger capture, and sends the captured data to a laptop. The laptop application (either an existing viewer such as **PulseView/sigrok** through a compatible protocol, or a custom Python viewer) displays waveforms, measures timing, and decodes UART, I2C, and SPI. An Arduino generates known test signals and talks to real peripherals so that the decoders and timing accuracy can be verified.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Capture at least 8 digital channels at a configurable sample rate, with a target of at least 1 MHz on all channels (higher rates as a stretch goal, determined empirically).
- Provide edge and level triggers with pre-trigger buffering.
- Transfer captured data to the laptop and display waveforms.
- Decode UART, I2C, and SPI, showing bytes, addresses, acknowledgements, and errors.
- Measure frequency, period, pulse width, duty cycle, and bus timings using cursors.
- Verify measurement accuracy against known signals from the Arduino.
- Export captures in standard formats (CSV and VCD).
- Keep hardware cost low (target under INR 1,000 beyond the ESP32 and Arduino boards).

### 2.2 Non-Goals
- Analogue or mixed-signal capture, or oscilloscope functions.
- Matching the performance of commercial analysers (e.g., 24 MHz+ sampling, 16+ channels, or protocol analysis at high speeds).
- Measuring 5 V or higher-voltage signals without external level shifting.
- Decoding every protocol (CAN, USB, 1-Wire, etc.) in v1.0.

---

## 3. Target Users

| User | Need |
|------|------|
| Students and makers | An affordable tool for debugging UART, I2C, and SPI |
| Embedded developers | A quick way to verify bus timing and protocol behaviour |
| Educators | A hands-on project that teaches sampling, triggering, and protocol decoding |

---

## 4. Use Cases

1. **Capture and view:** The user connects probes to a target, sets the sample rate and trigger, captures, and sees waveforms on the laptop.
2. **Decode UART:** The user captures a serial line and sees the baud rate, bytes, and framing or parity errors.
3. **Decode I2C:** The user captures SDA and SCL and sees the START/STOP conditions, addresses, read/write bit, ACK/NACK, and data.
4. **Decode SPI:** The user captures SCLK, MOSI, MISO, and CS, and sees the bytes for the selected SPI mode.
5. **Timing measurement:** The user measures the bus clock frequency, setup and hold, pulse widths, and response delays.
6. **Calibration check:** The user captures known Arduino signals to verify the analyser's timing accuracy.
7. **Export:** The user saves the capture for later analysis in other tools.

---

## 5. System Architecture

```
  Target / device under test                      Laptop
 +------------------------------+      +-------------------------------+
 | Arduino (signal source)      |      |  Viewer application           |
 |  - UART TX                   |      |   - Waveform display          |
 |  - I2C master + peripheral   |      |   - Cursors / measurements    |
 |  - SPI master + peripheral   |      |   - UART / I2C / SPI decoders |
 |  - Reference square waves    |      |   - Export (CSV / VCD)        |
 +--------------+---------------+      +---------------^---------------+
                | signals (level-shifted to 3.3 V)     | USB serial / Wi-Fi
         +------v--------------------------------------+---------+
         |                       ESP32                            |
         |  Input conditioning -> GPIO sampling (I2S parallel     |
         |  input + DMA) -> RAM buffer -> trigger logic ->        |
         |  optional compression (RLE) -> transmit                |
         +--------------------------------------------------------+
```

### 5.1 Capture Method Options

| Method | Description | Use |
|--------|-------------|-----|
| **I2S parallel input with DMA** | The I2S peripheral reads up to 8 or 16 GPIO pins in parallel at a fixed clock into DMA buffers, giving continuous, evenly spaced samples at MHz rates | Primary method for multi-channel capture |
| Timer-based GPIO polling | Read the GPIO input register in a timed loop | Simple fallback; limited to lower rates (hundreds of kHz) with more jitter |
| RMT peripheral | Records pulse durations for a single channel with hardware timing | Useful for single-channel timing and IR-style signals |

The achievable sample rate, number of channels, and buffer depth must be **measured and documented**, not assumed.

### 5.2 Data Flow
1. The user sets the sample rate, channels, buffer depth, and trigger from the laptop.
2. The ESP32 starts continuous capture into a circular buffer so that pre-trigger samples are available.
3. When the trigger condition is met, the ESP32 keeps capturing until the post-trigger depth is reached.
4. The buffer is transmitted to the laptop (optionally compressed).
5. The laptop displays waveforms, runs decoders, and offers measurements and export.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Capture device | Choose 8 contiguous-capable GPIO pins that suit the parallel-capture peripheral; consider a board with PSRAM for deeper buffers |
| Arduino Uno/Nano | Test-signal generator and target | Provides UART, I2C, SPI, and reference square waves; limited RAM and speed, so it is a source of signals, not the capture engine |
| Test peripherals (e.g., SSD1306 OLED or MPU6050 over I2C, an SPI device such as a MAX7219, MCP3008, or SD card module) | Real bus traffic | Gives realistic transactions to decode |
| Level shifter or resistor dividers and series resistors | Protect ESP32 inputs from 5 V Arduino signals | **ESP32 GPIO is not 5 V tolerant** |
| Probe leads, test clips, and a common ground wire | Connections | Keep leads short and add ground returns for fast signals |
| Laptop | Viewing and decoding | Python app or PulseView |
| Optional: reference commercial analyser or oscilloscope | Validate accuracy | Useful for the calibration test |

### 6.1 Electrical Design Notes
- Logic thresholds: the ESP32 input expects 3.3 V logic. 5 V signals must be divided or shifted.
- Connect grounds between the analyser, the Arduino, and the target before connecting signal lines.
- Use a small series resistor (e.g., 100 Ω to 1 kΩ) on each input for protection, considering the effect on bandwidth.
- Long probe wires degrade fast edges; keep them short for higher sample rates.

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The analyser shall capture at least 8 digital channels simultaneously. | Must |
| FR-2 | The analyser shall support selectable sample rates (e.g., 100 kHz up to the maximum achieved) with a documented maximum for 8 channels. | Must |
| FR-3 | The analyser shall support rising-edge, falling-edge, and level triggers on a selectable channel. | Must |
| FR-4 | The analyser shall support pre-trigger capture (a configurable percentage of the buffer). | Must |
| FR-5 | The analyser shall transfer the capture to the laptop reliably (checksum or length validation) over USB serial, with Wi-Fi as an optional alternative. | Must |
| FR-6 | The viewer shall display waveforms for all channels with zoom, scroll, and time cursors. | Must |
| FR-7 | The viewer shall measure frequency, period, pulse width, and duty cycle between cursors. | Must |
| FR-8 | The viewer shall decode UART (configurable baud rate, data bits, parity, stop bits) and show framing and parity errors. | Must |
| FR-9 | The viewer shall decode I2C (START, STOP, address, R/W, ACK/NACK, data bytes, repeated START). | Must |
| FR-10 | The viewer shall decode SPI (CPOL/CPHA modes 0 to 3, chip-select handling, bit order, and MOSI/MISO bytes). | Must |
| FR-11 | The viewer shall provide automatic baud-rate estimation for UART. | Should |
| FR-12 | The analyser shall export captures as CSV and VCD (viewable in PulseView or GTKWave). | Should |
| FR-13 | The analyser shall support run-length encoding or another compression to extend the effective capture length for sparse signals. | Should |
| FR-14 | The analyser shall report buffer overflow, dropped samples, or sampling-clock problems rather than silently producing wrong data. | Must |
| FR-15 | The analyser shall be compatible with the SUMP/OLS protocol so it can be used from PulseView/sigrok. | Could |
| FR-16 | The viewer shall support saving and loading captures and decoder settings. | Could |
| FR-17 | The analyser shall provide continuous (streaming) capture mode for lower sample rates. | Could |

---

## 8. Signal-Source and Test Plan (Arduino Role)

| Test signal | How the Arduino generates it | What it verifies |
|-------------|------------------------------|------------------|
| Reference square waves (e.g., 1 kHz, 10 kHz, 100 kHz) | Timer output (hardware PWM/CTC) | Frequency and timing accuracy |
| Known pulse patterns (e.g., 1 ms and 100 µs pulses) | Timer-based or `delayMicroseconds` | Pulse-width and trigger accuracy |
| UART at several baud rates (9600, 115200, and others) with different formats (8N1, 8E1, 7N2) | Hardware serial or SoftwareSerial | UART decoder, baud estimation, and error flagging |
| I2C transactions at 100 kHz and 400 kHz (read and write, multiple devices, a deliberate NACK to a non-existent address) | `Wire` library with an OLED or sensor | I2C decoder, ACK/NACK detection |
| SPI transactions in modes 0 to 3 at several clock speeds | `SPI` library with a real peripheral | SPI decoder and mode handling |
| Deliberate protocol errors (wrong parity, incorrect baud, missing STOP) | Custom code | Error detection |

The analyser's measured values are compared with the **known programmed values**, and the error is reported (target: within one or two sample periods).

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Accuracy | Timing error no greater than about 2 sample periods plus the reference-clock tolerance, verified with reference signals |
| Reliability | No silent data loss; overflow conditions are reported |
| Performance | Transfer of a full buffer to the laptop in a reasonable time (e.g., under 10 seconds for the maximum buffer over USB serial at a high baud rate) |
| Usability | Setup and first capture in under 10 minutes; clear indication of the channel-to-pin mapping |
| Electrical safety | Input protection and documented voltage limits (3.3 V logic) |
| Maintainability | Modular firmware (capture, trigger, transport) and a decoder library separated from the GUI |
| Cost | Total BOM under INR 1,000 beyond the two boards |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| ESP32 firmware | ESP-IDF (preferred for I2S parallel mode with DMA) or Arduino-ESP32 with low-level driver access |
| Transport | USB serial at a high baud rate, or Wi-Fi (TCP/WebSocket) |
| Arduino firmware | Arduino IDE/PlatformIO: signal generators and bus masters |
| Viewer (option A) | PulseView/sigrok with SUMP-compatible firmware and the built-in UART/I2C/SPI decoders |
| Viewer (option B) | Python (PyQtGraph or Plotly/Dash, NumPy, pandas) with custom decoders |
| Export | CSV and VCD; GTKWave for viewing |
| Testing | Python unit tests for decoders using synthetic waveforms |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Setup and signal source | Arduino test-signal firmware; level-shifting and wiring | Week 1 |
| 2. Basic capture | GPIO sampling at a low rate; transfer to the laptop; simple plot | Week 2 |
| 3. High-speed capture | I2S parallel capture with DMA; measured maximum sample rate; buffer handling | Weeks 3-4 |
| 4. Triggering | Edge and level triggers with a pre-trigger buffer | Week 4 |
| 5. Viewer | Waveform display, zoom, cursors, and measurements | Week 5 |
| 6. Protocol decoders | UART, I2C, and SPI decoders with unit tests | Weeks 5-6 |
| 7. Accuracy validation | Calibration against Arduino reference signals; error analysis | Week 7 |
| 8. Export and polish | CSV/VCD export, optional SUMP compatibility, documentation, and demo | Week 8 |

---

## 12. Success Metrics

- Captures 8 channels at 1 MHz or higher with no dropped samples (the achieved maximum is documented).
- Timing measurements of reference signals are within two sample periods of the programmed values.
- UART, I2C, and SPI decoders correctly decode at least 99% of the bytes in the test captures, and correctly flag the deliberately injected errors.
- Trigger and pre-trigger capture works reliably on the test signals.
- Captures can be exported and opened in PulseView or GTKWave.
- A comparison against a reference instrument (if available) is documented.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Sample rate too low relative to the signal | Missed edges and wrong decoding | Use a sample rate at least 4 times (preferably 10 times) the signal frequency; warn the user |
| ESP32 RAM limits capture depth | Short captures | Use RLE compression, PSRAM, or streaming for lower rates; document the limits |
| USB-serial throughput limits streaming | Dropped data | Capture to RAM first and then transfer; use a high baud rate or Wi-Fi |
| 5 V Arduino signals damage the ESP32 | Hardware damage | Level shifters or dividers on every input |
| GPIO pin constraints for parallel capture | Difficult wiring | Plan the pin mapping early with the documentation for the chosen peripheral |
| Noise, ringing, and long leads on fast signals | False edges | Short leads, ground returns, and series resistors; Schmitt-trigger buffers if needed |
| Arduino signals are limited in speed and accuracy (16 MHz, software timing) | Poor reference quality | Use hardware timers for reference signals; verify them with a reference instrument if available |
| Decoder bugs (I2C repeated START, clock stretching, SPI modes) | Wrong decoding | Unit tests on synthetic waveforms; compare with PulseView's decoders |
| Wi-Fi activity interfering with sampling | Jitter or gaps | Pin tasks, disable Wi-Fi during capture, or transfer after capture |
| Over-claiming performance | Misleading specification | Document the measured limits, conditions, and the logic-level thresholds |

---

## 14. Future Enhancements

- More protocol decoders (CAN, 1-Wire, I2S, and Modbus RTU).
- 16 channels and higher sample rates, using a faster MCU such as the ESP32-S3 (LCD/camera peripheral) or RP2040 with PIO.
- Hardware input buffering and adjustable logic thresholds.
- Wi-Fi live streaming with a browser-based viewer.
- Protocol-aware triggers (for example, trigger on an I2C address or UART byte).
- Simple analogue input channel for basic oscilloscope capability.
- Standalone mode with an on-board display and storage to an SD card.

---

## 15. Assumptions and Constraints

- The inputs are 3.3 V logic, with level shifting for 5 V sources.
- The achievable sample rate and channel count are determined empirically and reported.
- The Arduino is used as a signal source and target, not as the capture engine.
- The viewer runs on a laptop; the ESP32 is not required to display waveforms itself.

---

## 16. References

- ESP32 Technical Reference Manual: I2S (parallel/camera mode), GPIO, and RMT peripherals
- ESP-IDF documentation: I2S driver and DMA
- Sigrok / PulseView documentation and the SUMP (OLS) protocol description
- UART, I2C (NXP UM10204), and SPI protocol specifications
- Nyquist-Shannon sampling theorem and sampling guidance for logic analysers
- VCD (Value Change Dump) format description