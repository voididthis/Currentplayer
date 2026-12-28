---
title: "Currentplayer"
github: "https://github.com/voididthis/Currentplayer"
description: "A XIAO ESP32-C3 Display \u0026 Button Shield PCB for controlling the music"
created_at: "2026-12-24"
total_time: "2h 24m"
---

# December 24, 2026: Finished the schematich for the pcb
<!-- fabricate:entry 7690 -->

Finished the schematic for my Spotify controller (XIAO ESP32-C3, I2C OLED, 3 buttons), cleared ERC errors, assigned footprints (KMR2 SMD buttons + pin sockets), and synced everything to the PCB editor.

![](https://fabricate.hackclub-assets.com/98a62f2bffa43ad2086f732394fde836681a3068991017cf285a44217aba6785/image-png/resim.png)

Next step: Arranging the components, drawing Edge.Cuts, and routing the traces.

**Total time spent: 1h**

# December 24, 2026 (entry 2): Routed and designed the pcb.
<!-- fabricate:entry 7698 -->

Designed a double-layer (F.Cu/B.Cu) PCB in KiCad 10 with a B.Cu GND copper pour (SW1–SW3 KMR2 SMD buttons, J1/J3 1x7 headers for XIAO ESP32-C3, and J2 1x4 header for a 0.96" I2C SSD1306 OLED).

![](https://fabricate.hackclub-assets.com/0a0c5dd579de8ba391188bbd99afa61de6efb7b4947be12039245e65c2d2eadf/image-png/resim.png)
![](https://fabricate.hackclub-assets.com/b48b573f6611b78f1d60a34c45969c1fd8bdfc4c8954c7087a2ca695cec9e60f/image-png/resim.png)
![](https://fabricate.hackclub-assets.com/b48b573f6611b78f1d60a34c45969c1fd8bdfc4c8954c7087a2ca695cec9e60f/image-png/resim.png)

**Total time spent: 1h 24m**
