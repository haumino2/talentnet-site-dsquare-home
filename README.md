# Talentnet Website Prototype 2026

Interactive website prototype for Talentnet's DX/CX transformation — built by DSquare.

## Local Preview

Just open `index.html` in any browser — no build step, no npm, no server needed.

```bash
# macOS
open index.html

# Windows
start index.html

# Or with a local server (optional)
npx serve .
```

## Deploy to GitHub Pages

### Step 1 — Create a GitHub repository

1. Go to [github.com/new](https://github.com/new)
2. Name it e.g. `talentnet-prototype`
3. Set to **Public** (required for free GitHub Pages)
4. Click **Create repository**

### Step 2 — Push the files

```bash
git init
git add index.html README.md
git commit -m "Talentnet website prototype v2"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/talentnet-prototype.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main` / folder: `/ (root)`
4. Click **Save**

Your site will be live at:
```
https://YOUR_USERNAME.github.io/talentnet-prototype/
```
*(Takes ~60 seconds to deploy after first push)*

---

**Stack:** React 18 · Babel standalone · Zero dependencies · Single file
