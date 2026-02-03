# Voice Conversion Studio

A professional voice conversion application that transforms songs by replacing the original singer's voice with a target voice while preserving the background music.

## Features

- 🎵 Upload source songs (audio or video files)
- 🎤 Upload target voice samples
- 🎼 Automatic vocal extraction from source
- 🔄 Voice conversion using AI
- 🎶 Preserves original background music
- 📹 Supports both audio and video output

## Tech Stack

### Backend
- Python 3.9+
- FastAPI for API server
- Demucs for vocal separation
- RVC (Retrieval-based Voice Conversion) for voice conversion
- FFmpeg for audio/video processing
- Celery for async task processing

### Frontend
- React 18
- Vite for build tooling
- TailwindCSS for styling
- Axios for API calls
- React Dropzone for file uploads

## Setup

### Prerequisites
- Python 3.9+
- Node.js 18+
- FFmpeg installed on system

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Frontend Setup

```bash
cd frontend
npm install
```

## Running the Application

### Start Backend Server

```bash
cd backend
source venv/bin/activate
uvicorn main:app --reload --port 8000
```

### Start Frontend Dev Server

```bash
cd frontend
npm run dev
```

The application will be available at `http://localhost:5173`

## How It Works

1. **Upload**: User uploads a source song (audio/video) and target voice sample
2. **Vocal Extraction**: Demucs separates vocals from instrumental tracks
3. **Voice Conversion**: RVC converts the extracted vocals to match the target voice
4. **Mixing**: Converted vocals are mixed back with the original instrumental
5. **Output**: Final audio/video is generated and made available for download

## API Endpoints

- `POST /api/upload-source`: Upload source song file
- `POST /api/upload-target`: Upload target voice file
- `POST /api/process`: Start voice conversion process
- `GET /api/status/{job_id}`: Check processing status
- `GET /api/download/{job_id}`: Download processed file

## Project Structure

```
Audio-Translation-studio/
├── backend/
│   ├── main.py              # FastAPI application
│   ├── services/
│   │   ├── vocal_extractor.py
│   │   ├── voice_converter.py
│   │   └── audio_mixer.py
│   ├── models/             # AI model storage
│   └── uploads/            # Temporary file storage
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
└── README.md
```

## License

MIT
# Voice-Conversion-Studio
