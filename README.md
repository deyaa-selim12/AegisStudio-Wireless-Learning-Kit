# 🛡️ Aegis Studio — Wireless Communication Learning Kit

[![Live Dashboard](https://img.shields.io/badge/Live%20Dashboard-AegisStudio%20Monitor-0D9488?style=flat-square&logo=vercel)](https://aegisstudio-lab.vercel.app/)
[![MCU](https://img.shields.io/badge/MCU-ESP32%20Dual--Core%20240MHz-blue?style=flat-square)](https://www.espressif.com/)
[![RF](https://img.shields.io/badge/RF-nRF24L01%2B%202.4GHz%20GFSK-teal?style=flat-square)](#rf-physical-layer-settings-digitalino)
[![Security](https://img.shields.io/badge/Crypto-XTEA%20%7C%20AES--CTR%20%7C%20AES--CCM-brightgreen?style=flat-square)](#security-modes-comparison)
[![PCB](https://img.shields.io/badge/Hardware-KiCad%2010%202--Layer%20PCB-orange?style=flat-square)](#hardware--custom-pcb-design)
[![CAD](https://img.shields.io/badge/Enclosure-SolidWorks%203D%20CAD-lightgrey?style=flat-square)](#repository-structure)
[![Course](https://img.shields.io/badge/Course-ECE%20341%20Digital%20Communications-navy?style=flat-square)](#team--credits)

> **An interactive, benchtop Wireless Communication Learning Kit & Secure RF Testbed** built on symmetric **ESP32 + nRF24L01+** hardware nodes, custom 2-layer PCBs, and 3D-designed enclosures. Designed to demonstrate end-to-end digital communications, `GFSK` modulation, co-channel `Wi-Fi` interference, `Stop-and-Wait ARQ`, and real-time cryptographic protection against **Eavesdropping**, **Tampering**, and **Replay Attacks**.
>
> 🌐 **Live Web Dashboard:** [**AegisStudio · Live Lab Monitor**](https://aegisstudio-lab.vercel.app/) — Real-time packet telemetry, latency splitter, security alerts, and interactive lab report generator.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [System Architecture](#-system-architecture)
- [Repository Structure](#-repository-structure)
- [Hardware & Custom PCB Design](#-hardware--custom-pcb-design)
- [Pinout & Safety Guidelines](#-pinout--safety-guidelines)
- [Firmware, Frame Format & Cryptography](#-firmware-frame-format--cryptography)
- [Keypad Commands Catalog](#-keypad-commands-catalog)
- [Live Dashboard & Serial Telemetry Protocol](#-live-dashboard--serial-telemetry-protocol)
- [Experimental Results & Highlights](#-experimental-results--highlights)
- [Getting Started (Build & Flash)](#-getting-started-build--flash)
- [Documentation Library](#-documentation-library)
- [Team & Credits](#-team--credits)

---

## 🎯 Project Overview

**Aegis Studio** transforms abstract Digital Communications concepts into a hands-on laboratory kit. Using two hardware-identical transceiver stations (`NODE_A` and `NODE_B`), users can:

- **Switch live between 4 security modes** (`NONE`, `XTEA`, `AES-128 CTR`, `AES-128 CCM`) via a physical `4x4` matrix keypad.
- **Compare RF channel conditions in real time** by toggling between a clean interference-free lab channel (`CH 115` — `2515 MHz`) and a Wi-Fi-congested channel (`CH 06`).
- **Inject live security attacks** — one-button payload **Bit-Flip Tampering** (`C`) and **Replay Attack** (`#4*`) — and observe real-time defense (`Auth/CRC Error` / `BAD_TAG` and `REPLAY_REJECTED`).
- **Run automated 20-packet Burst Stress Tests (`#3*`)** measuring `PDR%`, `Throughput (pkt/s)`, isolated encryption latency (`EncMs`), round-trip air time (`AirMs`), retry counts, and dynamic `LQI%`.
- **Stream structured telemetry** (`CSV_TX` / `CSV_RX` over USB Serial at `115200 baud` in `Digital.ino`, and Wi-Fi HTTP/Firebase in the full [**AegisStudio · Live Lab Monitor**](https://aegisstudio-lab.vercel.app/) ecosystem) for live visualization and **MATLAB / Simulink** comparison.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    KP["4x4 Matrix Keypad"] --> TX["ESP32 Node A (TX/RX)"]
    TX --> LCD1["LCD 16x2 (I2C)"]
    TX <-->|VSPI| RF1["nRF24L01+ (2.4 GHz GFSK)"]
    RF1 <-->|"CH 115 (Clean) / CH 06 (Congested)"| RF2["nRF24L01+ (2.4 GHz GFSK)"]
    RF2 <-->|VSPI| RX["ESP32 Node B (RX/TX)"]
    RX --> LCD2["LCD 16x2 (I2C)"]
    TX -->|"Telemetry (Serial CSV / Wi-Fi)"| WEB["Web Monitoring Dashboard & MATLAB"]
    RX -->|"Telemetry (Serial CSV / Wi-Fi)"| WEB
```

---

## 📂 Repository Structure

```text
Digital/
├── Digital.ino                                  # Complete ESP32 firmware (Multi-cipher, ARQ, Key Rotation, Telemetry)
├── Report.pdf                                   # Official ECE 341 Final Project Report (Aegis Studio)
├── ESP32_TestBoard_Wiring_Guide.docx            # Complete breadboard/test-board wiring & pre-power checklist
├── المرجع التقني الشامل لتطوير لوحة التحكم (Web Dashboard).pdf  # Web Dashboard integration & JSON/CSV telemetry spec
├── boxrx.SLDPRT                                 # SolidWorks 3D CAD — Bottom enclosure housing
├── boxup.SLDPRT                                 # SolidWorks 3D CAD — Top enclosure lid (flush-mount LCD & Keypad)
│
├── Digital_project/                             # Custom Hardware & 2-Layer PCB Design (KiCad 10)
│   ├── Digital.kicad_pro                        # KiCad project configuration
│   ├── Digital.kicad_sch                        # Complete electrical schematic
│   ├── Empty_Project.kicad_pcb                  # Custom 2-layer FR-4 PCB layout (1.6 mm) with Antenna Keepout
│   ├── Digital.step                             # Exported 3D STEP model of assembled PCB
│   ├── Empty_Project_Custom.kicad_sym           # Custom schematic symbols
│   ├── Empty_Project.pretty/                    # Custom footprints (DC-005 5.5x2.1mm THT barrel jack)
│   ├── fp-lib-table & sym-lib-table             # KiCad symbol & footprint library tables
│   └── Empty_Project_drc_violations.json        # KiCad Design Rule Check (DRC) report
│
└── pdfs/                                        # Comprehensive Study Guides & Technical Documentation (Arabic/English)
    ├── 01_Project_Overview.pdf                  # Full project architecture, frame layout & keypad reference
    ├── 02_Encryption_Deep_Dive.pdf              # Detailed cryptography guide (XTEA, AES-CTR, AES-CCM, MIC, AAD, Nonce)
    ├── 03_nRF24L01_Modulation_Channels.pdf      # nRF24L01+ RF deep dive, GFSK modulation & channel analysis
    ├── 04_Web_Dashboard_Integration.pdf         # Web Serial / Dashboard telemetry architecture & KPI formulas
    ├── 05_AegisStudio_Final_Report_Guide.pdf    # Page-by-page walkthrough of the final report & MATLAB/HW plots
    ├── 06_Hardware_Presentation_CheatSheet.pdf  # 3x3 hardware defense guide + annotated nRF24L01+ anatomy diagram
    ├── AegisStudio Defense Questions Guide.pdf  # Team defense Q&A bank
    ├── خطة التطوير والهوية الجديدة للمشروع (1).pdf
    └── ملخص المشروع وكتالوج أوامر التشغيل.pdf
```

---

## 🔧 Hardware & Custom PCB Design

Each node (`NODE_A` & `NODE_B`) uses an identical **custom 2-layer `1.6 mm` FR-4 PCB** designed in **KiCad 10**, paired with a custom **SolidWorks** enclosure (`boxrx.SLDPRT` & `boxup.SLDPRT`):

### Key Hardware Engineering Highlights
1. **Isolated Dual-Rail Power (`5V` External → Dedicated `3.3V` LDO):**
   - External `5V DC` input via `DC-005` barrel jack (`J6`) feeds a dedicated **`XBL1117-3.3` LDO regulator (`U1`)** supplying a clean, isolated `+3.3V` rail exclusively for the `nRF24L01+`—preventing `ESP32` Wi-Fi current spikes from causing RF brownouts.
2. **Multi-Stage Decoupling & Noise Suppression:**
   - Input/output bulk electrolytic capacitors (`C1 = 10 µF`, `C2 = 22 µF`, plus optional `47 µF` bulk on breadboard) paired with a **`100 nF` ceramic bypass capacitor (`C3`)** placed directly across `nRF24L01+` `VCC/GND` pins to suppress high-frequency RF switching noise.
3. **RF-Aware PCB Layout (`Antenna Keepout`):**
   - Full **`ANTENNA KEEPOUT — NO COPPER`** zone cleared across all copper/ground planes directly beneath the `nRF24L01+` PCB trace antenna (`J3`) to prevent **antenna detuning** and maximize link budget.
4. **Modular & Serviceable Mechanical Design:**
   - All major modules (`ESP32 30-Pin CP2102`, `nRF24L01+`, `I2C LCD`, `4x4 Keypad`) mount on female headers (`J1–J5`) with `4` corner mounting holes (`H1–H4`) for rigid enclosure assembly.

### Bill of Materials (Per Node)

| Designator | Component | Specification | Role |
| :---: | :--- | :--- | :--- |
| `J1, J2` | `ESP32 Dev Board` | 30-Pin (`CP2102 USB-C`, Dual-Core `240 MHz`) + `2×15` Female Headers | Main MCU (`mbedTLS` crypto, ARQ, UI, Telemetry) |
| `J3` | `nRF24L01+` Module | `2.4 GHz` RF Transceiver (`PCB Antenna`) + `2×4` Female Header | Wireless `GFSK` link (`1 Mbps`, `CRC-16`) |
| `U1` | `XBL1117-3.3` | `5V → 3.3V` LDO Voltage Regulator | Clean isolated `3.3V` rail for `nRF24L01+` |
| `C1, C2` | Electrolytic Caps | `10 µF / 16V` (in) & `22 µF / 16V` (out) | Bulk voltage filtering & transient stability |
| `C3` | Ceramic Bypass Cap | `100 nF (0.1 µF)` Disc/MLCC | High-frequency RF noise suppression at `J3` |
| `J4` | `LCD 16x2` (`I2C`) | `I2C` Backpack (`0x27`) + `1×4` Right-Angle Header | Local message, link status, cipher & alert display |
| `J5` | `4x4 Matrix Keypad` | `1×8` Female Header | Message input, mode/channel control & attack injection |
| `J6` | `DC-005` Barrel Jack | `5.5 × 2.1 mm` Center-Positive (`5V DC`) | Standalone benchtop power input |
| `D1, R1` | Power Indicator | `5 mm Red LED` + `1 kΩ` Resistor | Visual `5V` power-on indicator |

---

## 🔌 Pinout & Safety Guidelines

### ESP32 Wiring Map (`Digital.ino` & `Digital.kicad_sch`)

| Peripheral | Pin / Signal | ESP32 GPIO | Notes |
| :--- | :--- | :---: | :--- |
| **`nRF24L01+` (`J3` — `VSPI`)** | `GND` (Pin 1, Square) / `VCC` (Pin 2) | `GND` / `U1 +3.3V` | **Strictly `3.3V` — `5V` destroys module!** |
| | `CE` (Pin 3) / `CSN` (Pin 4) | `GPIO 27` / `GPIO 4` | Active TX/RX enable & SPI Chip Select |
| | `SCK` (Pin 5) / `MOSI` (Pin 6) / `MISO` (Pin 7) | `GPIO 18` / `GPIO 23` / `GPIO 19` | Hardware `VSPI` bus (`IRQ` Pin 8 NC) |
| **`LCD 16x2` (`J4` — `I2C`)** | `GND` / `VCC` / `SDA` / `SCL` | `GND` / `+5V` / `GPIO 21` / `GPIO 22` | Default `I2C` addr `0x27` (or `0x3F`) |
| **`4x4 Keypad` (`J5`)** | Rows `R1, R2, R3, R4` | `GPIO 13, 14, 16, 17` | Matrix row scan lines |
| | Cols `C1, C2, C3, C4` | `GPIO 25, 26, 32, 33` | Matrix column scan lines |

> ⚠️ **Critical Power Safety Rules (see `ESP32_TestBoard_Wiring_Guide.docx`):**
> 1. **Never** connect `5V` to the `nRF24L01+` `VCC` pin.
> 2. **Never** short the ESP32 onboard `3V3` pin to the external `XBL1117-3.3` `+3V3` rail — connect **GND only**.
> 3. **Unplug** the external `5V` barrel adapter (`J6`) whenever flashing the ESP32 via `USB Type-C` to prevent power back-feeding.

---

## 🔐 Firmware, Frame Format & Cryptography

### RF Physical Layer Settings (`Digital.ino`)
- **Modulation:** `GFSK` (`Gaussian Frequency Shift Keying`, `BT = 0.5`, `±160 kHz` deviation, `< 1 MHz` occupied bandwidth)
- **Air Data Rate:** `1 Mbps` (`-85 dBm` receiver sensitivity)
- **TX Power:** `RF24_PA_LOW` (`-12 dBm`) to prevent indoor close-range receiver saturation
- **Hardware Link Protection:** `16-bit Hardware CRC` (`RF24_CRC_16`) + `Dynamic Payloads`
- **Channels:** `CH 115` (`2515 MHz`, clean lab baseline) and `CH 06` (`2406 MHz` in `Digital.ino`, overlapping Wi-Fi Channel 1)

### Self-Describing 32-Byte Data Frame (`Digital.ino`)

```text
+------+--------+--------+-------+-------+---------------+-------------------------+---------------------------+
| B[0] |  B[1]  |  B[2]  | B[3]  | B[4]  |  B[5]..B[7]   |       B[8]..B[23]       |        B[24]..B[31]       |
+------+--------+--------+-------+-------+---------------+-------------------------+---------------------------+
| 'M'  | Method | OrigLen| SeqHi | SeqLo | Nonce (24-bit)| Payload (Up to 16 Bytes)| MIC Tag (8B) / CRC-8 (1B) |
+------+--------+--------+-------+-------+---------------+-------------------------+---------------------------+
|<-------------- Header (8 Bytes - Unencrypted) -------->|<--- Encrypted Data ---->|<--- Auth / Integrity --->|
```

- **Dynamic Packet Types:** `'P'` (`2 Bytes` Heartbeat Ping every `2 s`, link timeout `6 s`), `'A'` (`3 Bytes` Software ACK with `CRC-8`), `'M'` (`32 Bytes` encrypted data frame).
- **Automatic Session Key Rotation:** Derives a fresh 128-bit `sessionKey` from `MASTER_KEY` every **10 packets** (`epoch = (seq - 1) / 10`), synchronized automatically between TX & RX without transmitting keys over the air.
- **Anti-Replay Protection:** Monotonic 16-bit sequence numbers (`seq <= lastRxSeq` → `REPLAY_REJECTED`), effective across all 4 security modes.

### Security Modes Comparison

| Mode ID | Algorithm | Type | Key Size | Padding | Nonce | Confidentiality | Cryptographic Auth | Anti-Replay |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | **`NONE`** | Plaintext + `CRC-8` | — | No | No | ❌ | ❌ (`CRC-8` only) | ✅ |
| `1` | **`XTEA`** | 64-bit Block Cipher (32 Feistel cycles) | `128-bit` | Yes (8B) | No | ✅ | ❌ (`CRC-8` only) | ✅ |
| `2` | **`AES-CTR`** | 128-bit Stream-like Cipher (`mbedTLS`) | `128-bit` | No | `24-bit` TRNG | ✅ | ❌ (`CRC-8` only) | ✅ |
| `3` | **`AES-CCM`** *(Default)* | `AEAD` (`CTR` + `CBC-MAC`, `mbedTLS`) | `128-bit` | No | `24-bit` TRNG | ✅ | ✅ (`8-Byte MIC Tag`) | ✅ |

---

## ⌨️ Keypad Commands Catalog

| Key / Command | Action | Description |
| :---: | :--- | :--- |
| **`0`–`9`** | Type Message | Enters up to `16` characters in the TX buffer |
| **`*`** | Send / Execute | Transmits typed message via ARQ, or executes `#` command |
| **`#`** | Clear / Command Prefix | Clears non-empty input, or inserts `#` to start a command |
| **`D`** / **`A`** | Backspace / Screen Reset | Deletes last character (`D`) or resets/re-initializes LCD (`A`) |
| **`B`** | Cycle Security Mode | Cycles `NONE → XTEA → AES-CTR → AES-CCM` |
| **`C`** | **Tamper Attack (`Bit-Flip`)** | Encrypts & tags message, then flips `buf[8] ^= 0x01` prior to TX |
| **`#0*`** | Link Stats Screen | Displays `LINK`, `KeyEpoch (K)`, `OK/Fail`, and `LQI (Q%)` for `6 s` |
| **`#1*`** / **`#2*`** | Switch RF Channel | Switches to clean **`CH 115`** (`#1*`) or congested **`CH 06`** (`#2*`) |
| **`#3*`** | **Burst Stress Test** | Sends `20` consecutive frames and prints `PDR%`, `Rate`, `AvgEnc`, `Retries` |
| **`#4*`** | **Replay Attack** | Re-transmits `"REPLAY_TEST1"` reusing previous `seq` (`txSeq - 1`) |
| **`#9*`** | Session & Counter Reset | Resets counters, sequence numbers, LQI (`100%`), and `KeyEpoch = 0` |
| **`#10*`–`#13*`** | Direct Cipher Select | `#10*` `NONE` \| `#11*` `XTEA` \| `#12*` `AES-CTR` \| `#13*` `AES-CCM` |

---

## 📊 Live Dashboard & Serial Telemetry Protocol

- 🌐 **Live Monitoring Dashboard:** [**AegisStudio · Live Lab Monitor**](https://aegisstudio-lab.vercel.app/) — Displays live TX/RX packets, latency breakdown (`Enc_ms` vs `Air_ms`), `CH 115 / CH 06` channel comparisons, `BAD_TAG` & `REPLAY_REJECTED` alerts, and automated lab reports.
- 🔌 **USB Serial Telemetry (`Digital.ino`):** Streams structured, newline-terminated CSV telemetry at **`115200 baud`** (compatible with **Web Serial API** dashboards and direct **MATLAB** CSV import):

```text
# Transmission record (after each TX packet / Burst packet):
CSV_TX,<Method>,<Channel>,<Length>,<Mode>,<Status>,<EncMs>,<AirMs>,<Retries>
# Example:
CSV_TX,AES-CCM,115,11,BURST,OK,0.145,2.310,0

# Reception & security verdict record:
CSV_RX,<Method>,<Channel>,<Length>,<Status>,<RxOk>,<RxBad>
# Status values: ACCEPTED | REJECTED | REPLAY_REJECTED
```

Additional real-time event streams: `LINK: connected`, `LINK: lost`, `KEY ROTATED -> New Session Key Epoch: <N>`, `RX KEY SYNC -> Epoch: <N>`, `=== BURST DONE: ... ===`, and `=== COUNTERS & SESSION KEY RESET ===`.

---

## 📈 Experimental Results & Highlights

Measured in the official **ECE 341 Final Report (`Report.pdf`)**:

| Metric / Benchmark | Key Finding |
| :--- | :--- |
| **Encryption Latency (`Enc_ms`)** | `NONE`: **`0.013 ms`** \| `XTEA`: **`0.023 ms`** \| `AES-CTR`: **`0.041 ms`** \| `AES-CCM`: **`0.106 ms`** (`< 1%` of total round-trip latency) |
| **Channel Congestion Impact** | Switching from clean `CH 115` to congested `CH 06` adds **`~0.5–1.8 ms`** round-trip air time and increases ARQ retries up to **`0.25 retries/pkt`** |
| **End-to-End Reliability (`PDR`)** | **`100% PDR`** maintained across all 4 security modes on both `CH 115` and `CH 06` via `Stop-and-Wait ARQ` |
| **Attack Defense (`10 Replay + 10 Tamper`)** | All modes reject **`100%`** of Replay attacks; **only `AES-CCM` achieves `100%` total defense** by rejecting all tampered frames via `BAD_TAG` (`NONE`, `XTEA`, `AES-CTR` accept tampered frames unverified) |
| **MATLAB / Simulink Modeling** | Simulink baseband `BER = 0.0009921` (`2 / 2016` bits); ARQ operating threshold at **`SNR = 6 dB`** (reaching `BER = 10⁻⁷` and `~136 kbps` goodput at `10 dB`) |

---

## 🚀 Getting Started (Build & Flash)

### 1. Required Arduino IDE Setup
- **Board Package:** `esp32` by Espressif Systems (Board: `ESP32 Dev Module`)
- **Libraries to Install (Library Manager):**
  - `RF24` by TMRh20
  - `LiquidCrystal I2C` by Frank de Brabander
  - `Keypad` by Mark Stanley & Alexander Brevig
  - *(Built-in with ESP32 Core: `Wire`, `SPI`, `mbedtls/aes.h`, `mbedtls/ccm.h`)*

### 2. Flash Both Transceiver Nodes
1. Open `Digital.ino` in Arduino IDE.
2. **Disconnect the external `5V` power adapter** before plugging in `USB-C`.
3. For the first board, uncomment `#define NODE_A` (and comment `#define NODE_B`) at lines 10–11, then upload.
4. For the second board, uncomment `#define NODE_B` (and comment `#define NODE_A`), then upload.
5. Open Serial Monitor at **`115200 baud`** (or open [**AegisStudio · Live Lab Monitor**](https://aegisstudio-lab.vercel.app/)) and test with `#3*` (Burst), `C` (Tamper), and `#4*` (Replay)!

---

## 📚 Documentation Library

For detailed Arabic + English study guides covering every aspect of this repository, check the [`pdfs/`](./pdfs/) folder:
- [`01_Project_Overview.pdf`](./pdfs/01_Project_Overview.pdf) — Complete system walkthrough & frame structure
- [`02_Encryption_Deep_Dive.pdf`](./pdfs/02_Encryption_Deep_Dive.pdf) — Step-by-step cryptography & attack analysis
- [`03_nRF24L01_Modulation_Channels.pdf`](./pdfs/03_nRF24L01_Modulation_Channels.pdf) — `nRF24L01+`, `GFSK` modulation & RF channels
- [`04_Web_Dashboard_Integration.pdf`](./pdfs/04_Web_Dashboard_Integration.pdf) — Web Dashboard telemetry & JSON/CSV spec
- [`05_AegisStudio_Final_Report_Guide.pdf`](./pdfs/05_AegisStudio_Final_Report_Guide.pdf) — Final report & MATLAB/hardware results guide
- [`06_Hardware_Presentation_CheatSheet.pdf`](./pdfs/06_Hardware_Presentation_CheatSheet.pdf) — Hardware defense summary & `nRF24L01+` anatomy

---

## 👥 Team & Credits

**Course:** `ECE 341 — Digital Communications`  
**Supervisor:** **Dr. Walid Raslan**

| Team Member | Role & Contributions |
| :--- | :--- |
| **Deyaa Salim** | **Hardware Engineering, Custom PCB Design (`KiCad 10`), 3D Enclosure (`SolidWorks`) & Assembly** |
| **Omar Ahmed** | **Aegis Studio Web Monitoring Dashboard & Wireless Telemetry Integration** |
| **Basmala Adel** | **Cryptographic Algorithms (`XTEA`, `AES-CTR`, `AES-CCM`), Python Unit Verification & Firmware** |
| **Marwa Mohamed** | **MATLAB/Simulink Baseband Modeling, Performance Analysis & Firmware** |
