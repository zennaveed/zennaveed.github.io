# Naveed Hayat — Portfolio

A minimal, responsive personal portfolio built with plain HTML, CSS, and JavaScript. It is designed for GitHub Pages and uses a white, blue, and near-black colour palette.

## Files

- `index.html` — page content and section structure
- `styles.css` — colours, layout, responsive styles, and decorative graphics styling
- `script.js` — mobile navigation, current footer year, and subtle scroll reveals
- `assets/favicon.svg` — simple monogram favicon
- GitHub profile photo — loaded automatically from `https://github.com/zennaveed.png`

## Edit the portfolio

Most edits can be made directly in `index.html`. The circular profile photo is linked to your public GitHub avatar, so it updates when you change your GitHub profile picture. To use a different image, replace the `src` on the `.profile-avatar` image with a local path such as `assets/profile.jpg`.

1. Update the introduction and About section.
2. Edit the two project cards under `Selected Work`.
3. Update the experience bullets and toolkit items.
4. Replace the email, LinkedIn, and GitHub links in the contact and footer sections.

To change the visual theme, edit the CSS variables at the top of `styles.css` (`--ink`, `--blue`, `--paper`, and related values).

The hero illustration and project graphics are inline SVGs in `index.html`; they can be edited there without adding a graphics framework.

## Deploy on GitHub Pages

1. Create a public repository named `zennaveed.github.io` (or use an existing repository for your site).
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub Pages will publish the site at `https://zennaveed.github.io/` once deployment completes.

If you use a project repository instead, such as `portfolio`, the site URL will usually be `https://zennaveed.github.io/portfolio/`.

## Run locally

Open `index.html` in a browser. No build step, package manager, or framework is required.
