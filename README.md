# Neon Aura AR (HandConnect) 🌟👐

An advanced, browser-based Augmented Reality (AR) hand-tracking experience. Built entirely without frameworks, it uses Google's MediaPipe for real-time machine learning inference, translating your hand movements into stunning, interactive neon visuals.

🔗 **[Live Demo](https://akshat17tiwari.github.io/HandConnect/)**

## ✨ Features

- **Real-Time Hand Tracking:** Accurately tracks up to 2 hands and 42 distinct landmarks simultaneously with zero perceivable latency.
- **Cinematic Visuals:** Includes dynamic particle physics, lightning arcs connecting fingertips, an interactive matrix rain background, and intense neon blooming effects.
- **Gesture Recognition:** Identifies specific gestures like pinching (triggers a shockwave and zap sound) and dynamic hand spreading percentages.
- **Audio Reactivity:** Emits a continuous, dynamic hum generated via the Web Audio API that modulates its pitch and volume based on the physical distance between your hands.
- **Dynamic Themes:** Includes 5 distinct, smooth-shifting color palettes (Rainbow, Cyberpunk, Lava, Ocean, Galaxy).

## 🛠️ Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Machine Learning:** [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) (TFLite running via WebAssembly/WebGL)
- **Rendering:** HTML5 Canvas (2D API) with complex `globalCompositeOperation` blending modes.
- **Audio:** Native Web Audio API for synthesized, procedural sound effects.
- **Deployment:** GitHub Pages

## 🚀 Running Locally

No build tools or package managers are required! 

1. Clone the repository:
   ```bash
   git clone https://github.com/AkShat17Tiwari/HandConnect.git
   ```
2. Navigate to the project directory:
   ```bash
   cd HandConnect
   ```
3. Start a local server (required due to browser security policies for webcam access):
   ```bash
   python3 -m http.server 8080
   ```
4. Open `http://localhost:8080` in your browser.

## 👨‍💻 Developer

Developed by **[Akshat Tiwari](https://github.com/AkShat17Tiwari)**
