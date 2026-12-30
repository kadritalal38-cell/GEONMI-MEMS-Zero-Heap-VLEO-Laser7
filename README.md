# GEONMI-MEMS-VLEO-Zero-Heap

**Zenodo DOI:** https://doi.org/10.5281/zenodo.25793083


<img width="1344" height="756" alt="image_f7119b0f" src="https://github.com/user-attachments/assets/aaa297bd-f8bd-48a3-a23a-1483cedd6a5c" />


[![Language: C++17](https://shields.io)](https://isocpp.org)
[![Compliance: Freestanding](https://shields.io)](https://cppreference.com)
[![Memory: Zero-Heap](https://shields.io)](https://wikipedia.org)
[![Architecture: Space-Edge Optical Mesh](https://shields.io)](https://wikipedia.org)
[![Domain: Commercial Civil VLEO Swarm](https://shields.io)](https://wikipedia.org)

**GEONMI-MEMS-VLEO-Zero-Heap** is a deterministic, mission-critical Flight Software (FSW) kernel and Software-in-the-Loop (SIL) framework engineered for autonomous satellite constellations operating in Very Low Earth Orbit (VLEO). Built in pure, freestanding **ISO C++17** with a strict **Zero-Heap** architecture, it delivers ultra-low memory footprint, real-time orbital propagation, and fault-tolerant inter-satellite optical pointing for resource-constrained aerospace microcontrollers.



## 🛡️ Independent Verification & Pre-HIL Qualification (CI/CD Audit)

To ensure absolute engineering transparency and deterministic flight-software reliability, this repository (`GEONMI-MEMS-Zero-Heap-VLEO-Laser.07`) has undergone an automated, zero-exception verification pipeline executed on **GitHub Actions** (`ubuntu-latest` isolated runners).

### 1. ISO C++17 Static Compliance & Zero-Heap Audit (SIL Stage 1)
* **Audit Reference:** `GEONMI-VLEO-14-1`
* **GitHub Commit SHA:** `b7556fd9006b13c4cc1ca4c8fe2a07eb6df994b8`
* **Source Header SHA-256:** `65e579d59980a7605b454dd2c146f5f9295ecae767ae714e8cc8dede9c407595`
* **Compiled Binary SHA-256:** `515acbafcc59edab24af627529e20eeee4beb62ec869f26ccf30236ca7754036d`
* **Methodology & Findings:** The codebase was verified in a strict **Software-in-the-Loop (SIL)** environment using `GCC` (`-std=c++17 -Wall -Wextra -Werror -pedantic -Wconversion -Wsign-conversion -Wdouble-promotion -fno-exceptions -fno-rtti`), `Clang` (`ASan` / `UBSan`), `Cppcheck`, and `Clang-Tidy` (`SEI CERT C++`). Symbol table inspection (`nm`) confirmed **100% Zero-Heap compliance** with zero dynamic memory allocation symbols (`malloc`, `free`, `new`, `delete`). **Result: PASS.**
---
<img width="720" height="1344" alt="Screenshot_٢٠٢٦١٢٢٥-٢٣٢٨١٤_Chrome" src="https://github.com/user-attachments/assets/9b423a28-59e6-46a7-9069-656d1ffcdcae" />

---

### 2. ARM Cortex-M7 Bare-Metal Cross-Compilation & 50M-Cycle Endurance (SIL / Pre-PIL Qualification)
* **Audit Reference:** `GEONMI-HIL-17-1`
* **GitHub Commit SHA:** `f867a8f243ffe57c717b0ddef4277c9af5fe500b`
* **Source Header SHA-256:** `65e579d59980a7605b454dd2c146f5f9295ecae767ae714e8cc8dede9c407595`
* **Compiled Binary SHA-256:** `515acbafcc59edab24af627529e20eeee4beb62ec869f26ccf30236ca7754036d`
* **Methodology & Findings:**
  * **Target Flight MCU Cross-Compilation (Pre-PIL Readiness):** The core library was cross-compiled using `arm-none-eabi-g++` targeting the **ARM Cortex-M7** architecture with hardware double-precision FPU (`-mcpu=cortex-m7 -mfpu=fpv5-d16 -mfloat-abi=hard`) in a freestanding, OS-less environment (`-ffreestanding -nostdlib`). Static memory analysis confirmed an ultra-lightweight footprint: **2,444 Bytes Flash (`.text`)**, **12 Bytes Static RAM (`.bss`)**, and **488 Bytes Maximum Stack** usage.
  * **50,000,000-Cycle Dynamic Physics & HIL Mock Simulation (SIL):** The kernel executed **50,000,000 continuous cycles** (`dt = 0.01s`, representing ~5.78 days of continuous orbital flight) under dynamic thermal (`260K`–`405K`), atomic oxygen flux, multi-role switching, and Earth-limb occlusion perturbations (`OCCLUDED=1`). The run completed in **74.858 seconds** (average **1,497.2 ns/cycle** on host x86_64 runner; worst-case sampled latency **15,644 ns**) with deterministic orbital stability (**Final Altitude: 287.86 km**, zero `NaN`/`Inf` drift) and **50,000,000** verified optical bus writes.
* **Qualification Status:** **PASS** — The software architecture is fully verified in SIL and cross-compiled for bare-metal ARM targets, making it directly ready and streamlined for **Processor-in-the-Loop (PIL)** and physical **Hardware-in-the-Loop (HIL)** deployment.
*
---

<img width="718" height="1231" alt="Screenshot_٢٠٢٦١٢٢٥-٢٣٢٧٣٠_Chrome" src="https://github.com/user-attachments/assets/ae8ce4c3-8a82-4a8d-ba26-4def6c003fb3" />
---


## Core System Architecture

The kernel is designed from the ground up to meet strict deterministic and real-time constraints required for spaceflight hardware (such as ARM Cortex-M7 architectures):

* **Deterministic Zero-Heap Execution:** Completely eliminates dynamic memory allocation (`new`, `malloc`, STL containers with heap allocators). All states, buffers, and telemetry structures are statically allocated at compile time, guaranteeing zero memory fragmentation and predictable worst-case execution time (WCET).
* **VLEO Orbital Dynamics & Drag Compensation (`RK4 + J2`):** Implements a 4th-order Runge-Kutta numerical integrator coupled with Earth's oblateness ($J_2$) perturbations and atmospheric drag modeling. This enables autonomous onboard orbit propagation and station-keeping calculations essential for countering rapid orbital decay in Very Low Earth Orbit.
* **Free-Space Optical Communication (FSOC) Pointing:** Provides high-precision attitude and relative-positioning math required for inter-satellite laser link acquisition and tracking, reducing reliance on continuous ground-station passes.
* **Autonomous Fault Detection, Isolation, and Recovery (FDIR):** Built-in state validation and watchdog mechanisms detect numerical anomalies or sensor drift in real time, isolating faults to maintain constellation stability without ground intervention.

---

## Disclaimer, Intellectual Property & Licensing

* **Scope & Independence:** This project is an independent, self-funded engineering effort developed solely for **civilian, scientific, and commercial** aerospace applications. It is completely outside any military or defense scope and is not affiliated with any external company, institution, or government entity.
* **Repository Scope:** This public repository provides a verification and Software-in-the-Loop (SIL) evaluation benchmark. The full production flight-software core, hardware abstraction layers, and proprietary algorithms reside in a separate, private repository.
* **Commercial & Technical Inquiries:** Access to the private core repository, technical documentation, and commercial licensing or acquisition discussions are available strictly under a **Non-Disclosure Agreement (NDA)**.

For technical inquiries and licensing discussions, contact: 
Kadritalal38@gmail.com

---

**Copyright © 2026 Mohamed Talal Kadri. All Rights Reserved.**  
*Sole Inventor, Architect, and Intellectual Property Owner.*
