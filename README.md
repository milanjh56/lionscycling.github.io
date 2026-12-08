# Lions Cycling Website

A simple, responsive, five-page static site for GitHub Pages.

## Pages
- `index.html` — Home
- `team.html` — All riders on one page
- `history.html` — History and results
- `sponsors.html` — Sponsors and proposed tiers
- `support.html` — Fundraising information

## Getting started
1. Create a GitHub repository (for example `lions-cycling`).
2. Upload **the contents of this folder** to the repository root.
3. In repository **Settings → Pages**, select **Deploy from a branch**, `main`, `/ (root)` and save.
4. Your site should be available at `https://YOUR_USERNAME.github.io/lions-cycling/` after deployment.

You can also preview locally by opening `index.html` in your browser.

## Before launch
- Replace `TEAM_EMAIL_HERE` in the HTML files with your public team contact email.
- Replace the placeholder Instagram links (`href="#"`).
- Update the six placeholder rider cards in `team.html`.
- Add photos to `images/` and replace photo placeholder elements with `<img src="images/filename.jpg" alt="...">`.
- Add the logo when ready.
- Confirm historical details and sponsorship terms.
- Add the GoFundMe URL to `support.html` when available.
- Add the final sponsorship PDF to `documents/` and link it from `sponsors.html`.

All colors and site styling are in `css/style.css`. The site uses no build tools or dependencies.
