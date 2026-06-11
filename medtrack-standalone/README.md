# MedTrack — Single File Edition

## Deploy to Vercel (2 minutes)

### Step 1 — GitHub
1. Go to github.com → sign in / create account
2. Click **+** → **New repository** → name it `medtrack` → **Create repository**
3. Click **uploading an existing file**
4. Drag in: `index.html`, `vercel.json`, `.gitignore`
5. Click **Commit changes**

### Step 2 — Vercel
1. Go to vercel.com → **Sign up with GitHub**
2. Click **Add New → Project** → select `medtrack`
3. Click **Deploy** (no settings needed — it just works)
4. You get a live URL like `medtrack.vercel.app`

### Step 3 — Add to iPhone
1. Open the URL in **Safari** on iPhone
2. Tap **Share** → **Add to Home Screen** → **Add**

---

## Updating the app
When Claude gives you a new version:
1. Go to your repo on github.com
2. Click `index.html` → pencil icon (Edit)
3. Select all → paste the new file
4. Click **Commit changes**
5. Vercel rebuilds automatically in ~30 seconds

**Only `index.html` ever changes.**
