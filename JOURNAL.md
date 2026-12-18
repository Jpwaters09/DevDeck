---
title: "DevDeck One: an open-source Linux phone for building electronics anywhere"
github: "https://github.com/Jpwaters09/DevDeck"
description: "DevDeck is an open-source, modular Linux phone combining a smartphone, portable computer and electronics development platform in one device.\n\nPowered by a Raspberry Pi Compute Module 5, it features a touchscreen, camera, 4G, GPS, a range of built-in sensors, NFC and a rechargeable battery, all housed in a custom 3D-printed enclosure.\n\nAn onboard ESP32-S3 exposes GPIO pins, allowing users to connect and control their own electronic circuits on the go. Replaceable modules make the hardware repairable and upgradeable.\n\nDevDeck will also feature a custom interface, SDK, on-device AI and HDMI desktop mode, making it a versatile platform for communication, computing and electronics experimentation."
created_at: "2026-12-12"
total_time: "14h"
---

# December 13, 2026: Researched and found suitable componenets
<!-- fabricate:entry 6198 -->

Compiled the following into the BOM file (more components to be added later, these are the main ones):
- Researched what compute module is best for this use case, went with the Raspberry Pi CM5 8gb RAM, 64GB storage, wireless, which will be able to run small AI models
- Researched what 4G modem is the best, went with the Quectel EG25GLGD-128-SGNS
- Researched what display is best to use, went with the Waveshare 6.25inch DSI Capacitive Touch Display Type B
- Found other components including camera, microcontrollers, battery, power/battery management, ports, audio components, NFC and antennas, motion and compass ICs, light and proximity sensors, vibration, LED (for the torch), and power/volume/action buttons.

![](https://fabricate.hackclub-assets.com/87235a5e26c3e826ea532a7fb9c9660adc31c30a2739d81e800a9d030b93966b/image-png/Capture.PNG)

**Total time spent: 5h**

# December 15, 2026: Researched and added more components onto the BOM list
<!-- fabricate:entry 6434 -->

Added the following into the BOM file (more components to be added later, these are the main ones):
 - SD card reader controller
 - 1.8V supply IC
 - ESD protection for HDMI, USB and SIM
 - 3.3V supply IC
 - 5V load switch
 - VBUS MOSFET
 - Level shifter for the modem
 - SIM card reader
 - U.FL connectors
 - LTE main, diversity and GNSS antennas
 - FPC connector for CM5
 - MIPI connectors for display and camera
 - Crystal for NFC IC

Changed the proximity sensor to one that is supported by the mainline kernel driver.

![](https://fabricate.hackclub-assets.com/ce0d7f893b6db0919520944e93ba54f57262dd4e489303a5a4942db248870c03/image-png/image_2026-12-15_202829102.png)

**Total time spent: 2h**

# December 16, 2026: Added more componenets to the BOM and mapped I2C addresses
<!-- fabricate:entry 6579 -->

Added the following components to the BOM:
 - RTC battery holder
 - Torch LED driver
 - Raspberry Pi CM5 passive heat sink

Also mapped every I2C address to avoid conflicts.

![](https://fabricate.hackclub-assets.com/ca7c69a66d9d57b72449f8c93cdc265d2b4d57023d03f28bc98fd2abfede743f/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4046cfc6fdac6d0f53d7fd33da9892e679661037773aa6d1b5b79dd54776cd72/image-png/image.png)

**Total time spent: 2h**

# December 18, 2026: Finished off the BOM and started the schematic
<!-- fabricate:entry 6792 -->

Added a WIFI/Bluetooth antenna, and a multiplexer for the audio circuit to the BOM.
Started the schematic in KiCad, added the USB-C, USB PD IC, and battery charging IC symbols, and wired them up.

![](https://fabricate.hackclub-assets.com/f3b967c3cb9878fd234b041d8b4639c07f07f653ea32d22921d7e9f09aaaacf5/image-png/image_2026-12-18_192818150.png)

**Total time spent: 5h**
