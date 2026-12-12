# webpage

Personal site of Jaime Riesgo Pardo: projects, research and a downloadable CV. Plain HTML and CSS, no build step. Spanish and English, switched with the ES/EN button (choice saved in the browser).

## Structure

- `index.html`: all content. Each text appears twice, `data-l="es"` and `data-l="en"`; CSS shows the one matching `<html lang>`.
- `assets/style.css`: styles (light and dark mode follow the system setting).
- `assets/CV_Jaime_Riesgo_Pardo.pdf`: the CV served for download. Replace this file to update it.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

`.github/workflows/pages.yml` publishes the site to GitHub Pages on every push to `main`. One-time setup: Settings → Pages → Source: **GitHub Actions**.
