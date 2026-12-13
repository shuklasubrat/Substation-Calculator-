<div align="center">

```
 ┌──────────────────────────────────────────────┐
 │   ✦ ˚  ⚡   P O W E R   C A L C   ⚡  ˚ ✦    │
 │      liquid-glass calculator for the grid     │
 └──────────────────────────────────────────────┘
```

<img src="docs/icon.png" width="128" alt="Power Calc icon"/>

# ⚡ Power Calc ⚡
### *Liquid-glass Android calculator for substation readings*

![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Pure-Java-F89820?style=for-the-badge&logo=openjdk&logoColor=white)
![Size](https://img.shields.io/badge/APK-~1.3%20MB-56E4FF?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-FFC15E?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-0-4FFFD0?style=for-the-badge)

**✨ 132 kV · 220 kV · Time Average · Actual 3-phase (Extra) ✨**

*made by **Subrat***

</div>

---

## 🌟 What is this?

**Power Calc** turns field readings into **MW / MVAR** in a tap, keeps a **scrollable log of hundreds of readings**, averages **HH:MM** times, and has an **Extra** mode with the real three-phase formulas for any voltage. The whole UI is a **liquid-glass** experience with an animated background, spring physics, haptics and a living *"made by Subrat"* capsule.

No Gradle, no AndroidX, no network, no permissions. One tiny APK.

<div align="center">
<img src="docs/home-design.jpg" width="260" alt="Home screen design preview"/>
<br/><sub>🎨 Home screen design preview (artwork composited over the background)</sub>
</div>

---

## 🧭 Modes

| | Mode | What it does |
|---|---|---|
| 🟡 | **132 kV** | `MW = Ampere ÷ 5` · `MVAR = MW × 0.41` — Termux-style reading log |
| 🔵 | **220 kV** | `MW = Ampere ÷ 3` · `MVAR = MW × 0.41` — Termux-style reading log |
| 🟣 | **Time Avg** | Average of any number of `HH:MM` times, with warnings for wrong entries |
| 🟢 | **Extra** | Actual 3-phase `S`, `P`, `Q` for 6.6 / 11 / 33 / 66 / 110 / 132 / 220 / 400 / 765 kV or any voltage |

### 📐 Formulas

**132 / 220 kV (field shortcuts)** — MW and MVAR are truncated to 2 decimals, exactly like the original shell scripts.

**Extra (balanced three-phase, line-to-line voltage, line current):**

```
S (MVA)  = √3 × V(kV) × I(A) / 1000
P (MW)   = S × cos φ
Q (MVAR) = S × sin φ        where sin φ = √(1 − cos²φ)
```

The Extra answer differs a little from the 132/220 shortcuts because those are rules of thumb and Extra uses the real formula with the power factor you choose.

### 🕐 Time Avg rules

* `12:6` → `12:06` · `12:60` → `13:00` · `1230` → `12:30` (minutes carry into hours)
* Wrong entries are listed in **red**, the average turns **red** with a warning
* Times later than `24:00` are flagged
* Midnight-aware answer shown when times wrap past `00:00`

---

## 💎 Look & feel

* 🎬 **Animated liquid-glass video background** on the home screen (with an instant still frame so there's never a black flash)
* 🧊 **Glass buttons** with a tilt-reactive highlight, light sweeps, finger caustics and **spring press physics**
* 📳 **Haptic ticks** on buttons and keypad
* 🌌 **Mode-tinted inner screens**: drifting glows + a magnetic particle constellation that follows your finger
* 🫧 **"made by Subrat" capsule**: spark-ignite intro, shockwave ring, sparkles, rising bubbles, raining hearts 💖, comet rims, glint sweep, and a *Dynamic-Island* morph that shows "Saved ✓" messages
* 🔢 **Rolling numbers** when results change
* 👆 **iOS-style edge swipe** from the left edge to go back
* 🪞 Silver / water-glass line icons drawn in code (no icon files)
* 💤 **Standby mode** after 4 s idle: slow scan beam, edge glow, floating cards

---

## 🗂 Project structure

```
pc/
├── build.sh                      ← one-command build (no Gradle)
├── AndroidManifest.xml
├── res/                          ← artwork, video, icons, theme
├── src/com/powercalc/app/
│   ├── Calc.java                 ← all the maths (no Android classes)
│   ├── MainActivity.java         ← screens, frame loop, wiring
│   ├── SubratPillView.java       ← the living "made by" capsule
│   ├── GlassButton.java          ← glass + spring + caustics
│   ├── GlassIcon.java            ← silver/water glass icons
│   ├── Glow.java                 ← particles & drifting glow
│   ├── AlienIdleOverlay.java     ← tap rings, standby visuals
│   ├── AlienPortalAnimator.java  ← screen materialise transition
│   ├── TiltEngine.java           ← gravity-sensor tilt
│   ├── VideoBg.java              ← looping video background
│   └── RainbowBar.java
└── test/T.java                   ← unit tests for Calc.java
```

---

## 🛠 Build it yourself

```bash
# Ubuntu / Debian
sudo apt install default-jdk-headless aapt dalvik-exchange zipalign apksigner libandroid-23-java

cd pc
./build.sh          # → PowerCalc.apk (debug-signed)
```

Run the maths tests:

```bash
javac -d /tmp/t src/com/powercalc/app/Calc.java test/T.java
java -cp /tmp/t com.powercalc.app.T      # → ALL TESTS PASSED
```

Install the APK on your phone and allow *Install unknown apps*.

---

## ⚠️ Honest notes

* Calculations are covered by unit tests (reference values from the original scripts and standard three-phase examples).
* The visual layer (video, glass, animations, haptics) is built to the Android 5.0 SDK and has **not been verified on a wide range of devices** — please open an issue with a screenshot if something looks off.
* True GPU refraction / frosted-backdrop blur needs Android 12/13+ APIs (`RenderEffect`, AGSL) and is **not** included.
* Everything stays on the device. The app asks for **no permissions**.

---

## 🙏 Credits & inspiration

* 🍏 Liquid-glass look inspired by Apple's design language — **not affiliated with Apple**, no Apple assets used.
* 💡 UI ideas inspired by the open-source web experiment [**mkj0kjay/vue-web-liquid-glass**](https://github.com/mkj0kjay/vue-web-liquid-glass) (SVG/CSS liquid glass in Vue 3).
* 🎨 Background video and button artwork supplied by the author.

---

## 📜 License

MIT — use it, change it, share it. *(Swap in the licence you prefer.)*

<div align="center">

### 💖 made with care by **Subrat** 💖
*if it helped you, leave a ⭐*

</div>
