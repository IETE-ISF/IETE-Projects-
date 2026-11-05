# Product Requirements Document (PRD)

## Real-Time Operating System Task Scheduler

**Domain:** Embedded Systems + Computer Architecture + Linux (RTOS)
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a real-time monitoring system built on **FreeRTOS** running on an ESP32. The system reads sensors, processes data, updates an OLED display, and handles events, while an **instrumentation layer** measures how the scheduler behaves: task priorities, execution times, response latency, jitter, and missed deadlines. The project's main deliverable is a set of measured, repeatable experiments that compare scheduling choices.

### 1.2 Problem Statement
Many embedded projects run everything in a single `loop()` and appear to work until sensors, displays, networking, and communication are added. Then timing becomes unpredictable: a button press is handled late, a display update delays a sensor reading, or a low-priority task blocks a high-priority one. Students often use an RTOS without ever measuring what it does. Understanding priorities, preemption, blocking, and latency requires measurement rather than assumption.

### 1.3 Proposed Solution
A multi-task FreeRTOS application (sensor acquisition, processing, display, logging, and an interrupt-driven event task) plus a measurement framework that records timing data using the CPU cycle counter, high-resolution timers, and external GPIO toggling observed on a logic analyser or oscilloscope. A set of controlled experiments changes one scheduling variable at a time (priorities, core assignment, tick rate, mutex type, system load) and reports the effect on latency, jitter, and deadline misses, with a super-loop (no RTOS) baseline for comparison.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Implement a real-time monitoring application with at least five FreeRTOS tasks of different priorities and periods.
- Measure per-task execution time, period jitter, response latency, CPU utilisation, and deadline-miss rate.
- Measure interrupt-to-task response latency.
- Compare scheduling configurations and report quantitative differences.
- Demonstrate priority inversion and its fix (priority inheritance).
- Compare RTOS-based behaviour against a bare-metal super-loop baseline.
- Display live statistics on the OLED and stream detailed data over serial for analysis.
- Keep hardware cost low (target under INR 1,500).

### 2.2 Non-Goals
- Hard real-time certification or formal schedulability proofs for safety-critical use.
- Porting FreeRTOS or writing a custom kernel.
- Benchmarking other RTOSes in v1.0 (listed as a future enhancement).
- Guaranteeing deterministic timing while Wi-Fi is under heavy load (this is measured and reported, not promised).

---

## 3. Target Users

| User | Need |
|------|------|
| Embedded systems students | Hands-on understanding of RTOS scheduling through measurement |
| Firmware developers | Evidence for choosing priorities, core assignment, and synchronisation primitives |
| Educators | A reusable lab setup demonstrating real-time concepts |

---

## 4. Use Cases

1. **Live monitoring:** Sensor values and task statistics are shown on the OLED while the system runs.
2. **Priority experiment:** The user changes task priorities and observes the effect on latency and deadline misses.
3. **Load experiment:** The user adds CPU-hogging tasks or Wi-Fi traffic and measures the degradation of the high-priority tasks.
4. **Interrupt latency measurement:** A button or signal triggers an ISR that wakes a task; the delay is measured on a logic analyser.
5. **Priority inversion demonstration:** The system shows a high-priority task blocked by a medium-priority task, then fixes it with a mutex that uses priority inheritance.
6. **Report generation:** Logged data is exported to CSV and analysed in Python to produce tables and plots.

---

## 5. System Architecture

```
                      ESP32 (FreeRTOS)
 +---------------------------------------------------------------+
 |  ISR (GPIO / timer)  --notify-->  EventTask   (highest prio)  |
 |                                                               |
 |  SensorTask   (periodic, e.g. 10 ms)  --queue-->              |
 |  ProcessTask  (filtering / computation) --queue-->            |
 |  DisplayTask  (OLED refresh, e.g. 100 ms, low prio)           |
 |  LoggerTask   (serial / buffer flush, lowest prio)            |
 |  LoadTask(s)  (optional CPU hogs for experiments)             |
 |                                                               |
 |  Instrumentation: timestamps, run-time stats, GPIO markers    |
 +---------------------------+-----------------------------------+
                             |
       +---------------------+---------------------+
       |                     |                     |
   Sensors (I2C/ADC)     OLED (I2C)     Logic analyser / scope (GPIO markers)
                                                |
                                         Laptop: CSV + Python analysis
```

### 5.1 Example Task Set (to be tuned during development)

| Task | Type | Period | Priority (example) | Purpose |
|------|------|--------|--------------------|---------|
| EventTask | Event-driven (ISR notification) | n/a | Highest | Fast response to an external event |
| SensorTask | Periodic | 10 ms | High | Read sensors, timestamp samples |
| ProcessTask | Periodic / queue-driven | 20 ms | Medium | Filter and compute |
| DisplayTask | Periodic | 100 ms | Low | Update the OLED |
| LoggerTask | Queue-driven | n/a | Lowest | Output log data |
| LoadTask | Optional | n/a | Configurable | Create controlled CPU load |

### 5.2 Measurement Approach
- **Software timestamps:** CPU cycle counter (e.g., `esp_cpu_get_cycle_count` / `xthal_get_ccount`, depending on the IDF version) or `esp_timer_get_time` for microsecond timing.
- **External timing:** each task and ISR toggles a dedicated GPIO pin at start and end; a logic analyser or oscilloscope measures latency and jitter independently of the software, which avoids the observer effect of printing.
- **Run-time statistics:** `vTaskGetRunTimeStats` and `uxTaskGetStackHighWaterMark` for CPU share and stack usage (requires enabling run-time stats in the configuration).
- **Buffered logging:** measurements are stored in RAM buffers and dumped after the run; no serial printing inside timing-critical paths.

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Dual-core target running FreeRTOS | Verify the core assignment and clock (240 MHz) |
| Sensors (e.g., MPU6050, BME280/DHT22, LDR/potentiometer) | Realistic periodic workloads | I2C sensors create blocking time that affects scheduling |
| OLED display (SSD1306, I2C) | Live statistics and sensor values | I2C display updates are slow; use them to create realistic low-priority load |
| Push button | Trigger the interrupt event | Debounce in hardware or software |
| Logic analyser or oscilloscope (a basic 8-channel USB analyser is sufficient) | Independent timing measurement | Required for credible latency numbers |
| Optional: signal generator or second MCU | Generate repeatable trigger pulses | Gives a reproducible interrupt source instead of a human button press |
| Laptop | Data collection and analysis | Python with pandas and matplotlib |

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall run at least five FreeRTOS tasks with distinct priorities and periods. | Must |
| FR-2 | The system shall use `vTaskDelayUntil` (or equivalent) for periodic tasks to avoid cumulative drift. | Must |
| FR-3 | The system shall record, per task, execution time (min, mean, max), start-time jitter, and deadline misses. | Must |
| FR-4 | The system shall measure ISR-to-task response latency using both software timestamps and an external GPIO measurement. | Must |
| FR-5 | The system shall provide configurable parameters (priorities, periods, core affinity, load level) without code changes where possible (e.g., a compile-time config header or serial commands). | Must |
| FR-6 | The system shall use queues, semaphores, and task notifications for inter-task communication, and compare their overhead. | Should |
| FR-7 | The system shall demonstrate priority inversion using a binary semaphore versus a mutex with priority inheritance. | Must |
| FR-8 | The system shall provide a super-loop (no RTOS) baseline implementation of the same functionality. | Must |
| FR-9 | The system shall report CPU utilisation per task and stack high-water marks. | Should |
| FR-10 | The system shall show live statistics (CPU load, latest latency, deadline misses) on the OLED. | Should |
| FR-11 | The system shall export measurement logs as CSV for offline analysis. | Must |
| FR-12 | The system shall support experiments with different tick rates (e.g., 100 Hz versus 1000 Hz). | Should |
| FR-13 | The system shall support pinning tasks to core 0 or core 1 and running everything on a single core. | Should |
| FR-14 | The system shall measure the effect of Wi-Fi activity on task timing. | Could |
| FR-15 | The system shall perform a rate-monotonic schedulability analysis for the periodic task set and compare predictions with measurements. | Could |

---

## 8. Experiment Plan

| ID | Experiment | Variable changed | Measured outcome |
|----|-----------|------------------|------------------|
| E1 | Super-loop versus FreeRTOS | Architecture | Event latency, jitter, and response during display updates |
| E2 | Priority assignment | Rate-monotonic (shorter period, higher priority) versus arbitrary versus inverted | Deadline misses and latency per task |
| E3 | Equal-priority time slicing versus distinct priorities | Priority equality | Response times and fairness |
| E4 | Core assignment | Single core versus dual core, and pinning of tasks | Latency, jitter, and utilisation |
| E5 | Tick rate | 100 Hz versus 1000 Hz | Timing resolution, jitter, and overhead |
| E6 | Synchronisation primitive | Binary semaphore versus mutex (priority inheritance) | Blocking time of the high-priority task (priority inversion) |
| E7 | Inter-task communication | Queue versus task notification versus semaphore | Latency and CPU overhead |
| E8 | System load | Number and priority of CPU-hog tasks | Deadline-miss rate versus utilisation |
| E9 | Wi-Fi interference | Wi-Fi idle versus active traffic | Jitter and latency on each core |
| E10 | Critical sections and ISR design | Long ISR versus deferred processing (ISR gives a notification and the task does the work) | Latency of other tasks |

Each experiment is repeated a minimum number of times (e.g., 5 runs of at least several thousand samples), with results reported as min, mean, median, 99th percentile, maximum, and standard deviation.

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Measurement integrity | Instrumentation overhead is quantified and reported; no blocking I/O inside measured paths |
| Reproducibility | Each experiment is fully described by a configuration; scripts regenerate the plots from raw logs |
| Reliability | The system runs for at least 1 hour without a crash or stack overflow |
| Usability | Switching between experiments takes less than 2 minutes |
| Maintainability | Clean task separation, documented configuration constants, and consistent naming |
| Cost | Total BOM under INR 1,500 (excluding the logic analyser, if borrowed) |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware | ESP-IDF (preferred for full FreeRTOS configuration) or Arduino-ESP32 with FreeRTOS APIs |
| RTOS | FreeRTOS as integrated in ESP-IDF (dual-core SMP variant) |
| Display | SSD1306 library (U8g2 or Adafruit) |
| Timing | CPU cycle counter, `esp_timer`, GPIO markers |
| Analysis | Python (pandas, NumPy, matplotlib), PulseView/sigrok or the analyser's own software |
| Build and flash | PlatformIO or ESP-IDF tools |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Setup | Sensors, OLED, and button working; super-loop baseline application | Week 1 |
| 2. FreeRTOS port of the application | Multi-task version with queues and periodic tasks | Week 2 |
| 3. Instrumentation | Timestamps, GPIO markers, run-time stats, and CSV logging | Week 3 |
| 4. Core experiments | E1 to E5 run and analysed | Weeks 4-5 |
| 5. Synchronisation experiments | E6 and E7 (priority inversion, communication primitives) | Week 5-6 |
| 6. Load and Wi-Fi experiments | E8 and E9 | Week 6 |
| 7. Analysis and visualisation | Plots, tables, and schedulability comparison | Week 7 |
| 8. Documentation and demo | Report, demo, and presentation | Week 8 |

---

## 12. Success Metrics

- All experiments are reproducible from the documented configurations.
- The external (logic-analyser) latency measurements agree with the software timestamps within the expected measurement uncertainty, with any difference explained.
- The priority-inversion demonstration clearly shows blocking without priority inheritance and its removal with a mutex.
- The highest-priority task meets its deadline in 100% of cycles under the nominal load in the final configuration, and the load level at which deadlines begin to be missed is identified.
- The report quantifies the difference between the super-loop and the RTOS version for event response latency.
- The system runs for 1 hour with no stack overflow or watchdog resets.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Instrumentation changes the behaviour being measured (observer effect) | Misleading results | Use GPIO markers and RAM buffers; quantify overhead; avoid printing in critical paths |
| ESP32's dual-core scheduling and Wi-Fi tasks add variability | Inconsistent measurements | Pin tasks, repeat runs, report percentiles, and record the Wi-Fi state |
| I2C sensors and OLED block for variable times | Jitter unrelated to the scheduler | Measure device access times separately; use DMA or lower the display update rate |
| Tick resolution limits timing (e.g., 10 ms at 100 Hz) | Coarse periods | Use a 1000 Hz tick for experiments and compare with 100 Hz |
| Arduino-ESP32 hides the FreeRTOS configuration | Cannot change some options | Use ESP-IDF for the experiments that need configuration changes |
| Button bounce corrupts latency tests | False latency values | Use a signal generator, a second MCU, or a hardware debounce |
| Over-interpreting results from one board | Incorrect conclusions | Repeat on a second board if available; state the conditions |
| Stack overflows in tasks | Crashes | Size stacks using high-water marks and enable stack overflow checking |
| Logic analyser sample rate too low | Poor latency resolution | Use a sample rate at least 10 times higher than the smallest time being measured |

---

## 14. Future Enhancements

- Compare FreeRTOS with other RTOSes (Zephyr, RT-Thread) on the same hardware.
- Compare ESP32 with other MCUs (e.g., STM32, RP2040).
- Add a Linux PREEMPT_RT comparison on a Raspberry Pi.
- Visualise the scheduler timeline (a Gantt chart of tasks) using trace tools such as SEGGER SystemView or Tracealyzer, where supported.
- Implement and compare alternative schedulers (earliest deadline first) at the application level.
- Add a web dashboard for live statistics.

---

## 15. Assumptions and Constraints

- The experiments use the ESP32's FreeRTOS port; results apply to this platform and configuration.
- Timing is measured under controlled lab conditions with a stable supply.
- The project demonstrates soft real-time behaviour; hard real-time guarantees are not claimed.
- A logic analyser or oscilloscope is available for external validation.

---

## 16. References

- FreeRTOS documentation and Mastering the FreeRTOS Real Time Kernel
- ESP-IDF documentation: FreeRTOS (SMP), high-resolution timer, task watchdog, run-time statistics
- Liu and Layland, "Scheduling Algorithms for Multiprogramming in a Hard Real-Time Environment" (rate-monotonic scheduling)
- Buttazzo, Hard Real-Time Computing Systems
- Documentation on the Mars Pathfinder priority-inversion incident