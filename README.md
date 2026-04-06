# MenyAI

AI-powered literacy platform (Kinyarwanda). **Mobile app** (React Native/Expo), **backend** (Node.js + Express + Firebase), and **admin panel** (React) for managing lessons, users, and progress.

---
## Project structure

```
MenyAI/
├── mobile/          # Expo app (auth, lessons, practice, progress)
├── backend/         # Express API (lessons, progress, auth, admin API)
├── admin-panel/     # Web dashboard (lessons CRUD, users, progress)
├── firestore.rules  # Firestore security rules
├── firebase.json    # Firebase CLI config
└── .firebaserc      # Firebase project id (menyai-27cfc)
```
## Prerequisites
 
- Node.js 18+
- pnpm (`npm install -g pnpm`)
- Firebase project (Auth + Firestore enabled)
- OpenAI API key *(optional, for AI tutor)*
 
---
 
## Installation
 
```bash
# From repo root
pnpm install
cd backend && pnpm install && cd ..
cd admin-panel && pnpm install && cd ..
cd mobile && pnpm install && cd ..
```
 
---
 
## Backend
 
```bash
cd backend
cp .env.example .env
```
 
Edit `backend/.env`:
 
```env
PORT=4000
GOOGLE_APPLICATION_CREDENTIALS=../your-firebase-key.json  # path to Firebase service account JSON
ADMIN_SECRET=your-secret                                   # omit to use mock Admin/123
OPENAI_API_KEY=sk-...                                      # optional
```
 
> **Firebase service account:** Firebase Console → Project settings → Service accounts → Generate new private key.
 
```bash
pnpm start
# Verify: http://localhost:4000/health
```
 
---
 
## Mobile App
 
```bash
cd mobile
# Create mobile/.env
echo "EXPO_PUBLIC_API_URL=http://localhost:4000" > .env
 
pnpm start          # then press 'a' for Android or 'i' for iOS
# or
pnpm android        # requires Android emulator
```
 
---
 
## Admin Panel
 
```bash
cd admin-panel
pnpm dev
# Opens at http://localhost:3000
# Login: Admin / 123 (or your ADMIN_SECRET)
```
 
---
 
## Build Android APK (local)
 
Requires Android Studio and `JAVA_HOME` set.
 
```bash
cd mobile
pnpm run build:apk
# Output: mobile/android/app/build/outputs/apk/release/app-release.apk
```
 
---
 
## Deployed Backend
 
Live URL: `https://menyai-nslw.onrender.com`
 
Set this as `EXPO_PUBLIC_API_URL` in `mobile/.env` and as Backend URL in the admin panel for production use.
 
---
 
## Key API Endpoints
 
| Endpoint | Description |
|---|---|
| `GET /health` | Health check |
| `GET /api/lessons` | List lessons |
| `GET/POST /api/progress` | User progress (Bearer token) |
| `POST /api/ai/chat` | AI tutor (Bearer token) |
| `/api/admin/*` | Admin CRUD (X-Admin-Key header) |
