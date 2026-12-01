# PC‑Building‑Simulator‑2‑Optimizer‑Overlay
**Author:** IntersectScholar

## Overview

The PC‑Building‑Simulator‑2‑Optimizer‑Overlay is an open‑source companion that runs alongside *PC Building Simulator 2*. It draws an on‑screen overlay showing real‑time performance data (FPS, CPU/GPU load, temperatures, etc.) and offers context‑aware suggestions to help you fine‑tune your in‑game builds.

## Features

- **Live Metrics** – FPS, frame time, CPU & GPU usage, memory consumption, and temperature readouts displayed in a compact overlay.
- **Optimization Hints** – Based on current hardware load, the overlay proposes component upgrades or configuration tweaks that would improve performance.
- **Customizable Layout** – Choose which metrics to show, adjust font size, colors, and screen position.
- **Lightweight & Non‑Intrusive** – Runs with minimal impact on game performance.
- **Open‑Source** – Fully transparent code under the MIT license; contributions are welcome.

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `OverlayLauncher.exe` **before** starting *PC Building Simulator 2*.

## Usage

- **Starting the overlay** – The launcher will automatically detect the game process and inject the overlay.
- **Configuration** – Press **F10** while in‑game to open the overlay settings menu. Here you can toggle individual metrics, change visual style, and set hot‑keys.
- **Saving presets** – Adjust the layout to your liking and click **Save Preset**; you can load different presets for various hardware setups.

## Development

- **Language:** C# (.NET 6)
- **Graphics:** DirectX 11 overlay rendering
- **Contributing:** Fork the repository, make your changes, and submit a pull request. Please follow the existing code style and include unit tests for new features.

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

Enjoy smoother building sessions and smarter performance decisions!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```