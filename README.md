# GateLink

Your Gate. Your Link.

An independent ESP32 touchscreen controller for HellzGate, developed by OnlyFin.

GateLink brings the HellzGate dashboard to a compact 2.8-inch Cheap Yellow Display (CYD). Monitor Wi-Fi and BLE collection, start and stop recordings, check node and system health, and manage your connection without having to keep the HellzGate web interface open.

A retro-inspired interface, customizable themes, animated backgrounds and an interactive companion make GateLink more than just a remote display.
GateLink is a controller, not a standalone wardriving scanner. HellzGate performs the survey and stores the recording data; GateLink connects to the master over Wi-Fi.

## Download

**[Download GateLink-ST7789-v1.zip](https://github.com/OnlyFin/GateLink-Releases/releases/download/GateLink-ST7789-v1/GateLink-ST7789-v1.zip)**

This package contains the Windows flasher and firmware build 7b78452 for the **4 MB ESP32-2432S028R CYD with an ST7789 display**. Extract the ZIP and run GateLinkFlasher.exe on 64-bit Windows. It verifies a backup before asking you to confirm the flash. [Read the full flashing instructions](https://github.com/OnlyFin/GateLink-Releases/releases/tag/GateLink-ST7789-v1).

## Features

Recording and monitoring
- Live Wi-Fi access point and BLE statistics, online node status and recording duration.
- Start and stop recordings from the touchscreen.
- Custom run names, an on-screen keyboard and reusable name presets.
- Pre-run checks and recording confirmation from the HellzGate master.
- Detailed run statistics, including 2.4 GHz and 5 GHz counts, unique devices and total records.
- Last-run summary with final Wi-Fi and BLE counts, duration and SD save status.
- Individual wired node monitoring and master-managed node firmware update controls.
- GPS fix, satellite count, accuracy, SD card status, available storage and write errors.
- Wi-Fi-only or mixed survey mode and cooling fan controls, where supported by the master.

Connection management
- Automatic connection at startup and configurable automatic reconnection.
- Manual Wi-Fi connection with editable SSID, password and master IPv4 address.
- On-demand discovery of nearby 2.4 GHz networks.
- Saved connection profiles, connection testing and a manual disconnect option.
- Separate Wi-Fi and HellzGate API status indicators.
- Quick access to connection information by tapping the link badge on the dashboard.

Personalization
- Seven built-in color palettes and custom RGB565 accent colors.
- Seven backgrounds: HellzGate Fortress, Synthwave, Starfield, Digital Rain, Inferno, Forest and Plain.
- Interactive, renameable companion with expressions, dialogue, outfits, evolution forms, XP and achievements.
- Animated GateLink startup screen with quick boot and tap-to-skip options.
- Adjustable display brightness, character and background animation settings, and touchscreen calibration.
- Persistent preferences and quick settings.

Performance and diagnostics
- Five graphics modes: Automatic, High, Balanced, Efficiency and Safe.
- Lightweight graphics rendering designed for the ESP32's constrained memory.
- Diagnostics for free and minimum heap, largest free block, scene rendering, API latency, signal strength, connection drop codes and controller uptime.

## Screenshots

Firmware UI previews rendered from build 7b78452 with sample run data.

| Home dashboard | Quick Settings |
| --- | --- |
| ![GateLink Home dashboard](gatelink-home.png) | ![GateLink Quick Settings](gatelink-quick-settings.png) |

| Pre-run Check | Last Run |
| --- | --- |
| ![GateLink Pre-run Check](gatelink-pre-run.png) | ![GateLink Last Run summary](gatelink-last-run.png) |
