# RacePad Web

**RacePad Web** is a free, open-source touch button box, live telemetry display, and **Rearview Camera** web app for **iRacing** and **Le Mans Ultimate (LMU)**. Run the small Windows server on your sim PC and open the interface in a browser on any tablet or phone over your local Wi-Fi. Nothing needs to be installed on the tablet or phone.

This repository hosts the official Windows standalone downloads. Get the latest version from the [Releases page](https://github.com/crysvega/RacePadWeb-Releases/releases/latest).

## Feature Highlights

- **Dual Simulator Support**: Switch between iRacing and Le Mans Ultimate, or let Live mode detect the running simulator automatically.
- **iRacing Black Boxes (`F1`-`F9`)**: Interactive pages styled after the in-game iRacing Black Boxes, including inline fuel adjustments on **F7 Pit Stop**.
- **Le Mans Ultimate WEC MFD**: A five-page multifunction display, plus dashboard gauges for **Virtual Energy %** and **Hybrid State of Charge (SoC %)**.
- **One-Tap Pit Service (iRacing)**: Tire, fuel, fast repair, and tearoff commands sent directly through the iRacing SDK.
- **Rearview Camera**: Streams a cropped view of your sim PC screen with Virtual Mirror and In-Car Rear Cam presets, plus a proximity radar.
- **Keybinds Manager (`KEYS`)**: Learn a key, use **Bind (2s)** to send it while the simulator waits for an assignment, scan Le Mans Ultimate controls, or reset defaults.
- **System Tray Icon (Windows)**: Runs without a console window. Right-click the tray icon to see or copy the tablet URL, open the browser, stop or start the server, view the log, or quit.
- **Responsive Layout**: Adapts to tablets and phones in portrait and landscape, with a per-device **S | A | L** UI scale.
- **Interactive Demo Mode**: Try every screen without launching a simulator.

## Quick Start (Standalone Windows Release)

1. Download `RacePadWeb-v0.4.2-Windows.zip` from the [latest GitHub Release](https://github.com/crysvega/RacePadWeb-Releases/releases/latest).
2. Extract the ZIP to a folder of your choice and double-click `RacePadWeb.exe`. Windows may show a SmartScreen prompt for unsigned apps: click **More info**, then **Run anyway**.
3. RacePad Web runs in the Windows system tray without a console window. Hover over the tray icon, or right-click it and choose **Show Tablet URL...**, to see the tablet URL, for example `http://192.168.1.20:8081`.
4. On your tablet or phone connected to the same Wi-Fi network, open that URL in Safari or Chrome.
5. Optionally run `setup_firewall_and_shortcut.bat` to allow inbound TCP 8081 through Windows Firewall and create a Desktop shortcut.

Python does not need to be installed. Verify downloads with the SHA-256 checksums in `SHA256SUMS.txt` attached to each release.

## Requirements

- Windows 10 or Windows 11 sim PC.
- iRacing and/or Le Mans Ultimate for Live mode (Demo mode works without either).
- A tablet, phone, or computer on the same local network.

## Support

If RacePad Web is useful to you, you can support development on [Buy Me a Coffee](https://buymeacoffee.com/CrysVega).

## License

MIT License.
