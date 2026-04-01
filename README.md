# BruceWayneOS 🦇

Growth operator client acquisition software.

## Deploy in 5 minutes

### Step 1 — Push to GitHub

1. Go to [github.com/new](https://github.com/new)
2. Create a new **private** repo called `bruce-wayne-os`
3. Upload all these files (drag & drop works):
   - `public/index.html`
   - `api/claude.js`
   - `package.json`
   - `vercel.json`
   - `.gitignore`
   - `README.md`

Or if you have git installed:
```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/YOUR_USERNAME/bruce-wayne-os.git
git push -u origin main
```

### Step 2 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Import your `bruce-wayne-os` repo
4. Leave all settings as default — Vercel auto-detects the config
5. Click **Deploy**

### Step 3 — Add your API key

1. In your Vercel project, go to **Settings → Environment Variables**
2. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-...` (your key from [console.anthropic.com](https://console.anthropic.com))
3. Click **Save**
4. Go to **Deployments** and click **Redeploy** (required for env vars to take effect)

That's it. Your app is live at `https://bruce-wayne-os.vercel.app` (or your custom domain).

---

## File Structure

```
bruce-wayne-os/
├── api/
│   └── claude.js      ← Vercel serverless function (proxies to Anthropic)
├── public/
│   └── index.html     ← Full app (all tabs, all features)
├── package.json
├── vercel.json
├── .gitignore
└── README.md
```

## How the API key works

- Your key is stored as a **Vercel environment variable** — never exposed in the frontend
- The app calls `/api/claude` (your own backend)
- Your backend calls Anthropic with the key from `process.env.ANTHROPIC_API_KEY`
- Users never see the key

## Data / Memory

- All lead state, notes, and pivot history are saved in **localStorage** in the browser
- Use **Export JSON** to back up your data
- Use **Import JSON** to restore or transfer between devices
