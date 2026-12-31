<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Astrolabe — animated cosmic orbital rings hero banner" />
</p>

<p align="center">
  <a href="https://dart.dev"><img src="https://img.shields.io/badge/Dart-%3E%3D3.0.0_%3C4.0.0-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" /></a>
  <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-Material_Design-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /></a>
  <a href="https://pub.dev/packages/sensors_plus"><img src="https://img.shields.io/badge/sensors__plus-%5E5.0.0-0d1330?style=flat-square&logoColor=38bdf8" alt="sensors_plus" /></a>
  <a href="https://pub.dev/packages/flutter_lints"><img src="https://img.shields.io/badge/flutter__lints-%5E3.0.0-38bdf8?style=flat-square&logoColor=white" alt="flutter_lints" /></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#key-features">Key Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#tech-stack--structure">Tech Stack &amp; Structure</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Divider" />
</p>

## Overview

Astrolabe transforms raw mobile accelerometer data into stable, human-readable motion metrics in real time. Rather than displaying jittery sensor readings directly, it routes every sample through a lightweight signal-processing pipeline—low-pass filtering, fixed-size ring buffering, peak-based step detection, motion-state classification, and zero-crossing frequency estimation—inside a clean dark-themed Flutter interface.

## Key Features

| Module | What It Does | Verified Implementation |
| :--- | :--- | :--- |
| **`LowPassFilter`** | Smooths high-frequency sensor noise before metrics update | Exponential moving average (`main.dart`) |
| **`RingBuffer(50)`** | Retains a sliding window of the latest 50 samples | Fixed-capacity circular buffer (`main.dart`) |
| **`LevelCalculator`** | Computes device tilt angle from `(x, y, z)` gravity vectors | `LevelCalculator.tiltAngle` (`main.dart`) |
| **`StepDetector`** | Counts steps with peak + debounce filtering | `delta > 1.3`, `magnitude > 10.2`, `300 ms` debounce + reset button |
| **`MotionAnalyser`** | Classifies current movement intensity | `Stationary`, `Walking`, `Vigorous Motion` |
| **`FrequencyAnalyser`** | Estimates dominant oscillation frequency | Zero-crossing rate near `~50 Hz` |
| **Unit Tests** | Verifies core math independently of UI | `LowPassFilter` & `LevelCalculator` tests (`sensor_test.dart`) |

> **Note:** `pubspec.yaml` also declares `fl_chart`, `path_provider`, and `share_plus`, which are not yet wired into `main.dart`.

## Architecture

```mermaid
flowchart LR
    A["Accelerometer Stream<br/>(sensors_plus)"] --> B["LowPassFilter<br/>(Noise Smoothing)"]
    B --> C["RingBuffer (50)<br/>(Sliding Window)"]
    B --> D["LevelCalculator<br/>(Tilt Angle)"]
    B --> E["StepDetector<br/>(Peak + 300 ms Debounce)"]
    C --> F["MotionAnalyser<br/>(State Classification)"]
    C --> G["FrequencyAnalyser<br/>(~50 Hz Zero-Crossing)"]
    D --> H["HomeScreen UI<br/>(Dark Metric Cards)"]
    E --> H
    F --> H
    G --> H
```

## Tech Stack & Structure

| Category | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| Language | Dart | `>=3.0.0 <4.0.0` | Signal processing and UI |
| Framework | Flutter | Material Design | Cross-platform mobile app |
| Sensors | `sensors_plus` | `^5.0.0` | Real-time accelerometer stream |
| Testing & Linting | `flutter_test`, `flutter_lints` | SDK / `^3.0.0` | Unit tests and lint rules |
| Declared (Unwired) | `fl_chart`, `path_provider`, `share_plus` | `^0.68.0`, `^2.1.2`, `^9.0.0` | Listed in `pubspec.yaml` |

```text
astrolabe/
├── assets/
│   ├── hero.svg       # Animated cosmic orbital hero banner
│   └── divider.svg    # Section divider
├── main.dart          # Signal processing classes, AstrolabeApp, and HomeScreen
├── pubspec.yaml       # Dart SDK constraint and Flutter dependencies
├── sensor_test.dart   # Unit tests for LowPassFilter and LevelCalculator
└── README.md          # Project documentation
```

## Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `>=3.0.0 <4.0.0`)
- A physical Android or iOS device (recommended for live accelerometer events)

### Install & Run

```bash
git clone https://github.com/hargunsingh-23/astrolabe.git
cd astrolabe

flutter pub get
flutter run
```

### Run Unit Tests

```bash
flutter test sensor_test.dart
```

> **Tip:** Core Dart files currently live at the repository root. If running from a full Flutter project scaffold, place `main.dart` inside `lib/` and `sensor_test.dart` inside `test/`.

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Divider" />
</p>

<p align="center">
  Built by <a href="https://github.com/hargunsingh-23">@hargunsingh-23</a> · Pull requests welcome.
</p>