# Music KPI Calculator

A simple React + Tailwind web app to calculate common music KPIs (save rate, skip rate, completion rate, listener→follower conversion, RPM, watch %, CTR, ticket sell-through, merch conversion, ROAS, CAC, payback months).

## Quick start

```bash
# 1) Install deps
npm install

# 2) Run locally
npm run dev

# 3) Build for production
npm run build
npm run preview
```

## Deploy (fast options)
- **Vercel**: Import the repo and deploy (Vercel auto-detects Vite).  
- **Netlify**: New site → Import → Build command `npm run build`, Publish dir `dist/`.  
- **GitHub Pages**: Build locally, then publish the `dist/` folder.

No data is uploaded—everything is computed in-browser.

## GitHub + Vercel (recommended)

1) Create a new **private GitHub repo** (e.g., `music-kpi-calculator`).
2) Push this folder to GitHub:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/<your-username>/music-kpi-calculator.git
   git push -u origin main
   ```
3) On **Vercel** → New Project → Import the GitHub repo.
4) Framework preset: **Vite**, Build command: `npm run build`, Output dir: `dist/`. (Already set by `vercel.json`.)
5) Deploy → You’ll get a live URL. Add your custom domain if desired.
