# Deploying savinasun.github.io

The site is built and published by `.github/workflows/deploy.yml` on every push to `main`
(or manually from the Actions tab via "Run workflow").

One-time setup: GitHub repo → Settings → Pages → Build and deployment → Source: **GitHub Actions**.

What the workflow does:
1. Compiles `cv.tex` to PDF with TeX Live (no local LaTeX needed).
2. Copies the repo (minus `.git`, `.github`, LaTeX sources and build files) into `_site/`.
3. Publishes the CV at its own addresses:
   - https://savinasun.github.io/cv.pdf  (main link, used on the homepage)
   - https://savinasun.github.io/cv/     (redirects to cv.pdf)
   - https://savinasun.github.io/CV.pdf and /static/CV.pdf (kept so old links still work)
4. Deploys `_site/` to GitHub Pages.

To update the CV: edit `cv.tex`, commit, push. Compiled PDFs are git-ignored.

Optional local preview (needs a LaTeX install, e.g. `brew install --cask mactex-no-gui`):

    latexmk -pdf cv.tex && python3 -m http.server 8000
