# SAT Tetris Review Game

A browser-based Tetris game that quizzes you with Digital SAT-style questions as you play. Wrong answers are logged locally so you can review them later.

## Play locally

Open `index.html` in a browser (Chrome, Edge, or Firefox).

Or from this folder:

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080`.

## Host on GitHub Pages

1. Create a new GitHub repository (public if you want free Pages hosting).
2. Push this folder:

```bash
git add index.html README.md .gitignore
git commit -m "Add SAT Tetris Review Game for GitHub Pages"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
4. After a minute, the game will be live at:

`https://YOUR_USERNAME.github.io/YOUR_REPO/`

## Controls

| Key | Action |
|-----|--------|
| ← → | Move |
| ↑ | Rotate |
| ↓ | Soft drop |
| Space | Hard drop |
| P | Pause |
| A / B / C / D | Answer quiz (when modal is open) |

Progress and wrong-answer logs are stored in your browser (`localStorage`). Use **Export log** to download a JSON backup.

## What’s included

- `index.html` — the full game (UI, Tetris logic, and embedded question bank)
- Self-contained: no build step, no external dependencies
