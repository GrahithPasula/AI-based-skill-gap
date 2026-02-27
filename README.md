# AI-Based Skill Gap Identification System

An AI-powered web application that analyzes resumes and job descriptions to identify missing skills and calculate match percentage.

## 🚀 Features

- Resume & Job Description analysis
- Skill extraction
- Skill gap detection
- Match percentage calculation
- REST API backend (FastAPI)
- Clean frontend UI

## 🛠 Tech Stack

Backend:
- Python
- FastAPI
- Scikit-learn

Frontend:
- HTML
- CSS
- JavaScript

## 📂 Project Structure

skill-gap-system/
│
├── backend/
│   ├── main.py
│   ├── skill_engine.py
│   ├── skills.json
│   └── requirements.txt
│
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js

## ⚙ Installation

### Backend

cd backend
pip install -r requirements.txt
uvicorn main:app --reload

### Frontend

Open frontend/index.html in browser

## 📊 Output

- Match Percentage
- Matched Skills
- Missing Skills
