# Currentplayer

Currentplayer is a display and button shield designed for the Seeed Studio XIAO ESP32-C3. It provides a 0.96-inch I2C SSD1306 OLED screen and three SMD tactile buttons on a custom PCB.

## Overview
* Modular shield / expansion board for the Seeed Studio XIAO ESP32-C3
* Uses pin headers so the microcontroller and OLED display can be easily mounted or reused
* Designed as an open development board without a dedicated enclosure

## Hardware
* **Main Module:** Seeed Studio XIAO ESP32-C3 (`J1`, `J3` via 1x7 pin headers)
* **Display:** 0.96" I2C SSD1306 OLED (`J2` via 1x4 pin header)
* **Inputs:** 3x KMR231G LFS SMD tactile buttons (`SW1`, `SW2`, `SW3`)
* **PCB Specs:** 42x56 mm, 2-layer, FR-4, green solder mask, white silkscreen
* **Estimated Cost:** $24.45 (excluding shipping; PCB manufacturing estimated at $5.00 via PCBWay, MOQ: 5 pcs)

## Repository Structure
* `BOM.csv` - Bill of Materials including the custom PCB
* `JOURNAL.md` - Development log and design notes
* `3d Pcb.png` - 3D render of the PCB
* `Zoomed Pcb.png` - Close-up PCB layout view
* `Unzoomed Pcb` - Full PCB layout view

## Bill of Materials
See `BOM.csv` for the full component list and sourcing options.
## Gallery
![3D PCB Render](3d%20Pcb.png)
![PCB Layout - Zoomed](Zoomed%20Pcb.png)
![PCB Layout - Unzoomed](Unzoomed%20Pcb.png)
