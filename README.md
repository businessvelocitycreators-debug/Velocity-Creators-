# Velocity Creators — Website (V2 + Google Sheets DB + Mobile V2)

Studio website for **Velocity Creators** (`Tumkur, Karnataka` · `business.velocitycreators@gmail.com` · `+91 6362135680`), built with React, Vite, Tailwind CSS, Framer Motion, Three.js, and Lucide icons.

## Quick Local Run

```bash
npm install
cp .env.example .env
# Edit .env and paste your Google Apps Script Web App URL:
# VITE_GOOGLE_SHEETS_WEBHOOK_URL=https://script.google.com/macros/s/.../exec
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

`vite.config.js` uses `base: process.env.VITE_BASE_PATH || './'`, so the built `dist/` folder works on GitHub Pages subpaths (`https://<user>.github.io/<repo>/`), custom domains, Cloudflare Pages, or Vercel.

## Google Spreadsheet Database Setup

1. Open your Google Sheet database: `Velocity Creators — Applications Database` (tabs: `Applications`, `Dashboard`, `Apps_Script_Setup`).
2. Open **Extensions → Apps Script** and paste the contents of `google-apps-script/Code.gs`.
3. Click **Deploy → New deployment → Type: Web app** (`Execute as: Me`, `Who has access: Anyone`) and copy the `/exec` URL.

## Deploy to GitHub Pages (Automatic)

1. Push all files from this folder (including the hidden `.github/workflows/deploy.yml` folder) to your GitHub repository's `main` branch.
2. In GitHub: **Settings → Secrets and variables → Actions → New repository secret**:
   - Name: `VITE_GOOGLE_SHEETS_WEBHOOK_URL`
   - Value: your `https://script.google.com/macros/s/.../exec` URL
3. In GitHub: **Settings → Pages → Source:** select **GitHub Actions**.
4. Every push to `main` automatically builds and publishes the live website.
