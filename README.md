# Jacopo Quizi — Academic website

Static, dependency-free personal website (plain HTML + one CSS file).

## Files
- `index.html` — home / introduction
- `publications.html` — papers, preprints, talks, teaching
- `cv.html` — embeds and links the CV PDF
- `contact.html` — contact details
- `style.css` — shared styling (white + lilac `rgb(211,195,255)`)
- `CV_Jacopo_Quizi.pdf` — the CV, served from this same repository

## Preview locally
Just open `index.html` in a browser, or serve the folder:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publish on GitHub Pages
1. Create a repository and push these files to the `main` branch
   (keep `CV_Jacopo_Quizi.pdf` in the repo root so `cv.html` can find it).
2. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`.
3. The site will be available at `https://<username>.github.io/<repo>/`.

To update the CV, replace `CV_Jacopo_Quizi.pdf` (same filename) and push.
