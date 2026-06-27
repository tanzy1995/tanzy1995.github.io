# tanzy1995.github.io

Personal academic website for **Zhiyuan Tan** — postdoctoral researcher in clinical
pharmacology & pharmacometrics, Ghent University. Built as a hand-crafted static site
(plain HTML + CSS + a little vanilla JS), served by GitHub Pages at
<https://tanzy1995.github.io/>.

## Structure

```
index.html              # the whole site (single page)
404.html                # not-found page
.nojekyll               # tells GitHub Pages to serve files as-is (no Jekyll)
robots.txt, sitemap.xml # basic SEO
assets/css/styles.css   # all styling (light/dark, responsive)
assets/js/main.js       # nav menu, scroll-spy, theme toggle
assets/img/             # favicon, app icon, social card, headshot
assets/cv/CV_ZhiyuanTan_EN.pdf   # downloadable CV (a COPY of the LaTeX-built CV)
```

## Edit content

Everything is in **`index.html`** — just edit the text and save. Styling lives in
`assets/css/styles.css`.

## Preview locally

Python is required (already installed). From this folder:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/> (use the server, not the `index.html` file directly,
so paths behave exactly like on GitHub Pages).

## Update the downloadable CV

The PDF here is a **copy**. After you re-knit the CV (in the OneDrive `ASCPT ID` folder),
copy the new PDF over `assets/cv/CV_ZhiyuanTan_EN.pdf` and commit.

## Deploy

This is a GitHub **user site**: the repo is named `tanzy1995.github.io`, so pushing to the
`main` branch publishes automatically. Typical update:

```bash
git add -A
git commit -m "Update site"
git push
```

Changes go live within a minute or two.

## TODO

- [ ] **Replace `assets/img/headshot.jpg`** with a real professional photo
      (square, ≥600×600). Keep the same filename — no code change needed.
- [ ] (Optional) Backfill DOIs for the remaining publications as they become available.
