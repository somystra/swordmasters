# ⚔️ SwordMasters.io – World Championship Clone

A pixel-faithful recreation of the **SwordMasters.io** login and item-shop pages, themed for the World Championship Edition.

---

## 📁 Project Structure

```
swordmasters-clone/
├── index.html    ← Login page + loading screen
├── game.html     ← Armor shop / game UI
└── README.md
```

---

## 🚀 Deploy on Render.com (Free Static Site)

### Step 1 – Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit – SwordMasters clone"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/swordmasters-clone.git
git push -u origin main
```

### Step 2 – Create a Render Static Site

1. Go to [https://render.com](https://render.com) → **New** → **Static Site**
2. Connect your GitHub repository
3. Fill in the settings:
   - **Name:** `swordmasters-clone` (or any name you like)
   - **Branch:** `main`
   - **Root Directory:** *(leave blank)*
   - **Build Command:** *(leave blank)*
   - **Publish Directory:** `.`
4. Click **Create Static Site**
5. Render will give you a live URL like `https://swordmasters-clone.onrender.com` 🎉

---

## 🎮 Features

- **Login page** – Epic fantasy background with swords, flags, knight silhouettes, trophy, soccer balls and a glowing center light beam
- **Loading screen** – Spinning multi-ring loader, CSS character animation, rotating tips, animated progress bar and "Connecting to server…" text
- **Armor shop** – 6 unlockable chestplates (Leather → Iron → Steel → Golden → Diamond → Void), stat display panel, buy button with toast confirmation, keyboard ← → navigation
- Fully responsive and works on mobile

---

## ⌨️ Keyboard Shortcuts (Game Page)

| Key         | Action              |
|-------------|---------------------|
| `←`         | Previous armor      |
| `→`         | Next armor          |
| `Enter`     | Chat highlight      |

---

## 🛠 Tech Stack

- Pure HTML5 + CSS3 + Vanilla JavaScript
- No dependencies, no build step
- Google Fonts: Cinzel, Rajdhani, Nunito

---

## 📝 Notes

- No backend required – this is a fully static front-end clone
- Login accepts any non-empty username (demo mode)
- Session username stored in `sessionStorage`
