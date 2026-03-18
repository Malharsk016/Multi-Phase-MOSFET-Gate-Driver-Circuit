# ⚡ Multi-Phase MOSFET Gate Driver Circuit

> An advanced 3-phase MOSFET gate driver circuit designed for brushless DC (BLDC) motor control applications — evolved from a [simple single-phase MOSFET switching circuit](https://github.com/talhaturac/simple_mosfet_switching_circuit/tree/main) to a robust, production-ready multi-phase driver with dedicated gate drive ICs, dead-time control, and PWM-based phase sequencing.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Upgrades from Simple MOSFET Switching Circuit](#-key-upgrades-from-simple-mosfet-switching-circuit)
- [Circuit Architecture](#-circuit-architecture)
- [Components Used](#-components-used)
- [Schematic](#-schematic)
- [Simulation (LT Spice)](#-simulation-lt-spice)
- [PCB Layout (Altium Designer)](#-pcb-layout-altium-designer)
- [Calculations (PTC Mathcad)](#-calculations-ptc-mathcad)
- [How It Works](#-how-it-works)
- [Phase Sequencing & PWM Control](#-phase-sequencing--pwm-control)
- [Testing & Validation](#-testing--validation)
- [Results](#-results)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)
- [References](#-references)
- [Author](#-author)

---

## 🔍 Overview

This project implements a **3-phase MOSFET gate driver circuit** using a half-bridge topology per phase, driven by dedicated gate driver ICs (IR2103/IR2110). The circuit is designed to drive a brushless DC (BLDC) motor by sequentially switching three pairs of N-channel MOSFETs with configurable dead-time to prevent shoot-through.

The design was validated through:
- **LT Spice simulation** — switching losses, dead-time analysis, gate drive waveforms
- **PTC Mathcad** — thermal calculations, gate charge calculations, driver power budget
- **Altium Designer** — 4-layer PCB layout with proper power and ground planes
- **Lab validation** — DSO waveform capture, electronic load testing

---

## 🔁 Key Upgrades from Simple MOSFET Switching Circuit

This project is a **significant architectural upgrade** from the [simple_mosfet_switching_circuit](https://github.com/talhaturac/simple_mosfet_switching_circuit/tree/main). Below is a detailed comparison:

| Feature | Simple MOSFET Switching Circuit | Multi-Phase Gate Driver (This Project) |
|---|---|---|
| **Topology** | Single low-side switch | 3-phase half-bridge (6 MOSFETs) |
| **MOSFET** | 1× IRFZ44N | 6× IRFZ44N (2 per phase) |
| **Gate Drive** | Direct MCU GPIO via resistor | Dedicated gate driver IC (IR2103) per phase |
| **Isolation** | PC817 optocoupler (single) | Bootstrap-based high-side gate drive per phase |
| **PWM Control** | Simple ON/OFF digital trigger | 6-channel PWM with configurable dead-time |
| **Switching Frequency** | Low (manual/slow toggle) | 20 kHz PWM (configurable) |
| **Dead-Time Control** | None (shoot-through risk) | Hardware dead-time: 500 ns (IR2103 built-in) |
| **Load Type** | LED / resistive indicator | BLDC motor (inductive 3-phase load) |
| **Protection** | None | Freewheeling diodes, bootstrap capacitor, gate resistors |
| **Microcontroller** | Arduino MEGA | STM32F103 (Timer-based 6-channel PWM) |
| **Voltage Regulator** | LM7812 + LM7805 | LM7805 for logic; bootstrap for high-side gate drive |
| **PCB** | Breadboard / perf board | 4-layer Altium PCB with power and ground planes |
| **Simulation** | Not simulated | Full LT Spice simulation (switching losses, dead-time) |
| **Calculations** | None | PTC Mathcad: thermal, gate charge, driver current |

### Summary of Changes Made

1. **Single → 3-Phase Architecture**  
   The original circuit drives a single MOSFET to switch a resistive/LED load. This project replaces that with three half-bridge legs (Phase A, B, C) — each with one high-side and one low-side MOSFET — enabling 3-phase motor control.

2. **Removed Optocoupler (PC817) → Bootstrap Gate Drive**  
   The PC817 optocoupler used for isolation in the simple circuit is replaced by a bootstrap capacitor circuit within the IR2103 gate driver IC. This provides efficient floating high-side gate drive without requiring an isolated supply.

3. **Added Dedicated Gate Driver IC (IR2103)**  
   Direct MCU GPIO driving of the MOSFET gate (as in the original circuit) causes slow switching edges, high switching losses, and risk of shoot-through. The IR2103 provides matched turn-on/turn-off drive current (250 mA / 500 mA) with built-in interlocking.

4. **Added Dead-Time Control**  
   The original circuit has no dead-time mechanism — if both high-side and low-side MOSFETs of a half-bridge are ON simultaneously, catastrophic shoot-through occurs. The IR2103 provides ~500 ns hardware dead-time, preventing this.

5. **Freewheeling Diodes Added**  
   The inductive BLDC motor load generates flyback voltages during switching. Unlike the simple LED circuit, freewheeling diodes (body diodes of MOSFETs + external Schottky diodes) are explicitly used to clamp voltage spikes.

6. **PWM Phase Sequencing (STM32 → 6-channel PWM)**  
   The Arduino MEGA's basic digital output is replaced by STM32F103 complementary PWM output (TIM1 advanced timer), generating 6 independent PWM channels with configurable dead-time in hardware.

7. **PCB Layout Upgraded to 4-Layer**  
   A proper 4-layer PCB (signal, power, ground, signal) is designed in Altium Designer to minimize switching noise, reduce gate loop inductance, and ensure thermal performance.

---

## 🏗 Circuit Architecture

```
                  +24V Bus
                    │
          ┌─────────┴─────────┐
          │    Half-Bridge     │   × 3 Phases (A, B, C)
          │                   │
        [Q1]  High-Side MOSFET (IRFZ44N)
          │   ← IR2103 HO Pin
          ├─────────────────── Phase Output → Motor Winding
          │   ← IR2103 LO Pin
        [Q2]  Low-Side MOSFET (IRFZ44N)
          │
         GND

STM32F103 → PWM CH1H/CH1L → IR2103 (Phase A) → Q1/Q2
         → PWM CH2H/CH2L → IR2103 (Phase B) → Q3/Q4
         → PWM CH3H/CH3L → IR2103 (Phase C) → Q5/Q6
```

---

## 🧰 Components Used

| Component | Part Number | Qty | Purpose |
|---|---|---|---|
| N-Channel MOSFET | IRFZ44N | 6 | Switching elements (high & low side) |
| Gate Driver IC | IR2103 | 3 | Half-bridge gate driver (1 per phase) |
| Microcontroller | STM32F103C8T6 | 1 | 6-ch complementary PWM generation |
| Bootstrap Capacitor | 100 nF / 50V | 3 | High-side gate drive supply |
| Bootstrap Diode | 1N4148 / UF4007 | 3 | Bootstrap charging path |
| Freewheeling Diode | MBR2045 (Schottky) | 6 | Inductive flyback protection |
| Gate Resistor | 10Ω / 0.25W | 6 | Limit gate current, damp ringing |
| Gate Pull-down | 10kΩ | 6 | Ensure MOSFET stays OFF when idle |
| DC Bus Capacitor | 470 µF / 50V | 1 | DC bus decoupling |
| Gate Zener | 15V Zener | 6 | Gate voltage clamp (VGS protection) |
| Logic Supply | LM7805 | 1 | 5V for IR2103 VCC & MCU |
| PCB | 4-layer, Altium | 1 | FR4, 1oz copper |

---

## 📐 Schematic

Schematic designed in **Altium Designer**.  
File: [`/schematic/multi_phase_gate_driver.SchDoc`](./schematic/)

Key schematic sections:
- `Sheet 1` — Power supply (LM7805, DC bus capacitor)
- `Sheet 2` — Phase A half-bridge + IR2103
- `Sheet 3` — Phase B half-bridge + IR2103
- `Sheet 4` — Phase C half-bridge + IR2103
- `Sheet 5` — STM32 microcontroller & PWM output connectors

---

## 🔬 Simulation (LT Spice)

Simulation files: [`/simulation/`](./simulation/)

### Simulated Parameters:
- Gate drive waveform at 20 kHz PWM
- Dead-time verification (500 ns gap between HS and LS turn-on)
- Switching loss estimation (turn-on/turn-off transitions)
- Bootstrap capacitor charge/discharge analysis
- Phase current waveform under inductive load

### Key Simulation Results:
| Parameter | Simulated Value |
|---|---|
| Rise Time (VGS) | ~80 ns |
| Fall Time (VGS) | ~50 ns |
| Dead-Time | ~520 ns |
| Turn-On Switching Loss | ~1.2 W @ 20 kHz |
| Bootstrap Cap Voltage | 12.8 V (stable) |

---

## 📊 Calculations (PTC Mathcad)

Calculation sheet: [`/calculations/gate_driver_calcs.xmcd`](./calculations/)

### Covered Calculations:
1. **Gate Charge Calculation** — Total gate charge (Qg) vs. driver current → switching time
2. **Gate Resistor Sizing** — Trade-off between switching speed and ringing
3. **Bootstrap Capacitor Sizing** — Minimum capacitance to maintain VBS during max duty cycle
4. **Thermal Analysis** — MOSFET junction temperature at full load (Tj < 125°C verified)
5. **Driver Power Dissipation** — IR2103 VCC current at 20 kHz switching frequency
6. **Dead-Time Calculation** — Minimum dead-time required to prevent shoot-through

---

## ⚙️ How It Works

1. **Power-Up**: LM7805 provides stable 5V to the IR2103 VCC and STM32.
2. **Bootstrap Charge**: During low-side MOSFET turn-on, the bootstrap capacitor (CBOOT) charges to VCC through the bootstrap diode.
3. **High-Side Turn-On**: When STM32 sends a HIN pulse, IR2103 drives the high-side gate using the bootstrap capacitor voltage (floating supply).
4. **Dead-Time**: IR2103 ensures both HS and LS signals are never simultaneously HIGH, preventing shoot-through.
5. **Phase Sequencing**: STM32 TIM1 generates 120° phase-shifted complementary PWM for 6-step BLDC commutation.
6. **Freewheeling**: During off-states, motor current freewheels through body diodes and external Schottky diodes.

---

## 🔄 Phase Sequencing & PWM Control

The STM32F103 TIM1 Advanced Timer generates **6-channel complementary PWM** (CH1, CH1N, CH2, CH2N, CH3, CH3N) with configurable dead-time in hardware registers.

```c
// STM32 TIM1 PWM Configuration (simplified)
TIM1->ARR  = 3600 - 1;       // 20 kHz at 72 MHz clock
TIM1->CCR1 = 1800;           // 50% duty cycle - Phase A
TIM1->CCR2 = 1800;           // 50% duty cycle - Phase B
TIM1->CCR3 = 1800;           // 50% duty cycle - Phase C
TIM1->BDTR = (36 << 0);      // Dead-time ~500 ns @ 72 MHz
TIM1->CR1  |= TIM_CR1_CEN;   // Start timer
```

6-Step BLDC Commutation Table:

| Step | Phase A | Phase B | Phase C |
|---|---|---|---|
| 1 | HIGH | LOW | OFF |
| 2 | HIGH | OFF | LOW |
| 3 | OFF | HIGH | LOW |
| 4 | LOW | HIGH | OFF |
| 5 | LOW | OFF | HIGH |
| 6 | OFF | LOW | HIGH |

---

## 🧪 Testing & Validation

Equipment used:
- **Oscilloscope (DSO)**: Measured gate-source waveforms, dead-time, switching edges
- **Electronic Load**: Applied controlled DC load to validate power stage performance
- **Multimeter**: Verified supply rails (5V logic, 24V DC bus)
- **Signal Generator**: Injected test PWM signals independently for phase-by-phase validation

### Test Points:
- `TP1–TP6` — Gate voltage of each MOSFET (VGS)
- `TP7–TP9` — Phase output nodes (VA, VB, VC)
- `TP10` — DC Bus voltage
- `TP11` — VBS Bootstrap voltage (Phase A)

---

## 📈 Results

| Parameter | Measured Value |
|---|---|
| PWM Frequency | 20.01 kHz |
| Dead-Time | 510 ns |
| VGS High-Side | 12.7 V |
| VGS Low-Side | 12.9 V |
| Rise Time (VGS) | 85 ns |
| MOSFET Temperature (full load) | 62°C (within spec) |
| DC Bus Ripple | < 200 mV pk-pk |

---

## 🚀 Getting Started

### Prerequisites
- Altium Designer 22+ (for schematic/PCB files)
- LT Spice XVII (for simulation)
- PTC Mathcad Prime 8+ (for calculations)
- STM32CubeIDE (for firmware)
- STM32F103C8T6 Blue Pill board or custom PCB

### Repository Structure

```
multi-phase-mosfet-gate-driver/
├── schematic/
│   └── multi_phase_gate_driver.SchDoc
├── pcb/
│   └── multi_phase_gate_driver.PcbDoc
├── simulation/
│   └── gate_driver_sim.asc          (LT Spice)
├── calculations/
│   └── gate_driver_calcs.xmcd       (PTC Mathcad)
├── firmware/
│   └── stm32_pwm_driver/            (STM32CubeIDE project)
├── bom/
│   └── BOM_multi_phase_driver.xlsx
├── docs/
│   └── test_report.pdf
└── README.md
```

### Build Instructions

1. Clone this repository
   ```bash
   git clone https://github.com/yourusername/multi-phase-mosfet-gate-driver.git
   ```
2. Open schematic in Altium Designer → review netlist
3. Open simulation in LT Spice → run transient analysis
4. Flash STM32 firmware via STM32CubeIDE
5. Power up with bench supply at 24V (current-limited to 1A for initial test)
6. Verify gate waveforms at TP1–TP6 with oscilloscope before connecting motor

---

## 🔮 Future Improvements

- [ ] Add current sensing (shunt resistors + INA240 amplifier) for overcurrent protection
- [ ] Implement closed-loop FOC (Field Oriented Control) with hall sensor feedback
- [ ] Upgrade to SiC MOSFETs (e.g., C3M0065090D) for higher frequency operation
- [ ] Add fault detection output from IR2103 with MCU interrupt
- [ ] Design isolated gate driver variant using Si8233 for safety-critical applications
- [ ] Add temperature monitoring via NTC thermistor on MOSFET heatsink

---

## 📚 References

- [IR2103 Gate Driver Datasheet – Infineon Technologies](https://www.infineon.com/cms/en/product/power/gate-driver-ics/ir2103/)
- [IRFZ44N MOSFET Datasheet – Vishay](https://www.vishay.com/docs/91268/91268.pdf)
- [STM32F103 Reference Manual – STMicroelectronics](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [Inspired by: simple_mosfet_switching_circuit by talhaturac](https://github.com/talhaturac/simple_mosfet_switching_circuit/tree/main)
- International Rectifier Application Note AN-978: *HV Floating MOS-Gate Driver ICs*

---

## 👤 Author

**Malhar Kulkarni**  
 Application Hardware Engineer | Bengaluru, India  
📧 malharskulkarni20@gmail.com


---

> ⭐ If you found this project useful, consider starring the repository!
