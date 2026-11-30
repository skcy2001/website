# Academic Website

Personal academic homepage for GitHub Pages. Plain HTML and CSS: no JavaScript, no build step, no external fonts or libraries.

## Files

- `index.html`: home page (About paragraph and photo)
- `projects.html`, `publications.html`, `awards.html`, `contact.html`: one page per section
- `styles.css`: the whole stylesheet (blue sidebar, one Arial text size, phone layout, print styles)
- `assets/headshot.jpeg`: portrait shown on the home page
- `assets/CV_digital(4).pdf`: the CV linked from the sidebar
- `.github/workflows/pages.yml`: deploys the site to GitHub Pages on every push to `main`
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Editing

Edit the HTML files directly. Content is plain headings, paragraphs and lists, so adding a project or paper means copying the block above it and changing the text.

The sidebar is repeated at the top of every page. To add or rename a page, update the sidebar in all five files and mark the current page's link with `aria-current="page"`.

To replace the CV, put the new PDF in `assets/` and update its links (search all HTML files for `.pdf`).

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
