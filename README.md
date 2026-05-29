# REZOX Music Player

A futuristic web-based music player with YouTube audio, spinning vinyl disc, and mobile support.

---

## Run Locally

```bash
npm install
npm start
```

Then open `http://localhost:3000` in your browser.

---

## Deploy to Render.com (GitHub method)

### Step 1 — Push to GitHub

1. Create a new GitHub repo (e.g. `rezox-music-player`)
2. Run inside this folder:

```bash
git init
git add .
git commit -m "Initial REZOX deploy"
git remote add origin https://github.com/YOUR_USERNAME/rezox-music-player.git
git push -u origin main
```

### Step 2 — Create a Web Service on Render

1. Go to [https://render.com](https://render.com) and sign in
2. Click **New → Web Service**
3. Connect your GitHub repo
4. Fill in these settings:

| Setting | Value |
|---|---|
| **Environment** | Node |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Branch** | `main` |

5. Click **Create Web Service** — Render will deploy automatically

### Step 3 — Environment Variables (optional)

No required environment variables. Render automatically sets `PORT`.

---

## Deploy via Dockerfile (optional)

Render also supports Docker deployments. Just select **Docker** as the environment when creating the service — it will use the included `Dockerfile` automatically.

---

## Project Structure

```
rezox-music-player/
├── public/
│   └── index.html       ← The complete REZOX app
├── server.js            ← Express server
├── package.json
├── Dockerfile
├── render.yaml          ← Render auto-deploy config
├── .gitignore
└── README.md
```
