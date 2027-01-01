# Fethi Bencherki — Academic Website

This version keeps the **Jiajia Jia-style Jemdoc** layout, with navy-blue headings and navigation (`#142D4E`).

## Updates (1 January 2027)

- Homepage profile and four research interests updated from `CV(10).pdf`.
- Homepage supervisor line completely removed.
- News dates use abbreviated month names with periods (Nov., Aug., Jul., Jun., etc.).
- Both PDF links on the homepage point to `Fethi_Bencherki_CV.pdf` in the root.
- The newly supplied 4-page CV PDF is present both at the root and in `documents/` for compatibility with any other pages.

## Publication, awards, talks and teaching sections

The existing content pages have been kept with the same layout and information. This ZIP includes `index.html`, `jemdoc.css`, `publications.html`, `awards.html`, `PP.html`, `bio.html`, `courses.html`, `research.html`, `teaching.html` and the other original pages.

## Color

For color-only updates to an already deployed website, replace just `jemdoc.css`. The standalone CSS file is also provided separately in the chat. The HTML theme-color and favicon are updated in the complete ZIP as well.

## Photograph

The site expects `Fethi.jpg`, which is **already in your live GitHub repository's root**. Keep it there when uploading the ZIP. GitHub image URL fallback is also set to the current photo in that repository; a local placeholder SVG is included as a last resort. The exact JPEG photo is not bundled in this ZIP because a direct binary export from GitHub was unavailable. For a fully offline copy, manually download `Fethi.jpg` from your GitHub repository and place it next to `index.html`.

## Deploy (replace, do not delete the repository)

1. Extract this ZIP; it contains the files directly at the archive's top level.
2. In https://github.com/Fethi-Bencherki/fethi-bencherki.github.io choose **Add file > Upload files**.
3. Upload the extracted files and folders to the `main` branch, committing changes. **Do not remove your existing `Fethi.jpg`.**
4. Check **Settings > Pages > Deploy from branch > main > /(root)**.
5. Verify the homepage and CV links after deployment.

Do **not** upload the ZIP as-is to GitHub; extract it first.
