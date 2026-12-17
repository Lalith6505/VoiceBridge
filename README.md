# VoiceBridge Translator – Website

Static site (no build step) for GitHub Pages.

## Deploy
1. Create a GitHub repo, e.g. `voicebridge` (public).
2. Upload all files in this folder to the repo root (keep `.nojekyll`).
3. Repo **Settings › Pages › Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)`.
4. Your site goes live at `https://<your-username>.github.io/voicebridge/` in about a minute.
5. Use `https://<your-username>.github.io/voicebridge/privacy.html` as the **Privacy Policy URL** in Google Play Console.

## Before launch
- Update the Play Store link in `index.html` if your package name differs.
- Optional: add a `CNAME` file for a custom domain.
