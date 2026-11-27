# DesignFoundry — Static Frontend Website

Pure HTML, CSS, and JavaScript version of the DesignFoundry website (converted from the ASP.NET Core Razor Pages project).

## Folder Structure

- `index.html` — Main landing page
- `contact/index.html` — Standalone Contact page (`/contact`)
- `applications/<slug>/index.html` — All 13 application detail pages (`/applications/<slug>`)
- `404.html` — Error / Not Found page
- `css/`, `js/`, `images/`, `leaflets/`, `videos/` — Static assets

## Run Locally

Because the pages use root-relative paths (`/css/...`, `/images/...`, `/applications/...`), serve the folder over HTTP rather than opening `index.html` via `file://`:

```bash
# Option 1: Python
python -m http.server 3000 -b 127.0.0.1

# Option 2: Node.js
npx serve -l 3000
```

Then open `http://127.0.0.1:3000`.

## Deploy

Upload the contents of `D:\CODING\ARYAMAN\DesignFoundry-static` to any static host:
- **Netlify / Vercel / Cloudflare Pages / GitHub Pages**
- **Nginx / Apache / IIS / AWS S3 + CloudFront**

## Contact Inquiry Modal

In `js/contact.js`, the inquiry modal opens a pre-filled `mailto:mail@aryamantechnologies.com` email by default (no backend required). To send silent form submissions without opening an email client, replace the `mailto:` block in `js/contact.js` with a `fetch()` POST to a static form provider such as Web3Forms or Formspree.
