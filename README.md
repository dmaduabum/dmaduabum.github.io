# dmaduabum.github.io

Personal site of Dili K. Maduabum. Plain HTML and CSS, served by GitHub Pages with no build step.

## Editing

- **Text:** edit `index.html` and push. The live site updates in about a minute.
- **Styles:** `style.css`. Colors and fonts are variables at the top.
- **CV:** replace `assets/pdf/cv.pdf`. Every CV link on the site points there.
- **Photo:** replace `assets/img/headshot.jpg` (portrait, about 3:4).

To preview locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publishing

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch `master` (or `redesign` while reviewing), folder `/ (root)`.

The `.nojekyll` file tells GitHub Pages to serve the files as they are, without running Jekyll.

The CV linked on the site is `assets/pdf/cv.pdf`.

The previous al-folio version of the site is kept on the `al-folio-backup` branch.
