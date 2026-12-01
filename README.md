<div align="center">

# 🌌 ZetaClient

### A utility client for Minecraft Bedrock on Android

*Built on a phone. Made for your own server.*

![Platform](https://img.shields.io/badge/platform-Android-7c3aed?style=for-the-badge&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-00e5ff?style=for-the-badge&logo=kotlin&logoColor=white)
![License](https://img.shields.io/badge/license-GPLv3-ff2d95?style=for-the-badge)
![Build](https://img.shields.io/badge/build-GitHub%20Actions-1f2937?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

---

## ✨ Overview

**ZetaClient** is an open-source utility client for **Minecraft Bedrock Edition** on Android. It works as a **man-in-the-middle (MITM) relay**: it sits between the game and the server and works with packets, so your Minecraft installation stays untouched. No root needed.

The goal is simple: a powerful, good-looking client you can build, edit, and ship **entirely from a phone**.

---

## 🧩 Modules

| Category | Modules |
|---|---|
| ⚔️ **Combat** | KillAura (with TP Aura), **InfiniteAura**, TriggerBot, Hitbox, HitAndRun, CrystalSmash, AntiCrystal, AntiKnockback |
| 🏃 **Motion** | Fly, MotionFly, NoClip, Speed, Bhop, Sprint, HighJump, JetPack, AirJump, AutoWalk, AntiAFK |
| 👁️ **Visual** | Zoom, FreeCamera, NoHurtCamera, TimeShift, WeatherController, WorldState, SpeedDisplay, PositionDisplay, NetworkInfo |
| 🧪 **Effects** | Night Vision, Haste, Regeneration, Strength, Resistance, Invisibility, and many more |
| ✨ **Particles** | Explosion, Heart, Bubble, Dust, Fizz, and more |
| 🛠️ **Misc** | CommandHandler, Desync, FakeDeath, FakeXP, NoChat, PositionLogger |

Every module has its own settings (range, CPS, speed, and so on) that you can change live from the in-game overlay.

---

## 🆕 What's New in ZetaClient

- ⚡ **InfiniteAura**: a long-range aura that hops toward a target in small, adjustable steps
- 🎨 **Custom GUI theme** with a dark neon look *(work in progress)*
- ☁️ **One-tap cloud builds** with GitHub Actions, so you don't need a PC or Android Studio

---

## 📱 Build From Your Phone

You don't need a computer. GitHub compiles the APK for you.

1. **Fork or clone** this repository.
2. Open the **Actions** tab and enable workflows if GitHub asks.
3. Choose **Build APK**, then tap **Run workflow**.
4. When the run turns green, download **ZetaClient-debug** from *Artifacts*.
5. Unzip it and install the APK. You may need to allow *install from unknown sources*.

**Editing on mobile:** open the repo in Chrome, switch the URL from `github.com` to `github.dev`, and you get a full code editor in your browser.

---

## 🧱 Tech Stack

- **Kotlin** and **Jetpack Compose** for the app and the UI
- **CloudburstMC Bedrock protocol** with a MITM relay for packet handling
- **Gradle** and **GitHub Actions** for building

---

## ⚠️ Disclaimer

ZetaClient is meant for use on **your own private servers** and for testing and learning. Using client modifications on public servers can get your account banned, and you are responsible for how you use it. This project is **not affiliated with Mojang Studios, Microsoft, or any official Minecraft team.**

---

## 📜 License

ZetaClient is licensed under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for the full text. If you share a modified build, you must also share its source code under the same license.

---

<div align="center">

### 💙 Credits

ZetaClient is built on top of **[MuCuteClient](https://github.com/OpenMITM/MuCuteClient)**. Huge thanks to the MuCuteClient team for the open-source foundation.

</div>
