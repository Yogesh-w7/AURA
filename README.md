&#x20;\<div align="center">

\<a href="[https://github.com/Yogesh-w7/AORA](https://github.com/Yogesh-w7/AORA)">   \<img src="[https://res.cloudinary.com/dyelgucps/image/upload/w_440,f_auto,q_auto/v1797928981/Gemini_Generated_Image_ywq3na.png](https://res.cloudinary.com/dyelgucps/image/upload/w_440,f_auto,q_auto/v1797928981/Gemini_Generated_Image_ywq3na.png)" alt="AURA Logo" width="190" /> \</a>

# AURA

### AI Healthcare Assistant with Interactive 3D Avatar

**Making healthcare education more conversational, accessible and interactive.**

\<p>
&#x20; \<strong>Conversational AI\</strong> \&nbsp;•\&nbsp;
&#x20; \<strong>Multilingual Voice\</strong> \&nbsp;•\&nbsp;
&#x20; \<strong>Phoneme-Based Lip-Sync\</strong> \&nbsp;•\&nbsp;
&#x20; \<strong>3D Interaction\</strong>
\</p>

\<p>
&#x20; \<a href="[https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4](https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4)">
&#x20;   \<img src="[https://img.shields.io/badge/▶\_REAL_APPLICATION-0284C7?style=for-the-badge](https://img.shields.io/badge/▶_REAL_APPLICATION-0284C7?style=for-the-badge)" alt="Real Application Demo" />
&#x20; \</a>
&#x20; \<a href="[https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4](https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4)">
&#x20;   \<img src="[https://img.shields.io/badge/✦\_PRODUCT_SHOWCASE-6D28D9?style=for-the-badge](https://img.shields.io/badge/✦_PRODUCT_SHOWCASE-6D28D9?style=for-the-badge)" alt="Product Showcase" />
&#x20; \</a>
&#x20; \<a href="#-getting-started">
&#x20;   \<img src="[https://img.shields.io/badge/LOCAL_SETUP-059669?style=for-the-badge](https://img.shields.io/badge/LOCAL_SETUP-059669?style=for-the-badge)" alt="Setup" />
&#x20; \</a>
\</p>

\<p>
&#x20; \<img src="[https://img.shields.io/github/repo-size/Yogesh-w7/AORA?style=flat-square&color=334155](https://img.shields.io/github/repo-size/Yogesh-w7/AORA?style=flat-square\&color=334155)" />
&#x20; \<img src="[https://img.shields.io/github/last-commit/Yogesh-w7/AORA?style=flat-square&color=0284C7](https://img.shields.io/github/last-commit/Yogesh-w7/AORA?style=flat-square\&color=0284C7)" />
&#x20; \<img src="[https://img.shields.io/badge/English-Hindi-Hinglish-D97706?style=flat-square](https://img.shields.io/badge/English-Hindi-Hinglish-D97706?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Healthcare_Education-Experimental-0F766E?style=flat-square](https://img.shields.io/badge/Healthcare_Education-Experimental-0F766E?style=flat-square)" />
\</p>

\<br/>

\<a href="[https://res.cloudinary.com/dyelgucps/image/upload/v1797849234/Screenshot_2026-03-22_101419_j56n2s.png](https://res.cloudinary.com/dyelgucps/image/upload/v1797849234/Screenshot_2026-03-22_101419_j56n2s.png)">   \<img src="[https://res.cloudinary.com/dyelgucps/image/upload/w_1100,f_auto,q_auto/v1797849234/Screenshot_2026-03-22_101419_j56n2s.png](https://res.cloudinary.com/dyelgucps/image/upload/w_1100,f_auto,q_auto/v1797849234/Screenshot_2026-03-22_101419_j56n2s.png)" alt="AURA Application Interface" width="94%" /> \</a>

\<p>\<sub>\<b>THE AURA EXPERIENCE\</b> — Interactive 3D avatar, AI-powered conversations and synchronized speech animation.\</sub>\</p>

\</div>

---

## ✦ Table of Contents

- [Overview](#-overview)
- [Demonstrations](#-demonstrations)
- [Core Features](#-core-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Speech & Avatar Pipeline](#-speech--avatar-pipeline)
- [API Reference](#-api-reference)
- [Performance Benchmarks](#-performance-benchmarks)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Limitations & Future Scope](#-limitations--future-scope)
- [Medical Disclaimer](#-medical-disclaimer)

---

## ✦ Overview

**AURA (AI Healthcare Assistant)** is a full-stack conversational application that explores how artificial intelligence, speech technologies and interactive 3D interfaces can make healthcare education more accessible.

Unlike conventional text-based chatbots, AURA presents AI-generated responses through an interactive 3D avatar that speaks using synthesized audio and synchronized mouth animations.

The application combines three major systems:

| Layer                           | Responsibility                                                                                          |
| :------------------------------ | :------------------------------------------------------------------------------------------------------ |
| **Conversational Intelligence** | Processes general and healthcare-related queries using language models and a dedicated medical service. |
| **Speech Generation**           | Converts generated responses into multilingual audio using gTTS and Kokoro fallback.                    |
| **Interactive Visualization**   | Displays the conversation through a Three.js avatar with phoneme-based lip synchronization.             |

### How AURA works

1. A user submits a conversational query or medical-related image.
2. The Node.js backend routes the request to the appropriate AI service.
3. The response is processed and divided into avatar-compatible messages.
4. A text-to-speech engine generates corresponding audio.
5. FFmpeg prepares the audio for playback.
6. Rhubarb Lip Sync generates timed mouth-cue data.
7. The React frontend plays the audio and animates the 3D avatar.

### Supported languages

- 🇬🇧 English
- 🇮🇳 Hindi
- 💬 Hinglish

> [!IMPORTANT]
> AURA is an experimental healthcare education application, not a clinically validated medical system. It does not replace professional diagnosis or treatment.

---

## ✦ Demonstrations

Two demonstrations are available: an actual application recording and a separate AI-generated product presentation.

\<table>
\<tr>
\<td width="50%" align="center">

### Real Application Demo

\<a href="[https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4](https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4)">
\<img src="[https://res.cloudinary.com/dyelgucps/video/upload/so_2,w_600,f_jpg,q_auto/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4](https://res.cloudinary.com/dyelgucps/video/upload/so_2,w_600,f_jpg,q_auto/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4)" width="100%" alt="Actual AURA application recording"/>
\</a>

**Actual software demonstration**

\<sub>Real interface, avatar interaction and application workflow.\</sub>

\<br/>\<br/>

\<a href="[https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4](https://res.cloudinary.com/dyelgucps/video/upload/v1797928118/Screen_Recording_2026-12-20_171125_24371f3e_t0-25.4_rsovdd.mp4)">
\<img src="[https://img.shields.io/badge/WATCH_REAL_DEMO-0284C7?style=for-the-badge](https://img.shields.io/badge/WATCH_REAL_DEMO-0284C7?style=for-the-badge)" />
\</a>

\</td>
\<td width="50%" align="center">

### Product Showcase

\<a href="[https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4](https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4)">
\<img src="[https://res.cloudinary.com/dyelgucps/video/upload/so_2,w_600,f_jpg,q_auto/v1797928440/aura_fja96a.mp4](https://res.cloudinary.com/dyelgucps/video/upload/so_2,w_600,f_jpg,q_auto/v1797928440/aura_fja96a.mp4)" width="100%" alt="AURA product showcase"/>
\</a>

**AI-generated concept presentation**

\<sub>Visual presentation of the product concept and capabilities.\</sub>

\<br/>\<br/>

\<a href="[https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4](https://res.cloudinary.com/dyelgucps/video/upload/v1797928440/aura_fja96a.mp4)">
\<img src="[https://img.shields.io/badge/WATCH_SHOWCASE-6D28D9?style=for-the-badge](https://img.shields.io/badge/WATCH_SHOWCASE-6D28D9?style=for-the-badge)" />
\</a>

\</td>
\</tr>
\</table>

---

## ✦ Core Features

\<table>
\<tr>
\<td width="50%" valign="top">

### \<img src="[https://img.shields.io/badge/01-AI-0284C7?style=flat-square](https://img.shields.io/badge/01-AI-0284C7?style=flat-square)"/> Conversational Intelligence

- Groq-hosted LLM integration.
- General and medical-mode routing.
- Response formatting for avatar playback.
- Primary and fallback model configuration.

\</td>
\<td width="50%" valign="top">

### \<img src="[https://img.shields.io/badge/02-3D-7C3AED?style=flat-square](https://img.shields.io/badge/02-3D-7C3AED?style=flat-square)"/> Interactive 3D Avatar

- Three.js rendering.
- React Three Fiber integration.
- Facial animation support.
- Synchronized speaking animations.

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### \<img src="[https://img.shields.io/badge/03-VOICE-D97706?style=flat-square](https://img.shields.io/badge/03-VOICE-D97706?style=flat-square)"/> Multilingual Speech

- English, Hindi and Hinglish workflows.
- gTTS speech generation.
- Kokoro fallback integration.
- Rule-based language identification.

\</td>
\<td width="50%" valign="top">

### \<img src="[https://img.shields.io/badge/04-LIP_SYNC-BE185D?style=flat-square](https://img.shields.io/badge/04-LIP_SYNC-BE185D?style=flat-square)"/> Phoneme-Based Animation

- Rhubarb Lip Sync integration.
- JSON-based mouth-cue generation.
- Timed phoneme animation.
- Audio and avatar synchronization.

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### \<img src="[https://img.shields.io/badge/05-MEDICAL-0F766E?style=flat-square](https://img.shields.io/badge/05-MEDICAL-0F766E?style=flat-square)"/> Medical Query Processing

- Dedicated Python FastAPI service.
- Medical-mode request routing.
- Medical-related image upload support.
- Healthcare education response handling.

\</td>
\<td width="50%" valign="top">

### \<img src="[https://img.shields.io/badge/06-SAFETY-DC2626?style=flat-square](https://img.shields.io/badge/06-SAFETY-DC2626?style=flat-square)"/> Safety-Oriented Design

- Non-diagnostic response instructions.
- Avoidance of unsupported medical claims.
- Restrictions on personalized medication dosages.
- Emergency guidance referencing India's 112 helpline.

\</td>
\</tr>
\</table>

---

## ✦ Technology Stack

\<table>
\<tr>
\<td width="24%">\<b>Frontend & 3D\</b>\</td>
\<td>
\<img src="[https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB](https://img.shields.io/badge/React-20232A?style=flat-square\&logo=react\&logoColor=61DAFB)"/>
\<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square\&logo=javascript\&logoColor=black)"/>
\<img src="[https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs](https://img.shields.io/badge/Three.js-000000?style=flat-square\&logo=threedotjs)"/>
\<img src="[https://img.shields.io/badge/React_Three_Fiber-20232A?style=flat-square](https://img.shields.io/badge/React_Three_Fiber-20232A?style=flat-square)"/>
\</td>
\</tr>
\<tr>
\<td>\<b>Backend\</b>\</td>
\<td>
\<img src="[https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-339933?style=flat-square\&logo=nodedotjs\&logoColor=white)"/>
\<img src="[https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express](https://img.shields.io/badge/Express.js-000000?style=flat-square\&logo=express)"/>
\<img src="[https://img.shields.io/badge/Multer-CA8A04?style=flat-square](https://img.shields.io/badge/Multer-CA8A04?style=flat-square)"/>
\</td>
\</tr>
\<tr>
\<td>\<b>Medical Service\</b>\</td>
\<td>
\<img src="[https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white)"/>
\<img src="[https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=flat-square\&logo=fastapi\&logoColor=white)"/>
\<img src="[https://img.shields.io/badge/Uvicorn-374151?style=flat-square](https://img.shields.io/badge/Uvicorn-374151?style=flat-square)"/>
\</td>
\</tr>
\<tr>
\<td>\<b>Language Models\</b>\</td>
\<td>
\<img src="[https://img.shields.io/badge/Groq_API-F55036?style=flat-square](https://img.shields.io/badge/Groq_API-F55036?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/Llama_3.1-0467DF?style=flat-square](https://img.shields.io/badge/Llama_3.1-0467DF?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/Mixtral-6D28D9?style=flat-square](https://img.shields.io/badge/Mixtral-6D28D9?style=flat-square)"/>
\</td>
\</tr>
\<tr>
\<td>\<b>Speech & Audio\</b>\</td>
\<td>
\<img src="[https://img.shields.io/badge/gTTS-2563EB?style=flat-square](https://img.shields.io/badge/gTTS-2563EB?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/Kokoro_TTS-7C3AED?style=flat-square](https://img.shields.io/badge/Kokoro_TTS-7C3AED?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square\&logo=ffmpeg)"/>
\<img src="[https://img.shields.io/badge/Rhubarb_Lip_Sync-BE185D?style=flat-square](https://img.shields.io/badge/Rhubarb_Lip_Sync-BE185D?style=flat-square)"/>
\</td>
\</tr>
\<tr>
\<td>\<b>Communication\</b>\</td>
\<td>
\<img src="[https://img.shields.io/badge/REST_API-334155?style=flat-square](https://img.shields.io/badge/REST_API-334155?style=flat-square)"/>
\<img src="[https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square\&logo=axios)"/>
\</td>
\</tr>
\</table>

\<details>
\<summary>\<b>Configured LLM Models\</b>\</summary>

| Role     | Model                  |
| :------- | :--------------------- |
| Primary  | `llama-3.1-8b-instant` |
| Fallback | `mixtral-8x7b-32768`   |

\<sub>These are configured model identifiers in the backend source. Availability depends on the provider's current model catalogue and account access.\</sub>

\</details>

---

## ✦ System Architecture

AURA follows a modular architecture that separates frontend rendering, conversational processing, medical request handling and audio generation.

```mermaid
flowchart TD
    A["User Input<br/>Text / Image"] --> B["React Frontend"]
    B --> C["Three.js / React Three Fiber"]
    B --> D["Node.js Express Backend"]

    D -->|"General Chat"| E["Groq LLM API"]
    D -->|"Medical Mode"| F["Python FastAPI Service"]

    F --> G["Medical Response Processing"]
    E --> H["Response Formatting"]
    G --> H

    H --> I["Text-to-Speech"]
    I --> J["gTTS Primary"]
    I -.-> K["Kokoro Fallback"]

    J --> L["FFmpeg Processing"]
    K --> L

    L --> M["Rhubarb Lip Sync"]
    M --> N["Audio + Mouth-Cue JSON"]

    N --> B
    B --> C
```

### Request Lifecycle

| Step | Process                                                      |
| :--: | :----------------------------------------------------------- |
|  01  | User submits a query or medical-related image.               |
|  02  | Express backend receives and routes the request.             |
|  03  | Groq or FastAPI processes the request according to its mode. |
|  04  | The response is formatted into avatar-compatible messages.   |
|  05  | gTTS generates speech, with Kokoro configured as fallback.   |
|  06  | FFmpeg prepares the generated audio.                         |
|  07  | Rhubarb generates timed mouth-cue JSON.                      |
|  08  | Frontend receives the response and animates the avatar.      |

\<details>
\<summary>\<b>Multilingual Detection Details\</b>\</summary>

| Language | Detection Method                         |
| :------- | :--------------------------------------- |
| English  | Baseline language rules                  |
| Hindi    | Devanagari Unicode character detection   |
| Hinglish | Predefined romanized Hindi word matching |

**Important:** Language detection is heuristic-based, not powered by a dedicated language-classification model.

\</details>

---

## ✦ Speech & Avatar Pipeline

One of AURA's central engineering components is the integration of speech synthesis with automated facial animation.

```mermaid
flowchart LR
    A["Generated Text"] --> B["Language Detection"]
    B --> C["gTTS"]
    C -.->|"Fallback"| D["Kokoro"]
    C --> E["FFmpeg"]
    D --> E
    E --> F["Rhubarb Lip Sync"]
    F --> G["Mouth-Cue JSON"]
    E --> H["Audio Output"]
    G --> I["3D Avatar"]
    H --> I
```

| Component          | Responsibility                                                |
| :----------------- | :------------------------------------------------------------ |
| Language Detection | Identifies English, Hindi and Hinglish using heuristic rules. |
| gTTS               | Primary text-to-speech provider.                              |
| Kokoro             | Configured secondary TTS provider.                            |
| FFmpeg             | Audio conversion, preparation and processing.                 |
| Rhubarb            | Generates timed mouth-cue data from audio.                    |
| Three.js           | Renders the animated 3D character.                            |

---

## ✦ API Reference

The Node.js Express backend exposes the following endpoints.

| Method | Endpoint            | Description                                 |
| :----- | :------------------ | :------------------------------------------ |
| `GET`  | `/`                 | Backend status                              |
| `GET`  | `/health`           | Backend and dependency health information   |
| `GET`  | `/voices`           | Available voice information when configured |
| `POST` | `/chat`             | Main conversational endpoint                |
| `POST` | `/api/medical/chat` | Medical API proxy                           |

\<details>
\<summary>\<b>Example: Chat Request\</b>\</summary>

**POST** `/chat`

```json
{
  "message": "What is dehydration?",
  "medical": true
}
```

\</details>

\<details>
\<summary>\<b>Example: Response Structure\</b>\</summary>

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

\<sub>Illustrative response structure based on the documented response fields; exact payloads may vary by request.\</sub>

\</details>

### Image Upload

- Content type: `multipart/form-data`
- Maximum configured image size: **5 MB**
- Upload handling: Multer
- Processing destination: Python FastAPI medical service

---

## ✦ Performance Benchmarks

AURA was evaluated through local backend testing on a **Windows 11 development environment**.

The following results represent separate test scenarios, not production benchmarks.

### Performance Summary

| Test                       | Requests | Success Rate | Average Time |
| :------------------------- | :------: | :----------: | :----------: |
| Python Response Generation |     4    |     100%     |   **2.37s**  |
| Sequential End-to-End      |     5    |     100%     |  **36.61s**  |
| 30-Request Stability Test  |    30    |      70%     | **15.49s**\* |

\<sub>\*Average calculated across successful requests only (21/30).\</sub>

### 01. Python Response Generation

\<details>
\<summary>\<b>View detailed results\</b>\</summary>

| Metric     | Result |
| :--------- | -----: |
| Requests   |      4 |
| Successful |      4 |
| Average    |  2.37s |
| Minimum    |  1.77s |
| Maximum    |  2.81s |

\</details>

### 02. End-to-End Pipeline

\<details>
\<summary>\<b>View detailed results\</b>\</summary>

| Request | Messages | Audio | Lip-Sync |   Time |
| :-----: | -------: | ----: | -------: | -----: |
|    1    |        6 |     6 |        6 | 35.13s |
|    2    |        6 |     6 |        6 | 45.71s |
|    3    |        6 |     6 |        6 | 40.19s |
|    4    |        5 |     5 |        5 | 31.69s |
|    5    |        6 |     6 |        6 | 30.31s |

**Results:**

- Successful requests: 5/5
- Total messages: 29
- Audio generated: 29/29
- Lip-sync generated: 29/29
- Average request time: 36.61 seconds

\</details>

### 03. Thirty-Request Stability Test

\<details>
\<summary>\<b>View detailed results\</b>\</summary>

| Metric                          | Result |
| :------------------------------ | -----: |
| Total Requests                  |     30 |
| Successful                      |     21 |
| Failed                          |      9 |
| Success Rate                    |    70% |
| Average Successful Request Time | 15.49s |
| Median (p50)                    | 10.60s |
| Observed p95                    | 36.26s |

**Engineering observation:** The backend became unreachable during testing after initial successful requests. This highlights the need for improved request lifecycle management, resource cleanup and bounded processing queues.

\</details>

> [!NOTE]
> These are local development measurements. They do not establish production scalability, concurrent-user capacity or guaranteed response times.

---

## ✦ Project Structure

```text
AORA/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   └── components/
│   └── package.json
│
├── backend/
│   ├── audios/
│   ├── index.js
│   └── package.json
│
├── medical-backend/
│   ├── medical_api.py
│   └── requirements.txt
│
├── screenshots/
│
├── .gitignore
└── README.md
```

\<sub>Illustrative structure. Actual repository contents and filenames may differ.\</sub>

---

## ✦ Getting Started

AURA is currently configured as a local development application.

### Prerequisites

- Node.js and npm
- Python
- FFmpeg
- Rhubarb Lip Sync
- Git
- Groq API key

### 1. Clone Repository

```bash
git clone https://github.com/Yogesh-w7/AORA.git
cd AORA
```

### 2. Start Frontend

```bash
cd frontend
npm install
npm run dev
```

### 3. Configure Backend

Open another terminal:

```bash
cd AORA/backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=3000

GROQ_API_KEY=your_groq_api_key

PRIMARY_MODEL=llama-3.1-8b-instant
FALLBACK_MODEL=mixtral-8x7b-32768

MEDICAL_API_URL=http://127.0.0.1:8001

KOKORO_PY_URL=http://127.0.0.1:5002/tts

FFMPEG_PATH=ffmpeg
RHUBARB_PATH=rhubarb
```

Start the backend:

```bash
node index.js
```

### 4. Start Medical Backend

Open another terminal:

```bash
cd AORA/medical-backend
pip install -r requirements.txt
```

Start FastAPI:

```bash
python -m uvicorn medical_api:app --host 127.0.0.1 --port 8001
```

### 5. Optional Kokoro Service

If using Kokoro as the fallback provider, start its separate service at:

```text
http://127.0.0.1:5002/tts
```

### 6. Verify Backend

Open:

```text
http://localhost:3000/health
```

This endpoint reports backend and configured dependency health information.

\<details>
\<summary>\<b>Environment Variable Reference\</b>\</summary>

| Variable              | Description                   |
| :-------------------- | :---------------------------- |
| `PORT`                | Backend port                  |
| `GROQ_API_KEY`        | Groq API authentication       |
| `PRIMARY_MODEL`       | Primary LLM                   |
| `FALLBACK_MODEL`      | Fallback LLM                  |
| `MEDICAL_API_URL`     | FastAPI service URL           |
| `MEDICAL_API_TIMEOUT` | Medical service timeout       |
| `KOKORO_PY_URL`       | Kokoro service endpoint       |
| `KOKORO_TIMEOUT`      | Kokoro timeout                |
| `KOKORO_EN_VOICE`     | English voice configuration   |
| `KOKORO_HI_VOICE`     | Hindi voice configuration     |
| `FFMPEG_PATH`         | FFmpeg executable path        |
| `RHUBARB_PATH`        | Rhubarb executable path       |
| `TTS_CONCURRENCY`     | TTS processing concurrency    |
| `KOKORO_CONCURRENCY`  | Kokoro processing concurrency |

> Never commit `.env` files, API keys or credentials to GitHub.

\</details>

---

## ✦ Limitations & Future Scope

AURA demonstrates the integration of several AI and multimedia technologies, but there are areas that require further engineering.

### Current Limitations

- Backend stability requires improvement under repeated requests.
- Audio synthesis and lip-sync processing increase total response time.
- Hinglish detection relies on predefined word matching.
- Medical image processing depends on the connected FastAPI service.
- Public production deployment and concurrent-user testing have not been completed.
- Healthcare responses are not clinically validated.

### Development Roadmap

- [ ] Improve backend stability and request lifecycle management.
- [ ] Introduce bounded worker queues for audio processing.
- [ ] Optimize TTS and lip-sync generation latency.
- [ ] Implement sentence-level audio streaming using SSE or WebSockets.
- [ ] Upgrade heuristic language detection to an ML-based classifier.
- [ ] Add automated API and integration tests.
- [ ] Improve logging, error handling and monitoring.
- [ ] Explore lightweight deployment options for individual services.

---

## ✦ Medical Disclaimer

AURA is an experimental healthcare education project developed for learning and demonstration purposes.

- It is not a medical device or clinically validated diagnostic system.
- It does not replace a qualified healthcare professional.
- AI-generated responses may be incomplete or inaccurate.
- Do not use its responses as a substitute for professional diagnosis, prescriptions or treatment.

**For medical emergencies in India, contact emergency services at 112.**

---

\<div align="center">

## Built with curiosity. Designed for interaction.

**Yogesh Waghmare**

\<sub>Computer Science Engineering Graduate · AI & Full-Stack Development\</sub>

\<br/>

\<a href="[https://github.com/Yogesh-w7](https://github.com/Yogesh-w7)">
\<img src="[https://img.shields.io/badge/GitHub-Yogesh--w7-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Yogesh--w7-181717?style=for-the-badge\&logo=github)" alt="GitHub"/>
\</a>

\<a href="[https://github.com/Yogesh-w7/AORA](https://github.com/Yogesh-w7/AORA)">
\<img src="[https://img.shields.io/badge/PROJECT-AORA-0284C7?style=for-the-badge&logo=github](https://img.shields.io/badge/PROJECT-AORA-0284C7?style=for-the-badge\&logo=github)" alt="Project Repository"/>
\</a>

\<br/>\<br/>

\<sub>Exploring the intersection of conversational AI, healthcare education, multilingual speech technology and interactive 3D experiences.\</sub>

\<br/>\<br/>

\<a href="#aura">↑ Back to Top\</a>

\</div>
