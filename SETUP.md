# Resume Builder Application - Setup Guide

This application is a full-stack resume analysis and tailoring tool with authentication, ATS scoring, and AI-powered resume optimization.

## Architecture Overview

### Backend (Node.js/Express)
- **Port**: 5000
- **Database**: MongoDB
- **API Routes**:
  - `/api/auth` - User authentication (signup/login)
  - `/api/resume` - ATS scoring and PDF generation
  - `/api/tailor` - AI-powered resume tailoring with Gemini AI

### Frontend (React)
- **Port**: 3000
- **Public APIs**: Communicates with backend at `http://localhost:5000`

## Prerequisites

- **Node.js** (v16+) and npm
- **MongoDB** (running locally or connection string)
- **Gemini API Key** (already configured in .env)

## Setup Instructions

### 1. Install Dependencies

**Backend:**
```bash
cd backend
npm install
```

**Frontend:**
```bash
cd frontend
npm install
```

### 2. Backend Configuration

The backend already has a `.env` file configured with:
- `GEMINI_API_KEY` - For AI resume tailoring
- `JWT_SECRET` - For authentication tokens
- `MONGODB_URI` - Database connection
- `PORT` - Server port (5000)

If you need to modify, update `backend/.env`:
```
GEMINI_API_KEY=your_api_key_here
JWT_SECRET=your_secret_key
MONGODB_URI=mongodb://localhost:27017/resume-builder
PORT=5000
```

### 3. MongoDB Setup

#### Option A: Local MongoDB
```bash
# Install MongoDB if not already installed
# macOS:
brew install mongodb-community

# Windows:
# Download and install from https://www.mongodb.com/try/download/community

# Start MongoDB
mongod
```

#### Option B: MongoDB Atlas (Cloud)
1. Create account at https://www.mongodb.com/cloud/atlas
2. Create a cluster and get connection string
3. Update `MONGODB_URI` in `.env`

### 4. Run the Application

**Terminal 1 - Start Backend Server:**
```bash
cd backend
npm start
# or use: node server.js
```

Expected output:
```
MongoDB connected
Server running on port 5000
```

**Terminal 2 - Start Frontend Development Server:**
```bash
cd frontend
npm start
```

The frontend will open at `http://localhost:3000`

## API Endpoints

### Authentication

**Sign Up**
```
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Login**
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}

Response:
{
  "token": "jwt_token_here",
  "user": {
    "id": "user_id",
    "email": "john@example.com",
    "name": "John Doe"
  }
}
```

### Resume Analysis

**ATS Score Analysis**
```
POST /api/resume/ats-score
Content-Type: application/json

{
  "resumeText": "Your resume text here...",
  "role": "frontend" | "backend" | "fullstack" | "devops" | "datascience"
}

Response:
{
  "totalScore": 78,
  "breakdown": {
    "keyword": 20,
    "verbs": 15,
    "impact": 10,
    "sections": 18,
    "length": 15
  }
}
```

**Download Resume as PDF**
```
POST /api/resume/download
Content-Type: application/json

{
  "resumeText": "Your resume text here..."
}
```

### AI Resume Tailoring

**Tailor Resume for Job**
```
POST /api/tailor/resume-tailor
Content-Type: application/json

{
  "resumeText": "Your resume text...",
  "jobDescription": "Job description text..."
}

Response:
{
  "output": "Tailored resume text here..."
}
```

## Features

✅ User Authentication (Signup/Login)
✅ ATS Score Analysis
  - Keyword matching
  - Action verb detection
  - Impact metric detection
  - Section analysis
  - Length optimization

✅ Resume PDF Generation
✅ AI-Powered Resume Tailoring (Gemini AI)
✅ Analysis History Tracking
✅ Responsive Design

## File Structure

```
backend/
├── server.js                 # Main server file
├── package.json
├── .env                      # Environment configuration
├── middleware/
│   └── authMiddleware.js     # JWT authentication
├── models/
│   ├── User.js              # User schema
│   └── resume.js            # Resume schema
├── routes/
│   ├── auth.js              # Authentication routes
│   ├── resume.js            # Resume analysis routes
│   └── gemaini.js           # AI tailoring routes
└── utils/
    ├── atsScorer.js         # ATS scoring logic
    └── pdfGenerator.js      # PDF generation

frontend/
├── src/
│   ├── App.jsx              # Main app component
│   ├── App.css
│   ├── index.js
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── ATSScore.jsx
│   │   ├── PersonalInfo.jsx
│   │   ├── Education.jsx
│   │   ├── Skills.jsx
│   │   ├── JobTailor.jsx
│   │   └── templates/
│   │       ├── TemplateOne.jsx
│   │       └── TemplateTwo.jsx
│   └── ...
└── package.json
```

## Troubleshooting

### Backend won't start
- Check if port 5000 is available
- Ensure MongoDB is running
- Verify `.env` file exists and has correct values

### Frontend can't connect to backend
- Ensure backend is running on port 5000
- Check browser console for CORS errors
- Verify API URLs in frontend code point to `http://localhost:5000`

### Authentication errors
- Clear localStorage in browser (DevTools → Application → Storage)
- Ensure JWT_SECRET matches between login and subsequent requests

### MongoDB connection fails
- Verify MongoDB is running (`mongod`)
- Check MONGODB_URI in `.env`
- For Atlas, ensure IP whitelist allows your connection

## Production Deployment

Before deploying:
1. Update `JWT_SECRET` to a secure random string
2. Use MongoDB Atlas for production database
3. Set `NODE_ENV=production`
4. Configure CORS for your domain
5. Use HTTPS
6. Update API endpoints to production URLs

## Notes

- The application uses JWT tokens stored in localStorage
- CORS is enabled for development (localhost:3000)
- Gemini API key is configured for AI features
- All routes use ES6 module syntax
