# Sangini AI 🏥
### *Empowering Every ASHA Worker, Caring for Every Village*

> An AI-powered digital healthcare assistant for ASHA (Accredited Social Health Activist) workers in rural India — built for the **Build for Good 2026 Hackathon**.

---

## 🌟 Problem Statement

ASHA workers are India's frontline healthcare heroes — but they are overwhelmed by paperwork, manual record-keeping, and lack of real-time decision support. Sangini AI is designed to reduce this burden so ASHA workers can spend more time caring for people and less time managing records.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔐 Authentication | Firebase Phone OTP + Email login |
| 👩‍⚕️ Patient Records | Real-time patient profiles stored in Firestore |
| 🏠 Home Visits | Record vitals, symptoms, and observations |
| 🤖 AI Health Assistant | Gemini AI-powered healthcare guidance |
| 📊 Village Dashboard | Real-time health analytics from Firestore |
| 🧠 AI Health Insights | Gemini-generated actionable village health insights |
| 📄 OCR Prescription Scanner | Gemini Vision extracts data from prescription images |
| 🔔 Notifications | Vaccination, ANC/PNC, and follow-up reminders |

---

## 🛠️ Tech Stack

### Frontend
- **React 18** + **TypeScript**
- **Tailwind CSS v3** — mobile-first responsive design
- **Vite** — fast build tool
- **Lucide React** — icons

### Backend & Database
- **Firebase Authentication** — Phone OTP + Email/Password
- **Firebase Firestore** — real-time NoSQL database (asia-south2, Delhi)
- **Firebase Storage** — document uploads (via Cloudinary in MVP)

### AI & Intelligence
- **Google Gemini AI** (gemini-3.5-flash) — health assistant + OCR
- Real conversation history maintained across sessions
- AI-generated village health insights

### Deployment
- **Vercel** — production deployment
- **GitHub** — version control with branch strategy

---

## 📁 Project Structure

```
src/
├── components/        ← Reusable UI components
├── pages/             ← Full screens
│   ├── Login.tsx      ← Firebase authentication
│   ├── Home.tsx       ← Dashboard with live data
│   ├── Patients.tsx   ← Firestore patient records
│   ├── Assistant.tsx  ← Gemini AI health assistant
│   ├── Village.tsx    ← Analytics + AI insights
│   └── OCR.tsx        ← Gemini Vision OCR
├── services/          ← Backend logic
│   ├── firebase.ts    ← Firebase connection
│   ├── authService.ts ← Authentication
│   ├── patientService.ts ← CRUD operations
│   ├── analyticsService.ts ← Village statistics
│   ├── geminiService.ts ← Gemini AI chat
│   └── insightsService.ts ← AI health insights
├── context/
│   └── AuthContext.tsx ← Global auth state
├── hooks/
│   └── usePatients.ts ← Firestore data hook
├── types/             ← TypeScript types
├── utils/             ← Helper functions
└── constants/         ← Fixed values
```

---

## 🗄️ Firestore Collections

```
patients/
  └── {patientId}     ← Patient profiles, vitals, conditions

visits/
  └── {visitId}       ← Home visit records

followUps/
  └── {followUpId}    ← Follow-up reminders
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Firebase project
- Gemini API key from aistudio.google.com

### Installation

```bash
# Clone the repository
git clone https://github.com/Juhimishra01/-Sangini-AI-Empowering-Every-ASHA-Worker-Caring-for-Every-Village.git

# Navigate to project
cd -Sangini-AI-Empowering-Every-ASHA-Worker-Caring-for-Every-Village

# Install dependencies
npm install

# Start development server
npm run dev
```

### Environment Variables

Create a `.env` file in the root directory:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_GEMINI_API_KEY=your_gemini_api_key
```

---

## 👥 Team

| Member | Role |
|--------|------|
| **Juhi Mishra** | Team Lead — Architecture, AI Integration, Firebase, Deployment, Analytics |
| **vipasha** | Frontend Development |
| **Deepti** | Machine Learning |
| **Gunjan** | Analytics & Data |

---

## 🌍 Impact

Sangini AI targets India's **1 million+ ASHA workers** who collectively serve over **1 billion people** in rural communities. By reducing administrative burden and providing AI-powered decision support, Sangini AI helps ASHA workers:

- Spend more time with patients, less time on paperwork
- Make better-informed decisions with AI guidance
- Track village health trends in real time
- Never miss a vaccination or follow-up appointment

---

## 🔒 Security

- Firebase Authentication with domain restrictions
- Environment variables secured via Vercel
- Firestore security rules with test mode (production rules in Phase 12)
- No sensitive data stored in version control

---

## 📱 Screenshots

*Mobile-first design optimized for ASHA workers in the field*

- Login screen with Firebase OTP
- Home dashboard with real-time village stats
- Patient records with medical history
- AI Health Assistant powered by Gemini
- Village analytics with AI-generated insights
- Gemini Vision prescription scanner

---

## 🏆 Hackathon

**Build for Good 2026**

Sangini AI was built as part of the Build for Good 2026 Hackathon with the goal of transforming rural healthcare delivery in India through AI.

---

## 📄 License

MIT License — feel free to build on this for social good.

---

*Built with ❤️ for India's frontline health workers*
