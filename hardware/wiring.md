# Wiring Plan – ESP STARKMOD

This document describes the electrical wiring of **ESP STARKMOD**, based on a classic **ESP32 DevKit** (`esp32dev`, WROOM-32D/E / WROVER), a **Sensirion SEN55** (I²C), dual **4-pin PWM fans** (25 kHz), and an optional **WS2812B status LED**.

---

## 1. Power Supply & Safety Notes

> [!WARNING]
> **A common ground (Common GND) is mandatory!**
> The `GND` reference of the power supply (12 V / 24 V), buck converter (5 V), ESP32, SEN55, both fans, and the optional WS2812B LED must be tied together solidly. Without a common ground, neither PWM control nor tachometer feedback will operate reliably.

> [!CAUTION]
> **Never feed USB 5 V and external 5 V in parallel without protection!**
> Before flashing over USB, disconnect the external `5 V` wire going to the ESP32 `VIN`/`5V` pin (or place a Schottky diode in forward bias from the buck converter to the ESP32) to prevent back-feeding your PC's USB port.

* **Main PSU:** 12 V DC (for 12 V fans such as Noctua NF-A14 industrialPPC-3000 PWM / Phanteks T30-120) **or** 24 V DC (for a 24 V radial blower build), min. 2–3 A.
* **DC-DC buck converter:** Steps 12 V / 24 V down to exactly **5.0 V** (verify with a multimeter *before* connecting the ESP32 and SEN55!) for the ESP32 (`5V`/`VIN`), SEN55 (`VDD`), and optional WS2812B (`5V`).
* **Decoupling / filtering:** Optional smoothing capacitor (e.g., `470 µF / 16 V` or `35 V` electrolytic + `100 nF` ceramic) across the fan supply rail, plus `470 µF / 10 V` near the WS2812B LED.
* **Fusing:** A small inline fuse (e.g., 2–3 A slow-blow) on the `+12V/+24V` main feed protects against short circuits inside the enclosure.

---

## 2. Schematic Wiring Diagram

```mermaid
flowchart LR
    PSU["12V / 24V DC PSU (2-3 A)"]
    BUCK["DC-DC Buck Converter (12V/24V -> 5.0V)"]
    ESP["ESP32 DevKit (esp32dev)"]
    SEN["Sensirion SEN55 (JST GH 6-Pin)"]
    FAN1["Fan 1 (4-Pin PWM)"]
    FAN2["Fan 2 (4-Pin PWM)"]
    LED["WS2812B LED (Optional)"]

    PSU -- "+12V / +24V" --> BUCK
    PSU -- "+12V / +24V" --> FAN1
    PSU -- "+12V / +24V" --> FAN2
    PSU -- "GND (Common)" --> BUCK
    PSU -- "GND (Common)" --> ESP
    PSU -- "GND (Common)" --> SEN
    PSU -- "GND (Common)" --> FAN1
    PSU -- "GND (Common)" --> FAN2
    PSU -- "GND (Common)" --> LED

    BUCK -- "+5V" --> ESP
    BUCK -- "+5V (Pin 1 VDD)" --> SEN
    BUCK -- "+5V" --> LED

    SEN -- "Pin 5 SEL -> GND (I2C mode)" --> PSU
    ESP -- "GPIO21 (I2C SDA)" --> SEN
    ESP -- "GPIO22 (I2C SCL)" --> SEN

    ESP -- "GPIO25 (25 kHz PWM)" --> FAN1
    ESP -- "GPIO25 (25 kHz PWM)" --> FAN2
    FAN1 -- "TACH -> GPIO26" --> ESP
    FAN2 -- "TACH -> GPIO27" --> ESP

    ESP -- "GPIO32 -> 330 Ohm -> DIN" --> LED
```

---

## 3. Pinout Tables

### 3.1 ESP32 DevKit GPIO Assignment

All chosen GPIOs avoid strapping pins (`0, 2, 5, 12, 15`), UART0 (`1, 3`), SPI flash (`6–11`), PSRAM (`16–17`), and input-only pins without internal pull-ups (`34–39`).

| ESP32 Pin | Signal / Function | Target Component | Electrical Note |
| :--- | :--- | :--- | :--- |
| `5V` / `VIN` | `+5 V` supply | Buck converter `OUT+` | Pre-set to exactly 5.0 V; disconnect when flashing via USB |
| `GND` | Ground (`Common GND`) | PSU / Buck / SEN55 / Fans / LED | Star-ground wiring recommended |
| `GPIO21` | `I²C SDA` | SEN55 Pin 3 (`SDA`) | Pull-up to **3.3 V** only (never 5 V!) |
| `GPIO22` | `I²C SCL` | SEN55 Pin 4 (`SCL`) | Pull-up to **3.3 V** only (never 5 V!) |
| `GPIO25` | `PWM` (25 kHz LEDC) | Fan 1 & 2 Pin 4 (`PWM`, parallel) | 3.3 V push-pull meets the Intel 4-pin PWM specification |
| `GPIO26` | `TACH 1` (`pulse_counter`) | Fan 1 Pin 3 (`TACH`) | Internal pull-up enabled (`pullup: true`), `use_pcnt: true` |
| `GPIO27` | `TACH 2` (`pulse_counter`) | Fan 2 Pin 3 (`TACH`) | Internal pull-up enabled (`pullup: true`), `use_pcnt: true` |
| `GPIO32` | `LED Data` (optional) | WS2812B `DIN` | **330 Ω series resistor** directly before `DIN` |

---

### 3.2 Sensirion SEN55 (6-Pin JST GH 1.25 mm Connector)

| Pin | Name | Connection | Note |
| :---: | :--- | :--- | :--- |
| `1` | `VDD` | `+5 V` (buck converter) | Supply voltage 4.5–5.5 V |
| `2` | `GND` | `GND` (Common GND) | Ground |
| `3` | `SDA` | `ESP32 GPIO21` | I²C data line (50 kHz in ESPHome) |
| `4` | `SCL` | `ESP32 GPIO22` | I²C clock line (50 kHz in ESPHome) |
| `5` | `SEL` | **`GND`** | **Required for I²C!** Floating/High selects UART mode |
| `6` | `NC` | Unconnected | Do not connect |

---

### 3.3 4-Pin PWM Fans (Intel Standard / Noctua)

| Pin | Function | Typical Wire Color (Standard / Noctua) | Connection |
| :---: | :--- | :--- | :--- |
| `1` | `GND` | Black / Black | `GND` (Common GND) |
| `2` | `+12V` (or `+24V`) | Yellow / Yellow | PSU `+` |
| `3` | `TACH` (open-collector) | Green / Green | Fan 1 → `GPIO26`, Fan 2 → `GPIO27` |
| `4` | `PWM` (25 kHz) | Blue / Blue | Both in parallel → `GPIO25` |

> [!TIP]
> **Dedicated tachometer lines instead of a TACH Y-splitter:**
> While both fans can safely share the `PWM` control line on `GPIO25`, each fan gets its own tachometer input (`GPIO26` and `GPIO27`). This lets Home Assistant detect immediately if only one fan stalls or fails.

---

## 4. Engineering Notes & Troubleshooting

* **Why `GPIO26` / `GPIO27` instead of `GPIO34–39`?**
  The ESP32's input-only pins `GPIO34–39` **do not have internal pull-up resistors**. Because 4-pin fan tachometers are open-collector outputs, using `GPIO34–39` would require external 10 kΩ pull-ups to 3.3 V. With `GPIO26`/`GPIO27`, the internal pull-ups suffice (`mode: {input: true, pullup: true}`).
* **I²C pull-ups:**
  The SEN55 is powered from 5 V, yet its I²C bus works natively with **3.3 V logic levels**. If using external pull-up resistors (4.7 kΩ – 10 kΩ) or breakout boards, ensure SDA/SCL are pulled up **only to 3.3 V**, never to 5 V.
* **Cable routing:**
  Keep the I²C wires (`SDA`/`SCL`) as short as practical (ideally < 30 cm) and routed away from the 12 V / 24 V fan power cables to minimize electrical noise.
* **Sensor placement:**
  Mount the SEN55 in the intake stream *ahead* of the filters or inside a small bypass chamber so it samples real room air while protecting the optical chamber from direct dust/aerosol buildup.
