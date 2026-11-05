# Product Requirements Document (PRD)

## Embedded Memory Management and Fault Detection System

**Domain:** Embedded Systems + Computer Architecture + Linux
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose
This document defines the requirements for a system that **studies, measures, and protects memory usage** in embedded applications on the ESP32 and the Arduino (AVR). The system monitors stack and heap utilisation, measures memory fragmentation, demonstrates buffer overflows and how to prevent them, and detects runtime faults such as stack overflow, heap corruption, memory leaks, and crashes. Results are shown on an OLED or the serial monitor and logged for analysis.

### 1.2 Problem Statement
Memory errors are among the most common and most difficult embedded bugs. Microcontrollers have very little RAM (2 KB on an Arduino Uno, a few hundred KB on an ESP32), usually no memory protection, and failures show up far from their cause: random resets, corrupted variables, or a system that works for hours and then crashes. Students often meet these problems without any tools or methods to find them. Understanding how stack, heap, and static memory behave, and how to detect and prevent errors, is a core embedded engineering skill.

### 1.3 Proposed Solution
A memory monitoring and fault-detection framework, plus a collection of **controlled fault-injection experiments**:

1. **Monitor:** report free heap, minimum free heap, largest free block, fragmentation, and per-task stack headroom.
2. **Study:** run experiments that show stack growth, heap allocation patterns, fragmentation, and leaks on both platforms.
3. **Break (deliberately and safely):** inject known bugs (stack overflow, buffer overflow, use-after-free, double free, leak, heap exhaustion) on test builds.
4. **Detect:** use platform features and custom checks (stack painting, canaries, heap integrity checks, watchdogs, and crash dumps) to detect each fault.
5. **Prevent:** apply safe coding practices (bounds-checked functions, static allocation, memory pools) and measure the improvement.
6. **Report:** display live status on an OLED/serial monitor and log events for post-mortem analysis.

---

## 2. Goals and Non-Goals

### 2.1 Goals
- Measure stack, heap, and static memory use on ESP32 and Arduino.
- Quantify heap fragmentation and show how allocation patterns affect it.
- Demonstrate buffer overflow behaviour and compare unsafe and safe coding approaches.
- Detect injected faults using built-in and custom mechanisms, and report the detection rate.
- Capture and analyse crash information (reset reason, backtrace, core dump on the ESP32).
- Measure the overhead (CPU time and memory) of the detection mechanisms.
- Compare the memory and fault-handling capabilities of AVR and ESP32.
- Keep hardware cost low (target under INR 1,000 beyond the boards).

### 2.2 Non-Goals
- Building a full memory allocator or garbage collector (a simple fixed-block pool may be implemented as an experiment).
- Formal verification or certification (MISRA/ISO 26262 compliance) of the code.
- Exploit development; fault injection is used only to demonstrate defences on one's own test builds.
- Replacing professional tools such as Valgrind or sanitisers on desktop systems (these are mentioned only as references).

---

## 3. Target Users

| User | Need |
|------|------|
| Embedded students | Understand stack, heap, and memory faults through hands-on experiments |
| Firmware developers | A toolkit to find and prevent memory problems in ESP32 and Arduino projects |
| Educators | Reproducible lab exercises on memory safety in embedded systems |

---

## 4. Use Cases

1. **Live memory monitor:** The developer sees free heap, minimum free heap, largest free block, and stack headroom on the OLED or serial output while the application runs.
2. **Fragmentation study:** The user runs allocation/free patterns and watches the largest free block shrink while total free memory remains high.
3. **Leak detection:** A task leaks memory; the monitor shows a steady decline, an alert is raised, and heap tracing identifies the allocating code.
4. **Stack overflow detection:** A recursive or large-buffer function overflows a task stack; the system detects it and logs the task name.
5. **Buffer overflow demonstration:** An unsafe copy overflows a buffer; a canary or integrity check detects it; the safe version prevents it.
6. **Crash analysis:** After a crash, the device reports the reset reason, and the developer decodes the backtrace or core dump.
7. **Platform comparison:** The user compares what each platform can detect and what it cannot.

---

## 5. System Architecture

```
          Application under test (normal or fault-injected build)
 +--------------------------------------------------------------------+
 |  Tasks / functions  ->  allocations, buffers, recursion, copies     |
 +---------------------------------+----------------------------------+
                                   |
          +------------------------+------------------------+
          |                                                 |
 +--------v----------+                            +---------v---------+
 | Memory monitor    |                            | Fault detectors   |
 | - heap statistics |                            | - stack canary /  |
 | - fragmentation   |                            |   stack painting  |
 | - stack headroom  |                            | - heap integrity  |
 | - leak trend      |                            | - bounds checks   |
 +--------+----------+                            | - watchdogs       |
          |                                       | - panic / crash   |
          |                                       |   handler         |
          |                                       +---------+---------+
          +----------------------+------------------------+
                                 |
                       +---------v----------+
                       | Reporting          |
                       | OLED / serial / log|
                       | (+ reset-reason &  |
                       |  crash log in      |
                       |  non-volatile mem.)|
                       +--------------------+
                                 |
                  Laptop: logs, backtrace decoding, plots
```

### 5.1 Platform Mechanisms

| Topic | ESP32 (ESP-IDF / Arduino-ESP32) | Arduino Uno/Nano (AVR) |
|-------|-------------------------------|------------------------|
| Heap statistics | `heap_caps_get_free_size`, `heap_caps_get_largest_free_block`, `esp_get_minimum_free_heap_size`, `ESP.getFreeHeap()` | Free-RAM routine using the heap start and break pointers (`__heap_start`, `__brkval`) |
| Stack usage | `uxTaskGetStackHighWaterMark` per FreeRTOS task | Stack painting: fill unused RAM with a known pattern at startup and scan for the high-water mark |
| Stack overflow detection | FreeRTOS stack overflow checking (canary or watchpoint method, configurable) | None built in; use canary words and periodic checks, and watch for heap-stack collision |
| Heap corruption detection | Heap poisoning (light/comprehensive) and `heap_caps_check_integrity` | No built-in detection; use custom guard bytes and checks |
| Leak tracing | `esp_heap_trace` | Manual allocation counters and wrappers |
| Compiler protections | Stack protector options (e.g., `-fstack-protector` variants through the build configuration) | Limited; compile warnings and static analysis |
| Crash handling | Panic handler with a backtrace, core dump to flash, task and interrupt watchdogs, reset reason | Watchdog timer; reset-cause register; limited post-mortem information |
| Memory protection | No full MMU-based isolation on the original ESP32; limited memory-protection features on some variants | None |
| Memory size (typical) | Hundreds of KB of SRAM, with optional PSRAM | 2 KB SRAM (Uno/Nano), 32 KB flash |

---

## 6. Hardware Requirements

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 DevKit | Main platform for detailed experiments | Use ESP-IDF for the full set of heap and debug features |
| Arduino Uno/Nano | Constrained-memory comparison platform | Shows the effect of 2 KB RAM and the lack of protection |
| OLED display (SSD1306, I2C) | Live memory dashboard | Optional; serial monitor is sufficient |
| Laptop and USB cables | Serial logs, crash decoding, plotting | Python for analysis |
| Optional: button | Trigger fault-injection scenarios | |
| Optional: logic analyser | Observe watchdog or reset timing | |

---

## 7. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system shall report total free heap, minimum free heap since boot, and the largest free block (ESP32), and free RAM (Arduino) at a configurable interval. | Must |
| FR-2 | The system shall report per-task stack high-water marks on the ESP32 and the stack high-water mark through stack painting on the Arduino. | Must |
| FR-3 | The system shall compute a fragmentation metric (for example, 1 − largest free block ÷ total free heap) and log it. | Must |
| FR-4 | The system shall detect a memory leak by tracking the free-heap trend over time and raising a warning when it falls steadily. | Should |
| FR-5 | The system shall provide configurable warning and critical thresholds for low memory and low stack headroom. | Must |
| FR-6 | The system shall implement stack-overflow detection (platform mechanism on the ESP32, canary or painted-stack checks on the Arduino). | Must |
| FR-7 | The system shall implement heap-integrity checks (heap poisoning and integrity checks on the ESP32, guard bytes on the Arduino). | Must |
| FR-8 | The system shall include a library of fault-injection experiments: stack overflow, heap buffer overflow, stack buffer overflow, use-after-free, double free, leak, heap exhaustion, and fragmentation. | Must |
| FR-9 | The system shall implement an unsafe and a safe version of each buffer-handling example (for example, `strcpy`/`sprintf` versus bounded alternatives such as `strlcpy`/`snprintf` and explicit length checks). | Must |
| FR-10 | The system shall record the reset reason at every boot and store crash events in non-volatile memory. | Must |
| FR-11 | The system shall capture a backtrace and, on the ESP32, a core dump, and provide the instructions and scripts to decode them. | Should |
| FR-12 | The system shall use the task and interrupt watchdogs to detect hangs and report which task caused them. | Should |
| FR-13 | The system shall show live memory status (heap, fragmentation, and stack headroom) on the OLED and as CSV on the serial output. | Should |
| FR-14 | The system shall measure the overhead of each detection mechanism (CPU time, RAM, and flash). | Should |
| FR-15 | The system shall provide a fixed-block memory pool and compare it with `malloc`/`free` for fragmentation and timing. | Could |
| FR-16 | The system shall support a "static allocation only" version of the application and compare its behaviour with the dynamic version. | Could |
| FR-17 | The system shall generate a summary report that lists the detection result for every injected fault. | Should |

---

## 8. Experiment Plan

| ID | Experiment | Platform | What it shows | Expected detection or observation |
|----|-----------|----------|---------------|-----------------------------------|
| M1 | Baseline memory map | Both | Flash, static RAM (`.data`, `.bss`), free heap, and stack at startup | Memory report from the build tools and runtime |
| M2 | Stack growth | Both | Stack use by recursion depth and by large local arrays | Headroom decreases; overflow when exceeded |
| M3 | Heap fragmentation | Both | Random-size allocations and frees; the largest free block against total free | A fragmentation metric that grows; allocation fails even when total free memory looks adequate |
| M4 | Memory leak | Both | A task that allocates without freeing | Free heap decreases; the trend alert fires; heap tracing (ESP32) points to the allocation site |
| M5 | Stack overflow | Both | A task with a too-small stack or deep recursion | ESP32: FreeRTOS overflow hook/panic; Arduino: canary or collision check; without detection, the system corrupts data or resets |
| M6 | Stack buffer overflow | Both | An unbounded copy into a small local buffer | Stack protector or canary detects it where enabled; otherwise the behaviour is undefined |
| M7 | Heap buffer overflow | Both | Writing past a heap block | ESP32 comprehensive heap poisoning and integrity checks detect it; Arduino needs guard bytes |
| M8 | Use-after-free and double free | Both | Accessing or freeing a freed block | ESP32 poisoning and integrity checks may detect it; Arduino generally cannot |
| M9 | Heap exhaustion | Both | Allocate until failure; handle the NULL return | Correct handling of a failed allocation versus a crash from an unchecked NULL |
| M10 | Watchdog | Both | A task that hangs | The watchdog resets the system; the reset reason is logged |
| M11 | Safe versus unsafe coding | Both | Bounded string functions, length checks, and static buffers | The unsafe version fails or corrupts memory; the safe version stays correct |
| M12 | Overhead of protections | ESP32 | Heap poisoning, stack checks, and stack protector on versus off | CPU and memory overhead measured |
| M13 | Dynamic versus static allocation and memory pools | Both | Long-run stability and fragmentation | The pool or static version keeps a stable memory profile |

Each experiment states the expected result **before** it is run, and the actual result is compared with the expectation.

---

## 9. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Safety of experiments | Fault injection is enabled only in dedicated test builds, using a compile-time flag, and is never active in the normal build |
| Overhead | The memory monitor itself uses less than 5% CPU and a small, documented amount of RAM, especially on the Arduino |
| Accuracy | Memory measurements are cross-checked against the compiler's size reports and the runtime values |
| Reproducibility | Each experiment can be re-run from a documented configuration and produces comparable results |
| Reliability | The monitoring code is itself free of memory errors and does not use unbounded dynamic allocation |
| Usability | Clear reporting of results and instructions for decoding crash logs |
| Cost | Total BOM under INR 1,000 beyond the boards |

---

## 10. Software Stack

| Layer | Tools |
|-------|-------|
| Firmware (ESP32) | ESP-IDF (preferred for heap tracing, heap poisoning, stack protector, and core dumps) or Arduino-ESP32 |
| Firmware (Arduino) | Arduino IDE/PlatformIO with AVR-GCC |
| Display | SSD1306 library (U8g2 or Adafruit) |
| Debugging | `idf.py monitor`, `addr2line` for backtrace decoding, `idf.py coredump-info`/GDB for core dumps |
| Build analysis | `size` tools (`avr-size`, Xtensa `size`) and the ESP-IDF size report |
| Analysis | Python (pandas, matplotlib) for logs and plots |
| Static analysis (optional) | `cppcheck`, compiler warnings (`-Wall -Wextra`), and clang-tidy |

---

## 11. Development Milestones

| Phase | Deliverable | Duration |
|-------|-------------|----------|
| 1. Setup | Both platforms, OLED, and a baseline memory report | Week 1 |
| 2. Memory monitor | Heap, stack headroom, and free-RAM reporting on both platforms | Week 2 |
| 3. Fragmentation and leak experiments | M3 and M4 with the metric, trend detection, and plots | Week 3 |
| 4. Stack experiments | M2 and M5 with detection mechanisms | Week 4 |
| 5. Buffer and heap-corruption experiments | M6 to M9 with the safe and unsafe comparisons | Weeks 4-5 |
| 6. Crash handling | Reset-reason logging, watchdogs, backtrace and core-dump decoding | Week 6 |
| 7. Overhead and mitigation | M10 to M13 and the memory-pool/static-allocation comparison | Week 7 |
| 8. Reporting and documentation | Detection summary, platform comparison, report, and demo | Week 8 |

---

## 12. Success Metrics

- Every injected fault type is classified as *detected*, *partly detected*, or *not detected* on each platform, with evidence.
- Stack overflow and heap-corruption faults are detected on the ESP32 in all test cases where the corresponding mechanism is enabled.
- A memory leak of a known size is detected by the trend monitor within a defined time.
- The fragmentation metric correlates with allocation failures in the fragmentation experiment.
- Safe coding versions run for at least 1 hour without memory errors, while the unsafe versions demonstrably fail or corrupt memory.
- The overhead of each protection mechanism is measured and reported.
- A crash is decoded to the faulting source line using the backtrace or core dump.

---

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Fault injection corrupts the development environment or bricks the board | Lost time or hardware | Use compile-time flags and dedicated test builds; keep known-good firmware; boards can be reflashed through the serial bootloader |
| Behaviour of memory errors is undefined and varies between runs | Inconsistent results | Run multiple times; record the compiler version, flags, and build; report the observed outcomes without over-generalising |
| Compiler optimisations hide or alter the bug | Unexpected results | Test at several optimisation levels; use volatile where needed to preserve the experiment |
| Monitoring code uses too much RAM on the Arduino | Affects the measurement | Keep the monitor small; use the `F()` macro or PROGMEM for strings; report its own footprint |
| Heap poisoning and checks slow the ESP32 or change timing | Misleading performance results | Measure the overhead; enable heavy checks only in the debug configuration |
| The Arduino has few protections, so many faults go undetected | Disappointing results | State this as a finding; show the manual techniques (canaries, painting, and guard bytes) and their limits |
| Misusing dynamic allocation in the monitor itself | New bugs | Use static buffers in the monitoring code |
| Core dump configuration is difficult | Delays | Start with serial backtraces; add core dumps later |
| Over-generalising from a small test set | Wrong conclusions | State the limits and the scope of each experiment |
| Ethical or misuse concerns around exploiting overflows | Misuse of material | Focus on detection and prevention; use only your own test builds; do not develop exploits |

---

## 14. Future Enhancements

- Port the monitoring framework to other platforms (STM32, RP2040, nRF52) and compare.
- Use MPU-based memory protection on a Cortex-M board (for example, STM32) to isolate tasks.
- Add AddressSanitizer or Valgrind-based testing of the portable parts of the code on a host PC.
- Integrate static analysis and coding-standard checks (MISRA C, CERT C) into the build.
- Develop a simple tracking allocator with leak reports and allocation statistics.
- Build a web dashboard that displays memory metrics from multiple devices.
- Combine with the RTOS scheduler project to correlate memory use with task behaviour.
- Add fuzz testing for input-parsing code to discover memory errors.

---

## 15. Assumptions and Constraints

- Detailed heap and fault-detection features are available mainly on the ESP32 through ESP-IDF; the Arduino results rely on manual techniques.
- Fault injection is intentional, limited to the learner's own devices and test builds.
- Results depend on the toolchain version, build configuration, and hardware.
- The project is educational and does not claim safety certification.

---

## 16. References

- ESP-IDF documentation: Heap Memory Debugging (heap poisoning, heap tracing, integrity checks), FreeRTOS stack overflow checking, task watchdog, panic handler, and core dump
- FreeRTOS documentation: `uxTaskGetStackHighWaterMark` and stack overflow detection
- AVR Libc documentation: memory areas and `malloc` internals
- SEI CERT C Coding Standard (memory and string handling rules)
- MISRA C guidelines (for background)
- Barr Group and similar guidance on embedded C memory-safety practices