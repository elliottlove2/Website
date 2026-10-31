# Elliott Website

A static website served by GitHub Pages.

- `index.html` — homepage; `image.png` is its portrait.
- `blog.html` — posts, editable text, and interactive demos.
- `calculus-resources.html` — redirects older links to the Calculus post.
- `style.css` — shared styles.
- `js/` — scripts used by the live pages.
- `images/` — images used by the blog.
- `archive/reflections-2026-10-15/` — preserved reflection post and demos for later reuse.
- `.github/workflows/static.yml` — deployment on pushes to `main`.

To preview locally, run `python3 -m http.server 8000` in this folder and open `http://localhost:8000`.
The separate Web Client lives in the neighboring `web-client` folder.

Original Claude exports, the old cat demo package, unused image variants, and the unused gradient demo were preserved during the October 31, 2026 cleanup in:

`../Elliott-Website Archive/2026-10-31/website-cleanup.zip`

The neighboring `manifest.json` lists the original file paths and checksums. Extract the ZIP into a separate folder to recover individual files. These source exports are not needed to serve the current website.
