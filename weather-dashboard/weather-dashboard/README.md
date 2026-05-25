# 🌦️ Nimbus — Weather Dashboard

A clean, full-stack weather dashboard with a Python Flask backend and a modern HTML/CSS/JS frontend.

![Weather Dashboard](https://img.shields.io/badge/Python-3.9%2B-blue) ![Flask](https://img.shields.io/badge/Flask-3.0-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

---

## ✨ Features

- 🌡️ Real-time current weather (temperature, humidity, pressure, wind, visibility)
- 📅 5-day forecast
- 🌅 Sunrise & sunset times
- 🔁 Toggle between °C and °F
- 🔍 Search any city worldwide
- 🎨 Beautiful dark sky UI with smooth animations

---

## 📁 Project Structure

```
weather-dashboard/
├── backend/
│   ├── app.py              # Flask API server
│   ├── requirements.txt    # Python dependencies
│   └── .env.example        # Environment variable template
├── frontend/
│   └── index.html          # Single-file frontend
└── README.md
```

---

## 🚀 Quick Start

### 1. Get a Free API Key

Sign up at [OpenWeatherMap](https://openweathermap.org/api) and get your free API key.

### 2. Set Up the Backend

```bash
cd backend

# Create a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt

# Configure your API key
cp .env.example .env
# Edit .env and add your OPENWEATHER_API_KEY
```

### 3. Run the Backend

```bash
python app.py
# API will be live at http://localhost:5000
```

### 4. Open the Frontend

Simply open `frontend/index.html` in your browser, or serve it with:

```bash
# Python built-in server
cd frontend
python -m http.server 8080
# Visit http://localhost:8080
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/weather?city=London&units=metric` | Current weather |
| GET | `/api/forecast?city=London&units=metric` | 5-day forecast |
| GET | `/api/health` | Server health check |

**Units:** `metric` (°C, m/s) or `imperial` (°F, mph)

---

## 🌐 Deployment

### Backend (e.g. Render / Railway)

```bash
# Use gunicorn for production
gunicorn app:app --bind 0.0.0.0:$PORT
```

Set environment variable `OPENWEATHER_API_KEY` in your hosting platform.

### Frontend

Deploy `frontend/index.html` to **GitHub Pages**, **Netlify**, or **Vercel**.  
Update `API_BASE` in `index.html` to point to your deployed backend URL.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.9+, Flask, Requests |
| Frontend | HTML5, CSS3 (custom), Vanilla JS |
| Data | OpenWeatherMap API |

---

## 📄 License

MIT License — free to use and modify.
