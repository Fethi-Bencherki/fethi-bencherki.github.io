# Fethi Bencherki — academic website (Jiajia Jia Jemdoc-style)

This is a **complete static website** in one folder, ready for GitHub Pages.
It is inspired by the page layout of https://jiajia-jia.github.io/index.html:
white bordered left menu, Palatino serif typography, blue section titles, dark-red
content links, a 210×280 profile photo next to contact details, and pale-yellow
info blocks for News, Publications, Courses, Talks and Awards.

## Contents

- `index.html` — homepage (profile, research interests and news)
- `bio.html` — biography, education, experience and skills
- `publications.html` — 7 journal papers, 5 conference papers, 3 preprints,
  2 extended abstracts, 5 posters and 2 theses (numbered reference lists)
- `courses.html` — courses taught
- `PP.html` — 8 talks/slides and 5 posters
- `awards.html` — 7 awards and grants, 3 academic honors
- `research.html` — research areas and academic visits
- `teaching.html` — teaching and professional service
- `jlinks.html` — academic and journal links
- `CV.html` — PDF CV link
- `documents/Fethi_Bencherki_CV.pdf` — full original CV
- `jemdoc.css` — local, standalone website styling
- `images/profile-placeholder.svg` — offline fallback portrait
- `images/favicon.svg` — website icon
- `presentations.html` — redirects existing links to `PP.html`
- `.nojekyll` — GitHub Pages will serve as static HTML without Jekyll

## How to publish

1. Extract the ZIP, then **upload the contents** (not the ZIP and not an outer
   folder) into your GitHub repository's `main` branch.
2. Verify that `index.html` and `jemdoc.css` are directly in the repository root.
3. GitHub: **Settings -> Pages -> Build and deployment -> Deploy from a branch**,
   branch `main`, folder `/(root)`; save.
4. Open https://fethi-bencherki.github.io/ after publication finishes.

Note: your current GitHub user login is `Fethi-Bencherki`. To get the root URL
`https://fethibencherki.github.io/` (no hyphen), GitHub requires changing that
account's username and renaming the repository to `fethibencherki.github.io`.

## Photo and external documents

The portrait image is loaded from the Lund University research portal while
online. A local placeholder appears if the external portrait cannot load.
No photograph of another person has been substituted for the researcher.

The original slide and poster PDFs were not accessible for inclusion in this
archive. Existing Google Drive links are retained exactly in `PP.html` and
`publications.html`. They require an internet connection and share permissions.
The CV PDF itself is embedded locally and works offline.

## Source and adaptation

The design follows the publicly viewable layout of Jiajia Jia's academic Jemdoc
website (https://github.com/Jiajia-Jia/Jiajia-Jia.github.io). The HTML and CSS
in this package were written for Fethi Bencherki rather than copying the other
researcher's biography, publications, images, or PDF files.

No framework, npm, Jekyll build, or server-side code is needed.
