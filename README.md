# Ebenezer Donkor, PhD — Academic Website

Static personal academic website for **Ebenezer Donkor, PhD — Independent Researcher, Brampton, Ontario, Canada**.
Plain HTML and CSS (one tiny script closes the mobile menu). No build step, no frameworks.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The single-page site (hero, about, research interests, publications, research in progress, conferences, teaching, education, projects, awards, certifications, skills, memberships, contact) |
| `styles.css` | All styling (responsive; sticky top navigation with a mobile menu) |
| `404.html` | "Page not found" page used automatically by GitHub Pages |
| `favicon.svg`, `favicon.png` | Site icon ("ED" monogram) |
| `images/` | Folder for the headshot (see below) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## To do before / after publishing

1. **CV:** add the academic CV as `cv.pdf` in this folder. The "Download CV" button links to `cv.pdf`, which does not exist yet.
2. **Headshot (optional):** save a square photo (at least 480×480 px) as `images/headshot.jpg`, then in `index.html` replace
   `<div class="avatar" role="img" aria-label="Ebenezer Donkor initials">ED</div>`
   with
   `<img class="avatar avatar-photo" src="images/headshot.jpg" alt="Portrait of Ebenezer Donkor" width="240" height="240">`.
   The instructions are also in an HTML comment next to the avatar.
3. **Site URL (optional):** once the address is known, add `<link rel="canonical" href="https://<username>.github.io/">`,
   `<meta property="og:url" content="https://<username>.github.io/">` and `"url"` in the JSON-LD block.

## Publishing on GitHub Pages

1. Create a public repository named `<username>.github.io` (for example `ebenezerdonkor.github.io`).
2. Upload the contents of this folder to the root of that repository (not inside a subfolder).
3. In the repository, open **Settings → Pages** and make sure the site is served from the `main` branch, root folder.
4. After a minute or two the site is live at `https://<username>.github.io/`.

To preview locally: `python3 -m http.server 8000` in this folder, then open `http://localhost:8000/`.

## Content sources

Content comes only from the academic CV (University of Guelph sessional lecturer application, December 2026),
the public ORCID record (0000-0001-8621-9705) and Crossref metadata for each DOI. Industry roles are intentionally left out.
The contact section lists only the email address and city.
