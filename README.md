# 🔴🟠🟡 Lulu's Light Messager 🟢🔵🟣

## About

This is an open-source hardware GPIO add-on for the Flipper Zero. 
It will paint glowing text and patterns when you wave your Flipper through the air.

This project is heavily inspired by the awesome **[fzLightMessenger](https://github.com/lab-401/fzLightMessenger)** by Lab401 & Tixlegeek. 
It was redesigned from scratch in KiCad with a custom board outline, that is kind of inspired by the Flipper itself, 
and custom silkscreen artwork for a small community kit batch at **40C3**.
The Main Features are: 

- **16× Addressable Side-Emitting RGB LEDs** (`SK6805SIDE-G-003`)
- **Onboard 3-Axis Accelerometer** (`LIS2DE12`, I²C) for motion direction & speed detection
- **Hand-Solder Friendly Layout:** 0805 SMD passives (`HandSolder` footprints)

---

## 📦 Bill of Materials (BOM)

| Designator | Qty | Value / Part | Footprint | LCSC Part # | Notes |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `U2` | 1 | `LIS2DE12` | LGA-12 (2×2 mm) | `C110926` | *Recommended: JLCPCB PCBA* |
| `D1`–`D16` | 16 | `SK6805SIDE-G-003` | LED-SMD 3.5×1.6 mm | `C31452139` | Side-emitting RGB LEDs (Upgraded from `SK6805SIDE-G-001` in original Design |
| `C1`–`C16` | 16 | `0.1 µF` (100 nF, X7R, 50 V) | 0805 | `C49678` | LED decoupling capacitors |
| `C17`, `C18` | 2 | `0.01 µF` (10 nF, X7R, 50 V) | 0805 | `C1710` | Accelerometer decoupling |
| `R1`, `R2` | 2 | `4.7 kΩ` (1%, 1/8 W) | 0805 | `C17673` | I²C pull-up resistors |
| `A1` | 1 | 2.54 mm Right-Angle Pin Header | 1×18 (split into 1×8 + 1×10) | `C56434862` | Flipper Zero GPIO |

---

## 👨🏻‍💻👨🏽‍🏭 Assembly Guide (Semi-Kit)

If you picked up one of the **40C3 Semi-Kits**, `U2` (the tiny `LIS2DE12` accelerometer) is already pre-soldered for you!

1. **Solder the 0805 Passives:** Start with `R1`, `R2` (`4.7 kΩ`), `C17`, `C18` (`10 nF`), and `C1`–`C16` (`100 nF`).
2. **Solder the LEDs (`D1`–`D16`):** Pay attention to the **orientation / Pin 1 mark** on the silkscreen! Use a low-to-medium iron temperature (~300 °C) and don't overheat the LEDs.
3. **Solder the Pin Headers:** Snap the 1×18 right-angle header into an **8-pin** and a **10-pin** section. Plug them into Flipper Zero (or a breadboard) to keep them both aligned while soldering.
4. **Visual Check:** Inspect for solder bridges, especially between `5V` and `GND`, before plugging the board into your Flipper Zero.

---

## 💻 Firmware / App

This board is designed to be compatible with the **LightMessenger** app for Flipper Zero.  
Check out the original repository for firmware, usage instructions, and compatible apps:
-> **[lab-401/fzLightMessenger](https://github.com/lab-401/fzLightMessenger)**

---

## 💖 Credits & Inspiration

- Inspired by **[Lab401 / fzLightMessenger](https://github.com/lab-401/fzLightMessenger)** (Lab401 + @Tixlegeek)
- Designed with KiCad for the **40C3** community

---

## 📄 License

This project is open-source hardware. Feel free to remix, build, and share!  
