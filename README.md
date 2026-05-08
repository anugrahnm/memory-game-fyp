# Memory Stones 🪨

A cross-platform mobile memory game built in both **Flutter** and **React Native** as part of a Final Year Project at the University of West London, achieving a mark of **76%**.

The project compares the runtime performance of Flutter and React Native using a functionally identical interactive application across both frameworks.

---
## Structure
- `flutter-app/` – Flutter implementation  
- `react-native-app/` – React Native implementation  

Each implementation is included as a Git submodule to keep the codebases separate while allowing unified access for comparison.

---

## The Game

Memory Stones is a tile-matching memory game. At the start of each round, all tiles are briefly revealed showing their icons. They then flip face-down and the player must tap tiles to find matching pairs.

- **Easy Mode** — 4×4 grid (8 pairs)
- **Hard Mode** — 6×6 grid (18 pairs)

Both versions follow the same rules, use the same visual assets, and have the same interaction flow to ensure a fair comparison.

---

## Purpose

This is primarily a **research repository**. The game was built as a controlled test application to measure and compare runtime performance between Flutter and React Native on iOS, focusing on:

- Interaction latency (tap-to-render)
- Frame timing and jank
- Application startup time
- Memory usage
- Application size

---

## Key Findings

| Metric | React Native | Flutter |
|---|---|---|
| Avg Startup Time | 298ms | 324ms |
| Avg Interaction Latency (Easy) | 21.4ms | 18.6ms |
| Avg Interaction Latency (Hard) | 28.8ms | 19.8ms |
| Avg Jank Frame % | ~21% | 0% |
| Avg Memory Usage | 94.2 MiB | 323.4 MiB |
| Installed App Size | 34.8 MB | 27.5 MB |

**Flutter** delivered lower interaction latency and more stable frame delivery with zero jank frames recorded.

**React Native** achieved faster startup time and significantly lower memory usage.

Neither framework is outright better — the right choice depends on the priorities of the application being built.

---

## Tech Stack

### React Native (TypeScript)
- Expo
- Firebase Performance Monitoring
- Custom in-app diagnostic tooling (tap latency, jank detection)

### Flutter (Dart)
- Flutter SDK
- Firebase Performance Monitoring
- Flutter DevTools
- Custom in-app diagnostic tooling

### Profiling Tools
- Firebase Performance Monitoring (startup time, interaction traces)
- Flutter DevTools (frame timing, rendering behaviour)
- Xcode Instruments (memory usage, rendering hitch events)

---

## Running the Apps

Both apps were developed and tested on a physical **iPhone 15 Pro Max running iOS 18.6.2** in developer mode.

- The React Native app uses **Expo** — you will need the Expo CLI and dependencies installed
- The Flutter app requires the **Flutter SDK** and Xcode for iOS builds

> Setting up the full dev environment is non-trivial. This repo is intended primarily as a research reference rather than a ready-to-run application.

---

## Report

The full project report is available on request. It covers the research methodology, experimental design, data collection procedure, results, and discussion in detail.

---

## Author

**Anugrah Narikuni Mattumpurath**  
BSc (Hons) Computer Science — First Class Honours  
University of West London, 2026

[LinkedIn](https://linkedin.com/in/anugrahnm) · [Portfolio](https://anugrah.dev) · [GitHub](https://github.com/anugrahnm)
