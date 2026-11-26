# Zeno — Embedded Voice-Controlled AI Assistant Device

End-to-end embedded hardware and cloud-connected voice assistant built around an ESP32 microcontroller and a containerized Python backend service. Captures real-time voice commands via an I2S microphone, streams audio over Wi-Fi for speech-to-text transcription and LLM reasoning, and plays back synthesized speech responses on the edge device.

## Repository Structure

- `esp32_zeno_final.ino` — ESP32 firmware (C++/Arduino) handling push-to-talk/VAD audio capture, Wi-Fi HTTP audio streaming, speaker playback, and status LED feedback.
- `main.py` — FastAPI Python backend server managing audio ingestion, Speech-to-Text transcription, LLM inference, and Text-to-Speech synthesis.
- `Dockerfile` — Containerized deployment setup for the Zeno backend service.
- `requirements.txt` — Python runtime dependencies.

## Quickstart

1. Flash `esp32_zeno_final.ino` onto your ESP32 board after setting your Wi-Fi credentials and backend server URL.
2. Run the backend service:
   pip install -r requirements.txt
   export GEMINI_API_KEY="your-api-key-here"
   uvicorn main:app --host 0.0.0.0 --port 8000
