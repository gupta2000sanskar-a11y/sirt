# MockAI - Complete AI Placement Prep Platform

## ✅ What's Built

### Backend (Node.js + Express + MongoDB)
- **JWT Authentication** - Secure signup/login with bcrypt password hashing
- **MongoDB Integration** - Persistent data storage with Mongoose models (User, Resume, Interview, AptitudeResult)
- **Fallback Mode** - Works with in-memory store if MongoDB unavailable
- **Resume Upload & Analysis** - PDF parsing, skill extraction, AI weakness analysis
- **RAG Interview System** - Context-aware question generation based on resume
- **AI Evaluation** - OpenAI GPT-3.5-turbo for answer scoring and feedback
- **Aptitude Test API** - Save and retrieve test results
- **Dashboard Analytics** - Aggregated stats, charts data, job readiness score
- **PDF Report Generation** - Structured JSON endpoint for interview reports
- **AI Mentor Chat** - OpenAI-powered career guidance

### Frontend (React + Vite + Tailwind-style CSS)
- **JWT Auth Flow** - Login, Signup, Profile with token-based auth
- **Dark/Light Mode** - Theme toggle with CSS variables
- **Resume Upload** - Drag-drop PDF upload with skill visualization
- **Mock Interview** - Voice input, webcam recording, AI avatar, TTS
- **Aptitude Test** - Timed MCQs with instant feedback
- **Dashboard** - Charts (Recharts), job readiness score, recent history
- **AI Mentor** - 7 tabs: overview, skill gaps, roadmap, career recs, badges, weekly plan, chat
- **PDF Report Download** - Client-side PDF generation with jsPDF
- **Responsive UI** - Mobile-friendly glassmorphic design

## 🚀 Quick Start

### 1. Install Dependencies
```bash
# Root
npm install

# Server
cd server
npm install

# Client
cd ../client
npm install
```

### 2. Configure Environment
Edit `server/.env`:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/placementai
JWT_SECRET=your_secret_key_here
JWT_EXPIRES_IN=7d
OPENAI_API_KEY=your_openai_key_here
```

### 3. Start MongoDB (Optional)
```bash
# If MongoDB installed locally
mongod

# Or use MongoDB Atlas cloud (update MONGODB_URI in .env)
```

### 4. Run the App
```bash
# From root directory
npm run dev
```

This starts:
- Backend: http://localhost:5000
- Frontend: http://localhost:5173

## 📁 Project Structure

```
sagathon/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── context/       # AuthContext (JWT)
│   │   ├── hooks/         # Custom hooks (TTS, webcam)
│   │   ├── pages/         # Route pages
│   │   ├── data/          # Static data (questions, mentor logic)
│   │   └── App.jsx        # Main app with routing
│   └── package.json
│
├── server/                # Node.js backend
│   ├── config/           # Database connection
│   ├── controllers/      # Business logic
│   ├── middleware/       # Auth, upload
│   ├── models/           # Mongoose schemas
│   ├── routes/           # API endpoints
│   ├── utils/            # AI, PDF parsing, skill extraction
│   ├── data/             # In-memory fallback store
│   ├── uploads/          # Resume PDFs
│   └── index.js          # Express server
│
└── package.json          # Root scripts
```

## 🔑 Key Features

### Authentication
- JWT tokens stored in localStorage
- Protected routes on frontend
- Auth middleware on backend
- Bcrypt password hashing
- Fallback to in-memory if MongoDB unavailable

### Interview System
- RAG-powered question generation
- Resume-based personalization
- Voice input (Web Speech API)
- Webcam recording (MediaRecorder API)
- Text-to-speech (SpeechSynthesis API)
- AI avatar with speaking animation
- Real-time answer evaluation
- Downloadable PDF reports

### Dashboard
- Job readiness score (weighted: 50% interview, 30% aptitude, 20% resume)
- Performance charts (Recharts)
- Recent interview history
- Aptitude test results
- Skill radar chart

### Dark/Light Mode
- CSS variables for theming
- Toggle button in navbar
- Persists in localStorage

## 🛠️ Tech Stack

**Frontend:**
- React 19
- React Router
- Framer Motion (animations)
- Recharts (charts)
- jsPDF (PDF generation)
- Lucide React (icons)

**Backend:**
- Node.js + Express
- MongoDB + Mongoose
- JWT (jsonwebtoken)
- Bcrypt (password hashing)
- Multer (file upload)
- pdf-parse (PDF extraction)
- OpenAI API (GPT-3.5-turbo)

## 📝 API Endpoints

### Auth
- `POST /api/auth/signup` - Create account
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user (protected)
- `PATCH /api/auth/profile` - Update profile (protected)

### Resume
- `POST /api/resume/upload` - Upload PDF
- `GET /api/resume` - List resumes
- `GET /api/resume/:id` - Get resume details
- `POST /api/resume/:id/analyze` - AI weakness analysis
- `DELETE /api/resume/:id` - Delete resume

### Interview
- `GET /api/interview/roles` - Get available roles
- `POST /api/interview/start` - Start interview
- `POST /api/interview/answer` - Submit answer
- `POST /api/interview/end` - End interview
- `GET /api/interview/:id` - Get session details

### Aptitude
- `POST /api/aptitude/result` - Save test result
- `GET /api/aptitude/history` - Get user history

### Dashboard
- `GET /api/dashboard/stats` - Get analytics

### Report
- `GET /api/report/interview/:id` - Get interview report JSON

### Mentor
- `POST /api/mentor/chat` - AI mentor chat

## 🎯 Default Credentials

The app works without MongoDB using in-memory storage. Just signup with any email/password.

With MongoDB, all data persists across restarts.

## 🔧 Troubleshooting

**MongoDB connection fails:**
- App automatically falls back to in-memory storage
- Check `MONGODB_URI` in `.env`
- Ensure MongoDB is running

**OpenAI API errors:**
- Set valid `OPENAI_API_KEY` in `.env`
- App falls back to mock responses if key missing

**Port 5000 already in use:**
- Change `PORT` in `.env`
- Update `API_URL` in frontend files

## 📦 Production Deployment

1. Set `NODE_ENV=production` in `.env`
2. Build frontend: `cd client && npm run build`
3. Serve static files from Express
4. Use MongoDB Atlas for database
5. Set secure `JWT_SECRET`
6. Enable HTTPS
7. Add rate limiting
8. Configure CORS for production domain

## 🎨 Customization

**Theme Colors:**
Edit `client/src/index.css` CSS variables

**Question Bank:**
Edit `server/utils/aiEvaluator.js` fallback question bank

**Aptitude Questions:**
Edit `client/src/data/aptitudeQuestions.js`

**AI Mentor Logic:**
Edit `client/src/data/mentorEngine.js`

## 📄 License

MIT

---

**Built with ❤️ for placement preparation**
