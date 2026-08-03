<div align="center">
  
  # 🌌 iamGajanan  - 3D Particle & Bone Gestures Engine
  
  **Next-Generation Browser Interactive Experience**
  
  [![Three.js](https://img.shields.io/badge/Three.js-black?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
  [![MediaPipe](https://img.shields.io/badge/MediaPipe-00A67E?style=for-the-badge&logo=google&logoColor=white)](https://google.github.io/mediapipe/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
  
  *Control 15,000 real-time 3D particles with just your bare hands.*

</div>

---

## 🚀 The Vision

Welcome to the **Hand gesture 3D System**, a high-performance, cinematic web experiment that bridges the gap between human biomechanics and digital particle physics. By utilizing your webcam, this engine maps your skeletal hand joints in real-time and uses your gestures to manipulate a massive 3D particle swarm. 

No controllers. No keyboards. Just you, the void, and 15,000 mathematically tethered points of light.

## ⚡ Mind-Blowing Features

- 🖐 **Real-Time Hand Tracking:** Powered by Google's MediaPipe, the engine tracks 21 distinct 3D landmarks on your hand at 60 to 120 FPS.
- 🦴 **Skeletal Rendering:** Watch a glowing, cyberpunk-inspired wireframe of your hand skeleton interact with the 3D space.
- 🌌 **Massive Particle System:** A highly optimized WebGL particle system using `THREE.PointsMaterial` and additive blending to render 15,000 individual nodes.
- 🪄 **Dynamic Gesture Recognition:**
  - **Show Fingers (1-5):** The particle swarm intelligently morphs to spell out dynamic messages (*"Hello", "iamGajanan", "HTML, CSS, JS",* etc.).
  - **Fist Gesture:** Triggers a massive kinetic repulsion wave. Particles scatter away from your hand and ignite into a blazing gold color.
  - **Idle State:** Particles drift organically in a zero-gravity idle loop when no hand is detected.
- 🖥️ **Glassmorphism UI:** Minimalist overlay built with Tailwind CSS, featuring real-time system status and gesture readouts.

## 🎮 How to Experience It

This is a zero-install, purely client-side experience. 

1. Simply open the `3deffect.html` file in any modern web browser (Chrome, Edge, Firefox, Safari).
2. Allow **Camera Access** when prompted by the browser. *(Processing happens 100% locally on your machine—no video is sent to the cloud).*
3. Wait for the `RECONNECT...` sequence to initialize the AI models.
4. **Hold up your hand** to the camera and start casting computational magic.

### 🖖 Gesture Controls
| Gesture | Effect on Particles | UI Status Readout |
|---|---|---|
| **0 Fingers (Fist)** | Kinetic radius explosion, turns gold | `WTF......!` |
| **1-5 Fingers** | Forms encoded typography | `[X] iamGajanan !` |
| **No Hand** | Ambient idle drifting | `ツ ...` |

## 🧠 Technology Stack

This project was forged using pure, unapologetic vanilla code and industry-leading CDN libraries:

- **Graphics:** [Three.js](https://threejs.org/) for WebGL rendering, camera perspective, and vector mathematics.
- **AI/ML:** [@mediapipe/hands](https://google.github.io/mediapipe/solutions/hands) for lightweight browser-based skeletal pose estimation.
- **Frontend Logic:** Native JavaScript (ES6+), leveraging canvas 2D contexts to procedurally generate textual coordinates for the particles.
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) for rapid, utility-driven UI glass overlays.

## ⚠️ Notes for Developers

The codebase heavily leverages `THREE.BufferGeometry` and single-array Float32 updates over the CPU-GPU bridge every frame to ensure the framerate stays silky smooth while calculating 45,000 coordinate changes (15,000 particles * X,Y,Z).

If you want to customize the text the particles form, simply edit the `messages` array in the script:
```javascript
const messages = [
    "Hello",       
    "iamGajanan", 
    "I dont regrets !",      
    "HTML, CSS, JS",  
    "Gen AI- CLAUDE AI"     
];
```

## 📜 License

Created strictly for blowing minds. Feel free to fork, hack, and evolve.
