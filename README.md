# ESPVIND

**ESPVIND** is a complete DIY smart air purifier powered by **Seeed Studio XIAO ESP32-S3** and **ESPHome**, designed for workshops and small rooms up to **10 m² × 2.5 m (~25 m³ air volume)**. It focuses on reliable filtration of ultrafine particles (UFPs) and volatile organic compounds (VOCs) from 3D printing and soldering at low noise levels, with **100 % local Home Assistant integration** (no cloud or proprietary hubs) and hardware readiness for **Matter over Wi-Fi**.

---

## Project Highlights

* **Proven filter media:** Uses affordable, widely available **IKEA STARKVIND** replacement filters (PM2.5 **Filter for particle removal** `304.619.43` + activated carbon **Filter for gas cleaning** `804.881.29` in series).
* **Compact 3D-printed enclosure:** Slim form factor designed for a 300 × 300 mm build plate (e.g., RatRig V-Core 4), printed in PETG or ASA with tool-less filter swaps.
* **Next-gen Sensirion sensing (`SEN65`):** Compact `55.2 × 25.6 × 21.3 mm` all-in-one module (3.3 V, I²C) measuring PM1.0, PM2.5, PM4.0, PM10, VOC Index, NOx Index, temperature, and humidity — with **drop-in upgrade support for `SEN66` (+ CO₂)**.
* **Dead-front 8×16 RGB LED matrix:** Two compact chained 8×8 **WS2812B-2020** modules behind a diffused printed front and light baffle show color-coded air quality, a red `!` alert, fan duty, and filter warnings with zero burn-in.
* **Quiet, budget-friendly dual 140 mm fans:** Starts with **2× Arctic P14 PWM PST** (25 kHz PWM, individual RPM monitoring) and uses the timeless 140 mm mounting pattern for easy upgrades (`Arctic P14 Max`, `Noctua NF-A14x25 G2 PWM`).
* **Autonomous `Auto` mode:** Proportional speed control based on PM2.5 and VOC Index runs **directly on the ESP32-S3** — even during Wi-Fi or Home Assistant outages.
* **Filter maintenance tracking:** Persistent operating-hours counter (with remaining life percentage and reset button) built right into the firmware.
* **Custom PCB roadmap:** Designed around the castellated **XIAO ESP32-S3** module, standard 6-pin JST GH sensor header, and fixed-voltage power regulation for a straightforward future carrier PCB.

> [!IMPORTANT]
> **Before final CAD export:** Measure the exact physical dimensions of your IKEA STARKVIND filters (`304.619.43` and `804.881.29`, see [SPEC.md](SPEC.md)) before exporting and printing the enclosure parts.

---

## Repository Structure

```text
espvind/
├── README.md                    # Project overview, BOM, setup & HA integration guide
├── SPEC.md                      # Technical specification
├── CONTRIBUTING.md              # Contribution guidelines & relicensing policy
├── LICENSE                      # Dual-license summary (GPL-3.0-or-later + CC-BY-NC-SA-4.0)
├── LICENSES/                    # Full SPDX license texts
│   ├── GPL-3.0-or-later.txt
│   └── CC-BY-NC-SA-4.0.txt
├── .gitignore                   # Excludes .esphome/, secrets.yaml, Python/OS/CAD temp files
├── esphome/
│   ├── espvind.yaml             # Production ESPHome configuration
│   └── secrets.yaml.example     # Template for Wi-Fi, OTA & API encryption keys
├── hardware/
│   └── wiring.md                # Wiring plan, Mermaid diagram & pinout tables
├── cad/                         # CAD models & exports (STEP, STL, Onshape/FreeCAD)
└── docs/                        # Measurements, photos & supplementary assembly notes
```

---

## Hardware Bill of Materials (BOM)

All core parts are chosen for straightforward EU availability (plus US compatibility), long-term supply (5+ years), and an easy transition to a future custom carrier PCB.

| Category | Component (v1 Baseline) | Qty | Upgrade / Drop-in Option | Est. Price (EU) |
| :--- | :--- | :---: | :--- | :---: |
| **Controller (MCU)** | **Seeed Studio XIAO ESP32-S3** (Pre-Soldered, 8 MB Flash / 8 MB PSRAM) | 1× | Castellated SMD mount on custom PCB | ~€10 |
| **Environmental sensor** | **Sensirion SEN65** (`SEN65-SIN-T`, 3.3 V, I²C `0x6B`) + 6-pin JST GH cable | 1× | **Sensirion SEN66** (+ CO₂, identical footprint & pinout) | ~€32–36 |
| **Display (Matrix)** | **Compact 8×16 WS2812B-2020** RGB LED matrix (2× 8×8 chained, ~64 × 32 mm) | 1× | Optional I²C OLED (shares I²C bus, 0 extra GPIOs) | ~€10–14 |
| **Fans (25 m³ target)** | **Arctic P14 PWM PST** (140 mm, 12 V, 200–1,700 RPM, 0 % stop) | 2× | `Arctic P14 Max` (high boost) or `Noctua NF-A14x25 G2 PWM` (silent) | ~€16–22 |
| **Power supply** | **Mean Well GST36E12** (12 V DC / 3 A, 36 W, 5.5 × 2.1 mm barrel plug) | 1× | 24 V PSU (if using a 24 V-rated custom PCB & fans) | ~€15–18 |
| **5 V buck converter** | **RECOM R-78K5.0-2.0** (fixed 5.0 V / 2.0 A, SIP-3, 6.5–36 V in, no potentiometer) | 1× | Drop-in: `Murata OKI-78SR-5/1.5-W36-C`, `Mean Well N7805-2C`, `TRACO TSR 2-2450` (future PCB: integrated buck IC) | ~€4–6 |
| **Particle filter** | **IKEA STARKVIND Filter for particle removal** (`304.619.43`) | 1× | PM2.5 filter certified to GB/T 18801 & AHAM | ~€12–15 |
| **Gas filter** | **IKEA STARKVIND Filter for gas cleaning** (`804.881.29`) | 1× | - | ~€10–13 |
| **Small parts** | 330 Ω resistor (LED data), 470 µF + 100 µF caps, DC barrel jack, 4-pin headers | — | — | ~€5–10 |
| **Estimated total** | *(excluding 3D-printer filament & gasket tape)* | | | **~€115–145** |

*Prices are approximate EU retail/distributor estimates (incl. typical VAT where applicable) as of late 2026. The SEN65 bare module is often sold without a cable — include a 6-pin JST GH 1.25 mm jumper harness for breadboard prototyping.*

---

## Pinout Quick Reference (XIAO ESP32-S3)

Detailed wiring diagrams, safety warnings (especially **3.3 V ONLY** for SEN65!), and full connector pinouts are available in [hardware/wiring.md](hardware/wiring.md).

| XIAO Pin | ESP32-S3 GPIO | Function | Connection |
| :--- | :--- | :--- | :--- |
| `D4` | `GPIO5` | `I²C SDA` | Sensirion SEN65 Pin 3 (`SDA`) (+ optional I²C OLED) |
| `D5` | `GPIO6` | `I²C SCL` | Sensirion SEN65 Pin 4 (`SCL`) (+ optional I²C OLED) |
| `D0` | `GPIO1` | `PWM` (25 kHz) | Fan 1 & Fan 2 Pin 4 (`PWM`, parallel) |
| `D1` | `GPIO2` | `TACH 1` (internal pull-up) | Fan 1 Pin 3 (`TACH`) |
| `D3` | `GPIO4` | `TACH 2` (internal pull-up) | Fan 2 Pin 3 (`TACH`) |
| `D10` | `GPIO9` | `LED Matrix Data` | WS2812B-2020 Matrix 1 `DIN` via 330 Ω resistor (`DOUT → DIN` to Matrix 2) |
| `D8` | `GPIO7` | *Reserved* | Optional 12 V fan-power MOSFET on future custom PCB |
| `D9` | `GPIO8` | *Reserved* | Optional local tactile button |

---

## Setup & Home Assistant Integration

### 1. Create `secrets.yaml`

Copy the template [esphome/secrets.yaml.example](esphome/secrets.yaml.example) to `esphome/secrets.yaml` (ignored by `.gitignore`) and fill in your credentials:

```bash
cp esphome/secrets.yaml.example esphome/secrets.yaml
openssl rand -base64 32   # Generates a 32-byte Base64 key for api_encryption_key
```

### 2. Initial Flash (USB-C)

> [!WARNING]
> Disconnect the external `5 V` rail from the 5 V buck converter (`RECOM R-78K5.0-2.0`) to the XIAO `5V` pin before connecting USB-C (on the v1 carrier PCB, remove the `JP1` `5V-EN` jumper cap).

```bash
esphome run esphome/espvind.yaml
```

Alternatively, compile and flash via the **ESPHome Dashboard** add-on in Home Assistant. After the initial flash, all subsequent updates are delivered wirelessly via **OTA**.

### 3. Add to Home Assistant

1. On first boot, the XIAO ESP32-S3 joins your Wi-Fi and is automatically discovered in Home Assistant under **Settings → Devices & Services** via **ESPHome**.
2. Click **Configure** and enter the `api_encryption_key` from your `secrets.yaml`.
3. If Wi-Fi is unreachable, the device brings up a fallback hotspot (`ESPVIND-Fallback`) using `ap_password`.

### 4. Exposed Entities

| Domain | Entities | Description |
| :--- | :--- | :--- |
| `fan` | `Air Purifier` | Stepless 0–100 %, presets: `Auto`, `Silent`, `Print`, `Boost / VOC-Purge` |
| `sensor` | `PM1.0`, `PM2.5`, `PM4.0`, `PM10`, `VOC Index`, `NOx Index`, `Temperature`, `Humidity` | Sensirion SEN65 readings via `sen6x` (10 s interval; optional `CO₂` with SEN66) |
| `sensor` | `Fan 1 RPM`, `Fan 2 RPM`, `Effective Fan Duty` | Individual tachometer monitoring & applied PWM duty |
| `sensor` | `Filter Operating Hours`, `Filter Remaining Life` | Persistent runtime counter & estimated remaining filter life |
| `number` | `Auto PM2.5 Low/High`, `Auto VOC Low/High`, `Filter Lifetime Target` | Flash-persisted thresholds for `Auto` mode & filter replacement |
| `switch` | `LED Matrix Display` | Turns the compact 8×16 WS2812B-2020 dead-front matrix on/off |
| `button` | `Reset Filter Timer`, `SEN65 Manual Fan Clean`, `Restart` | Maintenance actions & device reboot |
| `sensor` | `Wi-Fi Signal`, `Uptime` | Diagnostic metrics |

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## License

This project is dual-licensed (see [LICENSE](LICENSE)):

* **Software & Firmware** (`esphome/` and any code/scripts): **`GPL-3.0-or-later`** — full text in [LICENSES/GPL-3.0-or-later.txt](LICENSES/GPL-3.0-or-later.txt).
* **Hardware, CAD & Documentation** (`cad/`, `hardware/`, `docs/`, `SPEC.md`, `README.md`, `CONTRIBUTING.md`, images, and diagrams): **`CC-BY-NC-SA-4.0`** — full text in [LICENSES/CC-BY-NC-SA-4.0.txt](LICENSES/CC-BY-NC-SA-4.0.txt).

Commercial use, assembled unit sales, or DIY kit sales based on the hardware, CAD, or documentation files require prior written permission from the copyright holder.

---

## Disclaimer

**ESPVIND** is an independent open-source DIY project and is not affiliated with, endorsed by, or sponsored by Inter IKEA Systems B.V. or IKEA. **IKEA** and **STARKVIND** are registered trademarks of Inter IKEA Systems B.V. and are mentioned solely to identify compatible off-the-shelf replacement filters.
