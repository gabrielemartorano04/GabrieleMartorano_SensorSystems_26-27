# 🎚️ Sensor Systems — Coursework & Projects (A.Y. 2026-2027)


[![Portfolio](https://img.shields.io/badge/Portfolio-gabrielemartorano04.github.io-d95d16?style=flat-square)](https://gabrielemartorano04.github.io/)
[![Projects](https://img.shields.io/badge/Projects-17_Firmware_Modules-111318?style=flat-square)](#)
[![MCU](https://img.shields.io/badge/MCU-STM32F401RE_%7C_C-262a34?style=flat-square)](#)
[![Build](https://img.shields.io/badge/Build-CMake_%7C_Ninja-3f4654?style=flat-square)](#)

> **Course:** Sensor Systems (A.Y. 2026–2027) · **Program:** Smart Wearable Technologies (Politecnico di Milano × EssilorLuxottica) · **Team:** Group A10 · **Author:** [Gabriele Martorano](https://github.com/gabrielemartorano04)

This repository contains the weekly laboratory assignments, technical reports, and embedded C firmware developed by **Team A10** for the **Sensor Systems** course at Politecnico di Milano. The coursework bridges physical analog and digital sensors with real-time embedded signal processing on an **ARM Cortex-M4** microcontroller.

Across **11 practical homework modules (17 complete STM32F401RE firmware projects)**, the codebase progresses from external interrupts and PWM sound synthesis to DMA-driven UART telemetry, 16×2 LCD interfacing, timer-triggered multi-channel ADC acquisition, I2C digital sensors (`LM75B`, `LIS2DE`), SPI shift-register LED matrix multiplexing, 4×4 matrix keypad scanning, and infrared UART communication—built around a non-blocking, event-driven architecture.

* **University:** Politecnico di Milano — Department of Electronics, Information and Bioengineering (DEIB)
* **Course:** Sensor Systems
* **Professors:** Prof. Federica Villa, Ing. Arianna De Vecchi, Ing. Christian Veronesi
* **Team:** Group A10
* **Authors:** Alessandro Carbone, Alberto Casareale, Federico Colombi, [Luca Lorusso](https://github.com/Luc4Lo) and [Gabriele Martorano](https://github.com/gabrielemartorano04)

---

## 📖 Course & Project Overview

The curriculum explores analog and digital sensor technologies alongside their low-level integration into embedded systems, organized into two core areas:

1. **Sensors & Front-End Circuits:** Operating principles, conditioning circuits, and datasheet characterization for acoustic, optical (LDR, photodiodes, CMOS), thermal (`LM75B`, internal MCU sensor), inertial (`LIS2DE` 3-axis MEMS accelerometer), magnetic, piezoelectric, and proximity sensors.
2. **Event-Driven Embedded Firmware:** Bare-metal peripheral configuration and STM32 HAL firmware design on ARM Cortex-M4, focusing on hardware-timed execution and CPU offloading via **GPIO/EXTI, TIM/PWM, USART, ADC, I2C, SPI, NVIC, and DMA**.

> **Note on Homework 01:** *Homework 01* was a theoretical analysis of the NUCLEO-F401RE user manual and STM32F401RE datasheet (clock tree, power domains, ADC, DMA, NVIC, and morpho pinout) with no firmware deliverable. This repository includes all hands-on embedded assignments from **`homework_02`** through **`homework_12`**.

---

## 🛠️ Hardware & Software Stack

| Category | Technology / Component |
| :--- | :--- |
| **Microcontroller (MCU)** | STMicroelectronics NUCLEO-F401RE (`STM32F401RE`, ARM Cortex-M4 @ `84 MHz` via HSI + PLL) |
| **Expansion Board** | Custom PoliMi Sensor Expansion Board (Microphone, Speaker, 16×2 LCD, Potentiometer, LDR, `LM75B`, `LIS2DE`, 7×5 LED Matrix + Dual `74HC595`, 4×4 Keypad) |
| **Programming Language** | Embedded C (`C11`) with STM32F4xx HAL |
| **Hardware Configuration** | STM32CubeMX (`.ioc` pin mapping, clock tree, NVIC & DMA configuration) |
| **Build System & Toolchain** | CMake (`>= 3.22`) + Ninja + `arm-none-eabi-gcc` (`CMakePresets.json`: `Debug` / `Release`) |
| **IDE & Serial Interface** | VS Code (STM32Cube for VS Code / CMake Tools) & ST-Link V2-1 Virtual COM Port (`115200` baud, 8N1) |
| **Custom LCD Library** | `PMDB16_LCD` 4-bit parallel 16×2 character LCD driver (`homework_05A`, `homework_05B`, `homework_06B`) |

---

## 📂 Repository Structure

Each weekly module pairs its original assignment brief and Team A10 report inside `deliverables/` with one or two self-contained STM32CubeMX + CMake firmware projects.

```text
GabrieleMartorano_SensorSystems_26-27/
├── README.md
├── homework_02/
│   ├── deliverables/            ← HOMEWORK_02.pdf + Homework_02_Report.pdf
│   └── homework_02/             ← Finger snap LED toggle (EXTI + software debounce)
├── homework_03/
│   ├── deliverables/            ← HOMEWORK_03.pdf + Homework_03_Report.pdf
│   └── homework_03/             ← Sound-triggered melody player (EXTI + TIM1 PWM + TIM2)
├── homework_04/
│   ├── deliverables/            ← HOMEWORK_04.pdf + Homework_04_Report.pdf
│   ├── homework_04A/            ← Periodic 1 Hz UART TX telemetry via DMA + TIM1
│   └── homework_04B/            ← Variable-length UART RX/TX DMA LED controller
├── homework_05/
│   ├── deliverables/            ← HOMEWORK_05.pdf + Homework_05_Report.pdf
│   ├── homework_05A/            ← Alphabetical team name scroller on 16×2 LCD
│   └── homework_05B/            ← UART-to-LCD variable-length string receiver & scroller
├── homework_06/
│   ├── deliverables/            ← HOMEWORK_06.pdf + Homework_06_Report.pdf
│   ├── homework_06A/            ← TIM2-triggered single-channel ADC over UART (IT)
│   └── homework_06B/            ← TIM2-triggered ADC voltage & 80-segment LCD bar graph
├── homework_07/
│   ├── deliverables/            ← HOMEWORK_07.pdf + Homework_07_Report.pdf
│   ├── homework_07A/            ← 3-channel ADC scan mode via Circular DMA (Vref, Pot, Temp)
│   └── homework_07B/            ← 1 kHz LDR illuminance (Lux) meter via DMA Ping-Pong buffer
├── homework_08/
│   ├── deliverables/            ← HOMEWORK_08.pdf + Homework_08_Report.pdf
│   └── homework_08/             ← LM75B 11-bit temperature sensor over I2C1 DMA + UART DMA
├── homework_09/
│   ├── deliverables/            ← HOMEWORK_09.pdf + Homework_09_Report.pdf
│   └── homework_09/             ← LIS2DE 3-axis accelerometer over I2C1 burst DMA + UART DMA
├── homework_10/
│   ├── deliverables/            ← HOMEWORK_10.pdf + Homework_10_Report.pdf
│   └── homework_10/             ← 7×5 LED matrix multiplexing over SPI1 DMA + dual 74HC595
├── homework_11/
│   ├── deliverables/            ← HOMEWORK_11.pdf + Homework_11_Report.pdf
│   └── homework_11/             ← 4×4 hex matrix keypad scanner (TIM2 50 Hz + UART DMA)
└── homework_12/
    ├── deliverables/            ← HOMEWORK_12.pdf + Homework_12_Report.pdf
    ├── homework_12A_TX/         ← 4×4 keypad transmitter (38 kHz IR carrier + UART framing)
    ├── homework_12A_RX/         ← IR UART receiver + 7×5 LED matrix display
    └── homework_12B/            ← Integrated keypad-to-IR transmitter and LED matrix receiver
```

Every firmware folder follows the standard STM32CubeMX CMake layout: `Core/Src/main.c` (application & callbacks), `Core/Inc/` (headers, plus `PMDB16_LCD.h/.c` where applicable), `*.ioc` (CubeMX project), `CMakeLists.txt`, `CMakePresets.json`, `cmake/`, `Drivers/`, and `STM32F401xx_FLASH.ld`.

---

## 🔬 Laboratory Activities & Homework Index

| HW | Project | Sensors / Actuators | STM32 Peripherals & DMA | Key Implementation Highlights | Deliverables |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **02** | Finger Snap LED Toggle | Microphone (`PA8`), Green LED `LD2` (`PA5`) | `GPIO_EXTI8` (Rising/Falling), `NVIC` | `HAL_GPIO_EXTI_Callback` with `200 ms` `HAL_GetTick()` software debounce; `PC13` disabled | [Code](./homework_02/homework_02/Core/Src/main.c) · [Brief](./homework_02/deliverables/HOMEWORK_02.pdf) · [Report](./homework_02/deliverables/Homework_02_Report.pdf) |
| **03** | Play a Song | Microphone (`PA8`), Speaker (`PA9`) | `GPIO_EXTI8`, `TIM1_CH2` PWM, `TIM2` (`1 ms`) | 64-note melody (`200 ms`/note) via dynamic `TIM1` ARR/CCR (50% duty); `1 s` echo cooldown | [Code](./homework_03/homework_03/Core/Src/main.c) · [Brief](./homework_03/deliverables/HOMEWORK_03.pdf) · [Report](./homework_03/deliverables/Homework_03_Report.pdf) |
| **04A** | Send Data to PC | ST-Link Virtual COM Port | `USART2` TX (`DMA1_Stream6`), `TIM1` (`1 ms`) | Sends `"Group A10 2026\r\n"` every `1 s` with non-blocking DMA and `is_transmitting` lock | [Code](./homework_04/homework_04A/Core/Src/main.c) · [Brief](./homework_04/deliverables/HOMEWORK_04.pdf) · [Report](./homework_04/deliverables/Homework_04_Report.pdf) |
| **04B** | Receive Commands from PC | ST-Link VCP, Green LED `LD2` (`PA5`) | `USART2` TX/RX (`DMA1_Stream5/6`) | Variable-length `HAL_UARTEx_ReceiveToIdle_DMA`, case-insensitive `"LED ON"` / `"LED OFF"` parser + ACK | [Code](./homework_04/homework_04B/Core/Src/main.c) · [Brief](./homework_04/deliverables/HOMEWORK_04.pdf) · [Report](./homework_04/deliverables/Homework_04_Report.pdf) |
| **05A** | Scroll Group Members on LCD | 16×2 Character LCD (`PMDB16_LCD`) | 4-bit parallel GPIO, `TIM2` (`1 ms`) | Formats and alphabetically sorts Team A10 names, scrolling circularly across both rows every `1 s` | [Code](./homework_05/homework_05A/Core/Src/main.c) · [Brief](./homework_05/deliverables/HOMEWORK_05.pdf) · [Report](./homework_05/deliverables/Homework_05_Report.pdf) |
| **05B** | Display Received String on LCD | ST-Link VCP, 16×2 Character LCD | `USART2` RX (`DMA1_Stream5`), `TIM2` (`1 ms`), GPIO | `ReceiveToIdle_DMA` (`DMA_IT_HT` disabled); static/2-line/1.5 s scrolling modes, 64-char limit, empty & error handling | [Code](./homework_05/homework_05B/Core/Src/main.c) · [Brief](./homework_05/deliverables/HOMEWORK_05.pdf) · [Report](./homework_05/deliverables/Homework_05_Report.pdf) |
| **06A** | ADC Single Acquisition (IT) | Potentiometer (`PA1`), ST-Link VCP | `ADC1` (12-bit, IT), `TIM2` TRGO (`1 Hz`), `USART2` | Hardware timer-triggered sampling (`PSC=8400-1`, `ARR=10000-1`); streams raw value & mV over UART | [Code](./homework_06/homework_06A/Core/Src/main.c) · [Brief](./homework_06/deliverables/HOMEWORK_06.pdf) · [Report](./homework_06/deliverables/Homework_06_Report.pdf) |
| **06B** | Timer-Triggered ADC on LCD | Potentiometer (`PA1`), 16×2 LCD | `ADC1` (IT), `TIM2` TRGO (`1 Hz`), GPIO | Displays `Voltage: %.3f V` (`-u _printf_float`) on row 1 and an 80-segment `lcd_drawBar` on row 2 | [Code](./homework_06/homework_06B/Core/Src/main.c) · [Brief](./homework_06/deliverables/HOMEWORK_06.pdf) · [Report](./homework_06/deliverables/Homework_06_Report.pdf) |
| **07A** | ADC Scan Using DMA | Potentiometer (`PA1`), Internal `Vrefint` & Die Temp | `ADC1` Scan (`DMA2_Stream0` Circular), `TIM2` TRGO (`1 Hz`), `USART2` TX DMA | 3-channel scan (480-cycle sampling) into `adc_buffer[3]`; computes `Vref`, `Vpot`, and die °C in background | [Code](./homework_07/homework_07A/Core/Src/main.c) · [Brief](./homework_07/deliverables/HOMEWORK_07.pdf) · [Report](./homework_07/deliverables/Homework_07_Report.pdf) |
| **07B** | Light Dependent Resistor (LDR) | LDR (`PA0`, `100 kΩ` divider), ST-Link VCP | `ADC1` (`DMA2_Stream0` Circular), `TIM2` TRGO (`1 kHz`), `USART2` TX DMA | **DMA Ping-Pong buffer** (`adc_buffer[2000]`); alternates Half/Full callbacks every `1 s` to average 1,000 samples → Ohms & Lux | [Code](./homework_07/homework_07B/Core/Src/main.c) · [Brief](./homework_07/deliverables/HOMEWORK_07.pdf) · [Report](./homework_07/deliverables/Homework_07_Report.pdf) |
| **08** | Temperature Sensor over I2C | `LM75B` Digital Temp Sensor (`0x90`) | `I2C1` RX DMA, `TIM2` (`1 Hz`), `USART2` TX DMA | Reads 2 bytes from reg `0x00` via `HAL_I2C_Mem_Read_DMA`; signed `raw_temp >> 5` (11-bit, `0.125 °C/LSB`) | [Code](./homework_08/homework_08/Core/Src/main.c) · [Brief](./homework_08/deliverables/HOMEWORK_08.pdf) · [Report](./homework_08/deliverables/Homework_08_Report.pdf) |
| **09** | Accelerometer over I2C | `LIS2DE` 3-Axis MEMS Accelerometer (`0x50`) | `I2C1` RX DMA, `TIM2` (`1 Hz`), `USART2` TX DMA | Configures `CTRL_REG1` (`0x20` = `0x17`, 1 Hz ODR); 6-byte auto-increment burst (`0x28 \| 0x80`), `0.0156 g/digit` (`±2g`) | [Code](./homework_09/homework_09/Core/Src/main.c) · [Brief](./homework_09/deliverables/HOMEWORK_09.pdf) · [Report](./homework_09/deliverables/Homework_09_Report.pdf) |
| **10** | LED Matrix over SPI | 7×5 LED Matrix + Dual `74HC595` Shift Registers | `SPI1` TX (`DMA2_Stream3`), `TIM1` (`1 Hz`), `TIM2` (`4 ms`), `PB6` Latch | 50 Hz flicker-free column multiplexing (`TIM2`) + `RCLK` pulse in `HAL_SPI_TxCpltCallback`; cycles `"GROUPA10◡̈"` via `TIM1` | [Code](./homework_10/homework_10/Core/Src/main.c) · [Brief](./homework_10/deliverables/HOMEWORK_10.pdf) · [Report](./homework_10/deliverables/Homework_10_Report.pdf) |
| **11** | Keyboard Scan (Timer IT) | 4×4 Hexadecimal Matrix Keypad (`'0'–'F'`) | 4×4 GPIO Matrix (`PC8–11`, `PC2–3`, `PC12–13`), `TIM2` (`5 ms`), `USART2` TX DMA | 50 Hz full-matrix column scanning, 3-sample software debounce (`60 ms`) + one-shot latch; documents `PC13`/USER-button sharing | [Code](./homework_11/homework_11/Core/Src/main.c) · [Brief](./homework_11/deliverables/HOMEWORK_11.pdf) · [Report](./homework_11/deliverables/Homework_11_Report.pdf) |
| **12A** | Infrared UART Link (TX/RX) | 4×4 keypad (`'0'–'F'`), IR LED, 7×5 LED matrix | `TIM2_CH3` 38 kHz PWM, `TIM3` 2400-bit/s framing, `USART1` RX, `SPI1` TX DMA, `TIM4` refresh | Transmits debounced key bytes over IR; receiver decodes hexadecimal characters, displays them on the LED matrix, and echoes to the PC over `USART2` | [TX Code](./homework_12/homework_12A_TX/Core/Src/main.c) · [RX Code](./homework_12/homework_12A_RX/Core/Src/main.c) · [Brief](./homework_12/deliverables/HOMEWORK_12.pdf) · [Report](./homework_12/deliverables/Homework_12_Report.pdf) |
| **12B** | Integrated IR Keypad-to-Display Link | 4×4 keypad (`'0'–'F'`), IR LED, 7×5 LED matrix | `TIM2_CH3` 38 kHz PWM, `TIM3` 2400-bit/s framing, `TIM4` (`4 ms`) display refresh, `TIM5` (`5 ms`) keypad scan, `SPI1` TX DMA | Combines keypad scanning, IR transmission/reception, and hexadecimal LED matrix display in one firmware project | [Code](./homework_12/homework_12B/Core/Src/main.c) · [Brief](./homework_12/deliverables/HOMEWORK_12.pdf) · [Report](./homework_12/deliverables/Homework_12_Report.pdf) |

---

## 🧠 Firmware Architecture & Engineering Highlights

All projects share a consistent **zero-polling, event-driven architecture** (leaving the `while (1)` main loop completely empty once peripherals are armed):

* ⚡ **Hardware-Timed Execution:** `TIM1` and `TIM2` (driven by the `84 MHz` HSI+PLL clock) either generate periodic callbacks (`1 ms`, `4 ms`, `5 ms`, `1 s`) or directly trigger `ADC1` conversions in hardware via `TIM2_TRGO` without CPU intervention.
* 🔄 **DMA Ping-Pong Circular Buffering (`homework_07B`):** Acquires `1,000` LDR samples/second into a 2-second circular array (`adc_buffer[2000]`), alternating `HAL_ADC_ConvHalfCpltCallback` and `HAL_ADC_ConvCpltCallback` to compute `R_LDR = (V · 100 kΩ) / (3.3 - V)` and `Lux = 10 · (100 kΩ / R_LDR)^1.25` with zero dropped samples.
* 📡 **Variable-Length Asynchronous UART (`homework_04B`, `homework_05B`):** Uses `HAL_UARTEx_ReceiveToIdle_DMA` with overflow protection, CR/LF stripping, and automatic re-arming (including `HAL_UART_ErrorCallback` recovery in `5B`).
* 🌡️ **Bit-Accurate Digital Bus Decoding (`homework_08`, `homework_09`):** Handles sign-preserving arithmetic right shifts (`int16_t >> 5`) for `LM75B` 11-bit two's-complement readings and I2C register auto-increment (`0x28 | 0x80`) for 6-byte `LIS2DE` 3-axis DMA burst reads.
* 🔢 **Flicker-Free Multiplexing & Debouncing (`homework_10`–`homework_12`):** Achieves `50 Hz` visual refresh (`4 ms`/col) on the SPI-driven 7×5 LED matrix with hardware latch synchronization, and `50 Hz` (`5 ms`/col) matrix keypad scanning with 3-sample per-key debouncing.
* 📡 **Infrared UART Link (`homework_12`):** Sends debounced hexadecimal keypad bytes using UART-style `2400 bit/s` framing modulated by a `38 kHz` IR carrier; the receiver displays valid `0`–`F` characters on the 7×5 LED matrix and echoes received bytes to the PC over `USART2`.

```text
Physical Stimulus / Timer Event (EXTI · TIM1 · TIM2 TRGO)
  │
  ├─► Hardware Peripheral (ADC1 · I2C1 · SPI1 · GPIO Matrix)
  │        │
  │        ▼  Background DMA Transfer (DMA1 / DMA2, Zero CPU Stalling)
  │
  ├─► HAL Interrupt Callback (ConvHalf/ConvCplt · MemRxCplt · RxEvent · PeriodElapsed)
  │        │
  │        ▼  Debounce · Scaling / Unit Conversion · String Formatting
  │
  └─► Non-Blocking Output (USART2 TX DMA @ 115200 · 16×2 LCD · 7×5 LED Matrix · PWM)
```

---

## 📌 PoliMi Expansion Board Pin Mapping

Summary of verified STM32F401RE pins configured across the repository:

| Peripheral / Module | STM32F401RE Pins | Mode / Bus | Used In |
| :--- | :--- | :--- | :--- |
| **Microphone (`SND_IN`)** | `PA8` | `GPIO_EXTI8` | `02`, `03` |
| **Speaker** | `PA9` | `TIM1_CH2` (PWM) | `03` |
| **Green User LED (`LD2`)** | `PA5` | `GPIO_Output` *(shared with `SPI1_SCK`)* | `02`, `04B` |
| **Light Dependent Resistor (LDR)** | `PA0` | `ADC1_IN0` | `07B` |
| **Potentiometer** | `PA1` | `ADC1_IN1` | `06A`, `06B`, `07A` |
| **16×2 Character LCD (`PMDB16`)** | `PA4` (BL), `PB1` (E), `PB2` (RS), `PB12–PB15` (D4–D7) | 4-bit Parallel `GPIO_Output` | `05A`, `05B`, `06B` |
| **I2C Bus (`LM75B` / `LIS2DE`)** | `PB8` (`I2C1_SCL`), `PB9` (`I2C1_SDA`) | `I2C1` Standard Mode + RX DMA | `08`, `09` |
| **SPI LED Matrix (`74HC595`)** | `PA5` (`SCK`), `PA6` (`MISO`), `PA7` (`MOSI`), `PB6` (`RCLK`) | `SPI1` Master + TX DMA + GPIO | `10` |
| **4×4 Matrix Keypad** | Cols `PC8–PC11` (Out), Rows `PC12, PC13, PC2, PC3` (In) | `GPIO_Output` / `GPIO_Input` | `11` |
| **Virtual COM Port (ST-Link)** | `PA2` (`USART2_TX`), `PA3` (`USART2_RX`) | `USART2` (`115200` baud, 8N1) | `04A`–`09`, `11` |

---

## 🚀 Getting Started (Build & Flash)

### 1. Prerequisites

Install the embedded ARM CMake toolchain (or the **STM32CubeCLT** + **STM32Cube for VS Code** bundle):

- `arm-none-eabi-gcc` (GNU Arm Embedded Toolchain)
- `cmake` (`>= 3.22`) and `ninja`
- `STM32_Programmer_CLI` (or OpenOCD / ST-Link utilities) to flash the NUCLEO-F401RE

### 2. Clone the repository

```bash
git clone https://github.com/gabrielemartorano04/GabrieleMartorano_SensorSystems_26-27.git
cd GabrieleMartorano_SensorSystems_26-27
```

### 3. Build any homework project (CMake Presets)

Navigate into the desired STM32 firmware subfolder (e.g., `homework_11/homework_11` or `homework_07/homework_07B`) and build with the included `CMakePresets.json`:

```bash
cd homework_11/homework_11
cmake --preset Debug
cmake --build --preset Debug
```

*Output:* Compiled firmware `.elf` binary is generated inside `build/Debug/` (use `--preset Release` for an optimized release build). Alternatively, open any firmware subfolder directly in **VS Code** with the **STM32Cube for VS Code** extension to configure, build, and debug with one click.

### 4. Flash & monitor serial output

1. Connect the **ST-Nucleo F401RE** (with the PoliMi Sensor Expansion Board mounted) via USB.
2. Flash the built `.elf` binary via VS Code ST-Link debug/flash or `STM32_Programmer_CLI`:
   ```bash
   STM32_Programmer_CLI -c port=SWD -w build/Debug/homework_11.elf -v -rst
   ```
3. For UART-enabled projects (`04A`, `04B`, `05B`, `06A`, `07A`, `07B`, `08`, `09`, `11`), open a serial terminal on the ST-Link Virtual COM Port at **`115200` baud, 8N1** (e.g., VS Code Serial Monitor, PuTTY, CoolTerm, or `screen /dev/tty.usbmodem* 115200`).

---

## 🛠️ Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Floating-point values print blank in `sprintf` / `snprintf` | Ensure `-u _printf_float` is present in `target_link_options` inside `CMakeLists.txt` (already configured in `06B`, `07A`, `07B`, `08`, `09`). |
| Spurious detections on keys `4, 5, 6, 7` in `homework_11` | Expected hardware behavior: row pin `PC13` is physically shared with the NUCLEO-F401RE blue USER push-button (`B1`), which pulls `PC13` low when pressed. |
| Premature UART RX callbacks in `homework_05B` | Verify `__HAL_DMA_DISABLE_IT(&hdma_usart2_rx, DMA_IT_HT)` stays active right after `HAL_UARTEx_ReceiveToIdle_DMA`. |
| No output on the PC serial terminal | Confirm you selected the ST-Link Virtual COM Port and set **`115200` baud, 8 data bits, no parity, 1 stop bit (8N1)**. |
| `arm-none-eabi-gcc` not found during `cmake --preset Debug` | Add STM32CubeCLT or GNU Arm Embedded Toolchain binaries to your system `PATH`, or build through the STM32Cube for VS Code extension. |

---

> **Note:** All implementations, pin mappings, and register configurations rely on the *Sensor Systems* laboratory schematics, STM32F401RE reference manual/datasheet, and component datasheets (`LM75B`, `LIS2DE`, `74HC595`, `PMDB16_LCD`) provided during the course at Politecnico di Milano.


---

<p align="center">
  Featured in <a href="https://gabrielemartorano04.github.io/"><strong>Gabriele Martorano's Engineering Portfolio</strong></a> ·
  <a href="https://www.linkedin.com/in/gabrielemartorano/">LinkedIn</a> ·
  <a href="https://github.com/gabrielemartorano04">GitHub</a>
</p>
