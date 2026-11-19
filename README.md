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


## System Requirements

- Windows 10 (1607+) or later, x64
- ~1 MB of disk space for the executable

## Development

### Prerequisites

A portable [WinLibs](https://winlibs.com/) MinGW-w64 toolchain (GCC 16.2,
UCRT) is used — no installer needed, just unzip.
```

## License

[MIT](https://opensource.org/licenses/MIT) — do whatever you like, just keep
the notice.
