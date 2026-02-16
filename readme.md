# 🇧🇩 Spoken English Coach AI

An offline, free, AI-powered spoken English coach for Bangladeshi users.

Users speak English and receive:
- Grammar corrections
- Better natural sentences
- Full explanations in Bangla
- Voice feedback

No paid APIs. No cloud. Fully open-source.

---

## Features

- Voice to Text (Whisper)
- Grammar + Fluency Feedback (Mistral 7B)
- Bangla Explanations
- AI Voice Reply (Coqui TTS)
- Streamlit Frontend
- FastAPI Backend

---

## Tech Stack

| Layer | Technology |
|------|-----------|
| Frontend | Streamlit |
| Backend | FastAPI |
| STT | Faster-Whisper |
| LLM | Mistral 7B (GGUF) |
| TTS | Coqui TTS |
| Deployment | Local PC |

---

## Project Structure

english_ai/
├── backend/
├── frontend/
├── models/
├── .env
├── .gitignore
├── requirements.txt
└── README.md


---

## Setup

### 1. Create virtual environment
```bash
python -m venv venv
venv\Scripts\activate

2. Install dependencies
pip install -r requirements.txt

3. Download models

Whisper: auto

Mistral GGUF: place inside models/

Run Backend
cd backend
uvicorn main:app --reload


Backend runs at:
http://127.0.0.1:8000/docs

Run Frontend
cd frontend
streamlit run app.py


Frontend runs at:
http://localhost:8501

Roadmap

 Pronunciation scoring

 Mobile app

 User accounts

 Payment integration (bKash/Nagad)

 Cloud GPU deployment

Philosophy

This project follows:
Build small → test with real users → improve → monetize

No premature scaling.
No fake demos.
Real humans first.

License

MIT (Free for learning & startups)


---

# 4️⃣ Bonus: requirements.txt (Final)

```txt
fastapi
uvicorn
faster-whisper
llama-cpp-python
streamlit
TTS
transformers
torch
soundfile
python-dotenv
requests
