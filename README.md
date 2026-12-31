<div align="center">

<img src="assets/hero-banner.svg" alt="Gaming Hub — STM32F401CC Bare-Metal Embedded Gaming Console" width="100%" />

<br />

<img src="assets/typing-subtitle.svg" alt="Gaming Hub Feature Ticker" width="100%" />

<br /><br />

<!-- Core Tech & Repo Badges -->
<p>
  <img src="https://img.shields.io/badge/MCU-STM32F401CC-00D9F5?style=for-the-badge&logo=stmicroelectronics&logoColor=060913" alt="STM32F401CC" />
  <img src="https://img.shields.io/badge/Core-ARM_Cortex--M4-00F5A0?style=for-the-badge&logo=arm&logoColor=060913" alt="ARM Cortex-M4" />
  <img src="https://img.shields.io/badge/Language-Bare--Metal_C-FF9F1C?style=for-the-badge&logo=c&logoColor=060913" alt="Bare-Metal C" />
  <img src="https://img.shields.io/badge/Custom_Drivers-12_Modules-A78BFA?style=for-the-badge&logo=microchip&logoColor=060913" alt="12 Custom Drivers" />
  <img src="https://img.shields.io/badge/Games-4_Playable-FB7185?style=for-the-badge&logo=gamepad&logoColor=060913" alt="4 Games" />
</p>

<p>
  <a href="https://github.com/PhantomMW/Gaming-Hub/blob/main/LICENSE"><img src="https://img.shields.io/github/license/PhantomMW/Gaming-Hub?style=flat-square&color=00F5A0&labelColor=0B132B" alt="MIT License" /></a>
  <a href="https://github.com/PhantomMW/Gaming-Hub/stargazers"><img src="https://img.shields.io/github/stars/PhantomMW/Gaming-Hub?style=flat-square&color=FF9F1C&labelColor=0B132B" alt="GitHub Stars" /></a>
  <a href="https://github.com/PhantomMW/Gaming-Hub/network/members"><img src="https://img.shields.io/github/forks/PhantomMW/Gaming-Hub?style=flat-square&color=00D9F5&labelColor=0B132B" alt="GitHub Forks" /></a>
  <a href="https://github.com/PhantomMW/Gaming-Hub/issues"><img src="https://img.shields.io/github/issues/PhantomMW/Gaming-Hub?style=flat-square&color=A78BFA&labelColor=0B132B" alt="GitHub Issues" /></a>
  <a href="https://github.com/PhantomMW/Gaming-Hub/actions"><img src="https://img.shields.io/github/actions/workflow/status/PhantomMW/Gaming-Hub/publish-package.yml?style=flat-square&label=GHCR%20Build&color=22C55E&labelColor=0B132B" alt="GHCR Build" /></a>
  <img src="https://img.shields.io/badge/Status-Working_Hardware_Prototype-00F5A0?style=flat-square&labelColor=0B132B" alt="Working Hardware Prototype" />
</p>

<!-- Quick Navigation Bar -->
<p>
  <a href="#-overview"><strong>Overview</strong></a> &nbsp;•&nbsp;
  <a href="#-games-arcade"><strong>Games</strong></a> &nbsp;•&nbsp;
  <a href="#-hardware-architecture"><strong>Architecture</strong></a> &nbsp;•&nbsp;
  <a href="#-complete-stm32f401cc-pinout"><strong>Pinout</strong></a> &nbsp;•&nbsp;
  <a href="#-controls-ir-protocol--display-modes"><strong>Controls &amp; IR</strong></a> &nbsp;•&nbsp;
  <a href="#-dds-audio-engine--8-bit-r-2r-dac"><strong>DDS Audio</strong></a> &nbsp;•&nbsp;
  <a href="#-bare-metal-software-architecture"><strong>Drivers</strong></a> &nbsp;•&nbsp;
  <a href="#-build-flash--docker"><strong>Build &amp; Docker</strong></a> &nbsp;•&nbsp;
  <a href="#-author"><strong>Author</strong></a>
</p>

</div>

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🎯 Overview

**Gaming Hub** is a **100% bare-metal embedded gaming console** built from the ground up in **pure register-level C** for the **STM32F401CC (ARM Cortex-M4)** microcontroller — with **zero STM32 HAL runtime dependencies**.

Every peripheral driver — from `RCC`, `GPIO`, `NVIC`, `EXTI`, `SPI1`, `TIM2/TIM3`, and `SysTick` up to the **ST7735S 1.8" color TFT**, **dual-74HC595 8×8 LED matrix**, **interrupt-driven NEC IR decoder**, **8-bit R-2R resistor-ladder DAC**, and **8 kHz DDS audio synthesizer** — is custom-engineered in a clean, layered **MCAL → HAL → Application** architecture.

<table>
  <tr>
    <td width="25%" align="center">
      <h3>⚡ 100% Bare-Metal</h3>
      <p>12 custom register-level drivers written directly against STM32F401CC memory-mapped registers — zero HAL overhead.</p>
    </td>
    <td width="25%" align="center">
      <h3>🖥️ Dual-Display Engine</h3>
      <p>1.8" 128×160 RGB565 TFT over 8 MHz SPI1 with flicker-free partial redraws + multiplexed 8×8 LED matrix companion.</p>
    </td>
    <td width="25%" align="center">
      <h3>📡 Unified Dual Input</h3>
      <p>Seamless fusion of physical push buttons and a 5-state NEC IR remote decoder (<code>EXTI7 + TIM3</code>) via one unified API.</p>
    </td>
    <td width="25%" align="center">
      <h3>🎵 Real-Time DDS Audio</h3>
      <p>TIM2 8 kHz interrupt synthesizer with 32-bit phase accumulator, soft-attack anti-pop envelope &amp; 8-bit R-2R ladder DAC.</p>
    </td>
  </tr>
</table>

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🎮 Games Arcade

<div align="center">
  <img src="assets/games-showcase.svg" alt="Live Animated Preview of Math Quiz, Memory Match, Snake, and Music Maker" width="100%" />
</div>

<br />

### 1. 🧮 Math Quiz
> Fast-paced mental arithmetic challenge with custom pixel-drawn operators and balanced question generation.

- **8 Questions per Round**: Cycles deterministically across all four operations (**`+`**, **`-`**, **`×`**, **`÷`**) from a randomized starting offset — guaranteeing every operation appears **twice** per round while eliminating low-bit LCG bias.
- **Custom Vector-Style Operator Rendering**: Arithmetic symbols are rendered directly with primitives rather than relying on font glyphs, ensuring razor-sharp legibility on the 128×160 display.
- **4 Unique Multiple-Choice Boxes**: Arranged in a `2×2` interactive grid with duplicate-answer filtering and live partial-box selection highlighting.
- **Score & Feedback**: Instant `CORRECT` / `WRONG` feedback screens, dedicated piezo buzzer melodies, and automatic `HighScoreMath` tracking (`0–8`).

---

### 2. 🧠 Memory Match
> Classic pair-matching concentration game on a `2×4` card matrix with difficulty-scaled peek windows.

- **8 Cards (4 Pairs)**: Cards start concealed behind `?` tiles and flip cleanly to reveal high-contrast numeric pairs (`1–4`).
- **Live HUD Telemetry**: Real-time `MOVES` and `PAIRS` counters updated via localized rectangle fills (no full-screen flicker).
- **Adaptive Peek Delay**: Mismatched pairs remain visible for **1200 ms (Easy)**, **800 ms (Medium)**, or **500 ms (Hard)** before flipping back.
- **Victory & Record Tracking**: Tracks fewest moves to clear (`BestMovesMemory`) with distinct `Click`, `Match`, `Mismatch`, `Win`, and `NewHighScore` SFX.

---

### 3. 🐍 Snake
> Classic arcade Snake running on a `20×16` bordered TFT playfield with toroidal screen wrap-around.

- **Playfield Specs**: `120×96 px` arena using `6×6 px` blocks (initial length `5`, max length `30`), vivid green head, light-gray body, and orange food targets.
- **Toroidal Wrap-Around & Collision**: Crossing any arena wall seamlessly wraps the snake to the opposite side; self-collision triggers the `GAME OVER` summary screen.
- **3-Button Arcade Steering**: Ergonomic rotational steering engineered for a 3-button / IR layout — **`UP`** turns **counter-clockwise**, **`DOWN`** turns **clockwise**, and **`SELECT`** exits cleanly to the menu.
- **Difficulty Speed Scaling**: Dynamic frame tick driven by `SysTick_DelayMs()` at **240 ms (Easy)**, **180 ms (Medium)**, and **120 ms (Hard)**.

---

### 4. 🎵 Music Maker
> Interactive 2-octave Direct Digital Synthesis (DDS) tone generator outputting real analog waveforms over an 8-bit R-2R DAC.

- **14 Musical Notes Across 2 Octaves**: Full diatonic range from **`DO4` (261.63 Hz)** through **`SI5` (987.77 Hz)** displayed in large 3× scaled typography.
- **Play & Sustain Controls**:
  - **`UP` / `PREV`**: Cycle to the next musical note.
  - **`SELECT` (Physical Button)**: Plays and sustains the sine wave while held; **long-press hold** exits cleanly to the main menu.
  - **`SELECT` (IR Remote)**: Plays a crisp **250 ms** musical burst automatically.
- **Live LED Equalizer**: Displays a 4-bar equalizer visualization on the 8×8 LED matrix whenever `BOTH` display mode is active.

<img src="assets/neon-divider.svg" alt="" width="100%" />

## ⚙️ Hardware Architecture

<div align="center">
  <img src="assets/hardware-architecture.svg" alt="STM32F401CC System Hardware Architecture and Bus Topology" width="100%" />
</div>

<br />

### 🧰 Bill of Materials (BOM)

| Component | Key Specification | Interface / Role |
| :--- | :--- | :--- |
| **STM32F401CC** | ARM Cortex-M4 • 256 KB Flash • 64 KB SRAM • 16 MHz HSI (PLL up to 84 MHz) | Main MCU running bare-metal firmware |
| **ST7735S 1.8" TFT** | 128×160 px • RGB565 (16-bit color) • BGR color order | Primary UI & game canvas via `SPI1` @ 8 MHz |
| **8×8 LED Matrix** | 64 discrete LEDs • row-by-row multiplexed | Companion game icons & music equalizer |
| **2× 74HC595** | Cascaded 8-bit SIPO shift registers (16-bit serial frame) | Drives 8 rows (LSB byte) + 8 columns (MSB byte) |
| **IR Receiver + NEC Remote** | 38 kHz demodulator • Active-low open-collector output | Wireless navigation via `EXTI7` + `TIM3` |
| **3× Tactile Push Buttons** | Active-low with STM32 internal pull-up resistors | Physical `UP`, `DOWN`, and `SELECT` inputs |
| **Piezo Buzzer** | Active/digital GPIO-driven sounder | 10 distinct UI & gameplay sound effects |
| **8-Bit R-2R Resistor Ladder** | Discrete resistor-ladder DAC + 3.5 mm audio jack | 256-level analog sine-wave output for Music Maker |

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🔌 Complete STM32F401CC Pinout

All pin assignments below are verified directly against the driver headers and source files (`ST7735S_config.h`, `LED_MATRIX_program.c`, `DAC_program.c`, `IR_program.c`, and `main.c`).

| Subsystem | Signal / Function | STM32 Pin | Mode / Peripheral | Notes |
| :--- | :--- | :---: | :--- | :--- |
| **ST7735S TFT** | `SPI1_SCK` | `PA5` | `AF5` • Very High Speed | SPI Mode 0 (`CPOL=0, CPHA=0`), 8 MHz |
| **ST7735S TFT** | `SPI1_MOSI` | `PA7` | `AF5` • Very High Speed | 8-bit MSB-first, software NSS |
| **ST7735S TFT** | `CS` (Chip Select) | `PA4` | Output Push-Pull | Active-low display select |
| **ST7735S TFT** | `DC / A0` (Data/Cmd) | `PA6` | Output Push-Pull | `LOW` = Command, `HIGH` = Pixel/Data |
| **ST7735S TFT** | `RST` (Reset) | `PA3` | Output Push-Pull | Hardware reset sequence on boot |
| **74HC595 ×2 (Matrix)** | `DATA` (`DS / SER`) | `PA0` | Output Push-Pull | 16-bit serial shift stream (MSB first) |
| **74HC595 ×2 (Matrix)** | `CLOCK` (`SHCP`) | `PA1` | Output Push-Pull | Rising-edge shift clock |
| **74HC595 ×2 (Matrix)** | `LATCH` (`STCP`) | `PA2` | Output Push-Pull | Rising-edge parallel output latch |
| **8-Bit R-2R DAC** | `DAC Bit 0` (LSB) | `PA8` | Output Push-Pull | Weight `2⁰` (1) |
| **8-Bit R-2R DAC** | `DAC Bit 1` | `PA9` | Output Push-Pull | Weight `2¹` (2) |
| **8-Bit R-2R DAC** | `DAC Bit 2` | `PA10` | Output Push-Pull | Weight `2²` (4) |
| **8-Bit R-2R DAC** | `DAC Bit 3` | `PA11` | Output Push-Pull | Weight `2³` (8) |
| **8-Bit R-2R DAC** | `DAC Bit 4` | `PA12` | Output Push-Pull | Weight `2⁴` (16) |
| **8-Bit R-2R DAC** | `DAC Bit 5` | `PC15` | Output Push-Pull | Weight `2⁵` (32) |
| **8-Bit R-2R DAC** | `DAC Bit 6` | `PC13` | Output Push-Pull | Weight `2⁶` (64) |
| **8-Bit R-2R DAC** | `DAC Bit 7` (MSB) | `PC14` | Output Push-Pull | Weight `2⁷` (128) |
| **User Controls** | `UP` Button | `PB0` | Input Pull-Up | Active-low |
| **User Controls** | `DOWN` Button | `PB1` | Input Pull-Up | Active-low |
| **User Controls** | `SELECT` Button | `PB3` | Input Pull-Up | Active-low |
| **Feedback** | Piezo Buzzer | `PB6` | Output Push-Pull | Active-high pulse patterns |
| **Wireless Input** | IR Receiver | `PB7` | Input Pull-Up • `EXTI7` | Both edges (`EXTI9_5_IRQHandler`, IRQ 23) + `TIM3` |

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🎛️ Controls, IR Protocol & Display Modes

### 🕹️ Unified Dual-Input Mapping

`Input_ReadPin()` transparently merges physical button reads with decoded NEC IR commands so every menu and game works seamlessly from either controller:

| Action | Physical Button (`GPIOB`) | NEC IR Button | NEC 32-Bit Hex Code | Menu / Game Behavior |
| :--- | :---: | :---: | :---: | :--- |
| **UP** | `PB0` | `PREV` | `0x00FF44BB` | Previous menu item • Snake turn CCW • Next note |
| **DOWN** | `PB1` | `NEXT` | `0x00FF40BF` | Next menu item • Snake turn CW |
| **SELECT** | `PB3` | `SELECT` | `0x00FF43BC` | Confirm / flip card / play note / exit game |

<details>
<summary><strong>📡 Deep Dive: Interrupt-Driven NEC IR Decoder FSM (<code>src/IR_program.c</code>)</strong></summary>

<br />

- **Timing Engine**: `TIM3` runs as a free-running 16-bit microsecond counter (`Prescaler = 15`, `ARR = 65535` → `1 µs/tick` @ 16 MHz) with wrap-around-safe delta calculation (`IR_Elapsed()`).
- **5-State Edge FSM**: `IDLE` → `LEADER_HIGH` (8.5–9.5 ms low) → `DATA_HIGH` (4.0–5.0 ms high) → `BIT_LOW` (300–800 µs) → `BIT_HIGH` (`0` = 300–800 µs, `1` = 1300–1900 µs).
- **Frame Integrity**: Validates full 32-bit NEC complement checksums (`(Byte0 ^ Byte1) == 0xFF` and `(Byte2 ^ Byte3) == 0xFF`) before setting `IR_FrameReady`.
- **Race-Free Readout**: `IR_GetKey()` brackets shared state access inside a Cortex-M4 critical section (`cpsid i` / `cpsie i`).

</details>

### 🖥️ Dual Display Modes & 8×8 LED Matrix Multiplexing

Users can switch live between **`BOTH`** (ST7735S TFT + 8×8 LED Matrix) and **`TFT ONLY`** (disables LED matrix output) from the Settings menu. In `BOTH` mode, `LED_MATRIX_Refresh()` shifts a 16-bit word (`(ColumnData << 8) | (1 << CurrentRow)`) across two cascaded `74HC595` registers to multiplex the actual icons defined in `src/LED_MATRIX_program.c`:

<div align="center">
  <img src="assets/led-matrix-demo.svg" alt="8x8 LED Matrix Actual Firmware Bitmap Frames and Row-Scan Multiplexing" width="100%" />
</div>

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🔊 DDS Audio Engine & 8-Bit R-2R DAC

<div align="center">
  <img src="assets/audio-dds-pipeline.svg" alt="Direct Digital Synthesis 8 kHz Audio Engine to 8-Bit R-2R Ladder DAC Pipeline" width="100%" />
</div>

<br />

### How the Real-Time Synthesizer Works (`src/AUDIO_program.c`, `src/DAC_program.c`)
- **Hardware Sample Clock**: `TIM2` generates a rock-solid **8 kHz update interrupt** (`IRQ 28`, `ARR = (16,000,000 / 8,000) - 1 = 1999`, period = `125 µs`).
- **32-Bit Phase Accumulator**: Each ISR tick advances `Audio_Phase += Audio_PhaseStep` and extracts the top 5 bits (`Audio_Phase >> 27`) to index a 32-sample sine lookup table (`Audio_Data[32]`).
- **Click-Free Soft Attack**: `AUDIO_ApplyVolume()` scales samples symmetrically around the DC midpoint (`128`), ramping `Audio_Volume` from `0 → 255` in steps of `+8` per sample (~4 ms fade-in), and parks the DAC cleanly at `DAC_Write(128U)` when stopped.
- **10 Distinct Piezo Buzzer SFX (`PB6`)**: `Click`, `Select`, `Correct`, `Wrong`, `Match`, `Mismatch`, `Eat`, `Win`, `GameOver`, and `NewHighScore` — all globally muteable via **Settings → Sound**.

<details>
<summary><strong>🎹 Full 14-Note Frequency &amp; 32-Bit DDS Phase-Step Table (DO4–SI5)</strong></summary>

<br />

| Note | Musical Pitch | Exact Frequency | `Audio_PhaseStep` (`u32`) | Octave |
| :---: | :---: | :---: | :---: | :---: |
| `DO4` | C4 | 261.63 Hz | `140,461,537` | Octave 4 |
| `RE4` | D4 | 293.66 Hz | `157,657,512` | Octave 4 |
| `MI4` | E4 | 329.63 Hz | `176,968,759` | Octave 4 |
| `FA4` | F4 | 349.23 Hz | `187,491,429` | Octave 4 |
| `SOL4` | G4 | 392.00 Hz | `210,453,398` | Octave 4 |
| `LA4` | A4 | 440.00 Hz | `236,223,201` | Octave 4 |
| `SI4` | B4 | 493.88 Hz | `265,149,806` | Octave 4 |
| `DO5` | C5 | 523.25 Hz | `280,923,074` | Octave 5 |
| `RE5` | D5 | 587.33 Hz | `315,315,024` | Octave 5 |
| `MI5` | E5 | 659.25 Hz | `353,937,518` | Octave 5 |
| `FA5` | F5 | 698.46 Hz | `374,982,858` | Octave 5 |
| `SOL5` | G5 | 783.99 Hz | `420,906,796` | Octave 5 |
| `LA5` | A5 | 880.00 Hz | `472,446,402` | Octave 5 |
| `SI5` | B5 | 987.77 Hz | `530,299,612` | Octave 5 |

</details>

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🎚️ Difficulty Scaling & Settings Menu

### Difficulty Matrix

| Parameter | 🟢 EASY | 🟡 MEDIUM *(Default)* | 🔴 HARD |
| :--- | :---: | :---: | :---: |
| **Math Quiz** (`×` / `÷` operand ceiling) | Up to `20 × 20` | Up to `40 × 40` | Up to `80 × 60` |
| **Memory Match** (mismatch peek time) | `1200 ms` | `800 ms` | `500 ms` |
| **Snake** (step interval / speed) | `240 ms` (Relaxed) | `180 ms` (Arcade) | `120 ms` (Turbo) |

### Settings Menu (6 Interactive Options)
Both the Main Menu and Settings Menu use **localized partial-row redraws** (`UpdateMainMenuSelection()` / `UpdateSettingsSelection()`) to eliminate full-screen TFT flicker:

1. **🔊 Sound** — Toggle `ON` / `OFF` globally (controls both Piezo Buzzer SFX and DAC audio output).
2. **🎚️ Difficulty** — Cycle live across `EASY` → `MED` → `HARD`.
3. **🖥️ Display** — Switch between `BOTH` (TFT + 8×8 LED Matrix) and `TFT` (TFT only).
4. **🏆 High Scores** — View best scores for Math Quiz, Memory Match (fewest moves), and Snake.
5. **♻️ Reset Scores** — Clears all session records with a dedicated confirmation screen.
6. **↩️ Back** — Returns smoothly to the Main Menu.

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🏗️ Bare-Metal Software Architecture

```mermaid
flowchart TB
    subgraph APP["🎮 Application Layer (src/main.c)"]
        direction LR
        UI["Welcome, Main Menu & Settings<br/>(Partial-Redraw UI)"]
        G1["Math Quiz"]
        G2["Memory Match"]
        G3["Snake"]
        G4["Music Maker"]
        INP["Unified Input_ReadPin()<br/>+ Buzzer SFX Engine"]
    end

    subgraph HAL["🧩 Hardware Abstraction Layer (5 Custom Drivers)"]
        direction LR
        TFT["ST7735S<br/>128×160 RGB565 + Font"]
        MAT["LED_MATRIX<br/>Dual 74HC595 Mux"]
        IR["IR<br/>NEC 5-State FSM"]
        AUD["AUDIO<br/>8 kHz DDS Sine Engine"]
        DAC["DAC<br/>8-Bit R-2R Output"]
    end

    subgraph MCAL["⚙️ Microcontroller Abstraction Layer (7 Bare-Metal Drivers)"]
        direction LR
        RCC["RCC<br/>Clock Gating / PLL"]
        GPIO["GPIO<br/>Port & AF Control"]
        SPI["SPI1<br/>8 MHz Mode 0"]
        TIM["TIM2 / TIM3<br/>8 kHz & 1 µs"]
        EXTI["EXTI + NVIC<br/>IRQ 23 & IRQ 28"]
        STK["SysTick<br/>24-Bit µs / ms"]
    end

    UI & G1 & G2 & G3 & G4 --> TFT
    UI & G1 & G2 & G3 & G4 --> MAT
    INP --> IR
    INP --> GPIO
    G4 --> AUD --> DAC

    TFT --> SPI & GPIO & STK
    MAT --> GPIO
    IR --> EXTI & TIM & GPIO
    AUD --> TIM & EXTI
    DAC --> GPIO
    SPI & TIM & EXTI & GPIO --> RCC
```

### 📦 Driver Module Breakdown

| Layer | Module | Files | Technical Responsibility |
| :---: | :--- | :--- | :--- |
| **MCAL** | `RCC` | `RCC_interface.h`, `RCC_config.h`, `RCC_program.c` | AHB1/APB1/APB2 clock gating; HSI/HSE/PLL support up to 84 MHz |
| **MCAL** | `GPIO` | `GPIO_interface.h`, `GPIO_program.c` | Pin direction, push-pull/open-drain, speed, pull-up/down, AF0–AF15 |
| **MCAL** | `NVIC` | `NVIC_interface.h`, `NVIC_program.c` | Cortex-M4 interrupt enable/disable, pending flag management |
| **MCAL** | `EXTI` | `EXTI_interface.h`, `EXTI_program.c` | SYSCFG port mapping & dual-edge interrupt triggers (`EXTI7`) |
| **MCAL** | `TIM` | `TIM_interface.h`, `TIM_config.h`, `TIM_program.c` | Hardware timers, callbacks, PWM/IC helpers (`TIM2`, `TIM3`) |
| **MCAL** | `SysTick` | `SysTick_interface.h`, `SysTick_config.h`, `SysTick_program.c` | 24-bit core timer blocking `µs`/`ms` delays & interrupt hooks |
| **MCAL** | `SPI` | `SPI_interface.h`, `SPI_program.c` | Full-duplex `SPI1` master @ 8 MHz (`CPOL=0, CPHA=0`, 8-bit MSB) |
| **HAL** | `ST7735S` | `ST7735S_interface.h`, `ST7735S_config.h`, `ST7735S_font.h`, `ST7735S_program.c` | 128×160 RGB565 primitives, scalable 5×7 font, RGB565 images, rotations |
| **HAL** | `LED_MATRIX` | `LED_MATRIX_interface.h`, `LED_MATRIX_program.c` | 16-bit bit-banged dual `74HC595` multiplexing & game icon library |
| **HAL** | `IR` | `IR_interface.h`, `IR_program.c` | Interrupt-driven NEC infrared protocol decoder with XOR verification |
| **HAL** | `DAC` | `DAC_interface.h`, `DAC_program.c` | 8-bit parallel output mapping across `PA8–PA12` and `PC13–PC15` |
| **HAL** | `AUDIO` | `AUDIO_interface.h`, `audio_data.h`, `AUDIO_program.c` | 8 kHz DDS sine-wave tone generator with soft attack volume envelope |

<details>
<summary><strong>📁 Full Repository Tree</strong></summary>

```text
Gaming-Hub/
├── .github/workflows/
│   └── publish-package.yml      # Automated GHCR Docker build environment publisher
├── assets/                      # Animated SVG architecture, game previews & visuals
├── include/                     # Bare-metal driver interfaces, private regs & configs
│   ├── STD_Types.h              # Fixed-width integer types (u8, u16, u32)
│   ├── Bit_Math.h               # Register bit-manipulation macros
│   ├── RCC_*.h                  # Reset & Clock Control
│   ├── GPIO_*.h                 # General-Purpose I/O
│   ├── NVIC_*.h / EXTI_*.h      # Interrupt controllers
│   ├── TIM_*.h / SysTick_*.h    # Hardware & Cortex-M4 core timers
│   ├── SPI_*.h                  # Serial Peripheral Interface
│   ├── ST7735S_*.h              # 1.8" 128x160 TFT driver + 5x7 font
│   ├── LED_MATRIX_interface.h   # Dual 74HC595 8x8 matrix driver
│   ├── IR_interface.h           # NEC IR remote decoder
│   └── DAC_*.h / AUDIO_*.h      # 8-bit R-2R DAC + 32-sample sine LUT
├── src/
│   ├── main.c                   # UI, menu system, 4 games, buzzer SFX & state logic
│   └── *_program.c              # 12 bare-metal driver implementations
├── ldscripts/                   # STM32F401CC linker scripts (256KB Flash / 64KB RAM)
├── system/                      # Startup vector table & CMSIS headers
├── Dockerfile                   # Ubuntu 24.04 + gcc-arm-none-eabi toolchain container
├── .project / .cproject         # GNU ARM Eclipse CDT project configuration
├── LICENSE                      # MIT License
└── README.md
```

</details>

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🚀 Build, Flash & Docker

### Option 1 — Eclipse / GNU ARM Embedded Toolchain (Recommended for Flashing)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PhantomMW/Gaming-Hub.git
   cd Gaming-Hub
   ```
2. **Import into Eclipse (GNU MCU Eclipse / STM32CubeIDE):**
   - `File` → `Import...` → `Existing Projects into Workspace` → select `Gaming-Hub`.
3. **Build the firmware:**
   - Target MCU: **`STM32F401xC`** (`-mcpu=cortex-m4`, soft-float ABI, `256 KB Flash` / `64 KB RAM`).
   - Run **Build Project** (`Ctrl + B`) to generate the `.elf` / `.hex` / `.bin` image.
4. **Flash to STM32F401CC:**
   - Connect an **ST-Link V2** debugger (`SWDIO`, `SWCLK`, `GND`, `3.3V`) and flash via STM32CubeProgrammer, OpenOCD, or Eclipse Run/Debug.
5. **Wire & Play:**
   - Connect the ST7735S TFT, dual-74HC595 LED matrix, 3 buttons, IR receiver, buzzer, and 8-bit R-2R DAC according to the [Complete Pinout](#-complete-stm32f401cc-pinout) table and press **`SELECT`** on the welcome screen!

### Option 2 — Reproducible ARM GCC Docker Environment (GHCR)

This repository includes a `Dockerfile` and GitHub Actions workflow that publish a pre-configured Ubuntu 24.04 + `gcc-arm-none-eabi` build environment to **GitHub Container Registry (GHCR)**:

```bash
# Pull the pre-built ARM toolchain container
docker pull ghcr.io/phantommw/gaming-hub-build:latest

# Launch an interactive build shell with the repo mounted
docker run --rm -it ghcr.io/phantommw/gaming-hub-build:latest
```

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 🧩 Embedded Concepts & Roadmap

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>✅ Core Embedded Engineering Concepts</h3>
      <ul>
        <li>Direct register-level peripheral driver design (zero HAL)</li>
        <li>Layered MCAL / HAL / Application architecture</li>
        <li>High-speed <code>SPI1</code> (8 MHz) graphics &amp; flicker-free partial UI redraws</li>
        <li>Cascaded <code>74HC595</code> shift-register serial shifting &amp; LED multiplexing</li>
        <li>Interrupt-driven NEC infrared FSM (<code>EXTI7</code> + <code>TIM3</code> 1 µs ticks)</li>
        <li><code>TIM2</code> 8 kHz real-time DDS audio synthesis &amp; 8-bit R-2R DAC</li>
        <li>Race-free ISR-to-main communication via Cortex-M4 critical sections</li>
        <li>Containerized ARM GCC toolchain via Docker &amp; GitHub Actions</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔮 Future Roadmap</h3>
      <ul>
        <li>☐ Persistent high-score storage in internal Flash / external EEPROM</li>
        <li>☐ DMA-accelerated SPI1 framebuffer transfers for higher FPS</li>
        <li>☐ Enable 84 MHz PLL runtime clock profile for advanced effects</li>
        <li>☐ Polyphonic / multi-waveform (square, triangle, sawtooth) Music Maker</li>
        <li>☐ New classic arcade games (Tetris, Pong, Flappy Bird)</li>
        <li>☐ KiCad custom PCB schematic &amp; 3D-printed handheld enclosure</li>
      </ul>
    </td>
  </tr>
</table>

<img src="assets/neon-divider.svg" alt="" width="100%" />

## 👨‍💻 Author

<div align="center">

<table>
  <tr>
    <td align="center" width="160">
      <a href="https://github.com/PhantomMW">
        <img src="https://avatars.githubusercontent.com/u/192378215?v=4" width="120" alt="Mohammed Wael Nabil" />
      </a>
    </td>
    <td align="left">
      <h3>Mohammed Wael Nabil &nbsp;<code>@PhantomMW</code></h3>
      <p><strong>Mechatronics Engineering Student</strong> • Embedded Systems, Robotics &amp; AI • 📍 Giza, Egypt</p>
      <p>Designed, architected, and engineered <strong>Gaming Hub</strong> end-to-end — from 12 register-level STM32F401CC drivers and flicker-free ST7735S TFT graphics to dual-74HC595 LED multiplexing, interrupt-driven NEC IR decoding, 8 kHz DDS R-2R DAC audio synthesis, and containerized ARM GCC builds.</p>
      <p>
        <a href="https://github.com/PhantomMW"><img src="https://img.shields.io/badge/GitHub-PhantomMW-00F5A0?style=for-the-badge&logo=github&logoColor=060913" alt="GitHub" /></a>
        <a href="https://www.linkedin.com/in/mohammed-wael-nabil"><img src="https://img.shields.io/badge/LinkedIn-Connect-00D9F5?style=for-the-badge&logo=linkedin&logoColor=060913" alt="LinkedIn" /></a>
        <a href="https://phantommw.vercel.app"><img src="https://img.shields.io/badge/Portfolio-phantommw.vercel.app-FF9F1C?style=for-the-badge&logo=vercel&logoColor=060913" alt="Portfolio" /></a>
      </p>
    </td>
  </tr>
</table>

</div>

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.

<br />

<div align="center">
  <img src="assets/footer-wave.svg" alt="Gaming Hub — Crafted in Bare-Metal C for STM32F401CC" width="100%" />
</div>
