---
title: "DevDeck One: an open-source Linux phone for building electronics anywhere"
github: "https://github.com/Jpwaters09/DevDeck"
description: "DevDeck is an open-source, modular Linux phone combining a smartphone, portable computer and electronics development platform in one device.\n\nPowered by a Raspberry Pi Compute Module 5, it features a touchscreen, camera, 4G, GPS, a range of built-in sensors, NFC and a rechargeable battery, all housed in a custom 3D-printed enclosure.\n\nAn onboard ESP32-S3 exposes GPIO pins, allowing users to connect and control their own electronic circuits on the go. Replaceable modules make the hardware repairable and upgradeable.\n\nDevDeck will also feature a custom interface, SDK, on-device AI and HDMI desktop mode, making it a versatile platform for communication, computing and electronics experimentation."
created_at: "2026-12-12"
total_time: "5h"
---

# December 13, 2026: Researched and found suitable componenets
<!-- fabricate:entry 6198 -->

Compiled the following into a BOM file (more components to be added later, these are the main ones):
- Researched what compute module is best for this use case, went with the Raspberry Pi CM5 8gb RAM, 64GB storage, wireless, which will be able to run small AI models
- Researched what 4G modem is the best, went with the Quectel EG25GLGD-128-SGNS
- Researched what display is best to use, went with the Waveshare 6.25inch DSI Capacitive Touch Display Type B
- Found other components including camera, microcontrollers, battery, power/battery management, ports, audio components, NFC and antennas, motion and compass ICs, light and proximity sensors, vibration, LED (for the torch), and power/volume/action buttons.

![](https://fabricate.hackclub-assets.com/87235a5e26c3e826ea532a7fb9c9660adc31c30a2739d81e800a9d030b93966b/image-png/Capture.PNG)

**Total time spent: 5h**
