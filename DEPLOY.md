# Deploy BondUnity → bondunity.is-a.dev

## Step 1 — Push to GitHub (2 min)

1. Go to https://github.com/new
2. Create repo named: bondunity  (private is fine)
3. Run these commands in your project folder:

```
git init
git add .
git commit -m "BondUnity initial deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/bondunity.git
git push -u origin main
```

## Step 2 — Deploy to Railway (3 min)

1. Go to https://railway.app
2. Sign up with GitHub (free)
3. Click "New Project" → "Deploy from GitHub repo"
4. Select your bondunity repo
5. Railway auto-detects Python and deploys
6. Go to Settings → Networking → Generate Domain
7. You get: bondunity-production.up.railway.app
8. Copy this URL — you need it for Step 3

## Step 3 — Get bondunity.is-a.dev (5 min)

1. Go to https://github.com/is-a-dev/register
2. Fork the repo
3. In your fork, go to domains/ folder
4. Create new file: bondunity.json
5. Paste this content (replace YOUR_RAILWAY_URL):

{
  "owner": {
    "username": "YOUR_GITHUB_USERNAME",
    "email": "your@email.com"
  },
  "record": {
    "CNAME": "YOUR_RAILWAY_URL"
  }
}

Example CNAME value: bondunity-production.up.railway.app

6. Commit the file
7. Open a Pull Request to the main is-a-dev/register repo
8. They usually approve within a few hours (sometimes minutes)

## Done!
Your app will be live at: https://bondunity.is-a.dev
