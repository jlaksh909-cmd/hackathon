# Resume Builder - ATS Analysis & AI Optimization Tool

A full-stack web application for analyzing resumes against ATS (Applicant Tracking System) criteria and using AI to tailor resumes for specific job descriptions.

## 🎯 Features

### Core Features
- **User Authentication** - Secure signup/login with JWT tokens
- **ATS Score Analysis** - Comprehensive resume scoring with breakdown:
  - Keyword matching for specific job roles
  - Action verb detection
  - Impact metrics (numbers, percentages)
  - Section structure validation
  - Optimal length recommendations

- **Resume Tools**
  - PDF generation and download
  - Analysis history tracking
  
- **AI Integration**
  - Gemini AI powered resume tailoring
  - Job description-based optimization
  - Professional wording improvements

### Supported Job Roles
- Frontend Developer
- Backend Developer
- Full Stack Developer
- DevOps Engineer
- Data Scientist

## 📊 Technology Stack

### Backend
- **Framework**: Node.js + Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **AI**: Google Gemini API
- **PDF Generation**: PDFKit

### Frontend
- **Framework**: React 19
- **Testing**: Jest + React Testing Library
- **Animations**: Framer Motion
- **Styling**: CSS + Inline Styles

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    React Frontend                        │
│            (http://localhost:3000)                      │
│  - Auth Pages (Login/Signup)                            │
│  - Resume Analysis Dashboard                            │
│  - History & Results Display                            │
└──────────────────────┬──────────────────────────────────┘
                       │ REST API
                       │ (JSON)
┌──────────────────────▼──────────────────────────────────┐
│              Express.js API Server                      │
│            (http://localhost:5000)                      │
├──────────────────────────────────────────────────────────┤
│ Routes:                                                  │
│ • /api/auth          - User authentication             │
│ • /api/resume        - ATS analysis & PDF              │
│ • /api/tailor        - AI resume optimization          │
├──────────────────────────────────────────────────────────┤
│ Services:                                               │
│ • JWT Authentication (authMiddleware.js)               │
│ • ATS Scoring (atsScorer.js)                          │
│ • PDF Generation (pdfGenerator.js)                     │
│ • AI Tailoring (Gemini API)                           │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┴─────────────┐
        │                            │
    ┌───▼────┐              ┌───────▼────┐
    │ MongoDB │              │ Gemini API │
    │ (Users, │              │ (Resume    │
    │ Resumes)│              │ Tailoring) │
    └────────┘              └────────────┘
```

## 📋 API Endpoints

### Authentication
```
POST /api/auth/signup
POST /api/auth/login
```

### Resume Analysis
```
POST /api/resume/ats-score      - Get ATS compatibility score
POST /api/resume/download        - Download resume as PDF
```

### AI Tailoring
```
POST /api/tailor/resume-tailor  - Tailor resume for job description
```

## 🚀 Getting Started

### Prerequisites
- Node.js v16+
- npm/yarn
- MongoDB (local or Atlas)
- Gemini API key

### Installation

```bash
# Clone and setup
git clone <repo>
cd resume-builder

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd frontend
npm install
```

### Configuration

1. **Backend Environment** (backend/.env)
```
GEMINI_API_KEY=your_api_key
JWT_SECRET=your_secret_key
MONGODB_URI=mongodb://localhost:27017/resume-builder
PORT=5000
```

2. **Start MongoDB**
```bash
mongod
```

### Running the Application

**Backend Server** (Terminal 1)
```bash
cd backend
npm start
# Server runs on http://localhost:5000
```

**Frontend Development Server** (Terminal 2)
```bash
cd frontend
npm start
# App opens at http://localhost:3000
```

## 📖 Usage

1. **Sign Up/Login**
   - Create account with email and password
   - Login to access the dashboard

2. **Analyze Resume**
   - Paste your resume text
   - Select target job role
   - Click "Analyze Resume"
   - View detailed ATS score breakdown

3. **Review History**
   - All analyses are saved in history
   - Track score improvements over time

4. **Optimize with AI** (Coming Soon)
   - Paste job description
   - Get AI-powered resume suggestions
   - Maintain professional authenticity

## 📁 Project Structure

```
resume-builder/
├── backend/
│   ├── server.js                   # Express server
│   ├── package.json
│   ├── .env                        # Configuration
│   ├── middleware/
│   │   └── authMiddleware.js       # JWT verification
│   ├── models/
│   │   ├── User.js                 # User schema
│   │   └── resume.js               # Resume schema
│   ├── routes/
│   │   ├── auth.js                 # Auth endpoints
│   │   ├── resume.js               # Resume endpoints
│   │   └── gemaini.js              # AI tailoring
│   └── utils/
│       ├── atsScorer.js            # Scoring algorithm
│       └── pdfGenerator.js         # PDF creation
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── App.jsx                 # Main component
│   │   ├── App.css
│   │   ├── index.js
│   │   └── components/
│   │       ├── Navbar.jsx
│   │       ├── Hero.jsx
│   │       ├── ATSScore.jsx
│   │       ├── Login.jsx
│   │       ├── JobTailor.jsx
│   │       └── templates/
│   └── package.json
│
├── QUICK_START.md                  # Quick setup guide
├── SETUP.md                        # Detailed documentation
└── README.md                       # This file
```

## 🔐 Security

- **Passwords**: Hashed with bcryptjs
- **Authentication**: JWT tokens with configurable expiry
- **API Security**: CORS enabled for development
- **Environment Variables**: Sensitive data in .env file

## 🎓 Learning Resources

- [Express.js Documentation](https://expressjs.com)
- [React Documentation](https://react.dev)
- [MongoDB Guide](https://docs.mongodb.com)
- [JWT Authentication](https://jwt.io)
- [Google Gemini API](https://ai.google.dev)

## 🐛 Troubleshooting

### MongoDB Connection Issues
```bash
# Ensure MongoDB is running
mongod

# Check connection string in .env
MONGODB_URI=mongodb://localhost:27017/resume-builder
```

### Port Already in Use
```bash
# Kill process on port 5000
# Windows: netstat -ano | findstr :5000
# Linux/Mac: lsof -i :5000
```

### Frontend Can't Reach Backend
- Verify backend is running on http://localhost:5000
- Check CORS configuration
- Inspect browser console for errors

## 📈 Future Enhancements

- [ ] Resume templates editor
- [ ] Multiple file upload (PDF/Word)
- [ ] Real-time collaboration
- [ ] Advanced analytics dashboard
- [ ] Integration with job boards
- [ ] Mobile application
- [ ] Resume version history

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## 👨‍💻 Author

Resume Builder Team

---

**Start optimizing your resume today! 🚀📄**

For quick setup, see [QUICK_START.md](./QUICK_START.md)
For detailed documentation, see [SETUP.md](./SETUP.md)
