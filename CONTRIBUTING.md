# Contributing to ESP STARKMOD

Thank you for your interest in contributing to **ESP STARKMOD**! Community feedback, bug reports, CAD improvements, and firmware enhancements are warmly welcome.

---

## Language Policy

To keep collaboration open and accessible to the international community, **all project files must be written in English** — including code, YAML configurations, comments, documentation, specifications, diagrams, and commit messages.

---

## Ways to Contribute

* **Report bugs or issues:** Use GitHub Issues and include relevant details (ESP32 board variant, fan model, wiring setup, ESPHome version, and logs when applicable).
* **Propose improvements:** Open an Issue first for larger mechanical or architectural changes so we can align on the approach.
* **Submit Pull Requests:** Keep changes focused, clearly described, and easy to review.

---

## Contribution Guidelines

### CAD & Hardware (`cad/`, `hardware/`)
* Include **editable CAD source files** (e.g., STEP, FreeCAD, or Onshape links) alongside exported STL/3MF meshes so others can modify and review your design.
* Always verify physical **IKEA STARKVIND** filter dimensions (`404.619.37` particulate filter and `204.881.36` activated carbon gas filter) when proposing fit or sealing changes, as dimensions may vary slightly between production revisions.
* Preserve and accurately document electrical safety details (mandatory common GND, 3.3 V-only I²C pull-ups, disconnecting external 5 V when flashing over USB, and separate tachometer lines).

### ESPHome & Software (`esphome/`)
* **Never commit secrets** (`secrets.yaml`, Wi-Fi credentials, API keys, or OTA passwords).
* Keep the on-device **`Auto` mode autonomous** — core air quality control must continue working locally even when Wi-Fi or Home Assistant is unavailable.
* Validate your configuration before opening a PR (e.g., `esphome config esphome/esp-starkmod.yaml` and a test compile if hardware is available).
* Document any new or changed GPIO assignments in both `esphome/esp-starkmod.yaml` and `hardware/wiring.md`.

---

## Licensing & Future Relicensing

This project uses a dual license (see [LICENSE](LICENSE)):

* **Software & Firmware** (`esphome/` and any code/scripts): **`GPL-3.0-or-later`**
* **Hardware, CAD & Documentation** (`cad/`, `hardware/`, `docs/`, `SPEC.md`, `README.md`, `CONTRIBUTING.md`, images, and diagrams): **`CC-BY-NC-SA-4.0`**

By submitting a pull request or other contribution to this repository, you agree that:

1. Your contribution is licensed under the applicable project license above (`GPL-3.0-or-later` for software/firmware; `CC-BY-NC-SA-4.0` for hardware/CAD/documentation).
2. You have the right to submit the contribution under these terms.
3. **Future Relicensing:** If the maintainer later decides to adopt a more open **copyleft** license for the project (for example, moving from `CC-BY-NC-SA-4.0` to `CC-BY-SA-4.0` or `CERN-OHL-S-2.0`, while keeping derivative works open source), you grant the maintainer permission to relicense your contribution under that more open copyleft license without requiring separate re-approval.
