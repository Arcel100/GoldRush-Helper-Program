# GoldRush+ Helper (for Firefox)

The companion desktop helper program required to run the **GoldRush+** Firefox extension for Taming.io.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Firefox Companion](https://img.shields.io/badge/Companion-GoldRush+_for_Firefox-FF7139?logo=firefox&logoColor=white)

## Why is this needed?

Lapa removed support for artificial (script-generated) clicks in Taming.io, which means browser extensions can no longer trigger in-game clicks on their own. 

This helper bridges the gap by listening to signals from the **GoldRush+** Firefox extension and sending real, OS-level mouse clicks so the automation can actually work.

## Requirements

- **GoldRush+ for Firefox** installed *https://addons.mozilla.org/en-US/firefox/addon/goldrush/*

## Installation & Usage

1. Download the latest release or clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-helper-repo>.git
1. Unzip the downloaded folder.
2. Run `helper.exe`.
   - **Windows SmartScreen / Defender Note:** Because this program moves and clicks your mouse automatically, Windows may flag it as unrecognized. If a warning pops up, click **More info** → **Run anyway**.
