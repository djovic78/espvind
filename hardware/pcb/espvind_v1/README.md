# ESPVIND v1 Carrier PCB

KiCad 10 project for the **ESPVIND v1** pure through-hole (THT) carrier board, designed for easy hand-soldering and direct mechanical integration into the 3D-printed enclosure.

This board hosts a socketed **Seeed Studio XIAO ESP32-S3 (Pre-Soldered)** and a **RECOM R-78K5.0-2.0** fixed `5.0 V / 2.0 A` SIP-3 step-down regulator (TO-220/7805 pin-compatible, drop-in compatible with `Murata OKI-78SR-5/1.5-W36-C`, `Mean Well N7805-2C`, and `TRACO TSR 2-2450`), providing clean power distribution, USB-C backfeed protection, dual 4-pin PWM fan headers with individual tachometer lines, `3.3 V` I²C sensor/OLED headers with external `10 kΩ` pull-ups, the WS2812B-2020 LED matrix feed with `330 Ω` series resistor, and reserve expansion headers.

---

## Mechanical & CAD Reference

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Board outline** | `80.0 × 55.0 mm` | Rounded rectangle, `2.0 mm` corner radius (`Edge.Cuts`) |
| **Stackup** | 2-layer, `1.6 mm` FR-4 | Solid `GND` copper pours on both `F.Cu` and `B.Cu` with stitching vias |
| **Mounting holes (`H1`–`H4`)** | `4× Ø 3.2 mm` (M3) | Centers at `(4.0, 4.0)`, `(76.0, 4.0)`, `(4.0, 51.0)`, `(76.0, 51.0)` mm |
| **Mounting hole grid** | `72.0 × 47.0 mm` | Keep standoffs ≤ Ø 6.0 mm OD to maintain clearance |
| **XIAO USB-C edge position** | Centered at `x = 58.0 mm`, top edge `y = 0.0 mm` | Align enclosure USB-C cutout with `x = 58.0 mm` (top edge) |
| **Approx. max component height** | `~17.5 mm` above PCB top | Driven by the vertical SIP-3 RECOM R-78K5.0-2.0 (`11.5 × 8.5 × 17.5 mm`), socketed XIAO ESP32-S3, and vertical headers (plus plug/wire bend allowance) |
| **3D STEP model** | [`exports/espvind_v1.step`](exports/espvind_v1.step) | Generated via `kicad-cli` for direct CAD import |
| **Schematic PDF** | [`exports/espvind_v1_schematic.pdf`](exports/espvind_v1_schematic.pdf) | Full A4 schematic export |

---

## Safety & Bring-Up Notes

> [!CAUTION]
> **Sensirion SEN65 / SEN66 (`J4`) is strictly `3.3 V ONLY` (3.15–3.45 V)!**
> Never apply `5 V` to `J4` Pin 1 (`+3V3`). Verify header orientation before plugging in your 6-pin JST GH jumper adapter (leave SEN65 Pins 5 & 6 unconnected).

> [!WARNING]
> **USB-C 5 V Backfeed Protection (`D1` + `JP1`):**
> `D1` (`1N5819` Schottky diode) prevents USB-C `5 V` from backfeeding into the RECOM `R-78K5.0-2.0` output. For extra safety when flashing over USB-C while 12 V power is connected, remove the jumper cap on **`JP1` (`5V-EN`)**. Reinstall `JP1` for standalone `12 V` operation.

---

## Connectors & Pinouts

| Ref | Label / Function | Connector (2.54 mm / 5.08 mm THT) | Pinout (Pin 1 → Pin N) |
| :--- | :--- | :--- | :--- |
| `J1` | `12V IN` (from panel-mount barrel jack) | 2-pin screw terminal (`5.08 mm`) | `1`: `+12V_RAW` (`+`), `2`: `GND` (`-`) |
| `J2` | `FAN1` (Arctic P14 PWM PST #1) | 4-pin fan header (`2.54 mm`) | `1`: `GND`, `2`: `+12V`, `3`: `FAN1_TACH` (`GPIO2`), `4`: `FAN_PWM` (`GPIO1`) |
| `J3` | `FAN2` (Arctic P14 PWM PST #2) | 4-pin fan header (`2.54 mm`) | `1`: `GND`, `2`: `+12V`, `3`: `FAN2_TACH` (`GPIO4`), `4`: `FAN_PWM` (`GPIO1`) |
| `J4` | `SEN65 3V3!` (Sensirion SEN65 / SEN66) | 1×4 pin header (`2.54 mm`) | `1`: `+3V3`, `2`: `GND`, `3`: `I2C_SDA` (`GPIO5`), `4`: `I2C_SCL` (`GPIO6`) |
| `J5` | `LED 5V` (WS2812B-2020 Matrix 1) | 1×3 pin header (`2.54 mm`) | `1`: `+5V`, `2`: `LED_DATA` (`GPIO9` via `R1` `330 Ω`), `3`: `GND` |
| `J6` | `LED 5V` (WS2812B-2020 Matrix 2 power) | 1×2 pin header (`2.54 mm`) | `1`: `+5V`, `2`: `GND` |
| `J7` | `OLED 3V3` (optional I²C OLED) | 1×4 pin header (`2.54 mm`) | `1`: `GND`, `2`: `+3V3`, `3`: `I2C_SCL` (`GPIO6`), `4`: `I2C_SDA` (`GPIO5`) |
| `J8` | `BTN_D9` (optional tactile button) | 1×2 pin header (`2.54 mm`) | `1`: `BTN_D9` (`GPIO8`), `2`: `GND` |
| `J9` | `RSVD_D8` (reserved expansion) | 1×2 pin header (`2.54 mm`) | `1`: `RSVD_D8` (`GPIO7`), `2`: `GND` |
| `JP1` | `5V-EN` (XIAO 5 V enable jumper) | 1×2 pin header (`2.54 mm`) | `1`: `5V_XIAO_PROT` (from `D1`), `2`: `XIAO_5V` (`U1` Pin 14) |

---

## Bill of Materials (Carrier PCB Only — All THT)

| Ref | Qty | Value / Part | Footprint | Notes |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | 1 | **Seeed Studio XIAO ESP32-S3** (Pre-Soldered) | `espvind_v1:Seeed_XIAO_ESP32S3_THT` | Mount via two 1×7 female pin headers (`15.24 mm` row spacing) |
| `U2` | 1 | **RECOM R-78K5.0-2.0** (fixed `5.0 V / 2.0 A`, `6.5–36 V` in, SIP-3) | `Converter_DCDC:Converter_DCDC_RECOM_R-78B-2.0_THT` | TO-220/7805 pin-compatible; drop-in with `Murata OKI-78SR-5/1.5-W36-C`, `Mean Well N7805-2C`, `TRACO TSR 2-2450` (soldered or 1×3 female socket) |
| `F1` | 1 | `3A_PTC` (`MF-RG300` or eq.) | `Fuse:Fuse_Bourns_MF-RG300` | Resettable inline fuse on `+12V` input |
| `D1` | 1 | `1N5819` Schottky diode | `Diode_THT:D_DO-41_SOD81_P10.16mm_Horizontal` | USB-C `5 V` backfeed protection |
| `C1` | 1 | `470 µF / 25 V` electrolytic | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | `+12V` bulk decoupling |
| `C3` | 1 | `470 µF / 16 V` electrolytic | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | `+5V` bulk decoupling (LED matrix / XIAO) |
| `C5` | 1 | `100 µF / 16 V` electrolytic | `Capacitor_THT:CP_Radial_D6.3mm_P2.50mm` | `+3V3` SEN65 peak-current decoupling |
| `C2`, `C4`, `C6` | 3 | `100 nF` ceramic disc | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P2.50mm` | High-frequency decoupling (`+12V`, `+5V`, `+3V3`) |
| `R1` | 1 | `330 Ω` 1/4 W axial | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | WS2812B data series damping resistor |
| `R2`, `R3` | 2 | `10 kΩ` 1/4 W axial | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | External I²C pull-ups (required by Sensirion SEN65 datasheet) |
| `J1` | 1 | 2-pin screw terminal (`5.08 mm`) | `TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal` | Panel-mount DC barrel jack input |
| `J2`, `J3` | 2 | 4-pin PWM fan header | `Connector:FanPinHeader_1x04_P2.54mm_Vertical` | Keyed Intel 4-pin fan connectors |
| `J4`, `J7` | 2 | 1×4 pin header (`2.54 mm`) | `Connector_PinHeader_2.54mm:PinHeader_1x04_P2.54mm_Vertical` | `SEN65` + optional `OLED` |
| `J5` | 1 | 1×3 pin header (`2.54 mm`) | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` | LED matrix 1 (`+5V`, `DATA`, `GND`) |
| `J6`, `J8`, `J9`, `JP1` | 4 | 1×2 pin header (`2.54 mm`) | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | LED matrix 2 power, button, reserved, `JP1` jumper (+ 1 jumper cap) |

---

## Verification & Files

* **ERC:** `0 Errors, 0 Warnings, 0 Info` (KiCad `10.0.9`)
* **DRC (with schematic parity & refilled zones):** `0 Errors, 0 Warnings, 0 Info, 0 Unconnected`
* **Custom project libraries:** `espvind_v1.kicad_sym` and `espvind_v1.pretty/` (registered via `${KIPRJMOD}` in `sym-lib-table` and `fp-lib-table`)
* See [`../../wiring.md`](../../wiring.md) for the complete system wiring diagram and [`../../../SPEC.md`](../../../SPEC.md) for the project specification.
