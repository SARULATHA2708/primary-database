# ⚔ CodeBattle — Coding Challenge Platform

A fully free HackerEarth-style coding challenge platform.  
Built with plain HTML/CSS/JS + Supabase (free database) + Vercel (free hosting).

---

## 📁 Files

| File | Purpose |
|------|---------|
| `index.html` | Home page — lists all challenges |
| `challenge.html` | Challenge detail + code editor + AI hints |
| `leaderboard.html` | Live leaderboard sorted by score |
| `submit.html` | Submit score form |
| `create.html` | Create new challenges |
| `style.css` | All styles |
| `config.js` | Supabase URL + API key |

---

## 🚀 Deploy to Vercel (Free — 5 minutes)

### Step 1: Upload to GitHub
1. Go to github.com → your repository `challenge-platform`
2. Click "Add file" → "Upload files"
3. Drag ALL these files into the upload area
4. Click "Commit changes"

### Step 2: Deploy on Vercel
1. Go to vercel.com → click "Add New Project"
2. Click "Import" next to your `challenge-platform` repo
3. Leave all settings as default
4. Click "Deploy"
5. Wait 30 seconds → your site is LIVE! 🎉

Your site will be at: `https://challenge-platform.vercel.app`

---

## ⚙ Supabase Setup (already done)

Your Supabase tables needed:
- `problems` — stores all challenges
- `submissions` — stores all score submissions  
- `users` — stores participant info

Make sure Row Level Security (RLS) is OFF for all 3 tables,
or add these policies in Supabase → Authentication → Policies:
- Allow public SELECT on `problems`
- Allow public INSERT on `submissions`
- Allow public SELECT on `submissions`

---

## 🤖 AI Hints

AI hints use the Anthropic Claude API built into this platform.
They work automatically — no extra setup needed.

---

## 📌 How participants use the platform

1. Go to your site URL
2. Click any challenge
3. Read the problem, write code in the editor
4. Click "Run" to test, "Submit" to get score
5. Click "AI Hint" for hints
6. Go to Submit Score page to record their score
7. Check Leaderboard to see rankings

---

## 🔧 Customise

- Change platform name: search "CodeBattle" in all HTML files and replace
- Change colors: edit CSS variables in `style.css` under `:root`
- Add your logo: replace the text logo in navbar with an `<img>` tag
