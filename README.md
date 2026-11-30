# Academic Website

Personal academic homepage for GitHub Pages. Plain HTML and CSS: no JavaScript, no build step, no external fonts or libraries.

## Files

- `index.html`: all of the page content, written directly as HTML
- `styles.css`: the whole stylesheet (one text column, system serif fonts, print styles)
- `assets/headshot.jpeg`: portrait shown in the header
- `assets/CV_digital(4).pdf`: the CV linked from the page
- `.github/workflows/pages.yml`: deploys the site to GitHub Pages on every push to `main`
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Editing

Edit `index.html` directly. Each section (About, Projects, Publications, Awards and recognitions, CV, Contact) is a `<section>` with plain headings, paragraphs and lists, so adding a project or paper means copying the block above it and changing the text.

To replace the CV, put the new PDF in `assets/` and update the two links to it in `index.html` (search for `.pdf`).

## Local preview

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages

1. In GitHub, open `Settings > Pages`.
2. Under `Build and deployment`, set `Source` to `GitHub Actions`.
3. Push to `main`; the `Deploy GitHub Pages` workflow publishes the site to `https://skcy2001.github.io/website/`.

If GitHub Actions is disabled for the repository, enable it first in `Settings > Actions`.
