# KaiserMSU.github.io

Personal academic portfolio for **Kaiser Mostafiz**, migrated from Google Sites (`sites.google.com/view/kaiser-mostafiz/home`) into a clean, static GitHub Pages repository that you can edit directly with **Codex** or any code editor.

## Quick Setup (Deploy to `https://kaisermsu.github.io/`)

1. On GitHub (signed in as `KaiserMSU`), create a new **public** repository named **`KaiserMSU.github.io`**.
2. Unzip this folder locally and initialize Git:
   ```bash
   cd KaiserMSU.github.io
   git init
   git add .
   git commit -m "Initial portfolio migrated from Google Sites"
   git branch -M main
   git remote add origin https://github.com/KaiserMSU/KaiserMSU.github.io.git
   git push -u origin main
   ```
3. In your repository on GitHub, go to **Settings > Pages**, set **Source** to **Deploy from a branch** (`main`, `/ (root)`), and click **Save**. Your site will go live at `https://kaisermsu.github.io/` in 1–2 minutes.

## Adding Your Photos, CV & Comic PDF

- **Profile photo:** Save your portrait as `assets/profile.jpg` and replace the `KM` monogram `<div>` in `index.html` with `<img src="assets/profile.jpg" alt="Kaiser Mostafiz" class="h-24 w-24 rounded-2xl object-cover border border-slate-200" />`.
- **Fieldwork gallery photos:** Drop your 10 photos into `assets/gallery/` using the filenames listed in `assets/gallery/README.txt` and update `renderGallery()` in `index.html` to render `<img>` tags.
- **CV PDF:** Currently links to your Google Drive preview (`KM_CV_Phd_watersheds.pdf`). You can also place a copy in `assets/cv/Kaiser_Mostafiz_CV.pdf` and point the CV buttons there.
- **Cape Coral Comic:** Place `Cape-Coral-Episode-01.pdf` in `assets/comics/` (or host on Google Drive if over GitHub's 100 MB limit) and link it in the Creative Works section.

## Editing with OpenAI Codex

Once this folder is on your computer (or in GitHub), open it in **Codex** (CLI or app) and ask it to add new publications, swap in your gallery photos, or customize colors/sections—then `git push` to publish live.

## Privacy Note

Your Springfield, MO street address and personal phone number from the old Google Site Contact page were intentionally omitted from the public HTML page.
