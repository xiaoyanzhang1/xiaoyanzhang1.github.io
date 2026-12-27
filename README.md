# Xiaoyan Zhang — Academic Portfolio

Astro 5 academic homepage, configured for https://xiaoyanzhang1.github.io/.

## Deploy to the existing GitHub Pages repository

1. Keep a backup or create a backup branch of your existing repository.
2. Extract the ZIP contents into the root of the existing xiaoyanzhang1.github.io repository, keeping the .github directory and package-lock.json.
3. On GitHub, select repository Settings → Pages → Build and deployment → Source → GitHub Actions.
4. Commit the new files and push to your default branch (main or master). The supplied workflow builds and deploys the site. If an old Pages deployment workflow exists, disable it after confirming that the new workflow works.
5. Open Actions, wait for the deployment to succeed, then visit the GitHub Pages URL.

The included workflow follows the official Astro GitHub Pages deployment guide:
https://docs.astro.build/en/guides/deploy/github/

## Edit and preview locally

Use Node.js 24:
    npm ci
    npm run dev
    npm run build

- src/pages/index.astro: homepage biography, news, education, experience, teaching, awards.
- src/data/publications.ts: publication list and selected flag.
- src/pages/publications.astro: publications archive and filtering.
- src/styles.css: visual layout and colors.
- public/assets/: profile photo, university logos, and the CV.

The source package contains the latest uploaded CV, including its contact details. Review it before publishing to a public repository. Existing legacy paths for the CV, portrait, and university logos are also maintained. Both copies of each asset should be updated if the asset changes.
