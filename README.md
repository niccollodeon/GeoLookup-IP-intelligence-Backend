# GeoLookup — Backend API

Node.js/Express REST API for the GeoLookup app, hosted on **Railway**.

---

## 📁 Structure

```
api/
├── server.js       ← Express server, routes, seeder
├── package.json    ← Dependencies
├── .gitignore
└── db.json         ← Auto-generated on first run (never commit)
```

---

## 🚀 Local Development

```bash
npm install
npm start
```

Server runs at **http://localhost:8080**

On first start, `db.json` is auto-created and seeded with two users:

| Email | Password |
|-------|----------|
| admin@example.com | password123 |
| john@example.com | secret456 |

---

## 🔌 Endpoints

| Method | URL | Auth | Description |
|--------|-----|------|-------------|
| POST | `/api/login` | None | Login with email + password |
| GET | `/api/me` | Bearer token | Get current user info |
| POST | `/api/logout` | Bearer token | Logout |

### Login Request
```json
POST /api/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "password123"
}
```

### Login Response
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "name": "Admin User",
    "email": "admin@example.com"
  }
}
```

---

## 🌐 Deployment (Railway)

1. Push this `api/` folder to a GitHub repo
2. Go to [railway.app](https://railway.app) → **New Project → Deploy from GitHub**
3. Select your repo — Railway auto-detects Node.js and runs `npm start`
4. Copy the generated URL (e.g. `https://geolookup-ip-intelligence-backend-production.up.railway.app/api`)
5. Give that URL to the frontend as `VITE_API_BASE`

> Every push to GitHub triggers an automatic redeploy.

---

## 🛠 Tech Stack

- Node.js + Express
- JSON file database (`db.json` via Node's built-in `fs`)
- bcryptjs — password hashing
- jsonwebtoken — JWT authentication

---

## 🗄 Database

User data is stored in `db.json`, auto-created on first startup.  
To reset all users: delete `db.json` and restart the server.
