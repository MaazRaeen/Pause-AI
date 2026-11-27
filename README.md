# Pause AI — Real-Time Timestamp-Anchored Video Doubt Resolution

**Pause AI** is an interactive AI learning assistant built directly into the video-watching experience. Whenever you hit **Pause** on a lecture, tutorial, or local video, Pause AI automatically captures your exact playback timestamp, extracts what was being discussed around that moment, and answers your doubt in real time—without forcing you to switch tabs, rewind, or manually explain the video to a chatbot.

---

## 🎯 Why Pause AI? (How It Is Useful for Users)

Watching technical lectures, coding tutorials, or recorded classes often breaks down the moment you hit an unfamiliar term, formula, or architecture diagram:

- **Zero Context-Switching:** Ask questions directly beside the video player the instant you pause—no switching tabs to ChatGPT or searching forums.
- **No Manual Prompt Engineering:** You don't have to type *"I'm watching a video about React hooks at minute 14, and the speaker just mentioned..."* Pause AI already knows the video and the exact second you paused.
- **Faster, Deeper Comprehension:** Clarify confusing concepts immediately while the visual context is still fresh on screen, then hit play and keep learning.
- **Works with YouTube & Local Videos:**
  - **YouTube Mode (`demo/`):** Paste any YouTube URL with captions, pause anywhere, and get instant answers grounded in the ±10-second transcript window.
  - **Local Video RAG Mode (`demo/backend/advanced_demo.py`):** Process local `.mp4` files with OpenAI Whisper + Sentence Transformers + FAISS semantic search.
  - **File Upload & Custom Player (`frontend/` + `backend/server/`):** Upload local videos to a Node.js/Express + MongoDB server and use the full React player UI (including Web Audio API voice recording for doubts).

---

## 🆚 How Pause AI Solves the Problem Differently from ChatGPT & Other AI Models

General-purpose AI chatbots (like ChatGPT, Claude, or Gemini web chat) are **stateless and blind to your video playhead**. Pause AI is purpose-built for **in-flow, timestamp-anchored learning**:

| Dimension | General AI Chatbots (ChatGPT, etc.) | Pause AI |
| :--- | :--- | :--- |
| **Context Awareness** | You must manually describe the topic or copy-paste a huge transcript into chat. | **Automatic:** Captures the exact playback timestamp on pause and extracts only the relevant transcript slice. |
| **Hallucination Control** | Answers from broad pretraining memory, often giving generic explanations that differ from the instructor's approach. | **Strictly Grounded:** Constrains the LLM (`"Answer based only on context."`) to what is actually said in the video around your timestamp. |
| **Workflow & Focus** | Forces tab-switching, breaking concentration and video momentum. | **In-Player UX:** Embedded alongside the video player; pausing triggers doubt capture, playing clears it. |
| **Long Video Handling** | Pasting a 1-hour lecture transcript hits token limits, dilutes attention, and slows responses. | **Windowed & Vector Retrieval:** Uses a ±10s temporal window (YouTube mode) or FAISS top-$k$ semantic chunk retrieval (Local RAG mode). |
| **Response Speed** | Standard chat latency can interrupt study flow. | **Groq-Powered Inference:** Uses Groq's `llama-3.1-8b-instant` for near-instant doubt resolution. |
| **Local Video Support** | Requires uploading large video files or manually transcribing first. | **Local Pipeline:** Extracts audio (`moviepy`), transcribes locally (`whisper`), and indexes locally (`FAISS`). |

---

## ⚙️ How the Project Works

Pause AI has two complementary workflows in this repository:

### 1. Live Interactive YouTube Prototype (`demo/`)
1. **Load Video:** The React frontend (`demo/frontend`) loads a YouTube video using the **YouTube IFrame API** (default demo video or any pasted YouTube URL).
2. **Pause Detection:** When the player state changes to `PAUSED` (`event.data === 2`), the frontend captures `Math.floor(player.getCurrentTime())` and opens the doubt prompt.
3. **Context Extraction:** The frontend sends `{ videoId, timestamp, question }` to the Flask backend (`http://localhost:5002/ask`).
4. **Temporal Grounding:** `demo/backend/app.py` fetches the video's transcript via `youtube_transcript_api` and filters segments within **±10 seconds** of the pause timestamp (`abs(t.start - timestamp) < 10`).
5. **Grounded LLM Generation:** The backend sends the extracted transcript context + user question to Groq (`llama-3.1-8b-instant`) with an instruction to answer **based only on the context**, then returns both the AI answer and the exact transcript snippet used.

```text
User Pauses Video (t = 125s)
   │
   ▼
YouTube IFrame API captures timestamp (125s)
   │
   ▼
POST http://localhost:5002/ask  { videoId, timestamp: 125, question }
   │
   ▼
youtube_transcript_api fetches captions → filters [115s .. 135s]
   │
   ▼
Groq API (llama-3.1-8b-instant) answers strictly from context
   │
   ▼
Frontend displays Answer + Retrieved Context Snippet
```

### 2. Local Video RAG Pipeline (`demo/backend/advanced_demo.py`)
For offline/local video files (`.mp4`), `advanced_demo.py` runs a full Retrieval-Augmented Generation (RAG) pipeline:
1. **Audio Extraction:** Extracts `audio.wav` from the video using `moviepy` (`VideoFileClip`).
2. **Speech-to-Text:** Transcribes the audio using OpenAI **Whisper** (`base` model).
3. **Chunking:** Splits the transcript into 200-word chunks.
4. **Vector Indexing:** Encodes chunks with `SentenceTransformer('all-MiniLM-L6-v2')` and stores them in a local **FAISS** (`IndexFlatL2`) vector index.
5. **Semantic Retrieval & Answer:** Embeds the user's question, retrieves the top-$k$ (`min(3, len(chunks))`) most relevant chunks, and queries Groq (`llama-3.1-8b-instant`) to generate a grounded answer.

### 3. Full-Stack Player & Video Upload Server (`frontend/` + `backend/server/`)
- **`backend/server/index.js` (Express + MongoDB + Multer):** Handles physical video file uploads, persists metadata (`originalName`, `filename`, `videoUrl`, `uploadDate`) in MongoDB, and serves uploaded videos statically at `/uploads/<filename>`.
- **`frontend/` (React 18 + Vite):** Full multi-page UI (`Home`, `VideoPage`) with custom `VideoPlayer`, `DoubtCapture` (text + Web Audio API voice recording), `DoubtResponse` (confidence score, source citations, audio playback), and chat history. *(Note: `frontend/src/services/videoService.js` currently uses simulated RAG responses for the UI demo while file uploads hit the live Express/MongoDB backend on port `3001`.)*

---

## 🔌 How the API Works

### 1. AI Doubt Resolution API (`demo/backend/app.py` — Port `5002`)

#### `POST /ask`
Resolves a user's question against the video's transcript around the paused timestamp.

**Request Body (`application/json`):**
```json
{
  "videoId": "N3AkSS5hXMA",
  "timestamp": 125,
  "question": "Why is state reconciliation needed here?"
}
```

**Success Response (`200 OK`):**
```json
{
  "answer": "Based on the video context at this point, state reconciliation...",
  "context": "transcript text extracted within ±10 seconds of timestamp 125"
}
```

**Error Responses:**
- `400 Bad Request` — `{"error": "Transcript could not be retrieved from YouTube for this video."}` (e.g., captions disabled or unavailable).
- `500 Internal Server Error` — `{"error": "<exception details>"}`.

**Internal Flow:**
1. Calls `YouTubeTranscriptApi().fetch(video_id)`.
2. Collects all transcript entries where `abs(entry.start - timestamp) < 10`.
3. Formats prompt: `Context: {context}\nQuestion: {question}\nAnswer based only on context.`
4. Calls Groq's OpenAI-compatible endpoint (`https://api.groq.com/openai/v1`) with model `llama-3.1-8b-instant`.

---

### 2. Video Upload & Storage API (`backend/server/index.js` — Port `3001`)

#### `POST /api/upload`
Uploads a local video file (`multipart/form-data`, field name: `video`), saves it to `backend/server/uploads/`, and stores metadata in MongoDB.

**Response (`200 OK`):**
```json
{
  "success": true,
  "video_id": "65f1a2b3c4d5e6f7a8b9c0d1",
  "video_url": "http://localhost:3001/uploads/1710000000000-123456789.mp4",
  "title": "lecture.mp4",
  "message": "Video uploaded and saved to MongoDB"
}
```

#### `GET /api/videos`
Returns all uploaded videos stored in MongoDB, sorted by `uploadDate` descending.

#### `GET /api/health`
Health check returning `{"status": "ok", "message": "Pause AI Video Upload Server running"}`.

> For the full planned production RAG API specification (FastAPI + Pinecone/FAISS + OCR), see [docs/API_DOCUMENTATION.md](./docs/API_DOCUMENTATION.md).

---

## 📁 Project Structure

```text
Pause AI/
├── demo/
│   ├── backend/
│   │   ├── app.py                # Flask API (/ask) using YouTube transcripts + Groq
│   │   ├── advanced_demo.py      # Local video RAG pipeline (MoviePy + Whisper + FAISS + Groq)
│   │   └── requirements.txt      # Python dependencies
│   └── frontend/                 # React + Vite YouTube IFrame demo app
│       └── src/
│           ├── App.jsx
│           └── pages/Home.jsx
├── frontend/                     # Full React 18 + Vite UI (custom player, voice/text doubt capture)
│   └── src/
│       ├── components/           # VideoPlayer, DoubtCapture, DoubtResponse, Header, Toast, etc.
│       ├── pages/                # Home.jsx, VideoPage.jsx
│       ├── hooks/                # useMedia.js, useToast.js
│       └── services/             # api.js, videoService.js
├── backend/
│   ├── requirements.txt
│   └── server/                   # Node.js + Express + MongoDB + Multer upload server
│       ├── index.js
│       ├── models/Video.js
│       └── package.json
├── docs/                         # Detailed architecture, DB schema, API & setup docs
│   ├── API_DOCUMENTATION.md
│   ├── ARCHITECTURE.md
│   ├── AI_COMPONENTS.md
│   ├── DATABASE_SCHEMA.md
│   ├── INTEGRATION_GUIDE.md
│   └── SETUP_GUIDE.md
└── README.md
```

---

## 🚀 Quick Start

### Option A: Run the Live YouTube AI Demo (`demo/`)

1. **Start the Flask AI Backend (Port `5002`):**
   ```bash
   cd demo/backend
   pip install -r requirements.txt
   ```
   Create a `.env` file in `demo/backend/`:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```
   Run the server:
   ```bash
   python app.py
   ```

2. **Start the Demo Frontend:**
   ```bash
   cd demo/frontend
   npm install
   npm run dev
   ```
   Open the local Vite URL in your browser, play the video, **pause at any moment**, and ask a question.

---

### Option B: Run the Local Video RAG CLI (`advanced_demo.py`)

```bash
cd demo/backend
python advanced_demo.py
# Enter path to a local .mp4 file and your question
```

---

### Option C: Run the Full Frontend + Video Upload Server

1. **Start the Express + MongoDB Upload Server (Port `3001`):**
   ```bash
   cd backend/server
   npm install
   ```
   Create a `.env` file in `backend/server/`:
   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=3001
   ```
   Run the server:
   ```bash
   npm start
   ```

2. **Start the Main Frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

---

## 🛠️ Tech Stack

- **Frontend:** React 18, Vite, React Router, Axios, YouTube IFrame API, Web Audio API
- **AI / ML Backend:** Python, Flask, `youtube-transcript-api`, OpenAI Whisper, `moviepy`, `sentence-transformers` (`all-MiniLM-L6-v2`), FAISS, Groq API (`llama-3.1-8b-instant`)
- **Upload & Storage Server:** Node.js, Express, Multer, MongoDB / Mongoose

---

## 📖 Additional Documentation

- [API Documentation](./docs/API_DOCUMENTATION.md)
- [System Architecture](./docs/ARCHITECTURE.md)
- [AI Components Guide](./docs/AI_COMPONENTS.md)
- [Database Schema](./docs/DATABASE_SCHEMA.md)
- [Integration Guide](./docs/INTEGRATION_GUIDE.md)
- [Setup Guide](./docs/SETUP_GUIDE.md)
