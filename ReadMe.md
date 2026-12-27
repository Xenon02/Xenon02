# Jakub Jastrzębski

Electronics engineer and Master's student at Warsaw University of Technology. I mainly program microcontrollers and embedded processors, and I also design PCBs. In 2026 I served as president of ONYKS, the university's microsystems student club.

📍 Warsaw, Poland · [LinkedIn](https://www.linkedin.com/in/jakub-jastrz%C4%99bski-b33ab7457/) · [Email](mailto:xenon0232@gmail.com)

## Projects

### 🏆 [Shelter finder that works without GPS, internet or grid power](https://github.com/knonyks/onyks-best-hacking-league-2026)

**Winner of the Hardware category, BEST Hacking League 2026.** Built by our student club team in 25 hours.

<img src="https://raw.githubusercontent.com/knonyks/onyks-best-hacking-league-2026/main/docs/figures/zdjecie_odbiornik.jpg" alt="Handheld receiver with an e-paper display" height="300"> <img src="https://raw.githubusercontent.com/knonyks/onyks-best-hacking-league-2026/main/docs/figures/zdjecie_bunkier.jpg" alt="Shelter transmitter with an OLED display" height="300">

Shelters broadcast their position and nearby hazards over LoRa 433 MHz. A handheld receiver shows them on an offline map, and when GPS is jammed it estimates its own position from the signal strength of at least three shelters.

**My part:** the shelter transmitter firmware (ESP32, ESP-IDF, FreeRTOS), plus the SH1106 OLED and BMP280 barometer drivers.

### 🗂️ [ONYKS Bloodstone](https://github.com/knonyks/onyks-bloodstone)

A component library manager for Altium Designer, used with a PostgreSQL database and an SVN repository of symbols and footprints.

**My part:** the SVN operations and the Altium `.DbLib` file generator in the desktop app (Rust, Tauri, on the [`dev`](https://github.com/knonyks/onyks-bloodstone/tree/dev) branch), and earlier work on the web interface.

### 🔬 In progress

- **Master's thesis:** long-range monitoring over LoRa, based on the Rockchip RV1103 processor
- **Automated component counter**, with the ONYKS student club

## Tools

| | |
|---|---|
| **Embedded** | C, C++, STM32, ESP32 (ESP-IDF, PlatformIO), FreeRTOS, Arduino, Raspberry Pi |
| **PCB design** | Altium Designer, KiCad |
| **FPGA** | VHDL |
| **Software** | Python, Rust, Linux, Git, SVN |