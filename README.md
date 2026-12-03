# ✨ Lulu's Light Messager v1.0

**A custom Persistence-of-Vision (POV) LED add-on board for the Flipper Zero — designed for 40C3.**

![Lulu's Light Messager PCB](images/pcb_preview.png)
*(Replace this placeholder with a photo or 3D render of your board)*

---

## 💡 About

**Lulu's Light Messager** is an open-source hardware GPIO add-on for the Flipper Zero. Wave your Flipper Zero through the air, and the onboard accelerometer syncs 16 addressable side-emitting RGB LEDs to paint glowing text and patterns in mid-air.

This project is heavily inspired by the awesome **[fzLightMessenger](https://github.com/lab-401/fzLightMessenger)** by Lab401 & Tixlegeek. It was redesigned from scratch in KiCad with a custom board outline, hand-solder-friendly 0805 passives, and custom silkscreen artwork for a small community kit batch at **40C3**.

---

## 🛠️ Hardware & Features

- **16× Addressable Side-Emitting RGB LEDs** (`SK6805SIDE-G-001`) for bright, crisp POV text
- **Onboard 3-Axis Accelerometer** (`LIS2DE12`, I²C) for motion direction & speed detection
- **Hand-Solder Friendly Layout:** 0805 SMD passives (`HandSolder` footprints) for easy DIY assembly
- **Custom Flipper Zero GPIO Connector:** Right-angle 2.54 mm pin headers (1×8 + 1×10)
- **Purple Soldermask & White Silkscreen** with custom artwork

---

## 📦 Bill of Materials (BOM)

| Designator | Qty | Value / Part | Footprint | LCSC Part # | Notes |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `U2` | 1 | `LIS2DE12` | LGA-12 (2×2 mm) | `C110926` | *Recommended: JLCPCB PCBA* |
| `D1`–`D16` | 16 | `SK6805SIDE-G-001` | LED-SMD 3.5×1.6 mm | `C31452139` | Side-emitting RGB LEDs |
| `C1`–`C16` | 16 | `0.1 µF` (100 nF, X7R, 50 V) | 0805 | `C49678` | LED decoupling capacitors |
| `C17`, `C18` | 2 | `0.01 µF` (10 nF, X7R, 50 V) | 0805 | `C1710` | Accelerometer decoupling |
| `R1`, `R2` | 2 | `4.7 kΩ` (1%, 1/8 W) | 0805 | `C17673` | I²C pull-up resistors |
| `A1` | 1 | 2.54 mm Right-Angle Pin Header | 1×18 (split into 1×8 + 1×10) | `C56434862` | Flipper Zero GPIO |

---

## 🔥 Assembly Guide (Semi-Kit)

If you picked up one of the **40C3 Semi-Kits**, `U2` (the tiny `LIS2DE12` accelerometer) is already pre-soldered for you!

1. **Solder the 0805 Passives:** Start with `R1`, `R2` (`4.7 kΩ`), `C17`, `C18` (`10 nF`), and `C1`–`C16` (`100 nF`).
2. **Solder the LEDs (`D1`–`D16`):** Pay close attention to the **orientation / Pin 1 mark** on the silkscreen! Use a low-to-medium iron temperature (~300 °C) and don't overheat the LEDs.
3. **Solder the Pin Headers:** Snap the 1×18 right-angle header into an **8-pin** and a **10-pin** section. Plug them into your Flipper Zero (or a breadboard) to keep them aligned while soldering to the PCB.
4. **Visual Check:** Inspect for solder bridges, especially between `5V` and `GND`, before plugging the board into your Flipper Zero.

---

## 💻 Firmware / App

This board is designed to be compatible with the **LightMessenger** app for Flipper Zero.  
Check out the original repository for firmware, usage instructions, and compatible apps:
👉 **[lab-401/fzLightMessenger](https://github.com/lab-401/fzLightMessenger)**

---

## 💖 Credits & Inspiration

- Inspired by **[Lab401 / fzLightMessenger](https://github.com/lab-401/fzLightMessenger)** (Lab401 + @Tixlegeek)
- Designed with KiCad for the **40C3** community

---

## 📄 License

This project is open-source hardware. Feel free to remix, build, and share!  
*(Add your preferred license here, e.g. CERN-OHL-S v2 or MIT)*