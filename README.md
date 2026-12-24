# GateLink v2.5

Your Gate. Your Link.

An independent ESP32 touchscreen controller for HellzGate, developed by OnlyFin.

GateLink brings the HellzGate dashboard to a compact 2.8-inch Cheap Yellow Display (CYD). Monitor Wi-Fi and BLE collection, start and stop recordings, check node and system health.

A retro-inspired interface, customizable themes, animated backgrounds and an interactive companion make GateLink more than just a remote display.
GateLink is a controller, not a standalone wardriving scanner. HellzGate performs the survey and stores the recording data; GateLink connects to the master over Wi-Fi.

## Download

**[Download GateLink ST7789 v2.5 for Windows](https://github.com/OnlyFin/GateLink-Releases/releases/download/GateLink-ST7789-v2.5/GateLink-ST7789-v2.5.zip)**

This package contains the Windows flasher and firmware for the **4 MB ESP32-2432S028R CYD with an ST7789 display**. Extract the ZIP and run `GateLinkFlasher.exe` on 64-bit Windows. Choose **1** to back up and flash GateLink. The flasher verifies the backup before asking you to confirm the flash.

Choose **2** to enter a WDGWars API key through a masked USB prompt and sync the CYD clock, or **3** to sync the clock and keep the saved key. [Read the v2.5 release notes](https://github.com/OnlyFin/GateLink-Releases/releases/tag/GateLink-ST7789-v2.5).

## v2.5 Update

- **New dashboards.** Choose Companion, Compact, or Field Monitor from Quick Settings or Appearance. Compact shows separate 2.4 GHz, 5 GHz, and BLE counts, plus average AP/min and the last Wi-Fi network name.
- **Hellion companion update.** Earn XP across 50 levels and unlock eight evolution forms and an expanded wardrobe.
- **Field Check** shows recording readiness, GPS fix, online nodes, and storage for both HellzGate and the CYD.
- **Link Health** shows Wi-Fi signal, HellzGate API status and latency, and the last Wi-Fi disconnect code.
- **CSV Transfers** is now available directly from the main menu.

## Features

### CSV transfers and MicroSD storage

- Browse saved HellzGate runs and download CSVs over Wi-Fi to the CYD's MicroSD card.
- See which runs have already been downloaded, follow transfer progress, and discard incomplete downloads automatically.
- Browse and delete local CSVs with confirmation. See pending and uploaded files at a glance.
- View HellzGate and CYD storage separately, including CYD MicroSD capacity, used space, and free space.

### WDGWars uploads

- Verify a WDGWars API key and upload supported CSVs directly from the CYD over HTTPS.
- Follow upload progress and view saved upload receipts to identify previously uploaded files.
- See WDGWars verification status on the dashboard. Uploads require an internet-connected Wi-Fi profile, a verified key, a valid device clock, and a supported WiGLE-format CSV smaller than 40 MB.

### Live Signal View and node analytics

- Watch Wi-Fi and BLE detections from all nodes or filter by node. Signal rings show received signal strength.
- View per-node run detections and radio capabilities, including 2.4 GHz and 5 GHz Wi-Fi and BLE where reported.

### Recording and monitoring

- Live Wi-Fi access point and BLE statistics, online node status and recording duration.
- Start and stop recordings from the touchscreen.
- Custom run names, an on-screen keyboard and reusable name presets.
- Pre-run checks and recording confirmation from the HellzGate master.
- Detailed run statistics, including 2.4 GHz and 5 GHz counts, unique devices and total records.
- Last-run summary with final Wi-Fi and BLE counts, duration and SD save status.
- Individual wired node monitoring and master-managed node firmware update controls.
- GPS fix, satellite count, accuracy, SD card status, available storage and write errors.
- Wi-Fi-only or mixed survey mode and cooling fan controls, where supported by the master.

### Connection management

- Automatic connection at startup and configurable automatic reconnection.
- Save Wi-Fi profiles separately from connecting. A HellzGate master IP is optional for internet-only networks.
- Switch networks for the current session while retaining your startup profile.
- On-demand discovery of nearby 2.4 GHz networks.
- Saved connection profiles, connection testing and a manual disconnect option.
- Separate Wi-Fi and HellzGate API status indicators.
- Quick access to connection information by tapping the link badge on the dashboard.

### Personalization

- 11 preset color palettes, including Copper, Aurora, Deep Sea, and Orchid, plus custom RGB565 accent colors.
- 10 backgrounds, including Moonlit Dunes, Harbor Lights, and Aurora Ridge.
- Interactive, renameable companion with expanded dialogue, offline reactions, outfits, evolution forms, XP and achievements.
- Animated GateLink startup screen with quick boot and tap-to-skip options.
- Adjustable display brightness, character and background animation settings, and touchscreen calibration.
- Persistent preferences and quick settings.

### Performance and diagnostics

- Support for HellzGate v0.9.8 Beta session and record APIs.
- Streaming file transfers, transfer diagnostics, and ESP32 reset reason reporting.
- Five graphics modes: Automatic, High, Balanced, Efficiency and Safe.
- Lightweight graphics rendering designed for the ESP32's constrained memory.
- Diagnostics for free and minimum heap, largest free block, scene rendering, API latency, signal strength, connection drop codes and controller uptime.

## Screenshots

Firmware UI previews rendered with sample data.

| Live Signal View | CYD Storage | WDGWars setup and CSV transfers |
| --- | --- | --- |
| ![GateLink Live Signal View showing sample Wi-Fi and BLE detections](gatelink-signal-view.png) | ![GateLink CYD Storage showing sample MicroSD capacity and free space](gatelink-cyd-storage.png) | ![GateLink CSV Transfers screen showing WDGWars status and USB Key Setup](gatelink-wdgwars.png) |

| Home dashboard | Quick Settings |
| --- | --- |
| ![GateLink Home dashboard](gatelink-home.png) | ![GateLink Quick Settings](gatelink-quick-settings.png) |

| Pre-run Check | Last Run |
| --- | --- |
| ![GateLink Pre-run Check](gatelink-pre-run.png) | ![GateLink Last Run summary](gatelink-last-run.png) |
