# AI Resume Analyzer & Intelligent Job Recommendation Platform

A production-ready web application that helps job seekers analyze resumes, match with job descriptions, and generate interview questions using AI.

## 🎯 Project Overview

This is a final-year B.Tech CSE portfolio project that implements an enterprise-grade resume analysis system with AI-powered features including:

- **ATS Resume Scoring** - Analyze resume against Applicant Tracking System standards
- **Skill Gap Analysis** - Identify missing skills compared to job requirements
- **Job Matching Engine** - Match resumes with relevant job descriptions
- **AI Resume Feedback** - Get AI-powered improvement suggestions
- **Interview Question Generator** - Generate customized interview questions
- **Resume Builder** - Create and manage multiple resume versions
- **Analytics Dashboard** - Track resume improvements over time

## 🛠️ Technology Stack

### Frontend
- React.js with Hooks
- Tailwind CSS for styling
- Framer Motion for animations
- Recharts for data visualization
- Axios for HTTP requests

### Backend
- FastAPI (Python)
- MongoDB for data storage
- JWT for authentication
- OpenAI/Gemini API for AI features
- spaCy & NLTK for NLP

### DevOps
- Docker & Docker Compose
- Render for backend deployment
- Vercel for frontend deployment

## 📁 Project Structure

```
ai-resume-analyzer/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/
│   │   │       ├── auth.py
│   │   │       ├── resume.py
│   │   │       ├── ats.py
│   │   │       ├── jobs.py
│   │   │       ├── skills.py
│   │   │       └── analytics.py
│   │   ├── models/
│   │   │   ├── user.py
│   │   │   ├── resume.py
│   │   │   ├── job.py
│   │   │   └── skill.py
│   │   ├── services/
│   │   │   ├── auth_service.py
│   │   │   ├── resume_service.py
│   │   │   ├── ats_service.py
│   │   │   ├── ai_service.py
│   │   │   └── job_matching_service.py
│   │   ├── middleware/
│   │   │   ├── auth_middleware.py
│   │   │   └── error_handler.py
│   │   ├── utils/
│   │   │   ├── file_handler.py
│   │   │   ├── validators.py
│   │   │   └── constants.py
│   │   └── main.py
│   ├── .env.example
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   ├── Dashboard/
│   │   │   ├── ResumeUpload/
│   │   │   ├── AtsScoring/
│   │   │   ├── SkillGap/
│   │   │   ├── JobMatching/
│   │   │   └── Analytics/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.js
│   │   └── index.js
│   ├── .env.example
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
├── .gitignore
└── docs/
    ├── INSTALLATION.md
    ├── API.md
    └── DATABASE_SCHEMA.md
```

## 🚀 Quick Start Guide

### Prerequisites
- Node.js 16+
- Python 3.9+
- MongoDB Atlas (free tier)
- Git

### Step 1: Clone Repository
```bash
git clone https://github.com/krushikaanagatala-stack/ai-resume-analyzer.git
cd ai-resume-analyzer
```

### Step 2: Backend Setup
```bash
cd backend
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
# Edit .env with your MongoDB URI and API keys

python -m uvicorn app.main:app --reload
```

### Step 3: Frontend Setup (New Terminal)
```bash
cd frontend
npm install
cp .env.example .env
# Edit .env with backend URL

npm start
```

### Step 4: Access Application
- Frontend: http://localhost:3000
- Backend: http://localhost:8000
- API Docs: http://localhost:8000/docs

## 🔑 Environment Variables

### Backend (.env)
```
MONGODB_URI=your_mongodb_connection_string
SECRET_KEY=your_secret_key_here
OPENAI_API_KEY=your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:8000
```

## 📊 Features

### 1. Resume Upload & Parsing
- Support for PDF and DOCX files
- Automatic data extraction
- Version control

### 2. ATS Scoring
- Structure analysis
- Keyword optimization
- Skills matching
- Formatting evaluation

### 3. Job Matching
- Match resumes with job descriptions
- Calculate match percentage
- Identify skill gaps

### 4. AI Features
- Resume improvement suggestions
- Interview question generation
- Career guidance

### 5. Analytics Dashboard
- Score tracking
- Improvement trends
- Skill distribution

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

## 🐳 Docker Deployment

```bash
docker-compose up --build
```

Access:
- Frontend: http://localhost:3000
- Backend: http://localhost:8000

## 📝 API Documentation

See [API.md](docs/API.md) for complete API documentation.

## 📚 Additional Documentation

- [Installation Guide](docs/INSTALLATION.md)
- [Database Schema](docs/DATABASE_SCHEMA.md)
- [Deployment Guide](docs/DEPLOYMENT.md)

## 🔐 Security

- JWT authentication
- Password hashing with bcrypt
- Input validation
- CORS configuration
- Environment variable protection

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'feat: Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

## 📄 License

MIT License - see LICENSE file for details

## 👨‍💼 Author

**Krushika Anagatala**
- GitHub: [@krushikaanagatala-stack](https://github.com/krushikaanagatala-stack)
- Final Year B.Tech CSE Student

## ⭐ Support

If this project helped you, please give it a star!
