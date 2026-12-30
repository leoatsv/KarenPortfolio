# Karen Zhang — Portfolio Website

Static website converted from `Karen_Zhang_Portfolio.pdf`. No build step: plain HTML/CSS with images in `assets/`.

## Host on GitHub Pages
1. Create a new GitHub repository (e.g. `karen-zhang-portfolio`), public.
2. Upload everything in this folder (`index.html`, `assets/`, this README) to the repo root — drag-and-drop in the GitHub web UI works, or:
   ```
   git init && git add . && git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<username>/karen-zhang-portfolio.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. After a minute the site is live at `https://<username>.github.io/karen-zhang-portfolio/`.

Tip: name the repo `<username>.github.io` instead if you want the site at the root URL `https://<username>.github.io/`.
End
