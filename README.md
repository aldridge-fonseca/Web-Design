# Web Design coursework archive

Archived static HTML and CSS coursework pages committed in 2019, including introductory HTML practice and small multi-page styling exercises.

> Status: archived coursework; preserved for reference, not actively maintained.

## Overview

This repository contains early web-design exercises written as plain static files. It is a learning archive rather than a production website: there is no build step, package dependency, server-side application, or deployment configuration.

## Contents

| Path | What it contains |
| --- | --- |
| [HTML5/](HTML5/) | An introductory HTML practice page, a final-project page, and local image/audio/video assets. |
| [CSS3/](CSS3/) | A multi-page Ultimate Frisbee styling exercise, a styled final-project page, and two stylesheets. |
| [CSS3/css/](CSS3/css/) | CSS for the Ultimate Frisbee exercise and the CSS final project. |

## Quick start

Python 3 is used only to serve the static files; no package installation is required.

```bash
python3 -m http.server --bind 127.0.0.1 8000
```

While the server is running, open one of these pages:

- <http://localhost:8000/HTML5/index.html>
- <http://localhost:8000/HTML5/finalproject.html>
- <http://localhost:8000/CSS3/index.html>
- <http://localhost:8000/CSS3/finalproject.html>

Stop the server with `Ctrl+C`.

## Known issues

The code here is kept exactly as it was submitted. These bugs were found during a 2026 review and deliberately **not** fixed in the archived code:

- In `CSS3/teams.html` the active **Teams** navigation link does not point at the Teams page itself.
- `CSS3/history.html` has a malformed USA Ultimate URL (URL-scheme typo), so that link does not open.
- `HTML5/finalproject.html` loads `css/finalproject.css`, which does not exist; the page renders unstyled (the existing stylesheet lives under `CSS3/`).

Tested fixes are preserved, unmerged, on the [`fix/coursework-navigation`](https://github.com/aldridge-fonseca/Web-Design/tree/fix/coursework-navigation) branch ([pull request #2](https://github.com/aldridge-fonseca/Web-Design/pull/2)), if you ever need working versions.

## Limitations

- These are preserved learning exercises, not a polished or production-ready website.
- `HTML5/finalproject.html` references `css/finalproject.css`, but that file does not exist under `HTML5/`; the page therefore renders without its intended stylesheet.
- Some external images and links depend on third-party URLs, and at least one archived link contains a URL-scheme typo; external resources may fail to load.
- `HTML5/index.html` is an early practice page with informal placeholder content.
- No automated tests, accessibility checks, browser-compatibility checks, or deployment workflow are included.
- The repository does not document provenance or licenses for the bundled media files.

## Contributing

This repository is preserved for reference and is not actively maintained. Issues or pull requests may not be reviewed.
