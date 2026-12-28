# Project Specification: ESP STARKMOD

## 1. Project Goal & Context
**ESP STARKMOD** is a complete DIY smart air purifier based on **ESP32** and **ESPHome**, designed for a compact 3D-printing and electronics workshop (approx. 1.6 m × 3.0 m, ~12 m³ air volume).
The room houses two open CoreXY 3D printers (RatRig V-Core 3.1 & V-Core 4) and a soldering station. The goal is reliable filtration of ultrafine particles (UFPs) and volatile organic compounds (VOCs) at low noise levels, with full local integration into **Home Assistant** (no cloud or additional hubs).

---

## 2. Mechanical Concept & Filter Media
* **Filter Media (IKEA STARKVIND replacement filters):**
  * **Particulate filter (HEPA class E12):** IKEA part no. `404.619.37` (approx. Ø 300 mm / rounded shape depending on revision — verify exact physical filter dimensions before the final CAD export!).
  * **Gas filter (activated carbon for VOCs):** IKEA part no. `204.881.36` (installed in series behind the particulate filter).
* **Enclosure (3D-printed):**
  * Designed to print on a 300 × 300 mm build plate (RatRig V-Core 4), printed in PETG or ASA.
  * Slim form factor suited for a 1.6 m wide room.
  * Airflow path: large front intake → particulate filter → activated carbon gas filter → sealed plenum (with printed TPU gaskets or closed-cell foam tape to prevent air bypass) → top or side exhaust.
  * Tool-less filter replacement via a removable front cover (e.g., magnets or clips).

---

## 3. Hardware & Electronics BOM (Proposed)
* **Microcontroller:** ESP32 DevKit (e.g., ESP32-S3 or classic ESP32-WROOM-32D/E).
* **Sensors (I²C):**
  * **Sensirion SEN55** (all-in-one environmental sensor): Measures PM1.0, PM2.5, PM4.0, PM10, VOC Index, NOx Index, temperature, and relative humidity. *Note: Powered with 5 V; I²C logic levels are 3.3 V / 5 V tolerant (check pull-up voltage carefully).*
  * Placement: In the intake area *before* the filters (or inside a dedicated bypass sensing chamber) to measure actual room air quality and protect the optical cell from direct dust/aerosol buildup.
* **Fans (high static pressure for the filter stack):**
  * **2× Noctua NF-A14 industrialPPC-3000 PWM** (alternatively **2× Phanteks T30-120** or a high-performance **24 V radial fan / blower**).
  * Driven via **25 kHz 4-pin PWM** directly from an ESP32 GPIO, plus tachometer monitoring (RPM reporting in Home Assistant).
* **Power Supply:**
  * Shared **12 V or 24 V DC power supply** (depending on fan choice, min. 2–3 A) + **DC-DC buck converter** (12 V / 24 V to 5 V) powering the ESP32 and Sensirion SEN55.
  * Optional: WS2812B status LED (or dimmed single LED) for local air quality indication, switchable in Home Assistant.

---

## 4. Software & Home Assistant Integration (ESPHome)
* **Firmware:** ESPHome (local Native API for Home Assistant, OTA updates enabled, fallback hotspot).
* **Entities Exposed in Home Assistant:**
  * `fan`: Stepless speed control (0–100 %), preset modes (`Auto`, `Silent`, `Print`, `Boost / VOC-Purge`).
  * `sensor`: PM1.0, PM2.5, PM10 (µg/m³), VOC Index, NOx Index, temperature (°C), humidity (%), fan RPM, filter operating hours (cumulative runtime counter).
  * `switch` / `button`: Status LED on/off, filter timer reset.
  * `number`: Target thresholds for the on-device `Auto` mode (PM2.5 and VOC triggers).
* **On-Device Automation (ESPHome Logic):**
  * Autonomous `Auto` mode running directly on the ESP32 (continues operating during Wi-Fi outages), proportionally modulating fan speed based on PM2.5 and VOC Index.

---

## 5. Planned Repository Structure
```text
ESP STARKMOD/
├── README.md                # Project overview, BOM, build guide & HA integration
├── SPEC.md                  # This technical specification
├── .gitignore               # Excludes ESPHome build artifacts (.esphome/), secrets, CAD temp files
├── esphome/
│   ├── esp-starkmod.yaml    # Main ESPHome configuration
│   └── secrets.yaml.example # Template for Wi-Fi, OTA & API keys
├── cad/                     # CAD source files & exports (STEP, STL, Onshape/FreeCAD)
├── hardware/                # Schematic / wiring diagram (Markdown/Mermaid or KiCad)
└── docs/                    # Measurements, photos & assembly notes
```
