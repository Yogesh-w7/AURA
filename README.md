<div align="center">

  <a href="https://github.com/Yogesh-w7/AORA">
    <img src="https://res.cloudinary.com/dyelgucps/image/upload/w_440,f_auto,q_auto/v1797928981/Gemini_Generated_Image_ywq3na.png" alt="AURA Logo" width="220" />
  </a>

  <h1>AURA — AI Healthcare Assistant with Interactive 3D Avatar</h1>

  <p>
    <strong>Conversational AI  ·  Multilingual Speech  ·  Phoneme-Based Lip-Sync  ·  Interactive 3D Avatar</strong>
  </p>

  <p>
    <a href="https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4">
      <img src="https://img.shields.io/badge/REAL_DEMO-Application_Recording-0284C7?style=for-the-badge" alt="Watch Real Application Recording" />
    </a>
    <a href="https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4">
      <img src="https://img.shields.io/badge/SHOWCASE-Product_Presentation-6D28D9?style=for-the-badge" alt="Watch Product Presentation" />
    </a>
    <a href="#quick-start">
      <img src="https://img.shields.io/badge/SETUP-Local_Installation-059669?style=for-the-badge" alt="Local Installation" />
    </a>
  </p>

  <p>
   <img src="https://img.shields.io/badge/Architecture-Full--Stack-2563EB?style=flat-square&logo=stackshare&logoColor=white" alt="Full Stack Architecture" />
   <img src="https://img.shields.io/badge/AI_Integration-Groq_LLM-7C3AED?style=flat-square" alt="AI Integration" />
   <img src="https://img.shields.io/badge/3D_Experience-Three.js-0F172A?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js 3D Experience" />
   <img src="https://img.shields.io/badge/Project_Status-Experimental-F59E0B?style=flat-square" alt="Experimental Project" />
  </p>

  <br />

  <p>
    <a href="#overview">Overview</a>  | 
    <a href="#video-demonstrations">Demos</a>  | 
    <a href="#technology-stack">Tech Stack</a>  | 
    <a href="#system-architecture">Architecture</a>  | 
    <a href="#api-reference">API</a>  | 
    <a href="#performance-benchmarks">Benchmarks</a>  | 
    <a href="#quick-start">Quick Start</a>  | 
    <a href="#engineering-roadmap">Roadmap</a>
  </p>

  <br />

  <a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797849234/Screenshot_2026-03-22_101419_j56n2s.png" title="Click to view full-resolution screenshot">
    <img src="https://res.cloudinary.com/dyelgucps/image/upload/w_900,f_auto,q_auto/v1797849234/Screenshot_2026-03-22_101419_j56n2s.png" alt="AURA Interactive 3D Interface" width="66%" />
  </a>

  <br />
  <sub><em>AURA — Interactive 3D healthcare interface featuring conversational AI, multilingual interaction, and synchronized avatar speech animation. (Click image for full resolution.)</em></sub>

</div>

---

## Overview

**AURA** is a full-stack AI healthcare education assistant that pairs conversational AI and medical query routing with multilingual text-to-speech and an interactive 3D avatar. Instead of returning plain chat bubbles, AURA speaks its responses through a 3D character driven by synchronized phoneme lip-sync cues across **English**, **Hindi**, and **Hinglish**.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Interactive 3D Avatar</strong><br />
      <sub>Real-time 3D character built with React, Three.js, and React Three Fiber, synchronized with facial expressions, animations, and phoneme mouth cues.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Dual-Mode Query Routing</strong><br />
      <sub>Node.js / Express gateway routes general conversations to Groq LLMs and medical-mode requests (plus image uploads) to a dedicated Python FastAPI service.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Multilingual Speech Pipeline</strong><br />
      <sub>Synthesizes speech with <code>gTTS</code> (primary) and <code>Kokoro</code> (fallback), processes audio through <code>FFmpeg</code>, and builds lip-sync timelines with <code>Rhubarb Lip Sync</code>.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Safety & Emergency Awareness</strong><br />
      <sub>Guided prompts avoid definitive diagnoses, unsupported claims, or personalized dosages, while surfacing India's emergency helpline (<strong>112</strong>).</sub>
    </td>
  </tr>
</table>

> [!WARNING]
> **Medical Disclaimer:** AURA is an experimental healthcare education project. It is **not clinically validated** and must not replace professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional for medical concerns. For emergencies in India, call **112**.

---

## Video Demonstrations

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4">
        <img src="https://res.cloudinary.com/dyelgucps/video/upload/so_2,w_600,f_jpg,q_auto/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4" alt="AURA Real Application Recording" width="100%" />
      </a>
      <br /><br />
      <strong>Real Application Screen Recording</strong><br />
      <sub>Live application interface, 3D avatar interaction, and conversational workflow.</sub>
      <br /><br />
      <a href="https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4">
        <img src="https://img.shields.io/badge/WATCH-Real_Application-0284C7?style=flat-square" alt="Watch Real Application" />
      </a>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4">
        <img src="https://res.cloudinary.com/dyelgucps/video/upload/so_2,w_600,f_jpg,q_auto/v1797928440/aura_fja96a.mp4" alt="AURA Product Presentation" width="100%" />
      </a>
      <br /><br />
      <strong>AI-Generated Product Presentation</strong><br />
      <sub>Concept showcase highlighting AURA's design and core capabilities.</sub>
      <br /><br />
      <a href="https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4">
        <img src="https://img.shields.io/badge/WATCH-Product_Showcase-6D28D9?style=flat-square" alt="Watch Product Showcase" />
      </a>
    </td>
  </tr>
</table>

---

## Technology Stack

## 🛠️ Technology Stack

<div align="center">

<p>
  <strong>Core Languages</strong><br />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" title="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" title="Python" />
</p>

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <strong>🎨 Frontend & 3D Experience</strong><br /><br />
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" title="React" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" title="JavaScript" />
      <br />
      <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" title="Three.js" />
      <img src="https://img.shields.io/badge/React_Three_Fiber-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React Three Fiber" title="React Three Fiber" />
    </td>
    <td align="center" width="50%" valign="top">
      <strong>⚙️ Backend & API Services</strong><br /><br />
      <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" title="Node.js" />
      <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" title="Express.js" />
      <br />
      <img src="https://img.shields.io/badge/Multer-8B5CF6?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Multer" title="Multer" />
      <img src="https://img.shields.io/badge/REST_API-475569?style=for-the-badge&logo=fastapi&logoColor=white" alt="REST API" title="REST API" />
      <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white" alt="Axios" title="Axios" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <strong>🧠 AI & Medical Processing</strong><br /><br />
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" title="Python" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" title="FastAPI" />
      <img src="https://img.shields.io/badge/Uvicorn-374151?style=for-the-badge&logo=gunicorn&logoColor=white" alt="Uvicorn" title="Uvicorn" />
      <br />
      <img src="https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge" alt="Groq API" title="Groq API" />
      <img src="https://img.shields.io/badge/Llama_3.1-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="Llama 3.1" title="Llama 3.1" />
      <img src="https://img.shields.io/badge/Mixtral-6D28D9?style=for-the-badge" alt="Mixtral" title="Mixtral" />
    </td>
    <td align="center" width="50%" valign="top">
      <strong>🎙️ Speech, Audio & Lip Synchronization</strong><br /><br />
      <img src="https://img.shields.io/badge/gTTS-2563EB?style=for-the-badge&logo=googletranslate&logoColor=white" alt="gTTS" title="gTTS" />
      <img src="https://img.shields.io/badge/Kokoro_TTS-6D28D9?style=for-the-badge&logo=python&logoColor=white" alt="Kokoro TTS" title="Kokoro TTS" />
      <br />
      <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg" title="FFmpeg" />
      <img src="https://img.shields.io/badge/Rhubarb_Lip_Sync-BE185D?style=for-the-badge" alt="Rhubarb Lip Sync" title="Rhubarb Lip Sync" />
    </td>
  </tr>
</table>

<p>
  <strong>Supported Interaction Languages</strong><br />
  <img src="https://img.shields.io/badge/English-1E293B?style=flat-square&logo=googletranslate&logoColor=38BDF8" alt="English" />
  <img src="https://img.shields.io/badge/हिन्दी_(Hindi)-1E293B?style=flat-square&logo=googletranslate&logoColor=F59E0B" alt="Hindi" />
  <img src="https://img.shields.io/badge/Hinglish-1E293B?style=flat-square&logo=googletranslate&logoColor=A78BFA" alt="Hinglish" />
</p>

</div>

> **Architecture Flow:** `React Frontend` → `Node.js / Express Gateway` → `Python / FastAPI Medical Service`, powered by `Groq LLM` inference and the `gTTS` / `Kokoro` + `FFmpeg` + `Rhubarb Lip Sync` speech pipeline.


<details>
<summary><strong>Configured Language Models</strong></summary>

| Role | Model ID |
| :--- | :--- |
| **Primary LLM** | `llama-3.1-8b-instant` |
| **Fallback LLM** | `mixtral-8x7b-32768` |

<sub><em>Availability depends on Groq's current model catalogue and account access.</em></sub>

</details>

---

## System Architecture

AURA separates the 3D client, Express gateway, medical microservice, and speech pipeline into a clean horizontal flow.

```mermaid
flowchart LR
    U["User<br/>Text / Image"] --> FE["React +<br/>3D Avatar"]
    FE --> GW["Node.js /<br/>Express Gateway"]

    GW -->|General| LLM["Groq LLM"]
    GW -->|Medical| MED["FastAPI<br/>Medical Service"]

    LLM --> TTS["TTS<br/>gTTS · Kokoro"]
    MED --> TTS

    TTS --> SYNC["FFmpeg +<br/>Rhubarb Lip Sync"]
    SYNC -.->|Audio + Mouth Cues| FE

    classDef client fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#F8FAFC
    classDef gateway fill:#1E293B,stroke:#94A3B8,stroke-width:1.5px,color:#F8FAFC
    classDef ai fill:#1E1B4B,stroke:#818CF8,stroke-width:1.5px,color:#F8FAFC
    classDef speech fill:#064E3B,stroke:#34D399,stroke-width:1.5px,color:#F8FAFC

    class U,FE client
    class GW gateway
    class LLM,MED ai
    class TTS,SYNC speech
```


<details>
<summary><strong>Explore step-by-step request lifecycle</strong></summary>

1. The user submits a text prompt or uploads an image in the React interface.
2. The Node.js Express backend validates and receives the request.
3. General queries call the Groq API directly; medical-mode queries proxy to the Python FastAPI service.
4. The returned response is segmented into avatar-compatible message blocks.
5. `gTTS` synthesizes speech audio (falling back to `Kokoro` on failure).
6. `FFmpeg` converts, normalizes, and merges audio chunks.
7. `Rhubarb Lip Sync` inspects the audio and produces JSON mouth-cue timelines (`A–H`, `X`).
8. The backend responds with text, base64 audio, facial expressions, animations, and lip-sync cues.
9. The frontend plays the audio and animates the 3D avatar in sync.

</details>

<details>
<summary><strong>Explore multilingual detection strategy</strong></summary>

| Language | Detection Approach |
| :--- | :--- |
| **English** | Latin-script text and baseline language rules |
| **Hindi** | Devanagari Unicode character detection |
| **Hinglish** | Rule-based matching of common romanized Hindi terms |

> [!NOTE]
> Language identification is currently heuristic rather than powered by a dedicated classifier. Heavily mixed-language inputs may occasionally be misclassified.

</details>

<details>
<summary><strong>Explore key capabilities matrix</strong></summary>

| Capability | Technical Implementation |
| :--- | :--- |
| **Conversational AI** | Groq-hosted language models for general conversation and healthcare education. |
| **Dual-Mode Query Routing** | Routes general queries to Groq via Node.js and medical-mode requests to Python FastAPI. |
| **Interactive 3D Avatar** | Real-time 3D character rendered with Three.js and React Three Fiber. |
| **Multilingual Support** | English, Hindi, and Hinglish via rule-based script and keyword heuristics. |
| **Text-to-Speech (TTS)** | `gTTS` as primary speech generator with `Kokoro` configured as fallback. |
| **Phoneme-Based Lip-Sync** | `Rhubarb Lip Sync` generates timed JSON mouth cues (`A–H`, `X`) from speech audio. |
| **Audio Processing** | `FFmpeg` handles WAV/MP3 conversion, normalization, chunk processing, and merging. |
| **Medical Image Upload** | `multipart/form-data` uploads up to **5 MB** via Multer, forwarded to FastAPI. |
| **Safety Guardrails** | Prompt instructions avoid definitive diagnoses, unsupported claims, and personalized dosages. |


</details>

---

## API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Backend status check |
| `GET` | `/health` | Health and dependency availability check for backend, medical API, and audio tools |
| `GET` | `/voices` | Returns configured voice options when available |
| `POST` | `/chat` | Primary conversational endpoint (JSON or `multipart/form-data` image upload up to 5 MB) |
| `POST` | `/api/medical/chat` | Direct proxy endpoint to the Python FastAPI medical service |

<details>
<summary><strong>Inspect example <code>POST /chat</code> request</strong></summary>

```json
{
  "message": "What is dehydration?",
  "medical": true
}
```

</details>

<details>
<summary><strong>Inspect example <code>POST /chat</code> response payload</strong></summary>

```json
{
  "text": "Example healthcare education response",
  "audio": "BASE64_ENCODED_AUDIO",
  "audio_mime": "audio/mpeg",
  "lipsync": {
    "mouthCues": []
  },
  "facialExpression": "smile",
  "animation": "Talking"
}
```

<sub><em>Illustrative representation of response fields, not a guaranteed complete payload.</em></sub>

</details>

<details>
<summary><strong>Inspect image upload configuration</strong></summary>

| Property | Configuration |
| :--- | :--- |
| Upload method | `multipart/form-data` |
| Middleware | Multer |
| Max image size | `5 MB` |
| Target service | Python FastAPI medical service |

</details>

---

## ✦ Performance Benchmarks

AURA was evaluated locally on a **Windows 11 development environment** across Python response generation, the full speech and lip-sync pipeline, and repeated-request stability.

<table>
  <tr>
    <td align="center" width="33%">
      <sub><strong>PYTHON RESPONSE</strong></sub>
      <h2><code>2.37s</code></h2>
      <sub>4 / 4 successful  ·  <strong>100%</strong></sub>
    </td>
    <td align="center" width="33%">
      <sub><strong>END-TO-END PIPELINE</strong></sub>
      <h2><code>36.61s</code></h2>
      <sub>5 / 5 successful  ·  <strong>100%</strong></sub>
    </td>
    <td align="center" width="33%">
      <sub><strong>REPEATED-REQUEST STABILITY</strong></sub>
      <h2><code>70%</code></h2>
      <sub>21 / 30 successful  ·  <strong>Needs Tuning</strong></sub>
    </td>
  </tr>
</table>

| Test Suite | Requests | Success Rate | Avg. Latency | Status |
| :--- | :---: | :---: | :---: | :--- |
| **Python Service Response Generation** | 4 | **100%** | `2.37s` | Passed |
| **Sequential End-to-End Pipeline** | 5 | **100%** | `36.61s` | Passed |
| **Repeated-Request Stability Test** | 30 | **70%** | `15.49s`* | Needs Improvement |

<sub><em>*Average calculated over the 21 successful requests only. All measurements reflect local development runs—not production-scale or concurrent-user capacity.</em></sub>

<br />

<details>
<summary><strong>1. Python Service Response Generation</strong>  <sub>(4 requests · 100% passed)</sub></summary>

<br />

| Metric | Result |
| :--- | :---: |
| Total requests | 4 |
| Successful requests | 4 |
| Average response time | `2.37s` |
| Minimum response time | `1.77s` |
| Maximum response time | `2.81s` |

</details>

<details>
<summary><strong>2. Sequential End-to-End Pipeline</strong>  <sub>(5 requests · 29/29 audio & lip-sync outputs)</sub></summary>

<br />

Measures the complete text-to-speech and Rhubarb lip-sync generation workflow.

| Request | Messages | Audio Outputs | Mouth-Cue Outputs | Time |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 6 | 6 | 6 | `35.13s` |
| 2 | 6 | 6 | 6 | `45.71s` |
| 3 | 6 | 6 | 6 | `40.19s` |
| 4 | 5 | 5 | 5 | `31.69s` |
| 5 | 6 | 6 | 6 | `30.31s` |
| **Total** | **29** | **29** | **29** | **—** |

- **Successful requests:** 5/5  ·  **Avg:** `36.61s`  ·  **Min:** `30.31s`  ·  **Max:** `45.71s`

</details>

<details>
<summary><strong>3. Repeated-Request Stability Test</strong>  <sub>(30 requests · 21 passed / 9 failed)</sub></summary>

<br />

| Metric | Result |
| :--- | :---: |
| Total requests | 30 |
| Successful / Failed | `21` / `9` (`70%`) |
| Average successful-request time | `15.49s` |
| Median latency (p50) | `10.60s` |
| Observed p95 latency | `36.26s` |

<sub><em>Latency percentiles should be interpreted using the successful-request sample if that was the calculation method.</em></sub>

**Observation:** The backend became unreachable during the test, and the remaining 9 requests failed. This exposed a backend stability limitation during repeated requests.

</details>

<br />

> [!IMPORTANT]
> **Engineering Takeaway:** Individual services and the full speech/lip-sync pipeline complete cleanly in local testing, while sustained repeated requests expose a backend stability bottleneck. Planned hardening covers request lifecycle management, subprocess cleanup, bounded processing queues, and automated stress testing.


## Project Structure

<details open>
<summary><strong>Toggle repository tree</strong></summary>

```text
AORA/
├── frontend/               # React + Three.js interactive 3D avatar app
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   └── components/
│   └── package.json
├── backend/                # Node.js / Express gateway & speech pipeline
│   ├── audios/
│   ├── index.js
│   └── package.json
├── medical-backend/        # Python FastAPI medical microservice
│   ├── medical_api.py
│   └── requirements.txt
├── screenshots/            # Application UI screenshots
├── .gitignore
└── README.md
```

</details>

---

## Quick Start

> **Prerequisites:** Node.js & npm · Python · FFmpeg · Rhubarb Lip Sync · Git · Groq API key

<details open>
<summary><strong>Step 1 — Clone the repository</strong></summary>

```bash
git clone [https://github.com/Yogesh-w7/AORA.git](https://github.com/Yogesh-w7/AORA.git)
cd AORA
```

</details>

<details>
<summary><strong>Step 2 — Start the frontend</strong></summary>

```bash
cd frontend
npm install
npm run dev
```

</details>

<details>
<summary><strong>Step 3 — Configure and start the Node.js backend</strong></summary>

Open a new terminal:

```bash
cd AORA/backend
npm install
```

Create `backend/.env`:

```env
PORT=3000
GROQ_API_KEY=your_groq_api_key

PRIMARY_MODEL=llama-3.1-8b-instant
FALLBACK_MODEL=mixtral-8x7b-32768

MEDICAL_API_URL=[http://127.0.0.1:8001](http://127.0.0.1:8001)
KOKORO_PY_URL=[http://127.0.0.1:5002/tts](http://127.0.0.1:5002/tts)

FFMPEG_PATH=ffmpeg
RHUBARB_PATH=rhubarb
```

Start the server:

```bash
node index.js
```

</details>

<details>
<summary><strong>Step 4 — Start the Python medical service</strong></summary>

Open another terminal:

```bash
cd AORA/medical-backend
pip install -r requirements.txt
python -m uvicorn medical_api:app --host 127.0.0.1 --port 8001
```

</details>

<details>
<summary><strong>Step 5 — Start Kokoro TTS (optional fallback)</strong></summary>

If using Kokoro as the secondary TTS provider, run its Python service separately so it listens on:

```text
[http://127.0.0.1:5002/tts](http://127.0.0.1:5002/tts)
```

</details>

<details>
<summary><strong>Step 6 — Verify service health</strong></summary>

Open `http://localhost:3000/health` in your browser to confirm backend status, connected services, and audio tool availability.

</details>



---

## Engineering Roadmap

- [ ] **Backend Stability:** Harden request lifecycle management, error handling, and subprocess cleanup.
- [ ] **Latency Reduction:** Optimize TTS and Rhubarb lip-sync processing time per turn.
- [ ] **Audio Streaming:** Stream sentence-level audio using SSE or WebSockets.
- [ ] **Worker Queues:** Add bounded queues for audio and lip-sync subprocess execution.
- [ ] **Language Classification:** Replace heuristic Hinglish detection with a lightweight ML classifier.
- [ ] **Automated Testing:** Add API, integration, and regression test suites.
- [ ] **Production Deployment:** Containerize and deploy frontend and backend microservices.
- [ ] **Observability:** Introduce structured logging and service-level monitoring.

---

<details>
<summary><strong>Known Limitations</strong></summary>

- Backend stability under sustained load still needs optimization (see [30-Request Stability Test](#performance-benchmarks)).
- Speech synthesis and lip-sync generation significantly add to end-to-end latency.
- Rule-based Hinglish detection may misclassify complex code-switched input.
- Image analysis depends on the connected Python medical service being online.
- Not yet deployed as a public production service or validated for concurrent traffic.
- AI-generated healthcare responses are educational only and **not clinically validated**.

</details>

<p align="right"><sub><a href="#aura--ai-healthcare-assistant-with-interactive-3d-avatar">Back to top ↑</a></sub></p>

---

<div align="center">

  <h3>Author</h3>

  <p>
    <strong>Yogesh Waghmare</strong><br />
    <sub>Computer Science Engineering Graduate  ·  AI & Full-Stack Development</sub>
  </p>

  <p>
    <a href="https://github.com/Yogesh-w7">
      <img src="https://img.shields.io/badge/GitHub-Yogesh--w7-181717?style=for-the-badge&logo=github" alt="GitHub Profile" />
    </a>
    <a href="https://github.com/Yogesh-w7/AORA">
      <img src="https://img.shields.io/badge/Repository-AORA-0284C7?style=for-the-badge&logo=github" alt="AURA Repository" />
    </a>
  </p>

  <br />
  <sub>Built to explore conversational AI, healthcare education, multilingual speech pipelines, and interactive 3D interfaces.</sub>

</div>
