<div align="center">

# 🎹 WebSynth Pro + FX (Piano Synthesizer)

**Polyphonic Browser Synthesizer with Real-Time Oscilloscope, Delay FX & Audio Recording**

[![Live Demo](https://img.shields.io/badge/Live_Demo-mrx12dev.github.io-66fcf1?style=for-the-badge&logo=githubpages&logoColor=black)](https://mrx12dev.github.io/piano/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Web Audio API](https://img.shields.io/badge/Web_Audio_API-45a29e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

</div>

---

### 📖 Overview

**WebSynth Pro + FX (`piano`)** is a polyphonic digital synthesizer and playable 17-key piano built from scratch with **HTML5**, **CSS3**, and **Vanilla JavaScript** using the native **Web Audio API**. Styled like a hardware studio synth with an obsidian chassis, neon cyan (`#66fcf1`) LED indicators, and gold FX accents, it features multi-waveform synthesis, envelope shaping, a feedback delay unit, a live HTML5 Canvas oscilloscope, and one-click `.webm` audio recording.

---

### ✨ Features

- **🎹 17-Key Polyphonic Piano (`C4`–`E5`):** Playable via mouse clicks, mobile multi-touch gestures, or mapped computer keyboard keys (`A`–`;` and `W`–`P` for sharps) with live LED note readout.
- **🌊 Multi-Waveform Oscillator & Pitch Shift:** Switch instantaneously between **Sine**, **Square**, **Sawtooth**, and **Triangle** waveforms and transpose across `±12` semitones.
- **🎚️ ADSR Envelope & Master Dynamics:** Shape note **Attack** (`0s`–`2s`), **Decay/Release** (`0s`–`3s`), and **Master Volume**, protected by a built-in `DynamicsCompressorNode` to prevent clipping.
- **🔁 Delay / Echo FX Unit:** Dedicated wet/dry routing bus with adjustable **Delay Time** (`0.05s`–`1.5s`), **Feedback** (`0%`–`90%`), and **Wet Mix** (`0%`–`100%`).
- **📈 Real-Time Canvas Oscilloscope:** Powered by `AnalyserNode` (`fftSize = 2048`) to render live time-domain waveforms at 60 FPS.
- **🔴 Built-In Audio Recorder:** Captures live synth output via `MediaStreamDestination` and `MediaRecorder`, automatically downloading recordings as `.webm` audio files.

---

### 📊 Languages Used

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

---

### 🛠️ Tech Stack & Tools

| Category | Technologies |
| :--- | :--- |
| **Core Markup & Audio Engine** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript_(ES6+)-F7DF1E?style=flat-square&logo=javascript&logoColor=black) Web Audio API (`OscillatorNode`, `DelayNode`, `DynamicsCompressorNode`, `AnalyserNode`) |
| **Recording & Graphics** | HTML5 `<canvas>` 2D API, `MediaRecorder` API |
| **Styling & Typography** | ![CSS3](https://img.shields.io/badge/CSS3_Grid_&_Variables-1572B6?style=flat-square&logo=css3&logoColor=white) Google Fonts (`Rajdhani`) |
| **Hosting** | ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white) |

---

### 🚀 Getting Started

#### Prerequisites
- Any modern web browser with Web Audio API support (Chrome, Edge, Firefox, Safari)

#### Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/mrx12dev/piano.git](https://github.com/mrx12dev/piano.git)
   cd piano
   ```

2. **Launch the synthesizer:**
   - Open `index.html` directly in your browser (or run via VS Code **Live Server**), click or press any key to initialize the audio engine, and start playing.

---

### 👤 Author

**Mohamed Kammou (MRX)**
- **GitHub:** [@mrx12dev](https://github.com/mrx12dev)
- **LinkedIn:** [Mohamed Kammou](https://www.linkedin.com/in/mohamedkammou/)
- **Email:** [mrxmk700@gmail.com](mailto:mrxmk700@gmail.com)
