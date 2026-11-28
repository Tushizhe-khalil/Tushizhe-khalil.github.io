# Shizhe Tu — Academic Homepage

This repository contains the static personal academic homepage of **Shizhe Tu (涂诗哲)**, an undergraduate student at Fudan University.

## Files

- `index.html` — page content and semantic structure
- `style.css` — responsive visual styling
- `assets/` — reserved for future public assets such as a profile photo or CV
- `.nojekyll` — tells GitHub Pages to serve the site as plain static files
- `.gitignore` — ignores local editor, operating-system, and temporary files

## Local preview

From this directory, start any local static HTTP server. For example, with Python:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Stop the server with `Ctrl+C`.

## GitHub Pages deployment

1. Create a **public** repository named `Tushizhe-khalil.github.io` under the GitHub account `Tushizhe-khalil`.
2. Upload `index.html`, `style.css`, `README.md`, `.nojekyll`, `.gitignore`, and the `assets/` folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. After the Pages workflow finishes, the public address will be:
   <https://tushizhe-khalil.github.io/>

The homepage intentionally contains only information supplied by the owner. Add future publications, projects, a CV, or awards only after the corresponding material is public and ready to share.

## Updating the homepage

Edit the relevant section in `index.html` or the styles in `style.css`, commit the changes, and push them to the `main` branch. GitHub Pages will rebuild the site automatically.
