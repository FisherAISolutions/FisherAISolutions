# Fisher AI Solutions Landing Page

Static landing page for **fisheraisolutions.online**.

## Structure

- `index.html` – main page
- `styles.css` – layout & visual styles
- `script.js` – small enhancements (mobile nav + dynamic year)

## Quick start

Open locally:

```bash
# from this folder
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new repo, for example `fisheraisolutions-site`.
2. Commit these files and push to GitHub.
3. In the repo's **Settings → Pages**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main` (or `master`), folder: `/root`
4. Save – GitHub will build and give you a public URL.

## Deploy to Vercel

1. Go to Vercel and import your GitHub repository.
2. Framework preset: **Other** (it's just HTML/CSS/JS).
3. Build command: _leave empty_.
4. Output directory: `.` (a dot).
5. Deploy.

You can then attach your custom domain `fisheraisolutions.online` in Vercel's project settings.
