# Database Schema

## Collections Overview

```
MongoDB Database: resume_analyzer
├── users
├── resumes
├── jobs
├── skills
├── interview_questions
└── analytics
```

## Collection: users

Stores user account information.

```javascript
{
  _id: ObjectId,
  email: String (unique),
  username: String (unique),
  password_hash: String,
  name: String,
  profile_picture: String,
  bio: String,
  
  // Resume tracking
  resume_ids: [ObjectId],
  total_resumes: Number,
  
  // Preferences
  preferred_job_titles: [String],
  preferred_locations: [String],
  
  // Account status
  is_active: Boolean,
  is_verified: Boolean,
  verification_token: String,
  
  // Timestamps
  created_at: Date,
  updated_at: Date,
  last_login: Date
}
```

**Indexes:**
- `email` (unique)
- `username` (unique)
- `created_at`

## Collection: resumes

Stores resume data and analysis results.

```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  filename: String,
  file_path: String,
  file_type: String, // 'PDF' or 'DOCX'
  
  // Extracted data
  extracted_data: {
    name: String,
    email: String,
    phone: String,
    location: String,
    professional_summary: String,
    skills: [String],
    education: [
      {
        degree: String,
        field: String,
        institution: String,
        graduation_date: String
      }
    ],
    experience: [
      {
        title: String,
        company: String,
        duration: String,
        description: String
      }
    ],
    projects: [
      {
        name: String,
        description: String,
        technologies: [String]
      }
    ],
    certifications: [String],
    languages: [String]
  },
  
  // ATS Scoring
  ats_score: Number (0-100),
  ats_report: {
    category_scores: {
      structure: Number,
      keywords: Number,
      skills: Number,
      formatting: Number,
      experience: Number
    },
    recommendations: [String]
  },
  
  // Version control
  version: Number,
  is_public: Boolean,
  title: String,
  
  // Job matching history
  job_matches: [
    {
      job_id: ObjectId,
      match_percentage: Number,
      matched_at: Date
    }
  ],
  
  // AI Feedback
  ai_feedback: {
    grammar_improvements: [String],
    content_improvements: [String],
    project_enhancements: [String]
  },
  improvement_suggestions: [String],
  
  // Timestamps
  created_at: Date,
  updated_at: Date,
  last_analyzed: Date
}
```

**Indexes:**
- `user_id`
- `created_at`
- `ats_score`

## Collection: jobs

Stores job descriptions for matching.

```javascript
{
  _id: ObjectId,
  title: String,
  company: String,
  description: String,
  requirements: [String],
  
  // Extracted skills
  required_skills: [String],
  preferred_skills: [String],
  
  // Job details
  location: String,
  job_type: String, // 'Full-time', 'Part-time', 'Contract', 'Internship'
  salary_min: Number,
  salary_max: Number,
  currency: String,
  experience_level: String, // 'Entry-level', 'Mid-level', 'Senior', 'Lead'
  
  // Source info
  job_url: String,
  source: String, // 'LinkedIn', 'Indeed', 'Manual', etc
  
  // Posting info
  posted_date: Date,
  application_deadline: Date,
  is_active: Boolean,
  
  // Metadata
  created_at: Date,
  updated_at: Date
}
```

**Indexes:**
- `company`
- `title`
- `posted_date`
- `is_active`

## Collection: skills

Master list of skills for categorization.

```javascript
{
  _id: ObjectId,
  name: String (unique),
  category: String, // 'Programming', 'Framework', 'Database', 'Tool', 'Soft Skills'
  proficiency_levels: [String], // ['Beginner', 'Intermediate', 'Advanced', 'Expert']
  related_skills: [String],
  industry: String,
  is_trending: Boolean,
  
  created_at: Date,
  updated_at: Date
}
```

**Indexes:**
- `name` (unique)
- `category`
- `is_trending`

## Collection: interview_questions

Stores generated interview questions.

```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  resume_id: ObjectId,
  job_id: ObjectId,
  
  questions: [
    {
      question: String,
      category: String, // 'Technical', 'HR', 'Behavioral', 'Project-based'
      difficulty: String, // 'Easy', 'Medium', 'Hard'
      suggested_answer: String,
      related_skills: [String]
    }
  ],
  
  generated_at: Date,
  used_in_interview: Boolean
}
```

**Indexes:**
- `user_id`
- `resume_id`
- `job_id`

## Collection: analytics

Stores analytics data for dashboard.

```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  resume_id: ObjectId,
  
  metrics: {
    ats_scores_over_time: [{ date: Date, score: Number }],
    skill_improvements: [{ skill: String, progress: Number }],
    resume_versions: Number,
    job_applications: Number,
    interview_preparations: Number
  },
  
  skill_distribution: {
    programming_languages: [String],
    frameworks: [String],
    tools: [String],
    soft_skills: [String]
  },
  
  created_at: Date,
  updated_at: Date
}
```

**Indexes:**
- `user_id`
- `resume_id`
- `updated_at`

## Relationships

```
users (1) ----< (many) resumes
users (1) ----< (many) interview_questions
resumes (1) ----< (many) job_matches (in resume document)
jobs (1) ----< (many) job_matches (in resume document)
resumes (1) ----< (1) analytics
```

## Indexing Strategy

### Indexes on Common Queries

```javascript
// Find user's resumes
db.resumes.createIndex({ user_id: 1, created_at: -1 })

// Find active jobs
db.jobs.createIndex({ is_active: 1, posted_date: -1 })

// Find trending skills
db.skills.createIndex({ is_trending: 1, category: 1 })

// Find user's analytics
db.analytics.createIndex({ user_id: 1, updated_at: -1 })
```

## Data Validation Rules

### Users
- Email must be valid email format
- Username must be 3-50 characters, alphanumeric + underscore
- Password must be at least 8 characters
- Name must be 2-100 characters

### Resumes
- File size max 5MB
- Supported formats: PDF, DOCX
- ATS score must be 0-100
- Version must start from 1

### Jobs
- Title must be 5-200 characters
- Salary min must be <= salary max
- Job type must be one of predefined values
- Experience level must be one of predefined values

### Skills
- Name must be unique
- Category must be one of predefined categories
- Name length 2-50 characters
