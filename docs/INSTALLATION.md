# Installation Guide

## Prerequisites

- Node.js 16 or higher
- Python 3.9 or higher
- Git
- MongoDB Atlas account (free tier available)

## Step 1: Clone Repository

```bash
git clone https://github.com/krushikaanagatala-stack/ai-resume-analyzer.git
cd ai-resume-analyzer
```

## Step 2: Backend Setup

### 2.1 Create Virtual Environment

```bash
cd backend
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

### 2.2 Install Dependencies

```bash
pip install -r requirements.txt
```

### 2.3 Setup Environment Variables

```bash
cp .env.example .env
```

Edit `.env` file with your configuration:

```env
MONGODB_URI=your_mongodb_connection_string
SECRET_KEY=your_secret_key
OPENAI_API_KEY=your_openai_key
GEMINI_API_KEY=your_gemini_key
```

### 2.4 Run Backend Server

```bash
python -m uvicorn app.main:app --reload
```

Backend will be available at: `http://localhost:8000`
API Documentation: `http://localhost:8000/docs`

## Step 3: Frontend Setup

### 3.1 Install Dependencies

Open a new terminal:

```bash
cd frontend
npm install
```

### 3.2 Setup Environment Variables

```bash
cp .env.example .env
```

Edit `.env` file:

```env
REACT_APP_API_URL=http://localhost:8000
```

### 3.3 Run Frontend Server

```bash
npm start
```

Frontend will be available at: `http://localhost:3000`

## Step 4: MongoDB Setup

### 4.1 Create MongoDB Atlas Account

1. Go to https://www.mongodb.com/cloud/atlas
2. Click "Sign Up"
3. Create a free account
4. Create a new project
5. Create a cluster (M0 tier is free)

### 4.2 Get Connection String

1. Click "Connect"
2. Choose "Connect your application"
3. Copy the connection string
4. Replace `<password>` with your database password
5. Add to your `.env` file

## Step 5: Get API Keys

### OpenAI API

1. Go to https://platform.openai.com
2. Create an account
3. Go to API Keys
4. Create a new secret key
5. Add to `.env` file

### Gemini API

1. Go to https://makersuite.google.com
2. Create an API key
3. Add to `.env` file

## Docker Setup (Optional)

If you have Docker installed:

```bash
docker-compose up --build
```

This will start:
- MongoDB on port 27017
- Backend on port 8000
- Frontend on port 3000

## Troubleshooting

### Python Virtual Environment Issues

```bash
# Remove old venv
rm -rf venv

# Create new venv
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
```

### MongoDB Connection Error

- Verify connection string in `.env`
- Check IP whitelist in MongoDB Atlas
- Ensure database name is correct

### Backend Port Already in Use

```bash
# Run on different port
uvicorn app.main:app --reload --port 8001
```

### Frontend Dependencies Error

```bash
rm -rf node_modules package-lock.json
npm install
```

## Verification

### Check Backend

```bash
curl http://localhost:8000/health
```

Should return:
```json
{"status": "healthy"}
```

### Check Frontend

Open browser and go to `http://localhost:3000`

## Next Steps

- Read [API.md](API.md) for API documentation
- Check [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for database structure
- Start uploading resumes and testing the application
