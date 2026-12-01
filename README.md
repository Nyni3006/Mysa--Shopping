# MYSA – The art of a smarter buy

A fast, static front-end site (HTML, CSS and JavaScript, no build step). It is ready to host on GitHub Pages.

## Deploy on GitHub Pages (about 3 minutes)
1. Create a new **public** repository on GitHub (for example `mysa`).
2. Click **Add file → Upload files** and drag in **everything in this folder** (not the folder itself, and include the hidden `.nojekyll` file if your computer shows it). Click **Commit changes**.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select branch **main** and folder **/ (root)**, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/mysa/`.

`index.html` must sit at the top level of the repository, next to `styles.css`, `app.js` and the `assets` folder.

## What is here
- `index.html`, `styles.css`, `app.js`: the site
- `assets/`: product and category photos
- `404.html`: friendly not-found page
- `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `manifest.webmanifest`: icons and "add to home screen" support
- `robots.txt`, `.nojekyll`: search-engine and GitHub Pages settings

## Before you share it widely
- **Prices and seller labels are sample data.** The site says so in several places. Live prices need a backend or affiliate feeds.
- **Photo search** shows store search shortcuts until you connect an image-search service. To connect one, add this before the `app.js` line in `index.html`, and make sure the service allows requests from your site: `<script>window.MYSA_VISUAL_SEARCH_ENDPOINT="https://your-api.example.com/visual-search"</script>` (the page's security policy in `index.html` must also allow that script: host it as a small `.js` file next to `app.js` instead of inline).
- **Newsletter form** does not store emails yet. Connect it to a form service before inviting sign-ups.
- **Social share image:** after you know your final URL, add these to `<head>` in `index.html`: `<meta property="og:url" content="https://YOUR-URL/">` and `<meta property="og:image" content="https://YOUR-URL/assets/hero-stilllife.jpg">`.
- **Updating the site:** after editing `styles.css` or `app.js`, change `?v=1` to `?v=2` in `index.html` so visitors get the new files straight away.
- **Custom domain:** add it under Settings → Pages.

Designed & developed by Nyasa Singh.
