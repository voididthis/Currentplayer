# Currentplayer

Currentplayer is a display and button shield designed for the Seeed Studio XIAO ESP32-C3. It provides a 0.96-inch I2C SSD1306 OLED screen and three SMD tactile buttons on a custom PCB.

## Overview
- Modular shield / expansion board for the Seeed Studio XIAO ESP32-C3
- Uses pin headers so the microcontroller and OLED display can be easily mounted or reused
- Designed as an open development board without a dedicated enclosure

## Hardware
- **Main Module:** Seeed Studio XIAO ESP32-C3 (`J1`, `J3` via 1x7 pin headers)
- **Display:** 0.96" I2C SSD1306 OLED (`J2` via 1x4 pin header)
- **Inputs:** 3x KMR231G LFS SMD tactile buttons (`SW1`, `SW2`, `SW3`)
- **Estimated Cost:** $19.45 (excluding shipping)

## Repository Structure
- `hardware/` - KiCad project, schematic, and PCB layout files
- `production/` - Exported production and outline files (DXF, SVG, `.wrl` 3D model)
- `images/` - Board layout and 3D render images
- `bom.csv` - Bill of Materials including the custom PCB

## Bill of Materials
See `bom.csv` for the full component list and sourcing options.
