# 🎓 TrainFlow Pro — Sales Training Portal

A clean, colorful trainee management dashboard to track sales training program progress.

## Features
- 📊 Stats dashboard with clickable filter cards
- ✅ Phase checkboxes for all 10 training stages
- 📋 Per-stage remarks & notes modal per trainee
- 📨 Day message templates with WhatsApp integration
- 🗑 Delete trainees with confirmation
- 💾 All data saved to localStorage (persists on refresh)
- ⚠️ Overdue detection based on enroll date

---

## 🚀 Run Locally

```bash
npm install
npm run dev
```

Then open: http://localhost:5173

---

## 📦 Build for Production

```bash
npm run build
```

Output goes to `/dist` folder.

---

## 🌐 Deploy to GitHub Pages

### Step 1 — Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/trainflow-pro.git
git push -u origin main
```

### Step 2 — Install gh-pages
```bash
npm install --save-dev gh-pages
```

### Step 3 — Add to package.json scripts
```json
"homepage": "https://YOUR_USERNAME.github.io/trainflow-pro",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

### Step 4 — Deploy
```bash
npm run deploy
```

Your app will be live at: `https://YOUR_USERNAME.github.io/trainflow-pro`

---

## 🌐 Deploy to Vercel (Easiest)

1. Go to https://vercel.com
2. Click **"Add New Project"**
3. Import your GitHub repo
4. Framework: **Vite**
5. Click **Deploy** — done! ✅

---

## 🌐 Deploy to Netlify

1. Go to https://netlify.com
2. Drag & drop the `/dist` folder after running `npm run build`
3. Or connect your GitHub repo for auto-deploys

---

## Tech Stack
- React 18
- Vite
- Tailwind CSS (via CDN classes)
- localStorage for persistence
