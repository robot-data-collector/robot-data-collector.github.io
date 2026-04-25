# Paper Project Page — Getting Started

Based on the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template). The More Works dropdown, Supplementary button, and Poster section have been removed.

---

## 1. Local preview

No build step required. The simplest way is to open `index.html` in a browser directly.

For a local server (recommended — avoids some video path issues):

```bash
cd /c/Users/Kevin/OneDrive/Desktop/paper-page
python -m http.server 8000
# then open http://localhost:8000
```

---

## 2. What to edit (in page order)

Every placeholder in the HTML is marked with a `<!-- TODO: ... -->` comment. Search for `TODO` to jump to all of them.

### a. `<head>` block (SEO / share cards)
- `PAPER_TITLE` → your paper title
- `AUTHOR_NAMES` / `FIRST_AUTHOR_NAME` → authors
- `BRIEF_DESCRIPTION...` → one-line summary (150–160 chars, used in Google / Twitter cards)
- `KEYWORD1, KEYWORD2, ...` → keywords
- `INSTITUTION_OR_LAB_NAME` → school / lab
- `https://YOUR_DOMAIN.com/...` → deployed URL (usually `https://<github-username>.github.io/paper-page/`)

> These don't affect the visual page — only search/share previews. You can leave them for last.

### b. Title block (`<section class="hero">`, around line 200)
- `Academic Project Page` → paper title
- `First Author / Second Author / Third Author` → author names + personal links
- `Institution Name` → affiliation
- `Conference name and year` → venue
- `<ARXIV PAPER ID>` → arXiv id (if not yet on arXiv, comment out the Paper / arXiv buttons)
- `https://github.com/YOUR REPO HERE` → code repository

### c. Teaser video (around line 280)
- Drop your main video into `static/videos/` and update the `<source src="...">` path
- Default filename is `banner_video.mp4` — easiest to just overwrite it
- Update the `<h2 class="subtitle">` below it with your caption

### d. Abstract (around line 300)
- Replace the `Lorem ipsum...` paragraph with your abstract

### e. Image carousel (around line 320)
- Replace `static/images/carousel1.jpg ~ carousel4.jpg` with your figures
- If you have fewer than 4, delete extra `<div class="item">...</div>` blocks
- Update each `subtitle` with the figure caption

### f. YouTube video (around line 360)
- If you don't have a YouTube video, comment out / delete the entire `<section>`
- Otherwise replace `embed/JkaxUblCGz0` with your video id

### g. Video carousel (around line 380)
- Same idea as the image carousel: swap `static/videos/carousel1~3.mp4`
- Delete unused items

### h. BibTeX (around line 440)
- Edit the contents of `<pre id="bibtex-code">`

### i. Favicon (**don't forget**)
- `static/images/favicon.ico` is the template author's portrait — replace it
- Easy option: generate one at https://favicon.io

---

## 3. Where assets go

```
static/
├── images/    ← figures (jpg/png)
├── videos/    ← videos (mp4, ideally < 10MB; host larger ones on YouTube and embed)
└── pdfs/      ← PDFs if needed
```

Video compression with ffmpeg:
```bash
ffmpeg -i input.mp4 -vcodec libx264 -crf 28 -preset slow output.mp4
```

---

## 4. Deploy to GitHub Pages

```bash
cd /c/Users/Kevin/OneDrive/Desktop/paper-page
git init
git add .
git commit -m "Initial commit"

# Create an empty repo named paper-page on GitHub, then:
git remote add origin https://github.com/<your-username>/paper-page.git
git branch -M main
git push -u origin main
```

Then on GitHub: repo → Settings → Pages → Source: `main` branch, `/ (root)`. Save.

About a minute later: `https://<your-username>.github.io/paper-page/`

> Want a root-domain URL like `https://<your-username>.github.io/` (no path suffix)? Name the repo `<your-username>.github.io`.

---

## 5. Common gotchas

- **Video doesn't autoplay**: browsers block autoplay with sound; the template already adds `muted`, so it works. When adding new videos, include `muted autoplay loop`.
- **Images load slowly**: compress at [TinyPNG](https://tinypng.com).
- **Looks fine locally but breaks on GitHub Pages**: usually a path written as `/static/...` instead of relative `static/...`.
- **Browser shows old version after edits**: Ctrl+Shift+R to force-reload (bypasses cache).
