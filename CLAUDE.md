# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A personal portfolio website, served by GitHub Pages at https://denizkarya1999.github.io.
It is plain HTML, CSS and JavaScript: no framework, no package manager and no build step.

**Every push to `main` is published.** Check a change in a browser before it is pushed.

## Commands

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

There are no tests and nothing to install.

## Where things are

- `index.html` and twelve more pages at the top level, one per section: `education`,
  `courses`, `publications`, `experience`, `academic`, `studio`, `hackathons`, `personal`,
  `awards`, `certificates`, `extras` and `contact`.
- `styles.css`: all styles.
- `script.js`: all behavior. On a full page it builds the desktop-style interface (boot and
  login screens, the dock, windows that can be dragged) and opens the other pages inside
  windows. A page opened inside a window detects that it is embedded and hides what the
  desktop already provides. The background animation is at the end of the file.
- `assets/`: images by section (`projects/`, `experience/`, `certificates/`, ...) and the
  resume PDF.
- `Screenshots/PC` and `Screenshots/Mobile`: pictures of the site itself.

## Things to know before changing anything

- **The header and navigation are repeated in all 13 pages.** A new page or a renamed link
  has to be changed in every one of them. Each page sets `data-page` on `<body>`, and
  `script.js` reads it.
- **Cache versions.** Every page loads `styles.css?v=...` and `script.js?v=...`, and links the
  resume as `assets/Deniz%20K.%20Acikbas.pdf?v=...`. When one of those three files changes,
  set its new version in all 13 pages, or visitors keep the old file.
- **Do not run `generate_reference_site.py`.** It built the first version of the pages from
  another project and holds absolute paths that no longer exist. The pages have been edited
  by hand since then (the publications page, for example), and the script would overwrite
  them.
- **Project entries** are `<details class="expansion">` blocks in `academic.html`,
  `studio.html`, `hackathons.html` and `personal.html`. Copy the structure of a neighbouring
  entry, and put the picture in `assets/projects/`.
- **Facts come from the owner.** Dates, titles, course names, publications and awards are
  never guessed or reworded into something that was not said. Ask when one is missing.
- **Motion and access.** `script.js` checks `prefers-reduced-motion`; new animation has to
  respect it. Every image needs a meaningful `alt` text.
- The site has to work on a phone as well as on a desktop. Check both widths.

## Writing style

Entries are short, factual sentences in the past tense ("Built a desktop application ...").
Commit subjects are in the imperative and sentence case, for example
"Add Madeline and Purrari academic projects".
