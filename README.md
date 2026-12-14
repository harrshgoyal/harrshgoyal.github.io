# Harrsh Goyal — personal website

A static site in plain HTML, CSS and JavaScript. It has no build step and no dependencies, and Google Fonts falls back to system fonts. It's built to host on GitHub Pages.

| File | Purpose |
|---|---|
| `index.html` | Home: summary banner, muEDM explainer, timeline, contact. Also redirects old single-page links (`index.html#work`, `#thesis`, …) to the new pages |
| `work.html` | Case studies with the topic filters, then a **Projects** subsection (software, newest first) |
| `publications.html` | Publications and talks, newest first |
| `skills.html` | Skills, each linked to the case studies on `work.html` that use it |
| `cv.html` | Public CV. Its print stylesheet gives a clean PDF via *Print → Save as PDF* |
| `styles.css` | All styling. Colours are CSS variables at the top; dark mode uses `[data-theme="dark"]` |
| `script.js` | Theme toggle, project filters, draft mode |
| `charts.js` | Interactive SVG charts (emittance, phase-space ellipses) drawn from the thesis tables. Data lives at the top of each chart function |
| `projects/` | One page per in-depth case study (currently `mue1-phase-space.html`) |
| `assets/logos/` | Project logos (from each project's GitHub repo) and institute logos for the timeline, 144 px high WebP; `NAME-dark.webp` is the dark-mode version |
| `assets/figures/` | Plots and images (see its README for the approval and quality checklist) |
| `*.pdf` | Reference material (CV, thesis, paper). **All PDFs are git-ignored and never published.** |

## Preview

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Draft mode

Unfinished content (missing figures, profile links, thesis and slide links) is marked `draft-only` and shows as **orange** boxes or links. It only appears when previewing locally (`file://` or `localhost`) or with `?draft` in the URL. On the published site it's hidden, so you can deploy at any point without placeholders showing.

To finish an item, fill in the real link or figure and remove `draft-only` and `todo` from its class. A full list of what's left:

```sh
grep -n 'draft-only\|TODO' *.html projects/*.html
```

## Pages

Each page in the top menu (Home, Work, Publications, Skills, CV) is its own HTML file with the same header. When you add a page, copy the header from an existing one and set `aria-current="page"` on its own menu link.

## Adding a project

Copy an existing `<article class="case">` block in `work.html`: research goes in the first list, software in **Projects** (newest first). Fill in **Goal / Role / Result**, the tags, and evidence links (DOI, code, slides). Set `data-tags` to one or more of `particle`, `cosmology`, `software` for the filters. Give it an `id` and link to it from the skills table in `skills.html` as `work.html#id`.

## Logos

Anything with a logo, on any page, uses the same layout (`.logo-head` in `styles.css`):

- The logo sits on the left, centred in a fixed-width column, so all titles start at the same indent.
- The title is centred vertically on the logo; the details (date, place) start on the next line at the title's indent.
- Every logo covers the same area, about 7250 px² (`--logo-side`); the CSS computes each logo's height from its aspect ratio, so wide logos come out shorter. Logos wider than 2.25 : 1 are scaled down to fit the column.
- Two layouts share these sizing rules: `.logo-head` (logo left, title beside it) and `.logo-stack` (logo on top, text centred below; used for the degrees in the Home timeline).
- Variants: `--logo-scale` resizes a group (the Home timeline uses 0.75, and 1.5 for its degree logos); class `plain` drops the tile border, for transparent logos; a logo with a dark-mode version is two `<img>` with classes `light-only` and `dark-only`. If the dark image has a different shape (e.g. a square tile), give that `<img>` its own `style="--ar: W/H"`.

To add one:

1. Save the logo in `assets/logos/` as WebP, about 144 px high (sharp on high-resolution screens).
2. Use this markup, where W and H are the image's pixel width and height. The heading can be any level (`h1`–`h4`), and the details line is optional. In a project card it replaces the `case-meta` line and the `<h3>`.

```html
<div class="logo-head" style="--ar: W/H">
  <img src="assets/logos/NAME.webp" width="W" height="H" alt="" loading="lazy">
  <h3>Title</h3>
  <div class="case-meta"><span class="label">…</span><span class="label">…</span></div>
</div>
```

The Home page timeline has one row per degree (`<li class="tl-period">`): a `.logo-stack` degree block on the left, and the internships and projects from that period on the right as `.logo-head` items, newest first. See the comment above `<ol class="timeline">` in `index.html`.

## Publishing (GitHub Pages)

1. Push this repository to a public GitHub repo (name it `USERNAME.github.io` for a root URL).
2. In **Settings → Pages**, choose **Deploy from a branch** with the default branch and `/ (root)`.
3. Changes go live a minute or two after each push.
