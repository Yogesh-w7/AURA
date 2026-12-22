# AURA – AI Healthcare Assistant with Interactive 3D Avatar

An AI-powered healthcare education assistant that combines conversational AI, medical query processing, multilingual text-to-speech, and an interactive 3D avatar to make health information more accessible through voice-based interaction.

<p align="center">

  **AI Healthcare · Conversational Systems · 3D Avatar · Voice Interaction**

</p>

---

## Overview

AURA is a full-stack AI healthcare assistant designed to provide general health education through a conversational 3D avatar.

The application integrates a React-based frontend with a Node.js backend and a Python FastAPI medical service. It uses Groq-hosted language models for general conversational responses and a separate medical API for medical-mode requests.

AURA also includes a multilingual speech-generation pipeline and automated lip-sync generation, allowing the avatar to speak responses with synchronized facial animations.

The project was developed as an exploration of integrating AI, healthcare-oriented conversational systems, speech technologies, and real-time 3D interfaces.

## Key Features

- **AI-Powered Conversations:** Generates healthcare education responses using Groq LLM APIs.
- **Interactive 3D Avatar:** Displays conversational responses through a 3D avatar using Three.js and React Three Fiber.
- **Multilingual Interaction:** Supports English, Hindi, and Hinglish in tested conversational and speech workflows.
- **Text-to-Speech:** Converts generated responses into audio using gTTS, with Kokoro as a fallback provider.
- **Automated Lip Synchronization:** Uses FFmpeg and Rhubarb Lip Sync to generate phoneme-based mouth animation data.
- **Medical Query Processing:** Integrates a Python FastAPI service for handling medical-mode requests.
- **Image Upload Support:** Accepts medical-related image uploads for processing through the medical API.
- **Safety-Oriented Responses:** Includes instructions for avoiding definitive diagnoses, personalized medication dosages, and unsupported medical claims.
- **Emergency Awareness:** Instructs the assistant to direct users to India's emergency number (112) for possible emergencies.

## System Architecture

AURA follows a modular architecture in which the frontend, Node.js backend, and Python medical service communicate through HTTP APIs.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Interactive 3D Avatar]

    B --> D[Node.js Express Backend]

    D --> E[Groq LLM API]
    D --> F[Python FastAPI Medical Service]

    F --> G[Medical Response Processing]

    E --> H[Response Processing]
    G --> H

    H --> I[Text-to-Speech Pipeline]

    I --> J[gTTS]
    I -. Fallback .-> K[Kokoro TTS]

    J --> L[FFmpeg]
    K --> L

    L --> M[Rhubarb Lip Sync]
    M --> N[Audio + Lip-Sync Data]

    N --> B
    B --> C
```

### Request Processing

1. The user submits a text query or uploads an image through the frontend.
2. The Node.js Express backend receives the request.
3. In general chat mode, the backend sends the conversation to the Groq API.
4. In medical mode, the request is forwarded to the Python FastAPI medical service.
5. The response is converted into avatar-friendly message objects.
6. The text-to-speech pipeline generates audio using gTTS, with Kokoro as a fallback.
7. FFmpeg handles audio conversion and preparation.
8. Rhubarb Lip Sync generates JSON-based mouth-cue data from the audio.
9. The backend returns text, audio, and lip-sync data to the frontend.
10. The frontend uses the response to animate the 3D avatar.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| 3D Graphics | Three.js, React Three Fiber |
| Backend | Node.js, Express.js |
| Medical API | Python, FastAPI |
| Language Models | Groq API |
| Primary LLM | Llama 3.1 8B Instant (configured default) |
| Fallback LLM | Mixtral 8x7B (configured default) |
| Text-to-Speech | gTTS, Kokoro |
| Audio Processing | FFmpeg |
| Lip Synchronization | Rhubarb Lip Sync |
| HTTP Communication | REST APIs, Axios |
| Image Upload | Multer |

## Voice and Avatar Pipeline

One of AURA's main components is its speech-to-avatar pipeline.

### 1. Text-to-Speech

The backend converts generated text into audio using Google Text-to-Speech (gTTS).

Kokoro is configured as a secondary provider if gTTS fails.

### 2. Audio Processing

FFmpeg is used for audio conversion, including WAV and MP3 processing, normalization, and merging of audio chunks.

### 3. Lip-Sync Generation

Rhubarb Lip Sync analyzes the generated audio and produces JSON output containing mouth-cue timings.

This data is returned to the frontend for avatar animation.

### 4. Multilingual Support

The backend includes language detection for:

- English
- Hindi (Devanagari)
- Hinglish (Hindi words written using Latin characters)

Language detection is rule-based, using Devanagari character detection and a list of common Hinglish words.

**Note:** Language identification is heuristic rather than a dedicated language-detection model. Voice selection depends on the detected language.

## API Endpoints

The Node.js backend exposes the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend status |
| GET | `/health` | Backend and medical API health information |
| GET | `/voices` | Retrieves available ElevenLabs voices when configured |
| POST | `/chat` | Main conversational endpoint |
| POST | `/api/medical/chat` | Medical API proxy |

### Main Chat Endpoint

`POST /chat`

Example request:

```json
{
  "message": "What is dehydration?",
  "medical": true
}
```

The `medical` parameter determines whether the request is routed through the medical service.

The endpoint returns an array of messages containing fields such as:

- `text`
- `audio`
- `audio_mime`
- `lipsync`
- `facialExpression`
- `animation`

Audio is returned as Base64-encoded data.

### Image Upload

The chat endpoint also supports image uploads using multipart/form-data.

The configured maximum image size is **5 MB**.

Uploaded images are forwarded to the Python medical service for processing.

## Performance Testing

AURA was evaluated through local backend testing to examine request completion, audio generation, lip-sync generation, and backend stability.

### Sequential Request Testing

A five-request sequential test produced the following results:

| Metric | Result |
|---|---:|
| Successful requests | 5/5 |
| Total generated messages | 29 |
| Audio outputs generated | 29/29 |
| Lip-sync outputs generated | 29/29 |
| Average request completion time | 36.61 seconds |
| Minimum request time | 30.31 seconds |
| Maximum request time | 45.71 seconds |

<details>
<summary><strong>Detailed test results</strong></summary>

| Request | Status | Messages | Audio | Lip-sync | Time |
|---|---|---:|---:|---:|---:|
| 1 | PASS | 6 | 6 | 6 | 35.13s |
| 2 | PASS | 6 | 6 | 6 | 45.71s |
| 3 | PASS | 6 | 6 | 6 | 40.19s |
| 4 | PASS | 5 | 5 | 5 | 31.69s |
| 5 | PASS | 6 | 6 | 6 | 30.31s |

</details>

### Additional Backend Performance Test

An earlier local test measured Python response-generation latency separately from the speech-processing pipeline.

| Metric | Result |
|---|---:|
| Test requests | 4 |
| Average response-generation time | 2.37 seconds |
| Minimum | 1.77 seconds |
| Maximum | 2.81 seconds |

These measurements represent a separate test and should not be compared directly with complete chat-request times.

### 30-Request Stability Test

A separate 30-request test produced:

| Metric | Result |
|---|---:|
| Total requests | 30 |
| Successful | 21 |
| Failed | 9 |
| Success rate | 70% |
| Average time of successful requests | 15.49 seconds |
| Median (p50) | 10.60 seconds |
| Observed p95 | 36.26 seconds |

The backend became unreachable during the test after the initial successful requests.

This indicates that additional work is required to improve long-running request stability and resource management. The test does not establish production-scale capacity or concurrent-user performance.

**Testing environment:** Local Windows 11 development environment.

## Project Structure

The repository is organized around separate frontend and backend components.

```text
AURA/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── ...
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── index.js
│   ├── audios/
│   ├── package.json
│   └── ...
│
├── medical-backend/
│   ├── medical_api.py
│   ├── requirements.txt
│   └── ...
│
├── screenshots/
│
├── .gitignore
└── README.md
```

*The structure above is illustrative. Adjust directory and file names to match the actual repository.*

## Local Setup and Installation

AURA is currently designed to run as a local development application.

### Prerequisites

Install the following tools:

- Node.js and npm
- Python
- FFmpeg
- Rhubarb Lip Sync
- Git

You also need a Groq API key.

### 1. Clone the Repository

```bash
git clone https://github.com/Yogesh-w7/AORA.git
```

```bash
cd AORA
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

Start the frontend using the command configured in its package.json.

For a Vite-based development setup:

```bash
npm run dev
```

### 3. Configure the Node.js Backend

Navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file:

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

Make sure the configured model identifiers are available to your Groq account. The model names above are the defaults in the backend source, not a guarantee of current provider availability.

Start the backend using the appropriate npm script, or:

```bash
node index.js
```

### 4. Start the Python Medical Service

Navigate to the medical-backend directory.

Install its dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI service using the entry point configured in the project:

```bash
python -m uvicorn medical_api:app --host 127.0.0.1 --port 8001
```

### 5. Start the Kokoro Service (Optional)

If using Kokoro as the secondary TTS provider, start its Python service and make sure it exposes the configured `/tts` endpoint.

Default URL:

```text
http://127.0.0.1:5002/tts
```

### 6. Verify the Backend

Open:

```text
http://localhost:3000/health
```

The health endpoint reports the Node backend status and whether the medical API, FFmpeg, and Rhubarb are available.

## Configuration and Environment Variables

| Variable | Purpose |
|---|---|
| `PORT` | Node.js backend port |
| `GROQ_API_KEY` | Groq API authentication |
| `PRIMARY_MODEL` | Primary language model |
| `FALLBACK_MODEL` | Fallback language model |
| `MEDICAL_API_URL` | Python medical service URL |
| `MEDICAL_API_TIMEOUT` | Medical API request timeout |
| `KOKORO_PY_URL` | Kokoro TTS service endpoint |
| `KOKORO_TIMEOUT` | Kokoro request timeout |
| `KOKORO_EN_VOICE` | English Kokoro voice |
| `KOKORO_HI_VOICE` | Hindi Kokoro voice |
| `FFMPEG_PATH` | FFmpeg executable path |
| `RHUBARB_PATH` | Rhubarb executable path |
| `TTS_CONCURRENCY` | TTS processing concurrency |
| `KOKORO_CONCURRENCY` | Kokoro processing concurrency |

Keep API keys and other credentials in environment variables. Never commit `.env` files to GitHub.

## Screenshots and Demonstration

Screenshots and recorded demonstrations can be added to the repository to show the actual application interface and functionality.

Suggested screenshots:

1. `screenshots/homepage.png` – Main AURA interface.
2. `screenshots/avatar.png` – Interactive 3D avatar.
3. `screenshots/chat.png` – AI healthcare conversation.
4. `screenshots/voice.png` – Voice interaction.
5. `screenshots/medical-response.png` – Medical-mode response.

### Application Preview

Add screenshots here once uploaded:

```markdown
![AURA Interface](screenshots/homepage.png)

![3D Avatar](screenshots/avatar.png)

![AI Conversation](screenshots/chat.png)
```

### Demo Video

Add your demonstration video or a link to your hosted video here once available.

## Limitations and Future Improvements

AURA is a development-stage project and has not been validated for clinical use.

Current limitations:

- Backend stability needs further improvement under repeated requests.
- Speech generation and lip-sync processing increase total response time.
- Hinglish detection uses predefined word matching and may not identify every mixed-language sentence correctly.
- Medical responses are AI-generated educational information and should not be treated as professional medical advice.
- Image processing depends on the capabilities of the connected Python medical service.
- The complete application has not been deployed as a publicly available production service.

### Future Improvements

- Improve backend stability and request lifecycle management.
- Reduce audio-generation and lip-sync processing latency.
- Improve multilingual language detection.
- Add automated API and integration tests.
- Improve error handling and monitoring.
- Optimize the 3D avatar rendering and animation pipeline.
- Explore lightweight deployment options for individual services.

## Medical Disclaimer

AURA is an experimental healthcare education project.

It is not a substitute for a qualified healthcare professional and does not provide clinically validated diagnoses or treatment recommendations.

Users should consult qualified medical professionals for health concerns. In a possible emergency in India, contact emergency services at **112**.

## Developer

**Yogesh Waghmare**

Computer Science Engineering Graduate | AI & Full-Stack Development

- GitHub: [Yogesh-w7](https://github.com/Yogesh-w7)
- Project Repository: [AURA](https://github.com/Yogesh-w7/AORA)

---

<p align="center">

  **Built to explore the intersection of AI, healthcare, voice technology, and interactive 3D experiences.**

</p>
