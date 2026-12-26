# QBDrummer

**English** | [日本語](README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](Resources/license.txt)
[![VST3](https://img.shields.io/badge/VST3-MIDI%20Plugin-green)](https://steinberg.net/)
[![Platform](https://img.shields.io/badge/Platform-Windows-blue)](#)

A **drum MIDI plugin** for DAWs such as **Studio One** and **Cubase**.  
It converts drum MIDI in real time using drum maps created with **QBDrumMap**.

<img src="resource/images/screenshot_main.png" />

---

## Role

- **QBDrumMap**: Drum map creation and editing (standalone tool)  
- **QBDrummer**: Drum map playback and MIDI translation (VST3 plugin)

---

## Overview

QBDrummer is a **MIDI utility plugin** designed to absorb  
differences in drum note layouts between drum instruments.

By converting MIDI through **drum articulations**,  
the same drum MIDI data can be reused across multiple instruments.

---

## About QBDrumMap

Drum maps must be created using **QBDrumMap**,  
a standalone drum map editor.

👉  
https://github.com/MinMax25/QBDrumMap

---

## Usage in DAW

1. Insert **QBDrummer (VST3)** on a drum track  
2. Insert a drum instrument after QBDrummer  
3. Load a drum map created with QBDrumMap  

In Studio One, QBDrummer can be used as a **Note FX**.

---

## Download & Installation

### Steps

1. Download from **Releases** on this page.  
2. Extract the zip file.  
3. Copy the **VST3 file** to your VST3 directory.

### VST3 Location

- Windows  
  `C:\Program Files\Common Files\VST3`

### Preset Location

Drum map presets are stored in the following directory:   

%USERPROFILE%\Documents\VST3 Presets\MinMax\QBDrummer\Maps

   `%USERPROFILE%` depends on the current Windows user  

(e.g. `C:\Users\YourName`)   

---

## Tested DAWs

- Studio One  
- Cubase  

Other VST3-compatible DAWs should work as well.

---

## Notes

- QBDrummer is a **MIDI-only VST3 plugin**  
- Audio is not processed  
- **QBDrumMap** is required

  
---

## Build Requirements

This project is a VST3 MIDI plugin built using the Steinberg VST3 SDK.

To build QBDrummer from source, you will need:

- Windows 10 or later
- Visual Studio 2022
- Steinberg VST3 SDK

The VST3 SDK is **not included** in this repository.
Please download it from the official Steinberg website:

https://developer.steinberg.help/display/VST/VST+3+SDK

After downloading the SDK, configure your project to reference the local
VST3 SDK path according to your development environment.

---

## Third-Party Notices

This product uses the Steinberg VST3 SDK.
VST is a trademark of Steinberg Media Technologies GmbH.

---

## License

MIT License

---

## Author

MinMax
