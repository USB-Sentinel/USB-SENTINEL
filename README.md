#*Removable device malware scanner — for Windows.*

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)
![WinAPI](https://img.shields.io/badge/GUI-WinAPI%20(GDI)-informational)
![DPI](https://img.shields.io/badge/DPI-PerMonitorV2-success)
![Build](https://img.shields.io/badge/build-Makefile%20%2B%20MinGW--w64-064F8C)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2B-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

<div align="center">
  <img src="https://github.com/USB-Sentinel/USB-SENTINEL/blob/main/demo.gif"
</div>

## About

**USB Sentinel** is a demo interface of a security tool that inspects
removable media — USB flash drives, portable HDDs, MTP smartphones and card
readers — for malicious software across a small office network.

The application is written in **C++17 on top of the raw WinAPI** (no external
GUI frameworks), renders its entire dark-themed UI itself via GDI with double
buffering, and builds with a plain **Makefile** using **MinGW-w64**. It fully
supports **Per-Monitor DPI v2**: moving the window between monitors with
different scaling keeps text crisp and the layout correct.


## Features

- **Network view** — 5 computers (3 online, 2 offline) with per-host status,
  IP address and port occupancy (`2/8 ports`).
- **USB port map** — every host shows all 8 USB slots; occupied slots display
  the connected device, its type and live status colour, free slots are
  dashed and labelled `Free`.
- **Device scanning** — per-device progress bar, current-file ticker,
  quick-scan profile (~10 s), abortable via the `Stop` button or `Esc`.
- **Scripted detections** — realistic threat names with severity colours,
  file paths and per-threat actions: `Delete` / `Quarantine` / `Ignore`.
- **Security log** — per-device event journal with timestamps, threat badges
  and quarantine counters.
- **Parallel scans** — start a scan on one host, switch to another and scan
  there while the first one is still running.
- **Hidden test notification** — see [below](#hidden-test-feature).
- No runtime dependencies: the executable links statically and needs only
  Windows system DLLs.

## Screenshots

| Idle — host overview & USB port map | Scan complete — threats found |
|---|---|
| ![Idle](screenshot-idle.png) | ![Scan](screenshot-scan.png) |

## System Requirements

- Windows 10 (1607+) or later, x64
- ~1 MB of disk space for the executable

## Development

### Prerequisites

A portable [WinLibs](https://winlibs.com/) MinGW-w64 toolchain (GCC 16.2,
UCRT) is used — no installer needed, just unzip. If you do not have it yet:

```bat
:: download and unpack the toolchain, then add it to PATH for the session
set PATH=C:\Users\PC22228\.zcode\workspace\default\tools\mingw64\bin;%PATH%
```

### Build & Run

```bat
cd C:\Users\PC22228\.zcode\workspace\default\usb-scanner
mingw32-make          :: build UsbSentinel.exe
mingw32-make run      :: build (if needed) and launch
mingw32-make clean    :: remove build artifacts
```

### Project Structure

| Path | Purpose |
|---|---|
| `src/main.cpp` | Entry point, window, message loop, DPI & hotkey handling |
| `src/app.h` | Data model: `Host`, `Device`, `ThreatEvent`, layout, `App` |
| `src/app.cpp` | Demo network, scan simulation, input, tray notifications |
| `src/draw.cpp` | All rendering: sidebar, port map, device bar, journal |
| `src/dpi.h/.cpp` | `WndDpi()` / `Scaled()` — Per-Monitor V2 helpers |
| `src/theme.h` | Dark theme colour palette |
| `res/app.rc`, `res/app.ico` | Icon resources |
| `logo.png`, `logo.svg` | Project logo (raster 512px / vector) |
| `record_demo.ps1` | Records `demo.gif` (PrintWindow capture + ffmpeg) |
| `gen_icon.ps1` | Regenerates `res/app.ico` and `logo.png` |

### Configuration

| What | Where |
|---|---|
| Colour theme | `src/theme.h` |
| Hosts, IPs, port mapping | `App::MakeDevices()` in `src/app.cpp` |
| Devices, file pools, scripted threats | `App::MakeDevices()` in `src/app.cpp` |
| Scan speed | step in `App::Tick()`; `SetTimer` interval in `StartScan()` |
| Block sizes & paddings | `App::LayoutAll()` in `src/draw.cpp` |
| Default / minimum window size | `wWinMain` and `WM_GETMINMAXINFO` in `src/main.cpp` |

### Regenerating the demo GIF

```powershell
powershell -ExecutionPolicy Bypass -File record_demo.ps1
ffmpeg -framerate 4 -i frames\frame_%03d.png ^
  -filter_complex "[0:v]scale=720:-2:flags=lanczos,split[s0][s1];[s0]palettegen=160[p];[s1][p]paletteuse=dither=bayer" ^
  demo.gif
```

## Hidden Test Feature

The interface says nothing about it: press **`Ctrl+Shift+N`** inside the
window (or send it the private message `WM_APP+2`) and USB Sentinel fires a
real Windows toast notification through its tray icon:

> **USB Sentinel** — Scan required: "Seagate Expansion HDD" on WS-02 ·
> Accounting · USB port 1

Each invocation cycles to the next busy USB port of an online host — handy
for testing notification behaviour without touching any UI.

## Notes and Caveats

¹ *Simulation* — the scanner does not read real files or detect real malware;
progress, file names and detections are generated by the demo engine in
`App::Tick()`.

² *Fictional data* — hosts, IPs, devices and threat names in this repository
are invented for the demo and do not reference real systems or samples.

- The tray balloon API is used for notifications; if the system has Focus
  Assist enabled, toasts land in the Action Center instead of popping up.
- Offline hosts deliberately expose nothing: their port map is replaced with
  an explanatory placeholder, and scanning is unavailable until "online".

## License

[MIT](https://opensource.org/licenses/MIT) — do whatever you like, just keep
the notice.
