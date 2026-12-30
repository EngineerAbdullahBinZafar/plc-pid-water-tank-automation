<div align="center">

# Automatic Water-Tank Level Control — Analog `4–20 mA` & PID Process Control in a PLC

### *From Raw Sensor Current to Closed-Loop FATEK WinProLadder Architecture & HMI Design*

[![PLC Platform](https://img.shields.io/badge/PLC-FATEK_%2F_WinProLadder-1D4ED8?style=for-the-badge)](#program-structure)
[![Signal Standard](https://img.shields.io/badge/Analog-4--20_mA_%7C_15--bit_ADC-047857?style=for-the-badge)](#analog-signal-chain)
[![Control Law](https://img.shields.io/badge/Control-Closed--Loop_PID_(SP_60%25)-B45309?style=for-the-badge)](#closed-loop-pid-architecture)
[![Safety](https://img.shields.io/badge/Safety-5--Band_Alarm_%26_Broken--Wire_Fault-DC2626?style=for-the-badge)](#alarm--fault-interlocks)

**Author:** [Engineer Abdullah Bin Zafar](https://github.com/EngineerAbdullahBinZafar) · UET Lahore (Faisalabad Campus) · Mechatronics & Control Engineering

</div>

---

## Why Continuous PID Beats ON/OFF Control

Simple ON/OFF pump sequencing oscillates endlessly under inflow/outflow disturbances. This industrial automation case study designs a complete **closed-loop analog PID control system** holding tank level smoothly at **`SP = 60%`** with discrete safety interlocks and operator HMI visibility.

---

## Analog Signal Chain (`4–20 mA` → 15-Bit ADC → Engineering `%`)

```mermaid
flowchart LR
  LT["Level Transmitter (4-20 mA)"] --> ADC["PLC Analog Input (15-bit: 0-32767)"]
  ADC --> RAW["Raw Register (D100 / R3840)"]
  RAW --> SCALE["Linear Scaling -> D101 (%)"]
  SCALE --> PID["PID Block (SP=60% -> D104)"]
  PID --> DAC["Analog Output DAC (4-20 mA)"]
  DAC --> ACT["Proportional Valve / Pump"]
```

**Linear Scaling Formula:** `Level (%) = (Raw / 32767) × 100`

| Tank Condition | Current Signal | Raw 15-Bit Count | Scaled Engineering Value (`D101`) |
| :--- | :---: | :---: | :---: |
| **Empty** | `4 mA` | `0` | `0 %` |
| **Half-Full** | `12 mA` | `16,384` | `50 %` |
| **Setpoint Target** | `13.6 mA` | `19,660` | **`60 %`** |
| **Full** | `20 mA` | `32,767` | `100 %` |

---

## PLC I/O Allocation & HMI Tag Mapping

| PLC Address | Function | HMI Tag |
| :--- | :--- | :--- |
| `X0 / X1 / X2` | Start / Stop / Emergency Stop push buttons | `Start_PB` / `Stop_PB` / `Emergency_Stop` |
| `D100` | Raw tank-level count from AI module | — |
| `D101` | Scaled tank level (`0–100 %`) | `Tank_Level` |
| `D102` | Operator level setpoint (`60 %`) | `Level_Setpoint` |
| `D103` | Instantaneous error (`D102 - D101`) | — |
| `D104` | Closed-loop PID controller output (`P + I + D`) | `PID_Output` |
| `D105 / D106` | High-level (`90%`) / Low-level (`20%`) limits | — |
| `M10 / M11` | High-level & Low-level alarm flags | `High_Level_Alarm` / `Low_Level_Alarm` |
| `M12` | Sensor / broken-wire (`0 mA`) fault flag | `Sensor_Fault` |
| `Y0` | Pump / valve enable output | `Pump_Status` |

---

## Alarm & Fault Interlocks

| Condition | PLC Action |
| :--- | :--- |
| **Level > 90 %** | Trigger High-Level Alarm (`M10`) → Indicator Lamp `Y1` |
| **Level < 20 %** | Trigger Low-Level Alarm (`M11`) → Indicator Lamp `Y2` |
| **Level > 100 %** | Critical Overfill Alarm → **Immediate Safety Shutdown** |
| **Raw Value = 0 (`<4 mA`)** | Broken-Wire / Sensor Fault (`M12`) → Hold safe state |
| **Out of Valid Range** | Sensor Fault → Freeze actuator at last safe output |

---

## Program Structure (7 Modular WinProLadder Blocks)

1. **Safety Logic** — E-stop, guard interlock, fault permissives
2. **Mode Logic** — Start, stop, reset, Auto/Manual selection
3. **Analog Input Logic** — Sample raw AI register into `D100`
4. **Scaling Logic** — Convert `D100` (`0–32767`) → `D101` (`0–100%`)
5. **Alarm Logic** — High/low/overfill & broken-wire fault latches
6. **PID Logic** — Compute `P (Kp·e) + I (Ki·∫e dt) + D (Kd·de/dt)` into `D104`
7. **Output Logic** — Drive proportional actuator (`Y0`) & alarm lamps (`Y1`/`Y2`)

---

*Engineered by **[Engineer Abdullah Bin Zafar](https://github.com/EngineerAbdullahBinZafar)** · Faisalabad, Pakistan*
