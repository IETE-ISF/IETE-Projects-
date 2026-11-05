# Product Requirements Document (PRD)

## Embedded Processor Performance Benchmarking Platform

**Domain:** Embedded Systems + Computer Architecture + Linux
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a platform that fairly compares an **Arduino (8-bit AVR, e.g., Uno/Nano)** and an **ESP32 (32-bit dual-core Xtensa)** in terms of processing speed, memory utilisation, interrupt latency, and power consumption under different workloads. The platform provides standardised benchmark firmware, a measurement setup, and a reporting tool.

### 1.2 Problem Statement
Choosing a microcontroller is often based on clock speed or price alone. A 16 MHz AVR and a 240 MHz ESP32 differ not just by clock but by word size, hardware floating-point support, memory size, peripherals, and power behaviour. Published numbers are rarely comparable because of different compilers, optimisation levels, and test conditions. Students need a **repeatable, fair, and well-documented** method to compare processors and understand the architectural reasons for the differences.

### 1.3 Proposed Solution
A benchmark suite that runs identical algorithms on both boards, measures execution time, memory footprint, interrupt response, and current draw, and presents the results on an OLED and as exported data. The platform controls for fairness (same algorithms, documented compiler flags, repeated runs, normalised metrics) and explains results using architecture (8-bit vs 32-bit, FPU, clock, memory).

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Compare Arduino and ESP32 on processing speed using a defined set of workloads.
- Measure memory utilisation (flash, static RAM, stack, and heap) for each workload.
- Measure interrupt latency and jitter using external instruments.
- Measure power and energy consumption under idle, active, and sleep conditions.
- Report normalised metrics: performance per MHz, energy per task, and performance per watt.
- Present results on an OLED and in exported CSV and charts.
- Keep hardware cost low (target under INR 2,500, excluding the Arduino and ESP32 boards).

### 2.2 Non-Goals
- Replacing industry benchmarks (CoreMark, EEMBC) or claiming standard-compliant scores (a CoreMark-style workload may be included, but results are not official).
- Comparing every Arduino board; the baseline is one AVR board (Uno or Nano), with others as optional.
- Wireless performance (Wi-Fi/Bluetooth) benchmarking beyond its effect on power in v1.0.
- Chip-level (bare die) power measurement.

---

## 3. Target Users

| User | Need |
|------|------|
| Students | Understand the practical difference between 8-bit and 32-bit MCUs |
| Hobbyists and makers | Pick the right board for a project based on evidence |
| Educators | A reusable lab on processor architecture and benchmarking |

---

## 4. Use Cases

1. **Speed comparison:** The user runs the same set of algorithms on both boards and compares execution times.
2. **Memory comparison:** The user sees how much flash and RAM each benchmark needs, and which benchmarks do not fit on the Arduino.
3. **Interrupt latency test:** A pulse generator triggers an interrupt and the response delay is measured.
4. **Power profiling:** The user measures current in idle, active, and sleep modes, then computes energy per task.
5. **Report:** The platform generates a comparison table and charts.

---

## 5. System Architecture

```
          Test signal source (generator / 3rd MCU)
                    |  (level-shifted for ESP32)
        +-----------+-----------+
        |                       |
 +------v-------+       +-------v------+
 | Arduino (DUT)|       | ESP32 (DUT)  |
 | benchmark fw |       | benchmark fw |
 +------+-------+       +-------+------+
        |  Serial/I2C            |  Serial/I2C
        |                        |
   +----v----+              +----v----+
   |  OLED   |              |  OLED   |   (separate displays, or one shared display)
   +---------+              +---------+

 Supply ---[ current sensor ]---> each DUT   (power measurement)

 Logic analyser / scope: measures interrupt latency and GPIO timing
 Laptop: collects CSV results over serial, produces tables and charts
```

### 5.1 Measurement Methods

| Metric | Method |
|--------|--------|
| Execution time | Run the workload many iterations; time with a hardware timer (Arduino `micros()` has 4 µs resolution on a 16 MHz AVR, so use enough iterations or a timer-based method; ESP32 uses `esp_timer` or the CPU cycle counter) |
| Cross-check of time | Toggle a GPIO at the start and end of the workload and measure the pulse width with a logic analyser |
| Memory | Compile-time flash and static RAM from the build report; runtime free RAM, minimum free heap, and stack usage measured with standard techniques |
| Interrupt latency | External pulse to an interrupt pin; the ISR toggles an output pin; the delay between the two edges is measured with a logic analyser or oscilloscope |
| Power and energy | Current sensor in series with the supply, sampled during each workload; energy = integral of voltage × current over the task duration |

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| Arduino Uno or Nano (ATmega328P, 16 MHz, 2 KB SRAM, 32 KB flash) | Baseline 8-bit platform | Record the exact board and clone type |
| ESP32 DevKit (dual-core, up to 240 MHz, about 520 KB SRAM) | 32-bit comparison platform | Record the clock, flash, and Wi-Fi/Bluetooth state during tests |
| OLED display (SSD1306, I2C) | Show results on each device | Separate displays avoid cross-influence |
| Current sensor | Power measurement | **INA219 or INA226 recommended**; an ACS712 has poor resolution at the tens of mA levels typical of these boards |
| Logic analyser or oscilloscope | Interrupt latency and GPIO timing validation | A basic 8-channel analyser is enough |
| Signal source (function generator or a third MCU) | Repeatable interrupt trigger | |
| Level shifter or resistor divider | Interface 5 V Arduino signals to 3.3 V ESP32 | **The ESP32 GPIO is not 5 V tolerant** |
| Stable bench or USB power supply | Controlled supply voltage | Use the same supply voltage for both boards where possible |
| Laptop | Result collection and charting | Python with pandas and matplotlib |

### 6.1 Measurement Cautions
- Development boards include USB-serial chips, regulators, and LEDs that add to the measured current; document that results are **board-level**, not chip-level.
- Disable or document Wi-Fi/Bluetooth state on the ESP32, since the radio dominates power when on.
- The current sensor's sampling rate and averaging affect the capture of short current peaks (for example, Wi-Fi bursts); document the settings.

---

## 7. Benchmark Workloads

| ID | Workload | What it exercises |
|----|----------|-------------------|
| W1 | Integer arithmetic loop (add, multiply, divide) | Core ALU speed; 8-bit versus 32-bit |
| W2 | Floating-point operations (multiply, add, sqrt, sin) | Software floating point (AVR) versus FPU (ESP32) |
| W3 | Matrix multiplication (e.g., 8x8 and 16x16, integer and float) | Memory access and arithmetic; may not fit on the Arduino at larger sizes |
| W4 | FFT (e.g., 64 to 256 points) | DSP-style workload with memory demands |
| W5 | CRC32 and checksum over a buffer | Bit manipulation and memory throughput |
| W6 | Sorting (e.g., bubble and quick sort on arrays) | Branching and memory access |
| W7 | AES-128 encryption (software on both, and ESP32 hardware accelerated) | Compute-heavy crypto, and the effect of hardware acceleration |
| W8 | String and number formatting | Library and memory overhead |
| W9 | Memory copy (memcpy) bandwidth | Memory throughput |
| W10 | GPIO toggle speed (library call versus direct register access) | Peripheral access speed |
| W11 | ADC read speed and I2C transfer throughput | Peripheral throughput |
| W12 | Optional: CoreMark-style workload | Standard-style comparison (not an official score) |

All workloads use the **same source algorithm** on both platforms, fixed input data, and a checksum of the output to ensure that the compiler did not optimise the work away and that both boards computed the same result.

---

## 8. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The platform shall run the defined workloads on both Arduino and ESP32 from a common source where possible. | Must |
| FR-2 | The platform shall measure execution time per workload, with enough iterations for the timer resolution, and report the mean, minimum, maximum, and standard deviation over repeated runs. | Must |
| FR-3 | The platform shall verify correctness with an output checksum per workload. | Must |
| FR-4 | The platform shall report flash usage, static RAM usage, and peak runtime stack/heap usage per workload. | Must |
| FR-5 | The platform shall measure interrupt latency and jitter using an external trigger and an external measurement instrument. | Must |
| FR-6 | The platform shall measure supply current and compute power and energy per workload for each board. | Must |
| FR-7 | The platform shall measure power in idle, active (running a workload), and low-power/sleep modes. | Should |
| FR-8 | The platform shall show the current workload, time, and results on the OLED. | Should |
| FR-9 | The platform shall output results as CSV over serial for offline analysis. | Must |
| FR-10 | The platform shall compute normalised metrics: time per MHz (cycles per operation), energy per task, and performance per watt. | Should |
| FR-11 | The platform shall test the ESP32 at multiple CPU frequencies (e.g., 80, 160, 240 MHz) and in single-core and dual-core configurations. | Should |
| FR-12 | The platform shall record test conditions (board, clock, compiler version, optimisation flags, supply voltage, temperature, and radio state) with every result set. | Must |
| FR-13 | The platform shall generate a comparison report with tables and charts. | Should |
| FR-14 | The platform shall identify workloads that do not fit in the memory of a platform and report them as "does not fit". | Must |
| FR-15 | The platform shall include an optional additional board (e.g., Arduino Mega, Pico, or STM32) for extension. | Could |

---

## 9. Fairness and Methodology Requirements

- **Same algorithm, same data, same output:** verified by checksums.
- **Same optimisation level where possible:** the Arduino toolchain defaults to size optimisation (-Os) while the ESP32 toolchain's default differs; run both at the same level (e.g., -O2) and also at the default settings, and report both.
- **Warm-up and repetition:** discard the first run, and repeat each measurement multiple times (e.g., at least 10 runs).
- **Prevent compiler elimination:** use volatile results or output checksums.
- **Stable conditions:** same supply voltage, comparable room temperature, no radio activity unless being tested, and no serial printing inside timed regions.
- **Separate timing from power measurement:** the instrumentation used for power should not alter timing runs.
- **Normalisation:** report both absolute results and per-MHz results, and discuss the effect of word size, FPU, memory, and clock.
- **Document limits:** note that the results apply to the specific boards, toolchains, and settings tested.

---

## 10. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Repeatability | Repeated runs vary by less than 2% for deterministic workloads (aside from the timer resolution) |
| Accuracy | Time measurements are cross-checked against the external GPIO measurement within the measurement uncertainty |
| Usability | A full benchmark run on each board takes under 10 minutes; results are available without a laptop on the OLED |
| Maintainability | A common benchmark library with small platform-specific adaptation layers |
| Safety | Level-shifting is used wherever 5 V signals reach the ESP32 |
| Cost | Total BOM under INR 2,500 (excluding the two boards) |

---

## 11. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | Arduino framework for both boards (common source), or PlatformIO with two environments |
| Libraries | SSD1306 library, INA219/INA226 library, optional arduinoFFT and an AES library |
| Timing | `micros()` / hardware timers on the Arduino; `esp_timer` and the cycle counter on the ESP32 |
| Memory analysis | Compiler size reports (`avr-size`, `xtensa-esp32-elf-size`), free-RAM routines |
| Analysis | Python (pandas, matplotlib), PulseView or the logic analyser's software |
| Reporting | Jupyter notebook or a script that generates a Markdown/PDF report |

---

## 12. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Setup | Both boards, OLED, and a common project structure | Week 1 |
| 2. Benchmark library | Workloads W1 to W6 with checksums and timing | Week 2 |
| 3. Memory measurement | Flash, static RAM, stack, and heap measurement | Week 3 |
| 4. Interrupt latency setup | Trigger source, level shifting, and logic-analyser measurement | Week 4 |
| 5. Power measurement | Current sensor integration, idle, active, and sleep profiles | Week 5 |
| 6. Remaining workloads | W7 to W11, including ESP32 hardware AES comparison | Week 6 |
| 7. Analysis and reporting | Normalised metrics, charts, and the comparison report | Week 7 |
| 8. Documentation and demo | Final report, methodology notes, and presentation | Week 8 |

---

## 13. Success Metrics

- Both boards produce identical checksums for every workload that fits on both.
- Time measurements from software and from the external instrument agree within the measurement uncertainty.
- Repeat-run variation is below 2% for the deterministic workloads.
- The interrupt latency distribution (minimum, average, maximum, and jitter) is reported for both boards.
- Energy per task is reported for every workload on both boards.
- The report explains the main speed, power, and memory differences using architectural reasoning (word size, FPU, clock, memory, hardware accelerators).

---

## 14. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Unfair comparison due to different compiler flags or algorithm implementations | Misleading conclusions | Same source and flags, checksums, and documented settings |
| `micros()` resolution (4 µs on the AVR) too coarse for short workloads | Inaccurate timing | Use many iterations, a hardware timer, and an external cross-check |
| Compiler optimises away the benchmark | Meaningless results | Use volatile results and output checksums |
| 5 V Arduino signals damage the 3.3 V ESP32 | Hardware damage | Level shifters or dividers on all shared signals |
| Current sensor resolution or sampling rate is inadequate (e.g., ACS712) | Wrong power results | Use INA219/INA226; document the sampling settings; use averaging for steady loads |
| Board-level power hides the chip's behaviour | Misinterpretation | State that the results are board-level; document the board's peripherals |
| Wi-Fi/Bluetooth radio activity distorts timing and power | Inconsistent runs | Disable radios unless testing them; record the state |
| Workloads too large for the Arduino's 2 KB of RAM | Cannot compare | Use scaled-down sizes for the common comparison; report "does not fit" for larger sizes |
| ESP32 dual-core, cache, and background tasks add variability | Noisy results | Pin the benchmark task, repeat runs, and report the spread |
| Temperature and supply variation | Drift in results | Controlled conditions and repeated measurements |
| Clone boards differ from genuine boards | Results not generalisable | Record the exact board and chip identifiers |

---

## 15. Future Enhancements

- Add more platforms (Arduino Mega, Raspberry Pi Pico/RP2040, STM32, ESP32-S3/C3, ARM Cortex-M).
- Include a CoreMark-compatible port and compare against published scores.
- Power profiling with a high-rate current-measurement tool for radio bursts.
- Measure Wi-Fi/Bluetooth throughput and its energy cost.
- Battery life estimation tool from the power profiles.
- A web dashboard that lets users compare boards interactively.
- Automated test rig that runs all benchmarks without manual intervention.

---

## 16. Assumptions and Constraints

- Results apply to the specific boards, clock settings, toolchain versions, and conditions recorded.
- The Arduino baseline is an ATmega328P-class board.
- External measuring instruments (logic analyser or oscilloscope) are available for latency measurements.
- Benchmarks are for comparison and education, not for certification.

---

## 17. References

- ATmega328P and ESP32 datasheets and technical reference manuals
- ESP-IDF documentation: timers, CPU frequency, power management, and sleep modes
- EEMBC CoreMark documentation
- INA219 / INA226 datasheets
- Hennessy and Patterson, Computer Architecture: A Quantitative Approach (performance metrics and benchmarking)