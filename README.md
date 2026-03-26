## 🌌 Hand Tracking Galaxy – Interactive Web Experience
**Hand Tracking Galaxy** is an interactive web-based visualization that combines **computer vision** and **3D graphics** to create a dynamic galaxy controlled by hand movements. Using a webcam, the system detects the user’s hand and allows them to guide and interact with thousands of animated stars in real time.

The project uses **Three.js** to render a 3D galaxy made of thousands of particles, creating a visually appealing spiral galaxy effect. It also integrates **MediaPipe** hand tracking to detect and track the position of the user’s hand through the webcam.

When the user moves their hand, the detected hand position is mapped to the 3D scene, causing the galaxy to smoothly follow the motion. This creates the illusion that the user is **controlling a floating galaxy with their hand**.

### ✨ Key Features

* Real-time **hand tracking via webcam**
* Interactive **3D galaxy visualization**
* Smooth motion using **lerp-based animation**
* Dynamic particle colors forming a spiral galaxy
* Responsive canvas that adapts to screen size
* Fully browser-based — **no installation required**

### 🛠 Technologies Used

* **HTML5**
* **JavaScript**
* **Three.js** for 3D rendering
* **MediaPipe** for hand detection
* **WebGL** for GPU-accelerated graphics

### 🎮 How It Works

1. The browser activates the user’s webcam.
2. **MediaPipe** detects the hand landmarks in real time.
3. The position of a hand joint is mapped to coordinates in the 3D scene.
4. The galaxy smoothly moves and rotates based on the detected hand movement.

### 🚀 Result

The final result is a **cosmic interactive experience** where users can move their hands to control and explore a glowing galaxy made of thousands of animated particles.

---
----
