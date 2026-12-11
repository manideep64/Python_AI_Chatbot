# Python AI Chatbot

A FastAPI-powered AI chatbot web application using Google Gemini (`google-genai`) with a clean HTML/CSS/JS chat interface.

## Features

- FastAPI backend serving Jinja2 templates and static assets
- `/chat` POST endpoint powered by Google Gemini (`gemini-3.5-flash-lite`)
- `/test-gemini` and `/health` diagnostic endpoints
- Responsive chat UI in `templates/index.html`, `static/css/style.css`, and `static/js/script.js`

## Project Structure

```text
.
├── main.py
├── requirements.txt
├── render.yaml
├── static/
│   ├── css/style.css
│   └── js/script.js
└── templates/
    └── index.html
```

## Local Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the project root:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
4. Run the development server:
   ```bash
   uvicorn main:app --reload
   ```
5. Open `http://127.0.0.1:8000` in your browser.

## Deploy on Render

This repository includes `render.yaml` for Render deployment:

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
- **Environment Variable:** Set `GEMINI_API_KEY` in Render service settings.
