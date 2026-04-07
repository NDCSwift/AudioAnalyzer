# 🎙️ Audio Analyzer
A SwiftUI app that records audio and visualizes frequency data in real time using AVFoundation and Accelerate.

---

## 🤔 What this is
This project demonstrates how to capture microphone input with AVAudioEngine, run FFT analysis on the audio buffer using the Accelerate framework, and display the frequency spectrum as a live waveform or bar chart in SwiftUI. It shows the full pipeline from raw audio capture to visual output — a strong foundation for any audio-reactive app.

## ✅ Why you'd use it
- **AVAudioEngine tap** — Shows how to install an audio tap on the input node to access raw PCM buffers in real time
- **FFT with Accelerate** — Demonstrates how to use `vDSP` to compute a Fast Fourier Transform on audio data efficiently
- **Live SwiftUI visualization** — Bridges the audio data pipeline into a SwiftUI view that updates in real time

## 📺 Watch on YouTube
[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/x5via6aU1sc)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/AudioAnalyzer.git
cd AudioAnalyzer
```

### 2. Open in Xcode
Double-click `AudioAnalyzer.xcodeproj`.

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team** — select your team.

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique reverse-domain ID.

## 🛠️ Notes
- Microphone access requires a real device — the Simulator does not support live audio input.
- Add `NSMicrophoneUsageDescription` to `Info.plist` with a usage description string.
- If you see a code signing error, verify Team and Bundle ID are set.

## 📦 Requirements
- Xcode 15+
- iOS 16+
- Real iOS device (for microphone input)

📺 [Watch the guide on YouTube](https://youtu.be/x5via6aU1sc)
