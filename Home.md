Welcome to the AegisBat-Pro---Laptop-Battery-Repair-Granular-Diagnostic-Studio wiki!
# AegisBat Pro - Laptop Battery Repair & Granular Diagnostic Studio

**AegisBat Pro** is an advanced diagnostic, controller interfacing, and battery rejuvenation suite for laptop batteries. It bridges low-level ACPI Windows Battery Class Driver telemetry, Embedded Controllers (EC), and direct hardware SMBus/I2C Smart Battery System (SBS 1.1) gas gauge ICs (Texas Instruments BQ20zXX, BQ30zXX, BQ40zXX, Renesas, Maxim).

---

## ⚡ Key Capabilities

1. **Tri-Path Power Flow & Adapter/Battery Energy Tracking**:
   - **AC Power Adapter Input (DC-IN)**: Live Input Watts ($W_{in}$), Input Line Volts ($V_{in}$ e.g. 19.5V / 20.0V), and Input Amperes ($I_{in}$ / mA).
   - **Battery Ingest / Output Power**: Real-time Watts into cells (charging) or Watts out of cells (discharging), battery terminal Volts, and direct Amperes ($I_{bat}$).
   - **System Core Motherboard Load**: CPU/GPU active power draw ($W_{sys}$).
   - **Charger Removal (On-Battery) Output Transition**: Instantaneous output power, discharge amperage, active voltage sag ($\Delta V_{sag} = I \times R_i$), and remaining runtime in minutes.
   - **PMIC DC-DC Buck Converter Health**: Conversion efficiency (%) and heat dissipation loss in Watts.

2. **Granular Multi-Cell Visualizer**:
   - Live animated 2S / 3S / 4S battery pack diagram with real-time millivolt individual cell voltage levels.
   - Dynamic electron flux animation showing charging vs. discharging energy flow conduits.
   - Cell balance divergence warning matrix ($\Delta V$ in mV).
   - Dynamic Internal Resistance ($R_i = \frac{|\Delta V|}{|\Delta I|}$) monitoring.

3. **"Magic Repair" & Recalibration Engine**:
   - **5-Stage Controlled Deep Recalibrator**: Fixes **Gas Gauge Desynchronization (False Wear)** by realigning BMS $Q_{max}$ and Full Charge Capacity (FCC) data tables.
   - **Battery Longevity Mode**: Enforces 80% charge threshold protection to halt cathode crystal decomposition and triple cycle lifetime.
   - **0V Deep Sleep Wake-Up Assistant**: Step-by-step constant-current pre-charge bench procedure to safely wake over-discharged cells.
   - **3-Terminal Chemical Fuse & MOSFET Diagnostic**: Guides testing of blown self-control thermal fuses (SFJ/SCP) and power FETs.

4. **Bench SMBus Interfacing & Chip Unsealing**:
   - Read/write arbitrary SBS 1.1 registers (`0x00` - `0x3F`).
   - Manufacturer Unseal Keys database (`0x0414 0x3672`, `0x1122 0x3344`, etc.) and Permanent Failure (PF) register decoding/clearing (`SOV`, `SUV`, `DFF`, `PF`, `QEN`).
   - Ready-to-flash Arduino / ESP32 firmware sketch (`firmware/BatDoctor_Bridge.ino`) for standalone bench testing with any $3 microcontroller.

5. **Universal Connector Pinout Database**:
   - Pinouts (GND, VCC, Clock, Data, SysPres) for Dell, Lenovo ThinkPad, HP, Asus, Acer, and Apple MacBook batteries.

6. **Official Diagnostic Health Certificate**:
   - One-click printable / PDF battery inspection report.

---

## 🚀 Quick Start

### 1. Launch AegisBat Pro
Simply double-click `run.bat` or run:
```bash
python main.py
```
This starts the local telemetry server and opens the dashboard at `http://127.0.0.1:8765`.

---

## 🔌 Hardware Bench Wiring Guide (for Standalone Battery Packs)

To test a battery removed from a laptop using an Arduino, ESP32, or CP2112:

```
[ Battery Connector ]             [ Microcontroller / Bridge ]
Pin GND (Negative)      ------>   GND
Pin DATA (SMBus)        ------>   SDA (A4 on Uno, GPIO 21 on ESP32) + 4.7kΩ to 3.3V
Pin CLOCK (SMBus)       ------>   SCL (A5 on Uno, GPIO 22 on ESP32) + 4.7kΩ to 3.3V
Pin SysPres (Wake Pin)  ------>   Connect to GND (wakes pack output)
```
