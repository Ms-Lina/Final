## Environment configuration checklist (moderator-friendly)

This project has 3 separate apps:

- `backend/` (Express API)
- `admin-panel/` (React/Vite dashboard)
- `mobile/` (Expo/React Native)

The files below are **not committed** (or should not contain secrets). Create them locally as needed.

---

## Backend (`backend/.env`) — required

Create it:

```bash
cd backend
copy .env.example .env
```

Minimum required for the backend to serve real data:

- `PORT=4000` (optional; defaults to 4000)
- **Firebase Admin credentials** (choose ONE approach):
  - **A) Local file path (recommended locally)**:  
    Set `GOOGLE_APPLICATION_CREDENTIALS=../<service-account>.json`  
    The JSON is downloaded from Firebase Console → Project settings → Service accounts → Generate new private key.
  - **B) Inline JSON (recommended for Render/Railway/Fly)**:  
    Set `FIREBASE_SERVICE_ACCOUNT_JSON={...}` (one-line JSON)

Optional (feature-dependent):

- `OPENAI_API_KEY=...` to enable the AI tutor endpoints (`/api/ai/*`)
- `ADMIN_SECRET=...` to require a real admin key for `/api/admin/*`
  - If you do **not** set `ADMIN_SECRET`, the reviewer login **Admin / 123** works as a mock flow.

Health check:

- `GET http://localhost:4000/health`  
  - `"firebase": true` means Firebase Admin SDK initialized successfully.
  - `"firebase": false` means APIs that require Firestore/Auth will return `503` until credentials are configured.

---

## Mobile (`mobile/.env`) — optional for local dev, recommended for APK/production

Create it:

```bash
cd mobile
copy .env.example .env
```

- `EXPO_PUBLIC_API_URL=...`
  - Local dev: can be left unset; the app uses localhost / emulator defaults.
  - APK / production: set this to your deployed backend URL (then rebuild).

---

## Admin panel (`admin-panel/.env`) — optional

Create it:

```bash
cd admin-panel
copy .env.example .env
```

- `VITE_API_URL=...`
  - Used as the default backend URL in builds (and on Netlify).
  - In local dev, the Vite proxy already forwards `/api` to `http://localhost:4000`.

- `VITE_BASE_PATH=/admin/` (only if you are serving the built admin panel under a subpath, e.g. behind the backend at `/admin/`).

