<p align="center">
  <img src=".github/assets/banner.svg" alt="QR and Barcode Scanner — a native Android scanner and QR generator, offline and on-device" width="100%">
</p>

<h1 align="center">QR &amp; Barcode Scanner</h1>

<p align="center">
  <b>A native Android app that scans QR codes and barcodes on-device and creates QR codes — fully offline.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.1-DC2626" alt="Version 1.1">
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white" alt="Android 7.0 or newer">
  <img src="https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin 2.0">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/ML%20Kit-on--device-FF6F00?logo=google&logoColor=white" alt="ML Kit on-device">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT licence"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#build--run">Build &amp; run</a> ·
  <a href="#project-layout">Project layout</a> ·
  <a href="#tech-stack">Tech stack</a>
</p>

---

A native Android implementation of the `qr-scanner-ui.html` design, built with **Kotlin and Jetpack Compose**. It reproduces the three screens — **Scan**, **Create** and **History** — and the floating bottom navigation, and backs every control with real functionality. No account, no ads and no internet permission: everything runs on the phone.

## Features

| | |
| --- | --- |
| 📷 **Live scanning** | QR codes and 1D/2D barcodes through CameraX + ML Kit, on-device and offline |
| 🧾 **Smart results** | A bottom sheet that recognises links, Wi-Fi, phone numbers, email, locations, SMS, products and text, with the right action plus **Copy / Share** |
| 🖼️ **Scan from gallery** | Pick an image and decode any code inside it |
| 🔦 **Camera controls** | Torch, front/back camera and zoom |
| 🏷️ **Type filters** | QR code, barcode or all types |
| ✨ **Create QR codes** | Generated live as you type (ZXing), with an optional logo in the centre, saved to the gallery |
| 🕘 **History** | Grouped by day with live search; scans are kept for 7 days |

## Design fidelity

The palette, the red laser-sweep viewfinder, the two-mood (dark camera / light
content) layout, the type chips, the result sheet, and the floating dark nav all
mirror the original mock. Colours are taken directly from the HTML `:root`
variables (see [Color.kt](app/src/main/java/com/example/qrscanner/ui/theme/Color.kt)).

> **Fonts:** the mock uses *Inter* and *JetBrains Mono*. To keep the app fully
> offline the project uses the system sans-serif / monospace substitutes. For an
> exact match, drop `inter_*.ttf` and `jetbrains_mono_*.ttf` into `app/src/main/res/font`
> and update [Type.kt](app/src/main/java/com/example/qrscanner/ui/theme/Type.kt) — it is a two-line change.

## Requirements

- **Android Studio** (Ladybug / 2024.2 or newer) with **JDK 17+**.
- **Android SDK 35** (compileSdk 35), build-tools 35.
- A device or emulator running **Android 7.0 (API 24)** or newer with a camera.

## Build & run

### Option A — Android Studio (easiest)
1. `File ▸ Open…` and select this folder.
2. Let Gradle sync (it downloads dependencies on first run).
3. Pick a device/emulator and press **Run ▶**.

### Option B — command line
```bash
# from the project root
./gradlew assembleDebug          # builds app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug           # installs onto a connected device/emulator
```
If `gradlew` is missing, generate it once with `gradle wrapper` (or just open the
project in Android Studio, which creates it automatically).

## Permissions

- **Camera** — requested at runtime the first time you open the Scan tab.
- **Storage** (only on Android 9 and below) — requested when you save a generated QR.

## Project layout

```
app/src/main/java/com/example/qrscanner/
├─ MainActivity.kt            # hosts the three screens + floating bottom nav
├─ AppViewModel.kt            # camera state, scan history, active result
├─ model/ScanModels.kt        # ScanKind / ClassifiedScan / ScanEntry + Wi-Fi parser
├─ util/
│  ├─ ContentClassifier.kt    # raw text  ->  type + heading + primary action
│  └─ ImageSaver.kt           # save generated QR into the gallery
├─ scanner/
│  ├─ BarcodeAnalyzer.kt      # ML Kit analyzer + gallery decoder + format names
│  └─ CameraPreview.kt        # CameraX PreviewView binding (torch/lens/zoom)
├─ generator/QrGenerator.kt   # ZXing QR bitmap generation
└─ ui/
   ├─ theme/                  # Color / Type / Theme
   ├─ components/             # Viewfinder, ResultSheet, BottomNav
   └─ screens/               # ScanScreen, CreateScreen, HistoryScreen
```

## Tech stack

| Concern | Library |
|---|---|
| UI | Jetpack Compose (Material 3) |
| Camera | CameraX 1.4 |
| Scanning | ML Kit Barcode Scanning 17.3 |
| QR generation | ZXing core 3.5.3 |
| Language | Kotlin 2.0.21 |

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

### Author

**Md Mostafijur Rahman (Mostafij Emon)**<br>
Lead Website Designer &amp; full-stack developer · Dhaka, Bangladesh

[![Portfolio](https://img.shields.io/badge/Portfolio-mostafijemon.com-0D152C?style=flat-square)](https://mostafijemon.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mostafijemon24-181717?style=flat-square&logo=github)](https://github.com/Mostafijemon24)
[![Email](https://img.shields.io/badge/Email-hello%40mostafijemon.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@mostafijemon.com)

If this project is useful to you, please give it a ⭐. It helps other people find it.

</div>
