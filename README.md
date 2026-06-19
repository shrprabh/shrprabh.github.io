# Shreyas Prabhakar — Portfolio

A single self-contained file. No build step, no dependencies, works offline.

Live site: https://shrprabh.github.io/

Repository: https://github.com/shrprabh/shrprabh.github.io

## Run locally
Just open `index.html` in any browser (double-click it). That's it.

Optional — serve it like a real site:
```bash
cd deploy
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy to GitHub Pages
This repository is set up as a GitHub Pages user site. Push changes to `main` and GitHub Pages publishes from the repository root.

```bash
git add .
git commit -m "Update portfolio"
git push
```

Manual setup for a new repo:

1. Create a repo named `shrprabh.github.io`.
2. Put `index.html` in the repo root and push:
   ```bash
   git init
   git add index.html
   git commit -m "portfolio"
   git branch -M main
   git remote add origin https://github.com/shrprabh/shrprabh.github.io.git
   git push -u origin main
   ```
3. GitHub -> repo **Settings -> Pages** -> Source: **Deploy from a branch** -> Branch: `main` / `/ (root)` -> Save.
4. Live in ~1 min at `https://shrprabh.github.io/`.

## Custom domain (optional)
Add a `CNAME` file containing your domain, set the DNS record at your registrar, then set the domain under Settings → Pages.
