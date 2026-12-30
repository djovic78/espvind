# Wiring Plan – ESPVIND

This document describes the v1 electrical wiring of **ESPVIND**, based on the **Seeed Studio XIAO ESP32-S3 (Pre-Soldered)**, a **Sensirion SEN65** (3.3 V, I²C `0x6B`), dual **Arctic P14 PWM PST** 140 mm fans (12 V, 25 kHz PWM), a **Mean Well GST36E12** (12 V / 3 A) external PSU, a **RECOM R-78K5.0-2.0** fixed 5.0 V / 2.0 A SIP-3 buck converter, and a compact **8×16 WS2812B-2020** RGB LED matrix (2× 8×8 chained).

---

## 1. Power Supply & Critical Safety Notes

> [!CAUTION]
> **Sensirion SEN65 is strictly 3.3 V ONLY (3.15–3.45 V)!**
> Connecting `5 V` to SEN65 Pin 1 (`VDD`) will **permanently destroy** the sensor. For breadboard prototyping, power the SEN65 from the XIAO ESP32-S3 **`3V3`** pin (onboard ~700 mA LDO) and place a `100 µF` decoupling capacitor close to the sensor to absorb short 140–200 mA measurement peaks. On the future custom PCB, feed the SEN65 from a dedicated 500 mA 3.3 V LDO.

> [!CAUTION]
> **SEN65 Pins 5 & 6 MUST remain unconnected (`NC`)!**
> Unlike older Sensirion modules, Pin 5 is internally connected to `GND` and Pin 6 is internally connected to `VDD`. Leave both pins completely open/unconnected.

> [!WARNING]
> **A common ground (Common GND) is mandatory!**
> Tie the `GND` reference of the 12 V PSU, RECOM R-78K5.0-2.0 buck converter, XIAO ESP32-S3, SEN65, both fans, and both WS2812B-2020 matrix panels solidly together. Without a common ground, neither PWM control nor tachometer feedback nor LED data will operate reliably.

> [!WARNING]
> **Never feed USB-C 5 V and external 5 V in parallel without protection!**
> Disconnect the external `5 V` wire from the RECOM R-78K5.0-2.0 buck converter going to the XIAO **`5V`** pin before flashing over USB-C (or add a Schottky diode in forward bias on the future custom PCB).

* **Main PSU:** External **Mean Well GST36E12** (`12 V DC / 3 A`, 36 W, 5.5 × 2.1 mm barrel plug) — keeps mains voltage completely outside the 3D-printed enclosure.
* **5 V Buck Converter:** **RECOM R-78K5.0-2.0** (fixed `5.0 V / 2.0 A`, `6.5–36 V` input, TO-220/7805 pin-compatible SIP-3, **no potentiometer**; drop-in compatible with `Murata OKI-78SR-5/1.5-W36-C`, `Mean Well N7805-2C`, and `TRACO TSR 2-2450`). Supplies XIAO `5V` pin and the 8×16 WS2812B-2020 matrix.
* **Decoupling Capacitors:** Recommended `470 µF / 16 V` (or `35 V`) electrolytic + `100 nF` ceramic across the 12 V fan rail, `470 µF / 10 V` close to the WS2812B-2020 `5 V`/`GND` feed, and `100 µF / 6.3 V+` near SEN65 `VDD`/`GND`.
* **Inline Fuse:** Optional 2–3 A slow-blow inline fuse on the `+12 V` main feed protects against accidental shorts inside the enclosure.

---

## 2. Schematic Wiring Diagram

```mermaid
flowchart LR
    PSU["Mean Well GST36E12 (12V / 3A)"]
    BUCK["RECOM R-78K5.0-2.0 (SIP-3, 5.0V / 2.0A)"]
    XIAO["Seeed XIAO ESP32-S3"]
    SEN["Sensirion SEN65 (JST GH 6-Pin, 3.3V)"]
    FAN1["Arctic P14 PWM PST #1 (12V)"]
    FAN2["Arctic P14 PWM PST #2 (12V)"]
    MAT1["WS2812B-2020 8x8 #1 (64 LEDs)"]
    MAT2["WS2812B-2020 8x8 #2 (64 LEDs)"]

    PSU -- "+12V" --> BUCK
    PSU -- "+12V" --> FAN1
    PSU -- "+12V" --> FAN2
    PSU -- "GND (Common)" --> BUCK
    PSU -- "GND (Common)" --> XIAO
    PSU -- "GND (Common)" --> SEN
    PSU -- "GND (Common)" --> FAN1
    PSU -- "GND (Common)" --> FAN2
    PSU -- "GND (Common)" --> MAT1
    PSU -- "GND (Common)" --> MAT2

    BUCK -- "+5.0V" --> XIAO
    BUCK -- "+5.0V" --> MAT1
    BUCK -- "+5.0V" --> MAT2

    XIAO -- "3V3 (+100uF cap) -> Pin 1 VDD" --> SEN
    XIAO -- "D4 / GPIO5 (I2C SDA)" --> SEN
    XIAO -- "D5 / GPIO6 (I2C SCL)" --> SEN

    XIAO -- "D0 / GPIO1 (25 kHz PWM)" --> FAN1
    XIAO -- "D0 / GPIO1 (25 kHz PWM)" --> FAN2
    FAN1 -- "TACH -> D1 / GPIO2" --> XIAO
    FAN2 -- "TACH -> D3 / GPIO4" --> XIAO

    XIAO -- "D10 / GPIO9 -> 330 Ohm -> DIN" --> MAT1
    MAT1 -- "DOUT -> DIN" --> MAT2
```

---

## 3. Pinout Tables

### 3.1 Seeed Studio XIAO ESP32-S3 Pin Assignment

All ESP32-S3 GPIOs operate strictly at **3.3 V logic** and are **not 5 V tolerant**. `D2 (GPIO3)` is intentionally avoided because it is an ESP32-S3 JTAG strapping pin.

| XIAO Pin | ESP32-S3 GPIO | Signal / Function | Target Component | Electrical Note |
| :--- | :--- | :--- | :--- | :--- |
| `5V` | — | `+5.0 V` input | RECOM R-78K5.0-2.0 Pin 3 (`VOUT`) | Disconnect when flashing via USB-C |
| `3V3` | — | `+3.3 V` output | SEN65 Pin 1 (`VDD`) | ~80 mA typ., up to 200 mA peak (+ `100 µF` cap) |
| `GND` | — | Ground (`Common GND`) | PSU / Buck / SEN65 / Fans / Matrices | Star-ground wiring recommended |
| `D0` | `GPIO1` | `PWM` (25 kHz LEDC) | Fan 1 & Fan 2 Pin 4 (`PWM`, parallel) | 3.3 V push-pull meets Intel 4-pin PWM spec |
| `D1` | `GPIO2` | `TACH 1` (`pulse_counter`) | Fan 1 Pin 3 (`TACH`) | Internal pull-up (`pullup: true`), `use_pcnt: true` |
| `D2` | `GPIO3` | *Avoided* | — | ESP32-S3 JTAG strapping pin |
| `D3` | `GPIO4` | `TACH 2` (`pulse_counter`) | Fan 2 Pin 3 (`TACH`) | Internal pull-up (`pullup: true`), `use_pcnt: true` |
| `D4` | `GPIO5` | `I²C SDA` | SEN65 Pin 3 (`SDA`) | Hardware I²C bus (100 kHz); shared with optional OLED |
| `D5` | `GPIO6` | `I²C SCL` | SEN65 Pin 4 (`SCL`) | Hardware I²C bus (100 kHz); shared with optional OLED |
| `D6` | `GPIO43` | *Reserved* | UART0 `TX` | Keep free for serial debug |
| `D7` | `GPIO44` | *Reserved* | UART0 `RX` | Keep free for serial debug |
| `D8` | `GPIO7` | *Reserved* | Future custom PCB | Optional 12 V fan-power MOSFET switch |
| `D9` | `GPIO8` | *Reserved* | Optional push button | Local preset/power tactile button |
| `D10` | `GPIO9` | `LED Matrix Data` | WS2812B-2020 Matrix 1 `DIN` | **330 Ω series resistor** directly before `DIN` |

---

### 3.2 Sensirion SEN65 / SEN66 (6-Pin JST GH 1.25 mm Connector)

The **SEN65** and **SEN66** share an identical 6-pin connector, mechanical envelope (`55.2 × 25.6 × 21.3 mm`), supply voltage (`3.3 V`), and I²C address (`0x6B`).

| Pin | Typical Color | Name | Connection | Note |
| :---: | :--- | :--- | :--- | :--- |
| `1` | Red | `VDD` | **`XIAO 3V3`** | **Strictly 3.15–3.45 V! Never 5 V!** |
| `2` | Black | `GND` | `GND` (Common GND) | Ground |
| `3` | Green | `SDA` | `XIAO D4 (GPIO5)` | I²C data (TTL 5 V compatible, use 3.3 V pull-ups) |
| `4` | Yellow | `SCL` | `XIAO D5 (GPIO6)` | I²C clock (TTL 5 V compatible, use 3.3 V pull-ups) |
| `5` | — | `NC` | **Unconnected** | Internally tied to `GND` — leave open |
| `6` | — | `NC` | **Unconnected** | Internally tied to `VDD` — leave open |

---

### 3.3 4-Pin PWM Fans (Arctic P14 PWM PST / 140 mm Standard)

| Pin | Function | Typical Wire Color | Connection |
| :---: | :--- | :--- | :--- |
| `1` | `GND` | Black | `GND` (Common GND) |
| `2` | `+12V` | Yellow (or Black/labeled) | PSU `+12 V` |
| `3` | `TACH` (open-collector) | Green | Fan 1 → `D1 (GPIO2)`, Fan 2 → `D3 (GPIO4)` |
| `4` | `PWM` (25 kHz) | Blue | Both in parallel → `D0 (GPIO1)` |

> [!TIP]
> **Important note on Arctic `PST` daisy-chain splitters:**
> The built-in PST Y-cable passes `12 V`, `GND`, and `PWM` to the second fan, but **omits the second fan's tachometer wire**. On the breadboard or custom PCB, wire each fan's 4-pin plug individually so both `Fan 1 RPM` and `Fan 2 RPM` are monitored separately — allowing Home Assistant to detect a single stalled or failed fan immediately.

---

### 3.4 Compact 8×16 WS2812B-2020 LED Matrix (2× 8×8 Chained)

* **Power:** Feed `+5.0 V` and `GND` from the **RECOM R-78K5.0-2.0** to **both** 8×8 panels in parallel (do not draw LED matrix current through the XIAO onboard regulator!).
* **Current limit:** At the firmware's dimmed dead-front brightness (~25 % cap), 128 WS2812B-2020 LEDs typically draw `< 100–200 mA` (most pixels are dark during normal operation). Never set all 128 LEDs to full white (`255, 255, 255`) unless your 5 V supply and wiring are rated for the peak draw (~2–3 A depending on 2020 LED spec).
* **Data chain:** `XIAO D10 (GPIO9)` → `330 Ω resistor` → **Panel 1 `DIN`**, then **Panel 1 `DOUT`** → **Panel 2 `DIN`**.
* **Logic level note:** WS2812B-2020 panels usually accept 3.3 V data reliably over short wires (< 15 cm). If you see flickering, add a single fast 3.3 V → 5 V buffer (e.g., `74AHCT125`) or power Panel 1 via a slightly dropped ~4.5 V diode rail on the prototype.

---

## 4. Engineering Notes & Future Custom PCB

* **Cable routing:** Keep `I²C` (`SDA`/`SCL`) short (< 30 cm) and routed away from the 12 V fan cables to prevent noise coupling.
* **Sensor placement:** Mount the SEN65 in the intake stream *ahead* of the filters (or inside a small bypass chamber) so it samples real room air while protecting the optical chamber from heavy dust buildup.
* **Optional I²C OLED expansion:** A compact 3.3 V I²C OLED (e.g., `SSD1306` / `SH1106` at address `0x3C`) can be wired directly in parallel to `D4 (GPIO5)` / `D5 (GPIO6)` with zero additional GPIOs.
* **Custom PCB roadmap:** Future carrier board plans include castellated/socketed mounting for the **XIAO ESP32-S3**, an integrated `4.5–28 V → 5 V` buck regulator (e.g., `TI TPS54302`, allowing optional 24 V fan builds), a dedicated `500 mA 3.3 V` LDO for the SEN65/SEN66, dual 4-pin fan headers, a 6-pin JST GH socket (`SM06B-GHS-TB`), a 3-pin WS2812B header (or onboard `WS2812B-2020` matrix), and an optional 12 V fan cut-off MOSFET on `D8 (GPIO7)`.
