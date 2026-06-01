# API Documentation

## Base URL

```
http://localhost:8000/api
```

## Authentication

All protected endpoints require JWT token in the Authorization header:

```
Authorization: Bearer <token>
```

## Endpoints

### Authentication Routes

#### Signup

**POST** `/auth/signup`

Register a new user.

**Request Body:**
```json
{
  "email": "user@example.com",
  "username": "johndoe",
  "password": "SecurePassword123!",
  "name": "John Doe"
}
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "user_id",
    "email": "user@example.com",
    "username": "johndoe",
    "name": "John Doe",
    "created_at": "2024-01-01T00:00:00"
  }
}
```

#### Login

**POST** `/auth/login`

Login user and get JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response:**
```json
{
  "success": true,
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "bearer",
  "user": {
    "id": "user_id",
    "email": "user@example.com",
    "username": "johndoe",
    "name": "John Doe"
  }
}
```

### Resume Routes

#### Upload Resume

**POST** `/resume/upload`

Upload a resume file (PDF or DOCX).

**Headers:**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**Form Data:**
- `file`: Resume file (PDF or DOCX)
- `title`: Resume title (optional)

**Response:**
```json
{
  "success": true,
  "resume": {
    "id": "resume_id",
    "user_id": "user_id",
    "filename": "resume.pdf",
    "title": "My Resume",
    "extracted_data": {
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+1-555-0000",
      "skills": ["Python", "FastAPI", "MongoDB"],
      "education": [...],
      "experience": [...]
    },
    "created_at": "2024-01-01T00:00:00"
  }
}
```

#### Get Resume

**GET** `/resume/{resume_id}`

Get resume details.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "resume": {
    "id": "resume_id",
    "filename": "resume.pdf",
    "title": "My Resume",
    "version": 1,
    "ats_score": 78,
    "extracted_data": {...},
    "created_at": "2024-01-01T00:00:00"
  }
}
```

#### Get User Resumes

**GET** `/resume/user/{user_id}`

Get all resumes for a user.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "resumes": [
    {"id": "resume_id_1", ...},
    {"id": "resume_id_2", ...}
  ]
}
```

### ATS Scoring Routes

#### Calculate ATS Score

**POST** `/ats/score`

Calculate ATS score for a resume.

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "resume_id": "resume_id",
  "job_description": "Optional job description for context"
}
```

**Response:**
```json
{
  "success": true,
  "ats_score": 78,
  "category_scores": {
    "structure": 18,
    "keywords": 23,
    "skills": 25,
    "formatting": 14,
    "experience": 8
  },
  "recommendations": [
    "Add more technical skills",
    "Improve formatting"
  ]
}
```

#### Get ATS Report

**GET** `/ats/report/{resume_id}`

Get detailed ATS analysis report.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "report": {
    "resume_id": "resume_id",
    "overall_score": 78,
    "strengths": [...],
    "weaknesses": [...],
    "recommendations": [...]
  }
}
```

### Job Matching Routes

#### Match Resume with Job

**POST** `/jobs/match`

Match a resume against a job description.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "resume_id": "resume_id",
  "job_description": "Job description text"
}
```

**Response:**
```json
{
  "success": true,
  "match_percentage": 85,
  "missing_skills": ["Kubernetes", "Docker"],
  "matching_skills": ["Python", "FastAPI"],
  "optimization_suggestions": [...]
}
```

#### Get Job Recommendations

**GET** `/jobs/recommendations`

Get job recommendations based on resume.

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "recommendations": [
    {
      "title": "Senior Python Developer",
      "company": "Tech Company",
      "match_score": 92,
      "skills_match": [...]
    }
  ]
}
```

### Error Responses

#### 401 Unauthorized
```json
{
  "detail": "Invalid or expired token"
}
```

#### 400 Bad Request
```json
{
  "detail": "Invalid request data",
  "errors": {...}
}
```

#### 500 Internal Server Error
```json
{
  "detail": "Internal server error"
}
```

## Rate Limiting

- 100 requests per minute for authenticated users
- 10 requests per minute for unauthenticated endpoints

## Response Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Internal Server Error
