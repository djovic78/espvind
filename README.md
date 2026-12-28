# ESP STARKMOD

**ESP STARKMOD** is a complete DIY smart air purifier powered by **ESP32** and **ESPHome**, built for a compact 3D-printing and electronics workshop (~1.6 m × 3.0 m, approx. 12 m³ air volume). It focuses on reliable filtration of ultrafine particles (UFPs) and volatile organic compounds (VOCs) from 3D printing and soldering at low noise levels, with **100 % local Home Assistant integration** (no cloud or proprietary hubs).

---

## Project Highlights

* **Proven filter media:** Uses affordable, widely available **IKEA STARKVIND** replacement filters (E12 particulate filter + activated carbon gas filter in series).
* **Compact 3D-printed enclosure:** Slim form factor designed for a 300 × 300 mm build plate (e.g., RatRig V-Core 4), printed in PETG or ASA with tool-less filter swaps.
* **Accurate environmental sensing:** **Sensirion SEN55** (I²C) measures PM1.0, PM2.5, PM4.0, PM10, VOC Index, NOx Index, temperature, and relative humidity.
* **Quiet, high-static-pressure airflow:** Dual 4-pin PWM fans (25 kHz) with individual tachometer feedback per fan for fault detection.
* **Autonomous `Auto` mode:** Proportional speed control based on PM2.5 and VOC Index runs **directly on the ESP32** — even during Wi-Fi or Home Assistant outages.
* **Filter maintenance tracking:** Persistent operating-hours counter (with remaining life percentage and reset button) built right into the firmware.

> [!IMPORTANT]
> **Before final CAD export:** Measure the exact physical dimensions of your IKEA STARKVIND filters (they can vary slightly by production revision) before exporting and printing the enclosure parts (see [SPEC.md](SPEC.md)).

---

## Repository Structure

```text
ESP STARKMOD/
├── README.md                    # Project overview, BOM, setup & HA integration guide
├── SPEC.md                      # Technical specification
├── CONTRIBUTING.md              # Contribution guidelines & relicensing policy
├── LICENSE                      # Dual-license summary (GPL-3.0-or-later + CC-BY-NC-SA-4.0)
├── LICENSES/                    # Full SPDX license texts
│   ├── GPL-3.0-or-later.txt
│   └── CC-BY-NC-SA-4.0.txt
├── .gitignore                   # Excludes .esphome/, secrets.yaml, Python/OS/CAD temp files
├── esphome/
│   ├── esp-starkmod.yaml        # Production ESPHome configuration
│   └── secrets.yaml.example     # Template for Wi-Fi, OTA & API encryption keys
├── hardware/
│   └── wiring.md                # Wiring plan, Mermaid diagram & pinout tables
├── cad/                         # CAD models & exports (STEP, STL, Onshape/FreeCAD)
└── docs/                        # Measurements, photos & supplementary assembly notes
```

---

## Hardware Bill of Materials (BOM)

| Category | Component | Qty | Notes |
| :--- | :--- | :---: | :--- |
| **Particulate filter** | IKEA STARKVIND E12 (`404.619.37`) | 1× | HEPA class E12; verify physical dimensions before CAD export |
| **Gas filter** | IKEA STARKVIND Activated Carbon (`204.881.36`) | 1× | Installed in series behind the particulate filter |
| **Controller** | ESP32 DevKit (`esp32dev`, WROOM-32D/E) | 1× | Alternatively ESP32-S3 (adjust board & GPIOs in YAML) |
| **Sensors** | Sensirion SEN55 (incl. 6-pin JST GH cable) | 1× | 5 V supply; tie `SEL` to `GND` for I²C mode |
| **Fans** | Noctua NF-A14 industrialPPC-3000 PWM | 2× | Alternatively 2× Phanteks T30-120 or a 24 V radial blower |
| **Power supply** | 12 V DC PSU (2–3 A) | 1× | Use 24 V DC if running 24 V fans |
| **Buck converter** | DC-DC buck converter (12/24 V → 5.0 V) | 1× | Powers ESP32, SEN55 & optional WS2812B LED |
| **Status LED** | Single WS2812B LED + 330 Ω resistor | optional | Air quality indicator, toggleable in Home Assistant |
| **Enclosure & seal** | PETG / ASA filament, TPU gasket or foam tape | — | Prevents air bypass around the filter stack |

---

## Pinout Quick Reference

Detailed wiring diagrams, safety notes, and full connector pinouts are available in [hardware/wiring.md](hardware/wiring.md).

| ESP32 GPIO | Function | Connection |
| :--- | :--- | :--- |
| `GPIO21` | `I²C SDA` | Sensirion SEN55 Pin 3 (`SDA`) |
| `GPIO22` | `I²C SCL` | Sensirion SEN55 Pin 4 (`SCL`) |
| `GPIO25` | `PWM` (25 kHz) | Fan 1 & Fan 2 Pin 4 (`PWM`, parallel) |
| `GPIO26` | `TACH 1` (internal pull-up) | Fan 1 Pin 3 (`TACH`) |
| `GPIO27` | `TACH 2` (internal pull-up) | Fan 2 Pin 3 (`TACH`) |
| `GPIO32` | `LED Data` (optional) | WS2812B `DIN` via 330 Ω series resistor |

---

## Setup & Home Assistant Integration

### 1. Create `secrets.yaml`

Copy the template [esphome/secrets.yaml.example](esphome/secrets.yaml.example) to `esphome/secrets.yaml` (ignored by `.gitignore`) and fill in your credentials:

```bash
cp esphome/secrets.yaml.example esphome/secrets.yaml
openssl rand -base64 32   # Generates a 32-byte Base64 key for api_encryption_key
```

### 2. Initial Flash (USB)

> [!WARNING]
> Disconnect the external `5 V` rail from the buck converter to the ESP32 `5V`/`VIN` pin before connecting USB.

```bash
esphome run esphome/esp-starkmod.yaml
```

Alternatively, compile and flash via the **ESPHome Dashboard** add-on in Home Assistant. After the initial flash, all subsequent updates are delivered wirelessly via **OTA**.

### 3. Add to Home Assistant

1. On first boot, the ESP32 joins your Wi-Fi and is automatically discovered in Home Assistant under **Settings → Devices & Services** via **ESPHome**.
2. Click **Configure** and enter the `api_encryption_key` from your `secrets.yaml`.
3. If Wi-Fi is unreachable, the device brings up a fallback hotspot (`ESP-STARKMOD-Fallback`) using `ap_password`.

### 4. Exposed Entities

| Domain | Entities | Description |
| :--- | :--- | :--- |
| `fan` | `Air Purifier` | Stepless 0–100 %, presets: `Auto`, `Silent`, `Print`, `Boost / VOC-Purge` |
| `sensor` | `PM1.0`, `PM2.5`, `PM4.0`, `PM10`, `VOC Index`, `NOx Index`, `Temperature`, `Humidity` | Sensirion SEN55 readings (10 s interval) |
| `sensor` | `Fan 1 RPM`, `Fan 2 RPM`, `Effective Fan Duty` | Individual tachometer monitoring & applied PWM duty |
| `sensor` | `Filter Operating Hours`, `Filter Remaining Life` | Persistent runtime counter & estimated remaining filter life |
| `number` | `Auto PM2.5 Low/High`, `Auto VOC Low/High`, `Filter Lifetime Target` | Flash-persisted thresholds for `Auto` mode & filter replacement |
| `switch` | `Status LED` | Turns the optional WS2812B air quality indicator on/off |
| `button` | `Reset Filter Timer`, `SEN55 Manual Fan Clean`, `Restart` | Maintenance actions & device reboot |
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
