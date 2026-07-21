# JobFlow — Human-in-the-Loop AI Job Application Platform

An AI-powered job application automation platform with swipe-based discovery, intelligent resume tailoring, cover letter generation, and one-click application submission.

## Architecture

```
jobflow/
├── frontend/                  # React + Tailwind CSS SPA
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.js           # Navigation with mobile drawer
│   │   │   ├── ProgressStepper.js  # Multi-step progress indicator
│   │   │   └── ProtectedRoute.js   # Auth guard
│   │   ├── context/
│   │   │   └── AuthContext.js      # Firebase Auth provider
│   │   ├── pages/
│   │   │   ├── LoginPage.js        # Login / Signup with Google OAuth
│   │   │   ├── DashboardPage.js    # Overview dashboard
│   │   │   ├── UploadPage.js       # Resume upload (PDF/DOC)
│   │   │   ├── PreferencesPage.js  # Job type, location, skills
│   │   │   ├── SwipePage.js        # Tinder-style job cards
│   │   │   ├── TailorPage.js       # AI resume tailoring + cover letter
│   │   │   ├── SubmitPage.js       # Review & submit application
│   │   │   └── ApplicationsPage.js # Submitted applications list
│   │   ├── services/
│   │   │   ├── api.js              # Axios API client
│   │   │   └── firebase.js         # Firebase client config
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css               # Tailwind + custom styles
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── package.json
│
├── backend/                   # Node.js + Express API
│   ├── config/
│   │   ├── firebase.js        # Firebase Admin SDK setup
│   │   └── azure.js           # Azure OpenAI config
│   ├── middleware/
│   │   └── auth.js            # JWT token verification
│   ├── routes/
│   │   ├── jobs.js            # Job listing + recommendation
│   │   ├── resume.js          # Upload + storage + PDF parsing
│   │   ├── ai.js              # Resume tailoring + cover letter
│   │   ├── feedback.js        # Swipe feedback + learning
│   │   ├── application.js     # Application submission + email
│   │   └── user.js            # Preferences + profile
│   ├── services/
│   │   ├── aiService.js       # Azure GPT-4o integration
│   │   └── emailService.js    # Nodemailer email sending
│   ├── seedJobs.js            # Seed 15 jobs to Firebase
│   ├── server.js              # Express entry point
│   ├── .env.example
│   └── package.json
│
└── README.md
```

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React 18, Tailwind CSS, Framer Motion, Axios |
| Backend    | Node.js, Express, Firebase Admin SDK |
| Database   | Firebase Realtime Database          |
| Storage    | Firebase Storage                    |
| Auth       | Firebase Authentication             |
| AI         | Azure OpenAI GPT-4o                 |
| Email      | Nodemailer (SMTP)                   |

## Prerequisites

- Node.js 18+
- Firebase project with Auth, Realtime DB, and Storage enabled
- Firebase service account JSON key
- Azure OpenAI resource with GPT-4o deployment
- SMTP credentials (Gmail App Password recommended)

## Setup

### 1. Clone & Install

```bash
# Backend
cd backend
cp .env.example .env
# Edit .env with your credentials
npm install

# Frontend
cd ../frontend
cp .env.example .env
npm install
```

### 2. Configure Backend `.env`

```env
FIREBASE_DATABASE_URL=https://job-application-1ce2f-default-rtdb.firebaseio.com/
FIREBASE_STORAGE_BUCKET=job-application-1ce2f.firebasestorage.app
FIREBASE_SERVICE_ACCOUNT_PATH=./serviceAccountKey.json

AZURE_OPENAI_ENDPOINT=https://team7-4116-resource.services.ai.azure.com
AZURE_OPENAI_API_KEY=your_key_here
AZURE_OPENAI_DEPLOYMENT=gpt-4o
AZURE_OPENAI_API_VERSION=2024-08-01-preview

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
HR_EMAIL=hr@example.com

PORT=5000
FRONTEND_URL=http://localhost:3000
```

### 3. Firebase Service Account

Download your service account key from Firebase Console:
Project Settings > Service Accounts > Generate New Private Key

Save it as `backend/serviceAccountKey.json`.

### 4. Seed Jobs

```bash
cd backend
node seedJobs.js
```

This loads 15 job descriptions into Firebase Realtime DB.

### 5. Run

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm start
```

Frontend: http://localhost:3000
Backend: http://localhost:5000

## User Flow

1. **Sign Up / Login** — Email/password or Google OAuth
2. **Upload Resume** — PDF or DOC file, parsed and stored
3. **Set Preferences** — Job types, locations, skills, experience
4. **Swipe Jobs** — Drag-swipe cards right (like) or left (pass)
5. **AI Tailor Resume** — GPT-4o rewrites resume for the target job
6. **Generate Cover Letter** — AI-written cover letter
7. **Edit** — Human-in-the-loop editing of AI outputs
8. **Submit** — Email sent to HR with resume + cover letter attached

## Firebase Database Structure

```
/jobs/{jobId}           — Job listings (seeded)
/users/{uid}/resume     — Uploaded resume metadata + text
/users/{uid}/preferences — Job preferences
/users/{uid}/profile    — User profile
/feedback/{uid}/{jobId} — Swipe + application feedback
/applications/{uid}/    — Submitted applications
```

## Learning System

The feedback loop at `/feedback/{uid}/{jobId}` stores:
- `liked` — Whether the user swiped right
- `applied` — Whether they applied
- `success` — Application outcome (updated later)

This data is used to filter already-seen jobs and improve recommendations by tracking which job types, skills, and companies the user prefers.

## API Endpoints

| Method | Endpoint               | Description                |
|--------|------------------------|----------------------------|
| GET    | /api/jobs              | List all jobs              |
| POST   | /api/jobs/recommend    | Get recommended jobs       |
| POST   | /api/resume/upload     | Upload resume              |
| GET    | /api/resume            | Get user's resume          |
| POST   | /api/ai/tailor         | AI tailor resume           |
| POST   | /api/ai/cover-letter   | Generate cover letter      |
| POST   | /api/ai/match          | Get match score            |
| POST   | /api/feedback/swipe    | Save swipe feedback        |
| POST   | /api/application/submit| Submit application         |
| GET    | /api/application       | List applications          |
| POST   | /api/user/preferences  | Save preferences           |
| GET    | /api/user/preferences  | Get preferences            |

All authenticated endpoints require `Authorization: Bearer <firebase_token>`.

## Deployment

### Frontend (Vercel / Netlify)

```bash
cd frontend
npm run build
# Deploy build/ folder
```

Set environment variable: `REACT_APP_API_URL=https://your-api.com/api`

### Backend (Railway / Render / GCP)

```bash
cd backend
# Deploy with your platform of choice
# Ensure all .env variables are set
```

### Firebase

1. Enable Authentication (Email/Password + Google)
2. Enable Realtime Database (set rules to authenticated read/write)
3. Enable Storage (set rules to authenticated upload)

Recommended Realtime DB rules:
```json
{
  "rules": {
    "jobs": { ".read": true, ".write": false },
    "users": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    },
    "feedback": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    },
    "applications": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    }
  }
}
```


