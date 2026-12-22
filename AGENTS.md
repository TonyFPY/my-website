# AGENTS.md

Guidance for coding agents working on Pinyuan Feng's personal academic website (`TonyFPY/my-website`).

## Project Overview

- **Type:** Static personal academic website (no build step, bundler, framework, or package manager).
- **Source of truth:** `index.html`, `style.css`, and `email.html`. (`codex.md` is an older historical spec; always verify against the HTML/CSS directly.)
- **External CDN dependencies** (loaded in `index.html`): Font Awesome 6.5.2, Academicons 1.9.4, and Google Analytics (`G-STGLQW4BJX`). No jQuery, Isotope, or external web fonts.
- **Template attribution:** Adapted from Andy Zeng's template; keep the attribution line in `#footer` unless explicitly asked to change it.

## Repository Layout

```text
.
├── AGENTS.md           # This file
├── index.html          # Main single-page site (content + vanilla tab/media JS)
├── style.css           # Apple HIG-inspired tokens, Light/Dark mode, responsive CSS Grid
├── email.html          # Standalone obfuscated contact page ("pf2477 at columbia dot edu")
├── codex.md            # Historical spec/changelog (not auto-updated)
├── .gitattributes      # Git LFS rules for *.mp4 and *.pptx
└── images/
    ├── zuckerman.webp  # Full-width top banner (dissolves smoothly into canvas)
    ├── logo.png        # Favicon
    ├── profile.jpg     # Default profile avatar
    ├── profile2.jpg    # Profile photo shown on hover or click/tap
    ├── logo_*.png      # Institution logos (cu, brown, uon, ucb, nio)
    └── pubs/           # Publication thumbnails (images and .mp4 videos)
```

## Architecture & Runtime Behavior

- **Tab switching (Apple-style segmented control):**
  - `#filters` is a sticky translucent pill (`role="tablist"`) switching between **News** (`#panel-news`), **Research** (`#panel-research`), and **Misc** (`#panel-misc`) using vanilla JS (`activateTab`) with a sliding `.segmented-indicator` and keyboard arrow navigation (`ArrowLeft`, `ArrowRight`, `Home`, `End`).
  - **Default tab:** Always **News** on load and on `pageshow` (bfcache restore). Do not persist the selected tab across reloads unless requested.
  - Non-active panels use the native HTML `hidden` attribute so there is zero initial layout flash.
- **Profile hover cross-fade:** `.profile-frame` inside `#intro-image` layers `images/profile.jpg` and `images/profile2.jpg` with a CSS-only hover cross-fade (non-clickable).
- **Video playback accessibility:** `.thumbnail-video` blocks include a `.video-toggle` play/pause button and automatically pause initial autoplay when `prefers-reduced-motion: reduce` is active.
- **Email privacy:** The envelope icon opens `email.html` in a new tab (`target="_blank" rel="noopener"`) displaying an obfuscated address. Do not put a plaintext email or `mailto:` link in `index.html` unless asked.

## Content Conventions

When updating content in `index.html`, follow the existing semantic markup patterns so typography, contrast, and responsive layouts stay consistent.

### 1. News (`#main-highlights` inside `#panel-news`)

- Ordered reverse-chronologically by year (`<!-- 2026 -->`, `<!-- 2025 -->`, ...).
- Each year is a `<div class="timeline-year">` containing a `.year-label` and `<ul class="year-items">` with one concise `<li>` per item:

```html
<!-- 2026 -->
<div class="timeline-year">
  <div class="year-label">2026</div>
  <ul class="year-items">
    <li>
      Our paper <a href="PAPER_URL">Short Paper Title</a> was accepted by <a href="VENUE_URL">Venue 2026</a>.
    </li>
  </ul>
</div>
```

### 2. Publications (`#main-publications` inside `#panel-research`)

- Ordered reverse-chronologically.
- Add thumbnail media to `images/pubs/` (prefer reasonably sized JPG/PNG/WebP or short muted MP4).
- Each entry is an `<article class="publication-card">` with `.thumbnail` + `.project-description`:

```html
<article class="publication-card">
  <div class="thumbnail">
    <img src="images/pubs/example.jpg" alt="Concise description of figure" />
  </div>
  <div class="project-description">
    <h3><a href="PRIMARY_LINK">Full Paper Title</a></h3>
    <p class="pub-authors">
      <b>Pinyuan Feng*</b>, Coauthor One, Coauthor Two
    </p>
    <p class="pub-venue">
      <span class="venue-badge">Venue 2026</span>
      <span class="venue-full">Full Venue Name</span>
    </p>
    <div class="pub-links">
      <a href="...">OpenReview</a>
      <a href="...">Preprint</a>
      <a href="...">Webpage</a>
      <a href="...">Code</a>
    </div>
  </div>
</article>
```

- For video thumbnails, use `<div class="thumbnail thumbnail-video">` with `<video playsinline muted autoplay loop preload="metadata">` and a `<button type="button" class="video-toggle" ...>` control so users can pause playback.
- Bold the author's name (`<b>Pinyuan Feng*</b>` when first/co-first author, `<b>Pinyuan Feng</b>` otherwise).
- Ensure the `<h3>` title `href` points to the same paper's primary link and include descriptive `alt` text on images.

### 3. Research Overview & Misc

- Research overview lives at the top of `#panel-research` (`.research-directions` + `.callout-card` for Columbia student project ideas and Google Scholar).
- Misc lives in `#panel-misc` as hairline-separated `.misc-row` entries inside `.misc-sections` (`Communities` and `Peer Review`), matching the left-label / right-content alignment of the News timeline.

## Styling & Design Guidelines (`style.css`)

- **Typography:** Pure Apple system sans stack (`-apple-system, BlinkMacSystemFont, "SF Pro Text", "SF Pro Display", ...`) with `tabular-nums` for timeline years.
- **Colors & Dark Mode:** All colors are defined as CSS custom properties in `:root` with automatic `@media (prefers-color-scheme: dark)` variants (no manual theme switch), plus `prefers-contrast: more`, `prefers-reduced-transparency: reduce`, and `prefers-reduced-motion: reduce` support. Keep all foreground/background pairs at or above WCAG AA (4.5:1).
- **Two-layer glass discipline:** Translucent blur (`backdrop-filter`) belongs only on the floating functional `.segmented-control` bar and subtle video overlay button — never on content cards or backgrounds.
- **Responsive layout:** Fluid centered column (`max-width: 56rem`, `<meta name="viewport" content="width=device-width, initial-scale=1">`) that reflows cleanly below `720px`.

## Git & Asset Hygiene

- **Git LFS:** `.gitattributes` tracks `*.mp4` and `*.pptx` with Git LFS. Ensure Git LFS is active before committing new `.mp4` publication previews.
- **macOS metadata:** `.DS_Store` is in `.gitignore`, though some nested `.DS_Store` files (`images/.DS_Store`, `images/pubs/.DS_Store`) are already tracked in git. Do not stage or commit `.DS_Store` diffs.
- **Scope:** Keep commits focused on the requested change; do not touch unrelated files.

## Local Preview & Verification

There is no build or test suite. Preview locally with a static HTTP server from the repository root:

```bash
python3 -m http.server 8000
```

Before finishing an edit, verify:
1. Open `http://localhost:8000` at desktop and mobile widths (and both Light and Dark mode) and switch across **News**, **Research**, and **Misc** to confirm the segmented indicator, spacing, and contrast look clean.
2. Confirm newly added images/videos render cleanly without cropped text, the video pause toggle works, and all links point to the intended targets.
3. Check `git diff` and `git status` to ensure no unintended edits or `.DS_Store` changes are included.
