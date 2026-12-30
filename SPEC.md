# Project Specification: ESPVIND

## 1. Project Goal & Context
**ESPVIND** is a complete DIY smart air purifier based on **ESP32-S3** and **ESPHome**, designed for workshops and small rooms up to **10 m² with a 2.5 m ceiling height (~25 m³ air volume)**.
Originally conceived for a compact 3D-printing and electronics workshop (~12 m³) housing two open CoreXY 3D printers (RatRig V-Core 3.1 & V-Core 4) and a soldering station, the goal is reliable filtration of ultrafine particles (UFPs) and volatile organic compounds (VOCs) at low noise levels, with full local integration into **Home Assistant** (no cloud or additional hubs) and readiness for **Matter over Wi-Fi**.

### Design & Sourcing Principles
* **EU-first availability (US-compatible):** All core parts are readily stocked by European distributors (with solid US availability).
* **Affordable, proven, and durable:** Prioritizes reliable components with long service life — especially an accurate, long-lived optical particulate sensor.
* **5+ year longevity:** Uses standardized form factors and mainstream chipsets with multi-year manufacturer supply commitments.
* **Custom PCB path:** Mid-term goal is offering a custom carrier PCB (integrating a 4.5–28 V buck regulator, dedicated 3.3 V sensor LDO, fan headers, and SMD/socketed MCU mounting) so community builds become plug-and-play.

---

## 2. Mechanical Concept & Filter Media
* **Filter Media (IKEA STARKVIND replacement filters):**
  * **Particle filter:** IKEA part no. `304.619.43` | STARKVIND Filter for particle removal | PM2.5 filter certified according to GB/T 18801 and the AHAM Certification Program
  * **Gas filter (activated carbon for VOCs):** IKEA part no. `804.881.29` | STARKVIND Filter for gas cleaning | Installed in series behind the particle filter.
* **Enclosure (3D-printed):**
  * Designed to print on a 300 × 300 mm build plate (RatRig V-Core 4), printed in PETG or ASA.
  * Slim form factor suited for compact rooms and workshops.
  * Airflow path: large front intake → particle filter → activated carbon gas filter → sealed plenum (with printed TPU gaskets or closed-cell foam tape to prevent air bypass) → top or side exhaust.
  * Front dead-front display window: thin diffused front wall (approx. 0.4–0.6 mm) + printed pixel light baffle over the 8×16 WS2812B-2020 matrix.
  * Tool-less filter replacement via a removable front cover (e.g., magnets or clips).

---

## 3. Finalized v1 Hardware & Electronics BOM
* **Microcontroller:** **Seeed Studio XIAO ESP32-S3 (Pre-Soldered)** — 8 MB Flash / 8 MB PSRAM, native USB-C, 12+ year Espressif ESP32-S3 longevity commitment, castellated pads for easy custom PCB mounting, and ample memory headroom for **ESPHome + Matter over Wi-Fi**.
* **Sensors (I²C, 3.3 V):**
  * **Sensirion SEN65** (`SEN65-SIN-T`, `55.2 × 25.6 × 21.3 mm`): Measures PM1.0, PM2.5, PM4.0, PM10, VOC Index, NOx Index, temperature, and relative humidity. *Important: 3.3 V supply only (3.15–3.45 V); 6-pin JST GH connector; I²C address `0x6B`.*
  * **Drop-in upgrade:** **Sensirion SEN66** (`SEN66-SIN-T`) adds true **CO₂** sensing with identical dimensions, pinout, and I²C address.
  * Placement: In the intake area *before* the filters (or inside a dedicated bypass sensing chamber) to measure actual room air quality and protect the optical cell from direct dust/aerosol buildup.
* **Display (Dead-Front Status Matrix):**
  * **Compact 8×16 WS2812B-2020 RGB LED Matrix** (prototype: 2× compact 8×8 WS2812B-2020 modules chained `DOUT → DIN`, approx. `64 × 32 mm` total, single GPIO data line).
  * Shows color-coded AQI status, bold red `!` alerts when air quality exceeds high thresholds, fan duty bars, and filter replacement warnings behind a diffused 3D-printed front.
  * Optional expansion: 4-pin I²C header allows adding a compact I²C OLED without using extra GPIOs.
* **Fans (140 mm Standard Pattern for 25 m³ Rooms):**
  * **2× Arctic P14 PWM PST** (140 mm, 12 V, 200–1,700 RPM, 2.40 mmH₂O static pressure, 123.8 m³/h max airflow each, 0 % PWM full stop) as the quiet, budget-friendly v1 baseline.
  * **Upgrade options (identical `124.5 × 124.5 mm` mounting pattern):** **2× Arctic P14 Max** (4.18 mmH₂O, 161.4 m³/h each) for maximum purge power or **2× Noctua NF-A14x25 G2 PWM** for acoustic perfection.
  * Driven via **25 kHz 4-pin PWM** + individual tachometer signals for single-fan fault detection.
* **Power Supply:**
  * External **Mean Well GST36E12** (**12 V DC / 3 A**, 36 W, 5.5 × 2.1 mm barrel plug) — keeps mains voltage completely outside the 3D-printed enclosure.
  * **RECOM R-78K5.0-2.0** fixed 5.0 V / 2.0 A SIP-3 DC-DC buck converter (6.5–36 V input, TO-220/7805 pin-compatible, no potentiometer; drop-in compatible with Murata OKI-78SR-5/1.5-W36-C, Mean Well N7805-2C, and TRACO TSR 2-2450).
  * Future custom PCB: integrated 4.5–28 V → 5 V buck IC (supporting optional 24 V fan builds) plus a dedicated 500 mA 3.3 V LDO for the SEN65/SEN66.

---

## 4. Software & Home Assistant Integration (ESPHome)
* **Firmware:** ESPHome on **ESP-IDF** (local Native API for Home Assistant, OTA updates enabled, fallback hotspot; ESP-IDF + 8 MB Flash/PSRAM keeps **Matter over Wi-Fi** viable as a future option).
* **Entities Exposed in Home Assistant:**
  * `fan`: Stepless speed control (0–100 %), preset modes (`Auto`, `Silent`, `Print`, `Boost / VOC-Purge`).
  * `sensor`: PM1.0, PM2.5, PM4.0, PM10 (µg/m³), VOC Index, NOx Index, temperature (°C), humidity (%), optional CO₂ (with SEN66), individual fan RPMs, effective PWM duty (%), filter operating hours, and remaining filter life (%).
  * `switch` / `button`: LED Matrix Display on/off, filter timer reset, SEN65 manual fan clean, restart.
  * `number`: Target thresholds for the on-device `Auto` mode (PM2.5 and VOC triggers) and configurable filter lifetime target.
* **On-Device Automation (ESPHome Logic):**
  * Autonomous `Auto` mode running directly on the ESP32-S3 (continues operating during Wi-Fi outages), proportionally modulating fan speed based on PM2.5 and VOC Index with asymmetric exponential smoothing.
  * Autonomous 8×16 RGB matrix rendering (`addressable_light` display platform) providing dead-front status indication, red `!` alerts, and filter replacement warnings.

---

## 5. Repository Structure
```text
espvind/
├── README.md                    # Project overview, BOM with EU pricing, setup & HA guide
├── SPEC.md                      # This technical specification
├── CONTRIBUTING.md              # Contribution guidelines & relicensing policy
├── LICENSE                      # Dual-license summary (GPL-3.0-or-later + CC-BY-NC-SA-4.0)
├── LICENSES/                    # Full SPDX license texts
├── .gitignore                   # Excludes ESPHome build artifacts (.esphome/), secrets, CAD temp files
├── esphome/
│   ├── espvind.yaml             # Main ESPHome configuration (XIAO ESP32-S3 + SEN65 + 8x16 matrix)
│   └── secrets.yaml.example     # Template for Wi-Fi, OTA & API keys
├── cad/                         # CAD source files & exports (STEP, STL, Onshape/FreeCAD)
├── hardware/                    # Wiring plan & future custom PCB files
└── docs/                        # Measurements, photos & assembly notes
```

---

## 6. Disclaimer

ESPVIND is an independent open-source DIY project and is not affiliated with, endorsed by, or sponsored by Inter IKEA Systems B.V. or IKEA. IKEA and STARKVIND are registered trademarks of Inter IKEA Systems B.V. and are mentioned solely to identify compatible off-the-shelf replacement filters. All other product names and trademarks are the property of their respective owners.
