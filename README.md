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
| `assets/logos/` | Project logos (from each project's GitHub repo, resized to 144 px high WebP) |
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

Every logo uses the same layout. The logo sits on the left of the card, the title is centred vertically on it, and the short details (date, place) sit directly below the title at the logo's lower edge. All logos cover the same area, about 3220 px² (`--logo-side` in `styles.css`); the CSS computes each logo's height from its aspect ratio, so wide logos come out shorter. Each logo is centred in a fixed-width column (`--logo-box`), so all titles start at the same indent.

1. Save the logo in `assets/logos/` as WebP, about 144 px high (sharp on high-resolution screens).
2. In the card, replace the `case-meta` line and the `<h3>` with the following, where W and H are the image's pixel width and height:

```html
<div class="case-head" style="--ar: W/H">
  <img class="case-logo" src="assets/logos/NAME.webp" width="W" height="H" alt="" loading="lazy">
  <h3>Title</h3>
  <div class="case-meta"><span class="label">…</span><span class="label">…</span></div>
</div>
```

## Publishing (GitHub Pages)

1. Push this repository to a public GitHub repo (name it `USERNAME.github.io` for a root URL).
2. In **Settings → Pages**, choose **Deploy from a branch** with the default branch and `/ (root)`.
3. Changes go live a minute or two after each push.
