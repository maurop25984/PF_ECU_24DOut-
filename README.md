# ECU 24 Sections — Agricultural Seeding Controller Firmware

**English** | [Español](README.es.md)

> Bare-metal firmware for a **24-section precision seeding controller (ECU)** running on the
> NXP **LPC1769** (ARM Cortex‑M3). Real production code for agricultural machinery: section
> control, seed/fertilizer dosage, hydraulic actuators, CAN/J1939 networking, a 121-alarm
> engine and a containerized CI/CD pipeline that builds and versions every release.

![Language](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-NXP%20LPC1769%20%7C%20Cortex--M3-0B6EFD)
![Bus](https://img.shields.io/badge/Bus-CAN%202.0B%20%7C%20J1939%20%2F%20ISOBUS-2E7D32)
![IDE](https://img.shields.io/badge/IDE-MCUXpresso%20%2F%20Eclipse%20CDT-6A1B9A)
![CI/CD](https://img.shields.io/badge/CI%2FCD-AWS%20CodeBuild%20%2B%20Docker-FF9900?logo=amazonaws&logoColor=white)
![Version](https://img.shields.io/badge/version-v4.0.0-blue)
![License](https://img.shields.io/badge/license-Proprietary-lightgrey)

---

## Overview

This is the embedded firmware that drives a **24-section seeder ECU** for agricultural
planting machines. It reads speed, RPM, pressure and level sensors, decides which sections
must sow, drives high-current section outputs and hydraulic/PWM actuators, and reports
everything to the implement bus over **CAN** using a **J1939 / ISOBUS‑style** protocol.

The firmware is written in **C** with no RTOS: a deterministic cooperative process scheduler
with `preprocess → process → postprocess` phases runs the control logic at a fixed 20 ms
cadence, while a hardware abstraction layer isolates the application from the LPC1769
peripherals. Configuration is persisted to an external **SPI flash** with CRC32 protection and
in‑application programming (IAP).

It is a mature, field‑deployed product: **100+ releases**, semantic versioning driven by Git
tags, and release automation running inside Docker on AWS.

---

## Key Features

| Area | What it does |
|------|--------------|
| **Section control** | 24 independent high‑power section outputs, section cut‑off (corte), overlap handling, up to **106 rows** grouped into products |
| **Dosage** | Seed & fertilizer regulation with 4 product types and units (seeds/m, seeds/ha, kg/ha, turns/m) |
| **Actuators** | Configurable outputs: digital, PWM, full‑bridge (H‑bridge), electric valve, turbine, clutch coupling (embrague acople), hydraulic motor & gearbox control |
| **Control loops** | Integer & float **PID** for hydraulic motors/gearboxes, turbine RPM loop, electrovalve state machine with 4 work modes |
| **Sensing** | Analog, frequency, digital, 4–20 mA and multiplexed ADC inputs; speed/RPM/pressure/level/tank sensors |
| **Signal conditioning** | **Kalman**, **median**, running‑average filters and debounce logic |
| **Alarms** | 121 alarms, 27 alarm types, configurable comparators (constant / signal / global variable), critical‑alarm groups and ACK handling |
| **Networking** | CAN 2.0B with address claiming, keep‑alive, PGN/SPN dictionary, fast‑packet & multi‑packet transport |
| **Persistence** | External SPI flash + CRC32 + memory‑structure compatibility checks + safe defaults |
| **Diagnostics** | Runtime diagnostics table, hardware self‑test process, watchdog, reset‑cause reporting |
| **Calibration** | Sensor calibration, output current calibration, RPM calibration, speed calibration |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | C (C99), minimal C++ |
| MCU | NXP LPC1769 — ARM Cortex‑M3 @ 120 MHz |
| SDK | LPCOpen / CMSIS (NXP), `libslpc1769` submodule |
| Toolchain | MCUXpresso IDE, Eclipse CDT managed build, GNU ARM toolchain |
| Runtime | Bare‑metal, cooperative process scheduler, watchdog |
| Buses | CAN 2.0B, SPI, I²C‑style I/O expanders, UART debug |
| CI/CD | AWS CodeBuild + Docker (`mcuxpresso_nxp_builder`), Bash |
| Debug | SEGGER J‑Link (`.launch` config included) |
| Versioning | `git describe` → generated `version.h` + `appInfo.json` |

---

## Architecture

```mermaid
flowchart TD
    MAIN["main.c — 20 ms control loop"] --> NET["ecuNetworkManager<br/>CAN / J1939 / ISOBUS"]
    MAIN --> IO["ioManager / HAL"]
    MAIN --> PM["processManager<br/>cooperative scheduler"]
    PM --> APP["App processes<br/>sections · dosage · turbines · EV · clutch"]
    APP --> ALM["alarmManager<br/>121 alarms"]
    APP --> DICT["dictionary<br/>SPN / global variables"]
    IO --> DRV["Drivers<br/>ADC · CAN · SPI · PWM · Timers · Capture"]
    DICT --> FLASH["External SPI flash<br/>persistent configuration"]
```

**Layered design:** `App` → `Commons` (process, alarm, comm, HAL, dictionary, filters) →
`Drivers` (low‑level peripherals, I/O config) → `libslpc1769` (NXP chip/board layer).

The `App/Admin` folder holds **auto‑generated tables** (CAN messages, signals, I/O, alarms,
variables) produced by an internal *CAN Admin* tool, keeping the bus contract consistent with
the rest of the product family.

---

## Repository Structure

```
SW_Ecu_24Secciones/
├── App/
│   ├── main.c                 # entry point & main control loop
│   ├── appConfigParameters.*  # configurable parameter model
│   ├── appProcess*.c/.h       # application process orchestration
│   ├── AppFunctions/          # dosage, turbine, clutch, configurable I/O
│   ├── AppProcess/            # sensor reads, calibration, section outputs, alarms
│   └── Admin/                 # generated CAN / I/O / alarm / variable tables
├── Commons/
│   ├── Communication/         # CAN, J1939, PDU, fast/multi-packet
│   ├── AlarmManager/          # alarm engine
│   ├── Dictionary/            # SPN & variable dictionary
│   ├── LowIOTypes/            # I/O manager
│   ├── SpecificFunctions/     # PID, filters, motor DC
│   ├── Processes/             # generic process + scheduler
│   ├── Hal/ · Timers/ · Utils/
├── Drivers/
│   ├── LowDrivers/            # ADC, CAN, SPI, timers, capture, IAP, RTC, WDT
│   └── IOConfig/              # PWM, pulse/frequency in, system config
├── libslpc1769/               # LPCOpen chip & board (git submodule)
├── codebuild/                 # CI specs & appInfo builder
├── build.sh                   # local entry point for CI build
└── *.launch / *.jlink         # J-Link debug configuration
```

---

## Getting Started

### Prerequisites

- [MCUXpresso IDE](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE) (or Eclipse CDT + GNU ARM toolchain + LPCOpen)
- SEGGER J‑Link for flashing/debugging
- Git

```bash
git clone https://github.com/maurop25984/FW_ECU_24DOut.git
cd FW_ECU_24DOut
git submodule update --init --recursive
```

### Build

**Option A — MCUXpresso IDE**
1. Import the project (`File ▸ Import ▸ Existing Projects into Workspace`).
2. Select the `ECU_24Secciones` project and build the `Debug` configuration.
3. Output: `Debug/ECU_24Secciones.hex`.

**Option B — Containerized CI build**
```bash
./build.sh
```
This drives `codebuild/codebuild.sh` and produces `Debug/ECU_24Secciones.hex` plus a signed
`appInfo.json` with version, Git hash and hardware metadata.
> Requires access to the internal AWS ECR builder image. For local development, prefer Option A.

### Flash & debug

Open `ECU_24Secciones JLink Debug.launch` in MCUXpresso, or use the included
`script.jlink` with J‑Link Commander to download the generated `.hex`.

---

## CI/CD Pipeline

```
build.sh
  └─ codebuild/codebuild.sh
       └─ codebuild/specFile/buildspec.yml
            ├─ generates version.h from git describe (semver + build number)
            ├─ runs MCUXpresso headless build inside the NXP Docker image
            ├─ renames artifact  ECU_24S_1769_v<major>.<minor>.<patch>.<build>.<desc>.hex
            └─ emits appInfo.json (version, hash, PCB revision, MCU metadata)
```

Every release is fully reproducible and traceable from a Git tag to a versioned `.hex`
artifact and its metadata manifest.

---

## Engineering Highlights

- **Bare‑metal C on Cortex‑M3** — deterministic latency, no allocator in the control path.
- **Cooperative scheduler** — process lifecycle with pre/post hooks, easy to extend per machine.
- **J1939 / ISOBUS‑style stack** — address claiming, 39 messages, 125 signals, transport
  protocols (fast & multi‑packet), network node supervision.
- **Domain control** — PID loops, section cut‑off logic, multi‑product dosing, turbine and
  clutch coupling control.
- **Robustness** — watchdog, reset‑cause reporting, CRC32‑checked persistent memory,
  memory‑layout migration checks, debounced alarms.
- **Signal processing** — Kalman, median and moving‑average filters for noisy ag sensors.
- **DevOps for embedded** — Dockerized headless Eclipse builds on AWS CodeBuild, automated
  semantic versioning and artifact metadata.

---

## Project Status

Production firmware, actively released. Latest tag: **`release-v4.0.0`**.
Development follows a Git‑Flow‑style model (`master`, `develop`, `release-vX.Y.Z`,
`feature/HER-*`) tracked against Jira issues.

---

## About the Author

**Mauro Pivetta** — Embedded firmware & control systems engineer.
Design and development of this ECU firmware: real‑time control, CAN/J1939 networking,
signal processing, CI/CD for embedded.

- GitHub: [@maurop25984](https://github.com/maurop25984)
- Email: maurofpivetta@gmail.com

> Open to freelance / contract work on embedded firmware, industrial & agricultural
> controllers, CAN/ISOBUS integration and DevOps for embedded teams.

---

## License

Proprietary — © Leaf Agrotronic SRL. All rights reserved.
This repository is published as a **portfolio showcase**; the code is not licensed for reuse
or redistribution. Third‑party components (NXP LPCOpen, libcrc) remain under their respective
licenses.
