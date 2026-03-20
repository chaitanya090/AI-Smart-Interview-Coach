# AI Smart Interview Coach

A Flask-based web application that helps users practice interview questions, track performance across attempts, and improve with feedback and learning resources.

## Overview

AI Smart Interview Coach provides:
- User authentication (signup/login)
- Category-based interview practice
- Question and answer evaluation with feedback
- Attempt history and score tracking
- Learning content for popular interview domains
- Dashboard-style performance insights

The app uses SQLite for local data storage and server-rendered HTML templates for the UI.

## Tech Stack

- Python 3.x
- Flask
- SQLite (built-in Python module)
- HTML, CSS, Jinja2 templates

## Project Structure

```text
AI_Interview_Coach/
├── app.py
├── interview_coach.db
├── static/
│   ├── style.css
│   ├── files/
│   └── logos/
└── templates/
    ├── signin.html
    ├── home.html
    ├── dashboard.html
    ├── interview.html
    ├── results.html
    └── ...
```

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/chaitanya090/AI-Smart-Interview-Coach.git
cd AI-Smart-Interview-Coach/AI_Interview_Coach
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install flask
```

### 4. Run the app

```bash
python app.py
```

By default, Flask runs on:
- http://127.0.0.1:5000

Open that URL in your browser.

## How It Works

1. Create an account or log in.
2. Choose interview categories/topics.
3. Answer questions in practice sessions.
4. Receive score-based feedback and suggestions.
5. Review past attempts and performance trends.

## Data Storage

The application stores local data in SQLite:
- users
- interview_results
- interview_result_items
- interview_questions

Database file:
- interview_coach.db

## Important Notes

- This project currently stores passwords in plain text for local/demo usage. For production, use password hashing (for example, Werkzeug security helpers).
- Do not commit sensitive data, production secrets, or real user data.

## Future Improvements

- Add secure password hashing and auth hardening
- Add admin panel for question management
- Improve NLP-based answer evaluation
- Add export/report download features
- Add automated tests

## License

This project is available for educational and personal use.
