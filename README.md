<div align="center">
  <h1>✋ Hand Sign Detection with Real-Time Video Calling (ISL) 🎥</h1>
  <p><strong>A Real-Time Computer Vision & Communication Platform for Indian Sign Language (ISL)</strong></p>

  <p>
    <a href="https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform"><img src="https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python" alt="Language" /></a>
    <a href="https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform"><img src="https://img.shields.io/badge/Framework-TensorFlow%20%7C%20Keras-orange?style=for-the-badge&logo=tensorflow" alt="Framework" /></a>
    <a href="https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform"><img src="https://img.shields.io/badge/Video%20SDK-Agora%20AI-red?style=for-the-badge&logo=agora" alt="Video SDK" /></a>
  </p>
</div>

---

### 🌟 Breaking Communication Barriers!
Welcome to a world where technology bridges the gap! 🤝 This project introduces a real-time **Hand Sign Detection and Communication System** based on **Indian Sign Language (ISL)**, seamlessly integrated with a live video calling platform powered by **Agora AI SDK** and **MediaPipe**.

---

## 🔍 Overview & Problem Statement

For deaf and mute individuals, virtual communication is often difficult due to the lack of real-time translation tools on standard video calling platforms. 

This project solves this accessibility challenge by:
1. Capturing video streams via a standard webcam.
2. Normalizing hand landmark points using **MediaPipe**.
3. Classifying gestures using a trained Deep Learning model.
4. Converting classified gestures to **real-time text overlay** on the video call stream.

---

## ✨ Key Features
* 📷 **Real-Time Hand Tracking:** Employs Google MediaPipe for high-precision hand landmark mapping.
* 🧠 **Deep Learning Classifier:** Custom gesture classification model trained on ISL gestures (achieving **82% accuracy**).
* 📞 **Agora AI Video Integration:** Integrated directly into a custom video calling app.
* 🗣️ **Instant Translation:** Sign gestures are converted to text and displayed without latency.
* ♿ **Accessibility First:** Built to create inclusive web spaces for deaf and mute individuals.

---

## 🏗️ System Architecture

```
Webcam Stream ──> MediaPipe (Hand Detection) ──> TensorFlow/Keras Model (Classification)
                                                              │
                                                              ▼
                                               Agora WebRTC Video Call Overlay
```

---

## 🛠️ Tech Stack & Technologies Used

### 💻 Software & Packages
* **Languages:** Python
* **Libraries:** OpenCV, Google MediaPipe, NumPy, TensorFlow / Keras
* **WebRTC SDK:** Agora AI Video Calling SDK
* **Frontend/UI:** Streamlit / Tkinter (depending on app configuration)

### ⚙️ Hardware
* Standard PC/Laptop with a webcam.
* Active internet connection for Agora video server syncing.

---

## 🚀 Getting Started & Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/neharaj123346/Hand-sign-detection-integrated-with-Video-calling-platform.git
cd Hand-sign-detection-integrated-with-Video-calling-platform
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Agora AI Setup
* Create a free developer account on [Agora.io](https://www.agora.io).
* Create a project and fetch your **App ID** and **Temporary Token**.
* Configure the values inside `agora_call.py` (or your local config file):
  ```python
  APP_ID = "your_app_id"
  TOKEN = "your_token"
  CHANNEL_NAME = "isl_communication"
  ```

### 4️⃣ Run the Applications
* Run the gesture detection module:
  ```bash
  python detect.py
  ```
* Launch the integrated video calling system:
  ```bash
  python agora_call.py
  ```

---

## 🔮 Future Improvements
* 🔊 **Text-to-Speech Integration:** Add audio output to speak out the translated gestures.
* 📝 **Full Sentence Construction:** Implement NLP techniques to build grammatically correct sentences from sequence gestures.
* 📱 **Mobile App Development:** Port the application to Flutter/React Native for mobile devices.
* 🤖 **Edge Deployment:** Deploy on Raspberry Pi / NVIDIA Jetson for stand-alone portable setups.

---

## ✍️ Authors
* **Neha Raj** - Lead Developer & Computer Vision Engineer
* **Ashwin Suresh** - Project Collaborator & WebRTC Integrator

---

## 📜 License
This project is for academic and research purposes.

---

<div align="center">
  <h2>🤝 Connect with Me</h2>
  <p>Feel free to reach out for collaborations, queries, or just to say hi!</p>
  <a href="https://github.com/neharaj123346"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/neha-raj-528193286"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:neharaj03.rhythm@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
</div>
