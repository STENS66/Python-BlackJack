<div align="center">

[🇬🇧 English](README.md) • [🇫🇷 Français](README.fr.md)

# Python-BlackJack

**Copyright © Gaëtan Sencie 2025-2026**
**All rights reserved**

**Privacy-First, 100% Offline 6-Deck Blackjack Game for Windows and Linux**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9pbgqjn7xhld)
[![Snap Store](https://img.shields.io/badge/Snap%20Store-Linux%20%2F%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://snapcraft.io/python-blackjack)
[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/STENS66/Python-BlackJack/releases)

![100% Offline](https://img.shields.io/badge/Privacy-100%25%20Offline-2ea44f?style=flat-square)
![No Telemetry](https://img.shields.io/badge/Telemetry-Zero-2ea44f?style=flat-square)
![Xbox Controller](https://img.shields.io/badge/Controls-Xbox%20Controller-blue?style=flat-square)
![Zero Network](https://img.shields.io/badge/Security-Zero%20Network-informational?style=flat-square)

</div>

---

## Description

**Python-BlackJack** is a fast-paced and fully **offline** Blackjack game designed for players who simply want to enjoy authentic casino-style gameplay without distractions. **No accounts**, **no advertisements**, **no subscriptions**, and **no telemetry**. Just launch the game and play.

Experience classic 6-deck Blackjack with high-definition visuals, immersive casino audio, **Xbox controller support**, and smooth gameplay on both **Windows and Linux**. Whether you play a quick hand or a long session, everything runs entirely on your device with no internet connection required.

Despite its historical name, Python-BlackJack is developed entirely in C# and XAML, using native UWP technology on Windows and .NET 8 with Avalonia UI on Linux. Available **on the Microsoft Store and Snap Store**, it delivers a lightweight, privacy-focused Blackjack experience that remains fast, responsive, and completely under your control.


## Preview

![Screenshot of the Python-BlackJack app](https://github.com/STENS66/Python-BlackJack/blob/main/image_app.png?raw=true)

![Screenshot of the Python-BlackJack app](https://github.com/STENS66/Python-BlackJack/blob/main/Capture%20d'%C3%A9cran%202026-07-24%20190940.png?raw=true)


## Compatibility

Desktop application designed for:

- **Windows**: 10 and 11 (UWP C#/XAML — `x64` / `x86` / `ARM64`, PC — Xbox controller supported).
- **Linux**: Available via Snap package (`core24`, `.NET 8` / `Avalonia UI` — `amd64` / `arm64`) on **Ubuntu** and compatible distributions.


## Features

- **Total Privacy & Strictly Offline Execution:** All gameplay runs 100% locally without an internet connection, telemetry, or cloud dependency. Your virtual bankroll is stored strictly locally on your device (with an instant `$1000` reset dialog if your balance reaches `$0`).

- **Authentic 6-Deck Casino Blackjack Rules:**
  - **Real Casino Probabilities:** Full 312-card shoe (6 decks) shuffled via Fisher-Yates and automatically reshuffled at casino cut-card depth.
  - **Complete Action Set:** Supports **Hit**, **Stand**, **Double Down** (including on split hands), **Split**, **Late Surrender** (half-bet return), **3:2 Natural Blackjack** payouts, and **2:1 Insurance** whenever the dealer shows an Ace.

- **Xbox Controller, Keyboard & Mouse/Touch Support:**
  - **Full 2D Spatial Navigation:** Complete D-Pad and Left Analog Stick integration (native WinRT input on Windows and SDL2 GameController support with hot-plugging on Linux), alongside directional keyboard navigation.
  - **Unified Rounded Focus Visuals & In-Game Menu:** Smart programmatic focus prevents focus loss across phase transitions, displays unified rounded Gold focus borders tailored to every chip and action button, and provides a full controller-navigable top-left menu (*Pause/Play Music*, *Windowed / Full Screen Mode* on Linux, *Exit*).

- **Immersive Polyphonic Audio Experience:**
  - **Casino Ambiance & Low-Latency SFX:** Continuous looping casino background music strictly independent from overlapping polyphonic sound effects (`AudioGraph` on Windows / `OpenAL Soft` + `mpg123` 5-channel card-dealing pool on Linux).

- **Optimized 1080p / 4K UI Scaling:**
  - **Fixed-Resolution Layout:** Native `1920x1080` casino table wrapped in a uniform `Viewbox` that scales crisply to any window or screen resolution, up to 4K monitors and TV displays.


## Usage

To play **"Python-BlackJack"**:

**1. Launch the Game:**
- Open **Python-BlackJack** on your Windows PC or Linux desktop.

**2. Place Your Bets:**
- Use your mouse, touch screen, keyboard, or Xbox controller to select your chips (`+$10`, `+$50`, `+$100`, `All In`, or `Clear Bet`) and click **Deal**.

**3. Play the Hand:**
- Choose to **Hit**, **Stand**, **Double**, **Split**, **Surrender**, or take **Insurance** based on your cards and the dealer's visible upcard.

**4. Win and Repeat:**
- The dealer plays automatically according to standard casino rules (standing on 17), payouts are credited immediately, and you are ready for the next round.


## Advantages

- **Native Multi-Platform Stability:** Built on native compiled C#/XAML stacks (**UWP** on Windows, **.NET 8 + Avalonia UI** on Linux), ensuring an instant, zero-freeze user interface.
- **Absolute Privacy:** Zero network sockets, zero analytics, and zero data leaving your local application environment.
- **Turnkey Simplicity:** Self-contained Store packages requiring zero external runtime or manual dependency installation.


## Snap Store & Linux Specifics (Strict Confinement)

**Turnkey All-in-One Package & Kernel-Level Isolation**: The Linux (Snap) edition is packaged on `core24` as a self-contained **"all-in-one"** application under **strict confinement** (enforced at the Linux kernel level via AppArmor and seccomp). It declares **zero network permissions (`0` `network` plug)**, mathematically guaranteeing 100% offline execution.

💡 **Tip:** Press **`F11`** at any time (or open the top-left hamburger menu) to toggle seamlessly between **Full Screen** and **Windowed Mode**.

⚠️ **Note regarding Xbox / Gamepad Controllers (`joystick` permission)**: Because the application runs inside a strictly confined Snap sandbox, Linux does not auto-connect gaming controllers by default. To play with an Xbox or PC controller on Linux, grant access **once** by running this command in your terminal:

```bash
sudo snap connect python-blackjack:joystick
```

*(Alternatively, open **Ubuntu App Center** or **GNOME Settings → Applications → Python-BlackJack → Permissions** and enable the **Joystick** permission.)*


## Download

- [Download from Microsoft Store](https://apps.microsoft.com/detail/9pbgqjn7xhld)
- [![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/python-blackjack)
- Or via the terminal:

```bash
sudo snap install python-blackjack
```

- [GitHub Releases](https://github.com/STENS66/Python-BlackJack/releases)


## Contact

- Email: app.sencie@gmail.com
- Project Page: [Python-BlackJack](https://github.com/STENS66/Python-BlackJack)
- Bug Reports & Support: [GitHub Issues](https://github.com/STENS66/Python-BlackJack/issues)
- LinkedIn: [Gaëtan Sencie](https://www.linkedin.com/in/ga%C3%ABtan-sencie-applications-python)
- GitHub: [STENS66](https://github.com/STENS66)


## About the Developer

**STENS66 | Simple, Private & Offline Software**

Developed by **Gaëtan Sencie**, an independent and self-taught software developer based in Belgium.

STENS66 focuses on creating practical, privacy-conscious desktop applications for Windows and Linux. The development philosophy emphasizes simplicity, local processing, and user independence, without unnecessary complexity or mandatory cloud services.

Officially distributed on the **Microsoft Store**, **GitHub**, and the **Snap Store**. Discover more projects on [GitHub](https://github.com/STENS66).

Thank you for playing **"Python-BlackJack"**!
