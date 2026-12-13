# Community Hardware Editors & Integrations

A curated index of native, reverse-engineered, and open-source software tools for controlling external audio hardware, grooveboxes, and DSP units under Linux.

---

## Overview

When migrating from Windows or macOS to Linux, many hardware audio devices function out of the box for basic USB audio streaming and class-compliant MIDI communication. However, vendor-specific GUI configuration utilities—such as **Native Instruments Controller Editor**, **Line 6 HX Edit**, or **Arturia MIDI Control Center**—rarely provide official Linux binaries. Because these applications rely on custom USB bulk endpoints, vendor-specific HID interfaces, or MIDI System Exclusive (SysEx) handshakes, running them inside compatibility layers like WINE or Proton is notoriously fragile.

The community projects documented below bridge this gap by implementing native protocol clients, reverse-engineered hardware editors, and complete replacement workflows.

---

## Quick Reference Directory

| Project | Target Hardware | Tech Stack | Scope & Primary Features |
| :--- | :--- | :--- | :--- |
| [**TonePush**](https://github.com/crmne/tonepush) | Line 6 HX Family (HX Stomp, etc.), Sonulab StompStation PRO | Rust / Cross-platform GUI & CLI | Comprehensive signal chain editor, live split/merge routing, snapshot navigation, IR management, and verified hardware backups. |
| [**OpenHX**](https://github.com/allansomensi/openhx) | Line 6 HX Series (HX Stomp, Stomp XL, Helix) | Cross-platform | Community-driven configuration utility and patch manager across platforms. |
| [**helix_usb**](https://github.com/kempline/helix_usb) | Line 6 Helix / HX Stomp / Pod Go / HX Effects | Python | Reverse-engineered USB protocol scripts for low-level communication, packet analysis, and automated preset dumping. |
| [**LPEdit**](https://github.com/StarAurryon/lpedit) | Line 6 POD HD Family (HD500X, HD Pro X) | Go / Wails | Desktop GUI replacement for legacy 32-bit Line 6 HD Edit over native ALSA USB raw interfaces. |
| [**SysEx Controls**](https://github.com/soyersoyer/sysex-controls) | Akai (MPK Mini series), Arturia (KeyStep, BeatStep), Korg (nanoKONTROL) | C / Libadwaita / GTK4 | Native desktop alternative to vendor MIDI control centers; reads, modifies, and commits pad mappings, CC assignments, and velocity curves via SysEx. |
| [**maschine.rs**](https://github.com/wrl/maschine.rs) | NI Maschine Mk2, Maschine Mikro Mk1/Mk2 | Rust / HIDraw | Native Linux driver handling the proprietary USB HID protocol; exposes an ALSA MIDI output and drives pad backlights. |
| [**DECKARD**](https://github.com/Panic-Signals/Deckard) | NI Maschine Hardware Workflow | Rust | Standalone groovebox host with pattern sequencing, drum synths, sampler, and VST3 hosting designed for Maschine-style hardware integration. |
| [**Sonic Master**](https://github.com/Skyggedans/SonicMaster) | Sonicake Editor (Pocket Master/Smart Box) | Dart | Preset editor, NAM and IR importer for Sonicake Pocket Master/Smart Box |
| [**FxFloorboard**](sourceforge.net/projects/fxfloorboard) | Boss Katana (Mk1 / Mk2) & Roland/Boss Pedals | C++ | graphical editor for Boss Katana amps, GT-100/GT-1000, SY-300, and GR-55 |
---

## Device Class Breakdowns

### 1. Guitar Processors & DSP Modeling

#### Line 6 HX / Helix Ecosystem
* **TonePush (`tonepush`)**: The recommended desktop GUI replacement for Line 6 HX Edit. TonePush is written in Rust, offering a responsive interface for inspecting DSP blocks, adjusting parameter curves, organizing setlists, and uploading custom Impulse Responses (IRs). It also natively supports community hardware platforms like the Sonulab StompStation PRO.
* **OpenHX (`openhx`)**: A lightweight manager targeting patch library manipulation, backup dumps, and quick parameter adjustments across devices.
* **helix_usb (`helix_usb`)**: A Python-based protocol implementation useful for scripting, headless preset switching, and understanding how the Helix exposes control messages over raw USB pipes.

#### Line 6 POD HD Legacy Series
* **LPEdit (`lpedit`)**: Designed to modernize support for older rack and floor processors like the HD500X and HD Pro X. Because Line 6's original software is locked to deprecated 32-bit installers and legacy Windows USB stacks, LPEdit binds directly to the ALSA `snd-usb-podhd` / USB endpoints via Go and Wails, removing any requirement for virtual machines or WINE.

---

### 2. Keyboards, Drum Pads & Controllers

#### Akai, Arturia, & Korg Utilities
* **SysEx Controls (`sysex-controls`)**: A Libadwaita/GTK4 utility built to replace vendor configuration suites. Many compact controllers require SysEx messages to configure whether a pad triggers a toggle or momentary note, or what CC number a rotary encoder emits:
  * **Supported Devices:** Akai MPK Mini (mk1/mk2/mk3), MPD218; Arturia KeyStep, KeyLab Essential, DrumBrute Impact; Korg nanoKONTROL series.
  * **Operation:** Uses native ALSA rawmidi ports to read controller memory, exposes clean graphical controls for mapping, and writes configurations back to the hardware EEPROM.

#### Native Instruments Maschine Architecture
* **maschine.rs (`maschine.rs`)**: Native Instruments controllers do not speak generic USB-MIDI when plugged in; they emit proprietary raw HID packets. `maschine.rs` binds to `/dev/hidraw*` to interpret pad presses, velocity thresholds, and knob rotations, exposing them as clean ALSA MIDI events while controlling LED feedback.
* **DECKARD (`Deckard`)**: Rather than simply treating a Maschine controller as a generic MIDI controller, DECKARD recreates the integrated hardware-software groovebox experience. It acts as an instrument and host on Linux, providing pattern sequencing, sampling, slice editing, internal synthesis engines, and VST3 plugin hosting.

---
