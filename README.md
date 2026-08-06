# Laura Stevens — Portfolio Site

A static site (plain HTML/CSS, no build step) themed around the language of the
library catalog record. Ready to publish on GitHub Pages.

## File structure

```
index.html                          Home
projects.html                       Project index
projects/capstone-database.html     Capstone database (write this one first)
projects/workwear-thesaurus.html    Workwear thesaurus (write this one second)
projects/search-discovery.html      Search & discovery interface
projects/health-resources-database.html
resume.html                         Résumé page
contact.html                        Contact info
css/style.css                       All styling
assets/                             Put your résumé PDF and any images here
```

## Publishing on GitHub Pages

1. Create a new repository on GitHub — if you want it at
   `https://<yourusername>.github.io`, name the repo exactly
   `<yourusername>.github.io`. Otherwise any repo name works and your site
   will live at `https://<yourusername>.github.io/<reponame>/`.
2. Push these files to the repo (from inside this folder):
   ```
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<yourusername>/<reponame>.git
   git push -u origin main
   ```
3. On GitHub, go to the repo's **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to "Deploy from a branch,"
   pick the `main` branch and `/ (root)` folder, then save.
5. GitHub will give you the live URL in that same Pages settings panel
   (usually live within a minute or two).

## What to fill in before you publish

Every page with a red dashed box (`placeholder-note`) has a spot that needs
your real content. Priority order:

1. **`projects/capstone-database.html`** and **`projects/workwear-thesaurus.html`**
   — these are your strongest differentiators, so write these first.
2. **`resume.html`** — swap in your real work history and add a résumé PDF
   to an `assets/` folder, then update the download link.
3. **`contact.html`** — real email and LinkedIn.
4. The two secondary project pages, if you want them live at launch — or
   just remove their cards from `projects.html` and `index.html` if you'd
   rather add them later.

## Editing without touching CSS

The visual system lives entirely in `css/style.css`. You shouldn't need to
touch it to add content — every page reuses the same building blocks:

- `.record-card` / `.marc-field` — the catalog-record boxes (used on the homepage hero and résumé)
- `.index-card` — the project grid cards
- `.detail-meta` — the small metadata table at the top of a project page
- `.placeholder-note` — the red dashed "fill this in" markers (delete these once you've replaced the content)
- `.tracings` — the "See also" links at the bottom of each page

To add a fifth project: copy `projects/search-discovery.html`, edit its
content, then add a matching `<article class="index-card">` block to
`projects.html` and (optionally) `index.html`.
