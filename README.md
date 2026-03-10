## Hi there 👋

<!--
**YasserOVC/YasserOVC** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->


# MKS All-In-One V2.2 LCD Fix & Firmware

This repository is a specialized fork and enhancement of the [UGEelectronics 3D Printer](https://github.com/UGEelectronics/3d-printer) firmware. It specifically addresses the common display initialization and pinout errors found when using the **MKS All-In-One V2.2** board with standard 12864 LCDs or MKS Mini displays.

## 🛠 The Problem
Many users of the UGE/MKS All-In-One V2.2 boards experience:
* **Blank Blue Screens:** The LCD lights up but shows no text.
* **Garbled Characters:** Timing issues between the MCU and the LCD driver.
* **Pin Mismatch:** Standard Marlin configurations often swap the EXP1/EXP2 definitions for this specific board revision.

## ✅ The Fix (What’s Changed?)
I have modified the configuration files to ensure hardware compatibility:
1.  **Pin Mapping:** Corrected the `pins_MKS_BASE.h` (or relevant pins file) to match the V2.2 hardware trace layout.
2.  **Timing Delays:** Added `ST7920_DELAY` tweaks in `Configuration_adv.h` to stabilize the SPI communication for the display.
3.  **Contrast Settings:** Optimized default contrast values for better visibility out of the box.

## 🚀 How to Use

### 1. Requirements
* **Board:** MKS All-In-One V2.2 (Integrated Driver Version)
* **IDE:** VS Code with **PlatformIO** (Recommended) or Arduino IDE.

### 2. Installation
1.  Clone this repository:
    ```bash
    git clone [https://github.com/YasserOVC/MKS-AllInOne-V2.2-LCD-Fix.git](https://github.com/YasserOVC/MKS-AllInOne-V2.2-LCD-Fix.git)
    ```
2.  Open the folder in **PlatformIO**.
3.  Verify your `platformio.ini` is set to the correct environment (usually `mega2560`).
4.  Build and Upload to your printer.

## 🔌 Hardware Wiring Note
If your screen is still blank after flashing:
* Ensure the **EXP1** and **EXP2** ribbons are not reversed.
* On some MKS V2.2 boards, the plastic "shrouds" on the 10-pin connectors are installed backwards from the factory. You may need to trim the notch on your cable and rotate the connector 180°.

## 🤝 Credits & Relations
* **Original Firmware:** Based on the [UGEelectronics](https://github.com/UGEelectronics) 3D Printer repository.
* **Maintenance & Fixes:** Maintained by [YasserOVC](https://github.com/YasserOVC).

---
*If this fix helped you get your printer back online, consider giving this repo a ⭐!*
