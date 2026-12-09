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
