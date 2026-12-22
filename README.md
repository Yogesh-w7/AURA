<div align="center">

  <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797928981/Gemini_Generated_Image_ywq3na.png" alt="AURA Logo" width="220" />

  <h1>AURA — AI Healthcare Assistant with Interactive 3D Avatar</h1>

  <p>
    <strong>Conversational AI · Multilingual Speech · Real-Time Lip-Sync · Interactive 3D Avatar</strong>
  </p>

  <p>
    <a href="#-live-demonstrations"><img src="https://img.shields.io/badge/Watch-Demo%20Videos-00D8FF?style=for-the-badge&logo=video&logoColor=black" alt="Watch Demo Videos" /></a>
    <a href="#-system-architecture"><img src="https://img.shields.io/badge/Architecture-Full--Stack%20AI-0A192F?style=for-the-badge&logo=diagramsdotnet&logoColor=00D8FF" alt="Architecture" /></a>
    <a href="#-local-setup--installation"><img src="https://img.shields.io/badge/Setup-Quick%20Start-10B981?style=for-the-badge&logo=rocket&logoColor=white" alt="Quick Start" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Frontend-React%20%7C%20Three.js%20%7C%20R3F-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Medical%20API-Python%20%7C%20FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/LLM-Groq%20API-F55036?style=flat-square" alt="Groq API" />
    <img src="https://img.shields.io/badge/Audio%20%26%20Sync-gTTS%20%7C%20Kokoro%20%7C%20Rhubarb-8B5CF6?style=flat-square" alt="Audio" />
  </p>

</div>

---

## 📖 Overview

**AURA** is a full-stack AI healthcare education assistant that pairs conversational language models with a real-time, voice-enabled **3D avatar**. Rather than presenting health information as plain text, AURA processes queries across English, Hindi, and Hinglish, synthesizes natural speech, generates phoneme-accurate mouth cues, and animates a 3D companion directly in the browser.

> **Disclaimer:** AURA is an experimental healthcare education project. It does not provide medical diagnoses, prescriptions, or clinical advice. In an emergency in India, call **112** immediately.

---

## 🎬 Live Demonstrations

Explore both the real application screen recording and the AI-generated presentation showcase below:

| 🎥 Real Application Screen Recording | ✨ AI Presentation Showcase |
| :---: | :---: |
| <video src="https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4" controls width="100%"></video> | <video src="https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4" controls width="100%"></video> |
| **[▶ Open Screen Recording in Browser](https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4)**<br><sub>Actual UI, multilingual chat, and real-time 3D lip-sync</sub> | **[▶ Open Presentation Video in Browser](https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4)**<br><sub>Product overview and visual walkthrough</sub> |

---

## ✨ Key Capabilities

- **🧠 Dual-Mode AI Conversations:** Routes general wellness chats through **Groq LLM APIs** (`Llama 3.1 8B Instant` / `Mixtral 8x7B`) and specialized health queries through a dedicated **Python FastAPI Medical Service**.
- **🧍 Interactive 3D Avatar:** Built with **Three.js** and **React Three Fiber**, complete with dynamic facial expressions, camera controls, and idle/speaking animations.
- **🌐 Multilingual Support (EN / HI / Hinglish):** Heuristic script and keyword detection automatically selects matching voice profiles for English, Devanagari Hindi, and Hinglish.
- **🗣️ Resilient Text-to-Speech Pipeline:** Synthesizes audio via **gTTS** with automatic failover to **Kokoro TTS**, normalized and merged with **FFmpeg**.
- **👄 Automated Phoneme Lip-Sync:** Processes generated audio with **Rhubarb Lip Sync** to output frame-accurate JSON mouth cues for the 3D avatar.
- **🖼️ Medical Image Upload:** Accepts multipart image uploads (up to **5 MB**) via Multer and forwards them to the FastAPI medical pipeline.
- **🛡️ Safety & Emergency Guardrails:** Enforces educational framing without clinical diagnoses and directs users to India's **112** emergency helpline when urgent symptoms appear.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[👤 User Input: Text / Voice / Image] --> B[⚛️ React + R3F Frontend]
    B <--> C[🧍 Interactive 3D Avatar]
    B -->|REST / Multipart| D[🟢 Node.js Express Backend]

    D -->|General Chat| E[⚡ Groq LLM API]
    D -->|Medical Mode| F[🐍 Python FastAPI Medical Service]

    E --> G[📦 Avatar Message Formatter]
    F --> G

    G --> H[🔊 TTS Engine: gTTS]
    H -.->|Fallback| I[🎙️ Kokoro TTS]

    H --> J[🎛️ FFmpeg Audio Normalization]
    I --> J

    J --> K[👄 Rhubarb Lip Sync]
    K --> L[📤 JSON Payload: Text + Base64 Audio + Mouth Cues]
    L --> B
