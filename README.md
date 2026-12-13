# GateLink by OnlyFin

GateLink turns a compatible ESP32 CYD into a touchscreen remote for HellzGate. Use it to start and stop recordings, check the master and its nodes, and review your last run directly on the display.

## Download

**[Download GateLink-ST7789-v1.zip](https://github.com/OnlyFin/GateLink-Releases/releases/download/GateLink-ST7789-v1/GateLink-ST7789-v1.zip)**

This package contains the Windows flasher and firmware build 7b78452 for the **4 MB ESP32-2432S028R CYD with an ST7789 display**. Extract the ZIP and run GateLinkFlasher.exe on 64-bit Windows. It verifies a backup before asking you to confirm the flash. [Read the full flashing instructions](https://github.com/OnlyFin/GateLink-Releases/releases/tag/GateLink-ST7789-v1).

## Features

- **Live dashboard** with recording time, Wi-Fi AP and BLE counts, online nodes, GPS status, and the master’s SD status.
- **Run controls** with saved names and presets, a pre-run check, and stop confirmation.
- **Last Run** with final counts and the master’s save status when confirmed. The summary is stored in the CYD’s built-in flash and stays available offline.
- **Quick Settings** for the master fan, survey mode, animations, and brightness from 5% to 100%. Tap the title or down chevron to open it.
- **Connection Manager** with saved Wi-Fi profiles, manual network discovery, startup connection, and automatic reconnect.
- **Hellion companion** with XP, outfit unlocks, evolutions, and customizable pixel-art backgrounds.

## Screenshots

Firmware UI previews rendered from build 7b78452 with sample run data.

| Home dashboard | Quick Settings |
| --- | --- |
| ![GateLink Home dashboard](gatelink-home.png) | ![GateLink Quick Settings](gatelink-quick-settings.png) |

| Pre-run Check | Last Run |
| --- | --- |
| ![GateLink Pre-run Check](gatelink-pre-run.png) | ![GateLink Last Run summary](gatelink-last-run.png) |
