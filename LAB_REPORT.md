# Laboratory Report: Voice-Controlled Smart Fan — ESP32 Relay-Control System

**Course:** BCA152 – Microcontrollers  
**Program:** BS Computer Applications  
**Institution:** Mindanao State University – Iligan Institute of Technology (MSU-IIT)  
**Instructor:** Asst. Prof. Paul Rodolf P. Castor, M.Sc.  
**Authors:**
- Shyane Novelle R. Canayan
- Miche Louie B. Acompañado
- Emmery Mendoza

**Repository:** [https://github.com/WhimsyMushroom/voice-controlled-smart-fan](https://github.com/WhimsyMushroom/voice-controlled-smart-fan)  

---

## 1. Abstract

This laboratory report documents the design, firmware architecture, hardware configuration, and automated verification of the **Voice-Controlled Smart Fan** prototype built on the **ESP32-WROOM / ESP32 Dev Module** using the **ESP-IDF** framework and **FreeRTOS** within **PlatformIO**. The currently verified scope of the system implements a deterministic, hardware-independent relay-control architecture that maps four logical operating states—`OFF` (0%), `LOW` (33%), `MEDIUM` (66%), and `HIGH` (100%)—to three active-HIGH relay outputs (`GPIO 32`, `GPIO 33`, and `GPIO 25`) with an Output Enable (`OE`) control on `GPIO 27`. User input is acquired via four debounced pushbuttons (`GPIO 19`, `GPIO 18`, `GPIO 5`, and `GPIO 17`) using a 50 ms debounce interval.

To ensure reliability and testability, the firmware decouples hardware-specific GPIO operations (`lib/hw/app_hw.c`) from pure decision logic (`lib/hw/fan_logic.c`). This separation enables automated unit testing in a native host environment via GitHub Actions, where all 5 test cases (validating `OFF`, `LOW`, `MEDIUM`, `HIGH`, and rejection of invalid speed values) passed. Additionally, the ESP32 firmware successfully compiled under the `esp32dev` target in CI. Physical fan motor load testing, RPM/airflow measurement, and cloud/voice integration (`lib/wifi/`, `lib/aws/`) remain outside the currently verified scope and are identified as future work.

---

## 2. Introduction and Objectives

### 2.1 Background
Modern embedded systems require modular, maintainable firmware architectures that separate low-level hardware drivers from high-level application logic. In microcontroller-based appliance control—such as multi-speed fan controllers—relying on monolithic blocking loops makes both real-time responsiveness and automated software verification difficult. By leveraging a Real-Time Operating System (FreeRTOS) on the ESP32, input monitoring and state actuation can be structured as concurrent tasks.

### 2.2 Objectives
The specific objectives of this laboratory project are:
1. Develop an ESP32-based relay-control application using C and ESP-IDF.
2. Represent four logical fan states (`OFF`, `LOW`, `MEDIUM`, `HIGH`) using three discrete relay outputs.
3. Organize the control application using FreeRTOS tasks rather than a single blocking superloop.
4. Implement input validation to reject unsupported fan-speed values safely.
5. Decouple hardware-independent fan decision logic from hardware-specific GPIO control.
6. Verify the decision logic through native automated unit tests without requiring physical hardware.
7. Verify that the ESP32 firmware compiles cleanly for the `esp32dev` target via GitHub Actions CI.

---

## 3. System Architecture and Hardware Design

### 3.1 Microcontroller and Development Environment
- **Target Hardware:** ESP32-WROOM / ESP32 Dev Module
- **Framework:** ESP-IDF (Espressif IoT Development Framework)
- **RTOS:** FreeRTOS
- **Build System:** PlatformIO (`esp32dev` environment)
- **Programming Language:** C

### 3.2 GPIO Pin Assignment
The ESP32 interfaces with four tactile pushbuttons for local state selection, an Output Enable (`OE`) signal, and three relay control channels:

| Function | ESP32 GPIO | Direction | Configuration / Notes |
| :--- | :---: | :---: | :--- |
| `OFF` Button | `19` | Input | Local state request: 0% |
| `LOW` (33%) Button | `18` | Input | Local state request: 33% |
| `MEDIUM` (66%) Button | `5` | Input | Local state request: 66% |
| `HIGH` (100%) Button | `17` | Input | Local state request: 100% |
| Output Enable (`OE`) | `27` | Output | Hardware output enable control |
| Relay Output 1 | `32` | Output | Active-HIGH (`RELAY_ON_LEVEL = 1`) |
| Relay Output 2 | `33` | Output | Active-HIGH (`RELAY_ON_LEVEL = 1`) |
| Relay Output 3 | `25` | Output | Active-HIGH (`RELAY_ON_LEVEL = 1`) |

> **Electrical Safety Note:** The firmware configures relay outputs as active-HIGH (`RELAY_ON_LEVEL = 1`, `RELAY_OFF_LEVEL = 0`). Before connecting any physical relay module or AC/DC fan motor, the relay board's trigger polarity, optocoupler isolation, and load ratings must be verified against its datasheet.

### 3.3 Operating States and Relay Mask Mapping
The control logic maps each valid logical state to a 3-bit relay mask, ensuring that at most one relay channel is active for any non-zero state:

| Selected State | Logical Value | Relay Mask | Binary (`R3 R2 R1`) | Meaning |
| :--- | :---: | :---: | :---: | :--- |
| `OFF` | 0% | `0x00` | `000` | All relay outputs deactivated |
| `LOW` | 33% | `0x01` | `001` | Relay output 1 (`GPIO 32`) selected |
| `MEDIUM` | 66% | `0x02` | `010` | Relay output 2 (`GPIO 33`) selected |
| `HIGH` | 100% | `0x04` | `100` | Relay output 3 (`GPIO 25`) selected |

Any input value outside `{0, 33, 66, 100}` is rejected by the validation layer and must not energize any relay output.

---

## 4. Firmware Design and Software Architecture

### 4.1 Modular Separation of Concerns
To enable host-based unit testing, the codebase is partitioned into distinct modules:

| File / Module | Responsibility |
| :--- | :--- |
| `src/main.c` | Application entry point, initialization, and FreeRTOS task creation |
| `lib/hw/app_hw.c` / `app_hw.h` | ESP-IDF GPIO configuration, 50 ms button debouncing, and physical relay actuation |
| `lib/hw/fan_logic.c` / `fan_logic.h` | Pure C speed validation and relay-mask selection (hardware-independent) |
| `lib/wifi/app_wifi.c` / `app_wifi.h` | Wi-Fi connectivity module (structural placeholder; not yet verified in CI/hardware) |
| `lib/aws/app_aws.c` / `app_aws.h` | AWS IoT communication module (structural placeholder; not yet verified in CI/hardware) |

### 4.2 Data and Control Flow
```mermaid
flowchart TD
    A[Button Inputs: GPIO 19, 18, 5, 17] --> B[FreeRTOS Input Monitoring Task]
    B -->|50 ms Debounce| C[Fan-State Control Task]
    C --> D[fan_logic: Speed Validation]
    D -->|Valid: 0, 33, 66, 100| E[Relay Mask Selection: 0x00, 0x01, 0x02, 0x04]
    D -->|Invalid| H[Reject & Preserve Safe State]
    E --> F[app_hw: Hardware GPIO Interface]
    F --> G[Relay Outputs: GPIO 32, 33, 25]
```

### 4.3 FreeRTOS Task Organization
Instead of polling inputs and updating outputs in a single blocking `while(1)` loop, the application uses FreeRTOS tasks:
- **Input Monitoring:** Samples the four button GPIOs (`19`, `18`, `5`, `17`) with a **50 ms debounce interval** to filter mechanical contact bounce.
- **Control & Actuation:** Receives validated state requests via inter-task communication, computes the corresponding relay mask using `fan_logic`, and updates the GPIO outputs through `app_hw`.

---

## 5. Verification, Testing, and Results

### 5.1 Automated CI/CD Workflows
Two GitHub Actions workflows provide continuous verification on the `main` branch:
1. **Native Fan Tests:** Compiles `fan_logic` and its test suite on a native host runner without ESP32 hardware dependencies.
2. **ESP32 Build:** Compiles the full firmware project for the `esp32dev` target using PlatformIO and ESP-IDF.

### 5.2 Native Unit Test Results
The latest recorded successful run (commit `35a96e26533093ed9e95443656e3d140439280e8`) achieved a 100% pass rate:

| Test Case | Expected Behavior | Result |
| :--- | :--- | :---: |
| Fan `OFF` (0%) | Returns relay mask `0x00` | **PASS** |
| Fan `LOW` (33%) | Returns relay mask `0x01` | **PASS** |
| Fan `MEDIUM` (66%) | Returns relay mask `0x02` | **PASS** |
| Fan `HIGH` (100%) | Returns relay mask `0x04` | **PASS** |
| Invalid speed rejected | Rejects unsupported speed value | **PASS** |
| **Summary** | **5 passed, 0 failed** | **PASS** |

### 5.3 ESP32 Firmware Build Results
The **ESP32 Build** workflow completed without compilation errors for `esp32dev`, confirming that the ESP-IDF headers, FreeRTOS calls, and `app_hw` / `fan_logic` integrations link properly for the target microcontroller.

### 5.4 Visual Evidence
- **Prototype Hardware:** Documented in `docs/evidence/smart-fan-prototype-1.jpg` and `docs/evidence/smart-fan-prototype-2.jpg`.
- **Native Test Execution:** Documented in `docs/evidence/native-tests-passed.png`.
- **Demonstration Video:** Recorded in `docs/evidence/smart-fan-demonstration.mp4`.

---

## 6. Limitations

1. **No Physical Motor Load:** The fan motor is not connected or physically tested in the current scope.
2. **Logical vs. Physical Speed:** The labels `LOW` (33%), `MEDIUM` (66%), and `HIGH` (100%) represent logical relay states, not measured RPM, airflow, or electrical power.
3. **Software-Only Verification:** Native tests validate decision logic only; they do not verify physical relay switching, button wiring, or electrical isolation.
4. **Build vs. Runtime:** A successful GitHub Actions ESP32 build confirms compilation, not physical hardware execution.
5. **Unverified Cloud/Voice Features:** While `lib/wifi/` and `lib/aws/` exist in the repository structure, voice control and AWS IoT connectivity have not been integrated or demonstrated in a verified test.

---

## 7. Conclusion and Future Work

The **Voice-Controlled Smart Fan** firmware successfully demonstrates a clean, modular ESP32 control architecture using FreeRTOS and ESP-IDF. By isolating the relay-mask decision logic from hardware-specific GPIO drivers, the team achieved automated, hardware-free verification of all operating states and invalid-input protections alongside a passing `esp32dev` firmware build.

**Recommended Next Steps:**
- Perform physical bench testing of the relay module and `OE` (`GPIO 27`) signal.
- Interface a compatible fan load through an appropriately rated and optically isolated relay stage.
- Measure actual fan RPM and airflow across `LOW`, `MEDIUM`, and `HIGH` states.
- Complete and verify Wi-Fi, AWS IoT, and voice-command integration.
- Implement hardware-in-the-loop (HIL) testing for end-to-end validation.

---

## 8. AI Tool Disclosure

ChatGPT (CGPT), developed by OpenAI, was used as an AI assistance tool during the development and documentation of this project. It assisted with code explanations, troubleshooting, organizing the project structure, and preparing the README and laboratory report. All implementations and test results were reviewed against the actual project files and GitHub Actions results.
