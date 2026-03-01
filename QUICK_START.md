# Quick Start Guide

## 🚀 Start the Application in 3 Steps

### Step 1: Install Dependencies
```bash
# Terminal 1 - Install Backend Dependencies
cd backend
npm install

# Terminal 2 - Install Frontend Dependencies  
cd frontend
npm install
```

### Step 2: Start MongoDB
```bash
# Make sure MongoDB is running
mongod
```

### Step 3: Start Both Servers

**Terminal 1 - Backend (Port 5000):**
```bash
cd backend
npm start
```

**Terminal 2 - Frontend (Port 3000):**
```bash
cd frontend
npm start
```

## ✨ What's Connected

✅ **Backend Routes**
- `POST /api/auth/signup` - Create new user
- `POST /api/auth/login` - Login and get JWT token
- `POST /api/resume/ats-score` - Analyze resume for ATS compatibility
- `POST /api/resume/download` - Download resume as PDF
- `POST /api/tailor/resume-tailor` - Tailor resume using AI

✅ **Frontend Features**
- Sign up / Login with backend authentication
- Paste resume text and select job role
- Get ATS compatibility score with breakdown
- View analysis history
- AI-powered resume optimization coming soon

## 📝 Test the App

1. Open `http://localhost:3000` in browser
2. Sign up with email and password
3. Paste sample resume text
4. Select a job role (Frontend, Backend, etc.)
5. Click "Analyze Resume" to see ATS score
6. Check analysis history

## 🔑 Example Resume Text

```
JOHN DOE
john@example.com | (123) 456-7890

SUMMARY
Experienced software developer with expertise in JavaScript, React, and modern web technologies.

EXPERIENCE
Senior Frontend Developer | TechCorp | 2021-Present
- Developed responsive web applications using React and Node.js
- Optimized page load times by 40% through code splitting and lazy loading
- Led team of 5 developers on cross-functional projects

SKILLS
HTML, CSS, JavaScript, React, Node.js, Express, MongoDB, Git, API Design

EDUCATION
Bachelor of Science in Computer Science | State University | 2019
```

## 📂 What's Running Where

- **Frontend App**: `http://localhost:3000`
- **Backend API**: `http://localhost:5000`
- **MongoDB**: `mongodb://localhost:27017/resume-builder`

## ⚠️ Common Issues

| Issue | Solution |
|-------|----------|
| Port 5000 already in use | Kill the process or use different port |
| MongoDB connection error | Start MongoDB with `mongod` |
| Frontend can't reach backend | Check backend is running on 5000 |
| Login/Signup errors | Check browser console and backend logs |

## 📚 Full Documentation

See [SETUP.md](./SETUP.md) for detailed documentation on:
- API endpoints
- Architecture
- Environment configuration
- Troubleshooting
- Production deployment

---

**Happy Resume Building! 📄✨**
