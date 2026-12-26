# COVE landing page

This folder contains a standalone landing page made with HTML, CSS, and JavaScript. The GitHub Pages workflow in `.github/workflows/landing-pages.yml` publishes this folder directly without building the COVE app.

## Preview locally

From the repository root, run `npm run dev` and open the Vite address followed by `/landing/`. No app backend is needed to view this landing page.

## Publish with GitHub Pages

Push the repository to GitHub and enable GitHub Pages with **GitHub Actions** as the build and deployment source. The workflow publishes the `landing/` directory. The page can also be served from any static host.

All assets use relative paths, so the site works beneath a repository subpath as well as a custom domain. COVE links currently point to `https://cove.sreerajscs916225.workers.dev/`. Update the links in `index.html` if the production app domain changes.

## Media and previews

`assets/COVE-A-Little-Closer.mp4` is the existing product film. The product interface previews are illustrative HTML/CSS compositions, since the repository does not include captured app screenshots.
