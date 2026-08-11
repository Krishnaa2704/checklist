# Career OS — 6 Month Learning Roadmap

An interactive personal learning cockpit built around eight tracks:

- 🧠 DSA
- 💻 Backend / SDE
- 🐍 Python Engineering
- ☁️ Cloud / DevOps
- 🤖 AI Engineering
- 📊 Data Engineering
- 🏗️ Projects
- 💼 Job / Interviews

## Features

- Six-month structured roadmap per track
- Interactive checklist
- Per-track completion percentage
- Overall completion percentage
- Progress persisted in browser LocalStorage
- Responsive desktop/tablet/mobile UI
- CSS 3D animated roadmap core
- Hash-based navigation with Home / All Roadmaps navigation
- GitHub Pages deployment workflow

## Live deployment

GitHub Pages is configured to deploy through `.github/workflows/deploy.yml`.

After enabling GitHub Pages for the repository, the project URL is:

`https://krishnaa2704.github.io/checklist/`

## Local development

Open `index.html` directly in a browser, or run a small local server such as:

`python -m http.server 8000`

Then visit `http://localhost:8000`.

## Git workflow

```bash
git clone https://github.com/Krishnaa2704/checklist.git
cd checklist
git status
git add .
git commit -m "Update roadmap"
git push origin main
```

Every push to `main` triggers the GitHub Pages workflow once Pages has been enabled for the repository.