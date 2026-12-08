# HealthVerse

HealthVerse is a full-stack AI health coach web application designed to provide proactive wellness tracking, personalized health guidance, and interactive AI-driven insights.

> **Disclaimer:** HealthVerse is intended for educational and informational purposes only and does not provide medical diagnoses or replace professional medical advice.

---

## Tech Stack

- **Frontend:** React, Vite, JavaScript
- **Backend:** FastAPI, Python, SQLAlchemy
- **Database:** SQLite (local development) / PostgreSQL (production deployment)
- **AI & LLM Integration:** Google Gemini API (`gemini-2.5-flash` / `gemini-2.5-flash-lite`) via OpenAI-compatible client
- **Security:** JWT authentication, AES encryption for sensitive data

---

## Project Structure

```text
Healthverse/
├── client/                 # React + Vite frontend
│   ├── src/
│   ├── public/
│   ├── .env.example
│   └── package.json
├── server/                 # FastAPI backend
│   ├── app/
│   ├── scripts/
│   ├── tests/
│   ├── .env.sample
│   └── requirements.txt
├── docker-compose.yaml     # Containerized setup (PostgreSQL / MongoDB)
└── Readme.md


Local Setup & Installation
Prerequisites
Python 3.10+

Node.js 18+ and npm

A Google Gemini API key from Google AI Studio



1. Clone the Repository
Bash
git clone [https://github.com/MohitBH6/Healthverse.git](https://github.com/MohitBH6/Healthverse.git)
cd Healthverse




2. Backend Setup (server)
Bash
cd server
python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.sample .env




Open server/.env and set your LLM_API_KEY and JWT_SECRET, then start the FastAPI server:

Bash
uvicorn app.main:app --reload





The API will be available at http://localhost:8000 (Swagger docs at http://localhost:8000/docs).




3. Frontend Setup (client)
Open a second terminal in the root directory:

Bash
cd client
cp .env.example .env
npm install
npm run dev
The application will run locally at http://localhost:5173.

Author
Mohit Kumar

GitHub: @MohitBH6

