# Healio – Comprehensive Healthcare Management System

Healio modernizes day-to-day clinical operations by connecting healthcare providers and patients through a single cross-platform experience. The platform spans appointment scheduling, patient engagement, digital records, e-prescriptions, billing support, lab coordination, AI assistance, and real-time notifications.

## 🎯 Project Overview
- *Frontend*: React Native (Expo) app targeting web, iOS, and Android
- *Backend*: Node.js/Express server with Firebase Admin SDK and Socket.io
- *Database*: Firebase Firestore for secure, scalable document storage
- *Authentication*: Firebase Authentication with JWT handoff to the backend
- *AI Assist*: OpenRouter-powered chatbot for instant guidance

## 🏥 Key Features

### For Healthcare Providers
- *Unified Dashboard* for appointments, patients, revenue, and alerts
- *Patient Management* with profiles, medical history, and triage notes
- *Appointment Scheduling* with automated reminders and role-based actions
- *E-Prescriptions* for creating and tracking prescriptions digitally
- *Billing & Invoicing* hooks for recording payment intents and statuses

### For Patients
- *Profile & Medical Records* with secure access to history and notes
- *Appointment Booking* with doctor availability and follow-up reminders
- *Medication Tracking* with refill reminders via notifications
- *Lab & Telemedicine* flows for test bookings and remote consults

### Platform-Wide
- Multi-role access (Patient, Doctor, Lab, Admin)
- Reusable design system with responsive layouts
- Socket.io push notifications across devices
- Health-focused AI chatbot and knowledge retrieval

## 🛠 Tech Stack

| Layer      | Technology |
|-----------|------------|
| Frontend  | React Native (Expo), TypeScript, React Navigation, Zustand, Axios, React Native Paper |
| Backend   | Node.js, Express.js, Firebase Admin, Socket.io, Joi, Winston |
| Database  | Firebase Firestore |
| Auth      | Firebase Authentication + custom role middleware |
| Tooling   | npm, ESLint, Prettier, Jest, Expo CLI, EAS |

## 📋 Prerequisites
- Node.js 18+
- npm or yarn
- Firebase project (Firestore, Authentication, Cloud Messaging)
- Expo CLI and Expo Go for mobile testing
- Git (workflow + deployments)

## 🚀 Getting Started

### Backend
```
git clone https://github.com/gowtham893/Healio-SWE-project
cd healio/backend
npm install
```


Create backend/.env:
```
env
PORT=4000
HOST=0.0.0.0
NODE_ENV=development
FIREBASE_SERVICE_ACCOUNT_PATH=./serviceAccountKey.json
OPENROUTER_API_KEY=your-openrouter-api-key
```

Then run:
```
npm run dev    # development
npm start      # production
```

API base URL: http://localhost:4000

### Frontend
```
bash
cd ../frontend
npm install
```


Create frontend/.env or update src/utils/constants.ts:

```
export const API_BASE_URL = __DEV__
  ? getDevBaseUrl()
  : 'https://your-production-backend.com';

export const FIREBASE_CONFIG = {
  apiKey: 'xxx',
  authDomain: 'xxx.firebaseapp.com',
  projectId: 'xxx',
  storageBucket: 'xxx.appspot.com',
  messagingSenderId: 'xxx',
  appId: '1:xxx:web:xxx'
};
```


Start Expo:
```
npm start      # web and QR for mobile
npm run web    # browser
npm run android
npm run ios
```


## 🌐 API Documentation
- Interactive docs: http://localhost:4000/api-docs
- Base URL: http://localhost:4000/api

### Core Endpoints
- POST /api/auth/login – Firebase token validation + role sync
- GET /api/users / GET /api/users/doctors – Admin-facing user data
- POST /api/bookings / PATCH /api/bookings/:id – Scheduling workflow
- GET /api/medicines / GET /api/medicines/search – Catalog search
- POST /api/chatbot – AI health assistant
- GET /api/notifications – Real-time message history
- GET /api/system/status – Deployment health

See src/routes for the complete list.

## 🧪 Testing
```
cd backend && npm test
cd frontend && npm test
```

## 👤 Demo Credentials
- *Admin*: admin@healio.com / admin123
- *Doctor*: doctor@healio.com / doctor123
- *Patient*: patient@healio.com / patient123

## 🤝 Contributing
1. Fork the repo
2. git checkout -b feature/awesome
3. Commit with descriptive messages
4. Ensure tests/docs are updated
5. Open a PR linked to an issue

## 🚢 Deployment
- *Backend*: npm run build → deploy to Render/Railway/Heroku/Vercel functions
- *Frontend*: npm run build (web) or eas build --platform android|ios
- Update .env files with production Firebase credentials and secrets
- Set API_BASE_URL to the deployed backend before publishing

## 🔐 Security & Ops
- Enforce HTTPS and strict CORS
- Store secrets in environment variables or managed secrets
- Enable Firebase security rules & Firestore indexes
- Monitor logs via Winston + hosting dashboards
- Rate limiting and input validation already wired in middleware

## 📚 Additional Docs
- DEPLOYMENT_GUIDE.md – detailed backend + frontend rollout
- DEPLOYMENT_DAY_CHECKLIST.md – final go-live checks
- QUICK_REFERENCE.md – frequently used commands
- LECTURER_QA.md / PRESENTATION_TIPS.md – demo prep resources

## 📄 License
MIT License. See LICENSE for details.

## 📧 Contact
- Email: cs24b1042@iiitr.ac.in
- GitHub Issues: open an issue in this repo
- Project Board: track progress on the linked board

Made with ❤ by Team Healio.
