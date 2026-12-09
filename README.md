# Two-Factor Authentication System with Face Recognition

This is a local full-stack Two-Factor Authentication (2FA) project featuring user registration (Full Name, USN, Email, Password), Argon2id password hashing, RFC 6238 TOTP authenticator codes with replay protection, one-time Argon2id-hashed backup codes, OpenCV YuNet + SFace face recognition with basic head-movement liveness detection and Fernet-encrypted biometric templates, persistent 5-attempt account lockout, and audit logging.

## Requirements

- Python 3.10 or newer
- Node.js LTS with npm
- A phone with an authenticator app (Google Authenticator / Microsoft Authenticator)
- A working webcam for face enrollment and verification

## Start the backend

Open PowerShell in the project folder and run:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend\requirements.txt
python backend\download_models.py
copy .env.example .env
python backend\app.py
```

The API runs on `http://127.0.0.1:5000`. On first start it creates `backend/instance/users.db` and `backend/instance/app.key` (unless `SECRET_KEY` is set in `.env`). Existing `users.db` databases are upgraded automatically on startup by `migrate_existing_database()`.

## Start the frontend

Open a second PowerShell window in the project folder and run:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api` requests to `http://127.0.0.1:5000`, keeping cookies same-origin.

## Main demo flow

1. **Register:** Enter Full Name, USN, Email, and Password.
2. **Authenticator Setup:** Click **Show setup QR code**, scan it in an authenticator app, and confirm with a 6-digit code.
3. **Face Registration:** Accept consent and capture 3 camera frames while slightly turning your head.
4. **Sign In (3-Step):**
   - Step 1: Email and password (`POST /api/login/password`).
   - Step 2: 6-digit TOTP code or one-time backup recovery code (`POST /api/login/verify-code`).
   - Step 3: Live face recognition + head-movement liveness check (`POST /api/login/verify-face`).
5. **Dashboard:** View account profile, re-enrol or delete face template, generate 8 one-time backup codes, review security activity, and log out.
