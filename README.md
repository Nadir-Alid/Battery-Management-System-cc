# Autonomous 3S Battery Management System

A custom Battery Management System (BMS) designed, assembled and tested for a three-cell lithium-ion battery pack. The project combines a 4-layer PCB based on the Texas Instruments BQ76922 with STM32 firmware running FreeRTOS for State of Charge (SoC) estimation, battery monitoring and user interaction.

The BMS operates autonomously, meaning that battery protection does not depend on the STM32 microcontroller.

![Assembled BMS PCB](images/PCB-images/pcb-assembled-top.jpg)

## Key Specifications

| Parameter | Specification |
|---|---|
| Battery configuration | 3S |
| Battery cells tested | Samsung INR21700 NMC |
| Battery chemistry | Configurable |
| Continuous current | 20 A (experimentally tested) |
| Voltage measurement accuracy | 1 mV under tested conditions |
| Battery monitor and protector | TI BQ76922 |
| Microcontroller | STM32F411CEU6 |
| Communication | I²C |
| Operating system | FreeRTOS |
| Programming language | C |
| PCB design | Custom 4-layer PCB |
| Design software | Altium Designer |
| Firmware development | VS Code, CMake, ARM GCC |

## 1. System Architecture

The system is divided into two main parts:

- **Autonomous BMS:** The BQ76922 handles battery monitoring, protection, cell balancing and charge/discharge MOSFET control.
- **Embedded controller:** The STM32 handles SoC estimation, telemetry, user interaction and communication with the BQ76922.

Keeping battery protection independent of the microcontroller allows the BMS to continue performing its protection functions even when the STM32 is disconnected or no longer operating.

![System architecture](images/system/bms-test-system-diagram.png)

Although the PCB is designed specifically for a 3S battery configuration, the BQ76922 protection parameters can be reconfigured for different supported battery chemistries. The SoC estimation parameters must also be adapted when changing chemistry.

## 2. Hardware Design

The PCB was designed from scratch using Altium Designer, with particular attention to current-carrying capability, measurement accuracy, power distribution and signal routing.

### PCB Layout

The design uses four copper layers to accommodate power routing, ground distribution and signal connections.

![Four-layer PCB layout](images/PCB-images/pcb-layer-stackup.png)

### PCB 3D Models

| Top view | Bottom view |
|---|---|
| ![Top view](images/PCB-images/pcb-3d-top.png) | ![Bottom view](images/PCB-images/pcb-3d-bottom.png) |

### Assembled PCB

| Top side | Bottom side |
|---|---|
| ![Assembled top](images/PCB-images/pcb-assembled-top.jpg) | ![Assembled bottom](images/PCB-images/pcb-assembled-bottom.jpg) |

The complete Altium project, schematic, PCB layout, component libraries, Gerber files, bill of materials and manufacturing files are available in the [PCB_design](PCB_design/) directory.

### Circuit Schematic

![BMS circuit schematic](images/system/bms-circuit-schematic.png)

## 3. Battery Monitoring and Protection

The BQ76922 provides the core monitoring and protection functionality of the system.

Its supported features include:

- Individual cell voltage monitoring
- Battery pack current measurement
- Temperature monitoring
- Cell balancing
- Cell overvoltage and undervoltage protection
- Charge and discharge overcurrent protection
- Short-circuit protection
- Overtemperature and undertemperature protection
- Independent charge and discharge MOSFET control
- Configurable fault recovery
- Permanent fault detection

Protection thresholds and operating parameters can be configured through the BQ76922 registers or stored in its OTP memory.

![Battery protection logic](images/system/bms-protection-logic.png)

## 4. Embedded Firmware

The firmware was developed in C for the STM32F411 using FreeRTOS, with VS Code, CMake and the ARM GCC toolchain.

The software is organised into separate modules for battery communication, data acquisition, SoC estimation, display management and RTOS task scheduling.

### BQ76922 Driver

A dedicated I²C driver provides communication with the battery monitor, including:

- Direct command and subcommand access
- Cell voltage, current and temperature acquisition
- Protection and fault status monitoring
- Cell balancing status monitoring
- MOSFET control commands
- Communication error handling

[View BQ76922 driver](firmware_vscode/src/bq76922_driver.c)

### FreeRTOS Architecture

The firmware separates battery data acquisition from user interface processing using two FreeRTOS tasks.

| Task | Responsibility |
|---|---|
| Battery task | Periodic battery measurements, SoC calculations, BQ76922 communication and command execution |
| User interface task | Display updates, user interaction and command submission |

FreeRTOS queues are used to exchange telemetry, commands and command results between tasks.

The implementation also includes:

- Static task and queue allocation
- Prioritised task scheduling
- Stale telemetry detection
- Stack usage monitoring
- Deadline-miss monitoring
- Communication failure handling

This structure keeps display processing separate from battery communication and measurement acquisition.

[View FreeRTOS implementation](firmware_vscode/src/bms_rtos.c)

## 5. State of Charge Estimation

The SoC estimation algorithm combines coulomb counting with voltage-based initialisation and automatic recalibration.

Rather than relying solely on battery voltage, the firmware uses the accumulated charge measurements provided by the BQ76922 to track the remaining battery capacity.

The algorithm includes:

- **Voltage-based initialisation:** An NMC voltage-to-SoC lookup table provides an initial estimate at startup.
- **Coulomb counting:** Accumulated charge measurements track charging and discharging.
- **Auxiliary power compensation:** An experimentally derived lookup table compensates for current consumed by the auxiliary electronics that is not captured by the main current measurement.
- **Automatic recalibration:** The estimated SoC is synchronised when full-charge or empty-cell conditions are detected.
- **Counter reset handling:** The algorithm preserves the estimated remaining capacity when the hardware charge counter is reset.

The current implementation is configured for the Samsung INR21700 NMC cells used during testing.

![State of charge estimation results](images/system/state_of_charge_estimation.png)

[View SoC estimation implementation](firmware_vscode/src/coulomb_counter.c)

## 6. User Interface

An LCD connected to the STM32 provides live battery information and access to BMS control functions.

The interface displays battery measurements, estimated SoC, temperature, charging status and protection faults.

![BMS LCD interface](images/system/bms-lcd-display.jpg)

| Live monitoring | Fault monitoring and control |
|---|---|
| ![Live monitoring](images/system/LIVE%26TEMP.png) | ![Fault monitoring](images/system/FAULTS%26CONTROL.png) |

The display is an additional monitoring and control interface. It is not required for autonomous battery protection.

## 7. Hardware Testing and Validation

A dedicated hardware test setup was assembled to evaluate the PCB and firmware under real operating conditions.

![Hardware test setup](images/system/bms-hardware-test-setup.jpeg)

### Experimental Results

| Test | Result |
|---|---|
| Continuous-current operation | Successfully tested at 20 A |
| Cell voltage measurement | Agreement within 1 mV against a laboratory multimeter |
| Temporary protection trips | Experimentally verified |
| Battery charging | Tested |
| Live battery monitoring | Tested |
| SoC estimation | Evaluated using physical battery measurements |

Peak current capability has not been characterised. Permanent fault protections have not been experimentally validated.

### Charging Test

![Battery charging test](images/system/battery-charging.png)

### Measurement Noise

Measurement noise was evaluated to assess the stability of the battery monitoring system.

![Measurement noise](images/system/noise-measurements.png)

## 8. Repository Structure

```text
Battery-Management-System-cc/
├── PCB_design/         # Altium design and manufacturing files
├── firmware_vscode/    # STM32 firmware and build configuration
├── images/             # PCB images, diagrams and test results
├── Archive/            # Previous project files
├── .gitignore
└── README.md
```

## 9. Building the Firmware

The firmware project is located in the `firmware_vscode` directory.

### Requirements

- ARM GNU Toolchain (`arm-none-eabi-gcc`)
- CMake 3.20 or later
- Ninja
- VS Code (optional)
- ST-LINK and STM32CubeProgrammer for programming the microcontroller

### Build

Open a terminal in the repository root and run:

```bash
cd firmware_vscode
cmake --preset Debug
cmake --build --preset Debug
```

The generated firmware executable is located at:

```text
firmware_vscode/build/Debug/BMS1.elf
```

If using an existing build directory on a different computer, remove or relocate the generated build directory before configuring CMake to avoid conflicts with machine-specific cached paths.

The firmware can be programmed onto the STM32F411 using an ST-LINK programmer and STM32CubeProgrammer.

## 10. Project Summary

This project covers the complete development of a Battery Management System, from schematic design and PCB layout to embedded firmware development, physical assembly and hardware validation.

The main engineering contributions are:

- Custom 4-layer, 20 A-tested BMS PCB
- Autonomous battery monitoring and protection architecture
- Custom STM32 I²C driver for the BQ76922
- Multitasking embedded firmware using FreeRTOS
- Coulomb-counting SoC estimation with auxiliary power compensation
- Real-time battery monitoring and user interface
- Experimental hardware validation

## References

- [Texas Instruments BQ76922](https://www.ti.com/product/BQ76922)
- [STMicroelectronics STM32F411CE](https://www.st.com/en/microcontrollers-microprocessors/stm32f411ce.html)
- [FreeRTOS](https://www.freertos.org/)

## Safety Notice

This project is an engineering prototype and has not undergone commercial battery safety certification. Protection settings, thermal performance and electrical limits must be independently verified before use in other battery systems or applications.
