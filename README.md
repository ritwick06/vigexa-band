# VIGEXA Band

Custom ESP32-S3 smart safety and health wearable band featuring biometric monitoring, motion/fall detection, ammonia (NH₃) gas sensing, and haptic/acoustic alerting inside a compact 3D-printed enclosure.

<p align="center">
  <img src="assets/watch_assembled.png" alt="VIGEXA Band v8 Assembled Watch Design" width="100%">
</p>

## Features

| Subsystem | Hardware | Capability |
|---|---|---|
| **Wireless MCU** | Espressif `ESP32-S3-MINI-1-N8` | Dual-core LX7 MCU, 8 MB Flash, Wi-Fi + BLE 5.0, native USB-C programming & CDC/JTAG |
| **Biometric Sensing** | `MAX30101` optical PPG breakout | Heart-rate & SpO₂ monitoring aligned to a raised wrist-contact optical dome |
| **Motion & Fall Detection** | ST `LSM6DSO` 6-axis MEMS IMU | 3-axis accelerometer + 3-axis gyroscope with hardware interrupt (`IMU_INT1`) |
| **Hazardous Gas Detection** | Winsen `GM-802B` + TI `ADS1115` | MEMS ammonia (NH₃) sensor (1–300 ppm) with dedicated 2.0 V heater LDO and 16-bit I²C ADC |
| **Power & Charging** | TI `BQ24075` + `TPS63802` | USB-C power-path Li-Po charger (`500 mAh`), `USBLC6-2SC6` ESD protection, 3.3 V buck-boost rail, and ADC battery voltage sense |
| **Feedback & Controls** | `SW1`–`SW3`, RGB LED, Buzzer, ERM | Captive tactile user button, recessed `RESET`/`BOOT` pinholes, wide-angle RGB status LED, `MLT-8530` acoustic buzzer, and Ø8 mm ERM coin vibration motor |
| **Mechanical Design** | 4-Layer PCB + PLA Case (v8) | `42 × 35 mm` 4-layer PCB inside a `47.6 × 43.2 × 16.8 mm` sculpted case (`55.0 mm` lug-to-lug) with integrated 22 mm quick-release strap lugs & engraved **VIGEXA** branding |

## PCB Design

4-layer FR-4 PCB (`42.0 × 35.0 mm`, `R = 6.5 mm`) with a full 4-layer copper-free RF keepout under the `ESP32-S3` antenna and zero DRC errors.

- **KiCad 10 PCB layout:** [`pcb/vigexa-band.kicad_pcb`](pcb/vigexa-band.kicad_pcb)

<table>
  <tr>
    <th align="center">Front (Top Side)</th>
    <th align="center">Back (Bottom Side)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/pcb_front.png" alt="VIGEXA Band PCB Front" width="440"></td>
    <td align="center"><img src="assets/pcb_back.png" alt="VIGEXA Band PCB Back" width="440"></td>
  </tr>
</table>

## Schematics

This repository publishes the hardware schematics, 4-layer KiCad PCB layout, and visual renders (manufacturing Gerbers, BOMs, and enclosure CAD files are kept private).

- **View in browser:** [`schematics/vigexa-band-schematics.pdf`](schematics/vigexa-band-schematics.pdf)
- **KiCad 10 source sheets:**
  - [`schematics/vigexa-band.kicad_sch`](schematics/vigexa-band.kicad_sch) — Root sheet & USB-C/charger front-end
  - [`schematics/esp32.kicad_sch`](schematics/esp32.kicad_sch) — `ESP32-S3-MINI-1-N8`, buttons, programming test points
  - [`schematics/regulators.kicad_sch`](schematics/regulators.kicad_sch) — 3.3 V buck-boost & 2.0 V gas-heater LDO
  - [`schematics/sensors.kicad_sch`](schematics/sensors.kicad_sch) — `LSM6DSO` IMU, `ADS1115` ADC, `MAX30101` header
  - [`schematics/peripherals.kicad_sch`](schematics/peripherals.kicad_sch) — `GM-802B` NH₃ sensor, RGB LED, buzzer, vibration motor, battery sense

## Repository Structure

```text
vigexa-band/
├── README.md
├── assets/
│   ├── watch_assembled.png
│   ├── pcb_front.png
│   └── pcb_back.png
├── pcb/
│   └── vigexa-band.kicad_pcb
└── schematics/
    ├── vigexa-band-schematics.pdf
    ├── vigexa-band.kicad_sch
    ├── esp32.kicad_sch
    ├── regulators.kicad_sch
    ├── sensors.kicad_sch
    └── peripherals.kicad_sch
```

---

<sub>Designed by **Ritwick Rentala** · **Team VIGEXA**</sub>
