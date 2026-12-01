<div align="center">

<h1>ZetaClient</h1>

<p><b>A high-performance MITM utility client for Minecraft: Bedrock Edition on Android</b></p>

<p>
  <img src="https://img.shields.io/badge/Platform-Android%209%2B-7c3aed?style=flat-square&logo=android&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Language-Kotlin-00e5ff?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Protocol-CloudburstMC-ff2d95?style=flat-square" alt="Protocol">
  <img src="https://img.shields.io/badge/License-GPLv3-1f2937?style=flat-square" alt="License">
</p>

</div>

---

## Overview

**ZetaClient** is an open-source utility client for **Minecraft: Bedrock Edition**, engineered for Android. It runs as a **man-in-the-middle (MITM) relay** between the game and the remote server, giving it direct, low-level control over the Bedrock network protocol without touching the game itself.

Because it operates purely at the network layer, **no game files are patched, no code is injected into the game process, and no root access is required.**

---

## Architecture

ZetaClient places a relay session between the Minecraft client and the destination server. Every packet passes through a composed handler pipeline before it is forwarded.

```mermaid
flowchart LR
    A[Minecraft Client] <-->|Bedrock / RakNet| B[ZetaClient Relay]
    B <-->|Bedrock / RakNet| C[Remote Server]
    B --- D[Packet Pipeline]
    D --- E[Module Engine]
    D --- F[Game State]
    E --- G[Compose Overlay UI]
```

| Layer | Responsibility |
|---|---|
| **Relay** | Terminates the client connection, authenticates upstream, and forwards traffic in both directions |
| **Packet Pipeline** | Decodes packets and passes them through ordered handlers, each able to read, modify, inject, or cancel them |
| **Game State** | Tracks the local player, entities, inventory, and world data in real time from the packet stream |
| **Module Engine** | Self-contained feature units with their own typed settings and lifecycle hooks |
| **Overlay UI** | A Jetpack Compose interface rendered as a floating window above the game |

---

## Technical Highlights

- **Protocol-level control.** Built on the CloudburstMC Bedrock protocol library for fast, typed packet encoding and decoding.
- **Interceptable packet pipeline.** Handlers run before and after each packet is bound, and any handler can short-circuit a packet before it is forwarded.
- **Modular design.** Every feature extends a common `Module` base class with declarative, typed settings (boolean, int, float, list), so adding a feature is a single self-contained file.
- **Live-configurable.** Settings update at runtime from the overlay with no reconnect.
- **Persistent configuration.** Module state and settings are serialized to JSON with `kotlinx.serialization` and restored on launch.
- **Non-blocking networking.** Netty-based I/O keeps traffic flowing with minimal added latency.
- **Native Microsoft / Xbox authentication** for upstream sessions.
- **Compose-first UI.** Declarative, themeable, and responsive on small screens.
- **Localization.** Built-in translation layer, currently English and Chinese.
- **Crash handling.** A dedicated crash activity captures and surfaces unhandled errors.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin 2.1 |
| UI | Jetpack Compose, Material 3 |
| Networking | Netty, CloudburstMC Bedrock Protocol |
| Serialization | kotlinx.serialization (JSON) |
| Auth | Xbox Live / Microsoft account authentication |
| Build | Gradle (Kotlin DSL), AGP 8.9 |
| Target | Android 9+ (API 28), SDK 35, `arm64-v8a` and `armeabi-v7a` |

---

## Requirements

- Android **9.0** or newer
- Minecraft: Bedrock Edition installed on the device
- A Microsoft account that owns Minecraft
- Permission to display over other apps, used for the overlay

---

## Installation

1. Download the latest APK from the **[Releases](../../releases)** page.
2. Allow installation from unknown sources if prompted.
3. Install and launch ZetaClient, then sign in with your Microsoft account.
4. Start a session and join through the relay.

---

## Project Structure

```text
app/src/main/java/.../client/
├── activity/        Entry points and crash handler
├── game/            Session, packet pipeline, module system
│   ├── entity/      Local player and entity tracking
│   ├── inventory/   Inventory state
│   ├── module/      Feature modules
│   └── world/       World and level state
├── overlay/         Floating Compose overlay
├── router/          Navigation and pages
└── ui/              Themes and components
```

---

## License

ZetaClient is released under the **GNU General Public License v3.0**. See [`LICENSE`](LICENSE) for the full text. Redistributed builds must include their complete source under the same license.

---

## Disclaimer

ZetaClient is not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft. "Minecraft" is a trademark of Mojang Synergies AB. Use this software at your own risk, follow the rules of any server you play on, and understand that you are solely responsible for any resulting penalties or bans.

---

<div align="center">

### Credits

Built on top of **[MuCuteClient](https://github.com/OpenMITM/MuCuteClient)**. Thank you to the MuCuteClient team for the open-source foundation.

</div>
