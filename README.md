# DesignFoundry — Static Frontend Website

A 100% frontend-only (**HTML, CSS, and Vanilla JavaScript**) website for **DesignFoundry** by **Aryaman Technologies Private Limited** — an AI & parametric CAD design automation Copilot for industrial equipment manufacturers (SolidWorks, Autodesk Inventor, PTC Creo, Siemens NX).

No backend server, database, or `.NET` runtime is required to run or host this site.

---

## 1. Project Structure

```text
DesignFoundry-static/
├── index.html                          # Main landing page (/)
├── 404.html                            # Fallback error / not-found page
├── .nojekyll                           # Tells GitHub Pages to serve files as-is (skip Jekyll)
├── README.md                           # This project documentation
├── Github-Deployment.md                # Dedicated GitHub Pages & DNS checklist
│
├── contact/
│   └── index.html                      # Standalone Contact page (/contact)
│
├── applications/                       # 13 pre-built product detail pages (/applications/<slug>)
│   ├── axial-fan/index.html
│   ├── belt-conveyor/index.html
│   ├── bucket-elevator/index.html
│   ├── cyclone-separator/index.html
│   ├── ducting-systems/index.html
│   ├── fin-tube-exchanger/index.html
│   ├── industrial-damper/index.html
│   ├── screw-conveyor/index.html
│   ├── sheet-metal-nesting/index.html
│   ├── shell-and-tube-exchanger/index.html
│   ├── storage-tank/index.html
│   ├── web-dryer/index.html
│   └── wet-scrubber/index.html
│
├── css/                                # Global, layout, section, and component stylesheets
│   ├── site.css, variables.css, navbar.css, footer.css
│   ├── hero.css, problem.css, answers.css, impact.css
│   ├── copilot.css, foundation.css, customers.css, about.css, contact.css
│   ├── application-detail.css, faq.css, why.css
│   └── components/ (buttons.css, cad-viewer.css, cards.css, dialog.css)
│
├── js/                                 # Client-side interactivity (Vanilla JS)
│   ├── site.js                         # Theme toggle, mobile drawer, scroll progress, cloth grid canvas
│   ├── answers.js                      # Conventional vs. DesignFoundry interactive stage
│   ├── copilot.js                      # Live CAD demo + workflow video fullscreen controller
│   ├── foundation.js                   # Applications grid, "See More", and product quick-view modal
│   ├── customers.js                    # 3-card customer testimonial carousel + mobile controls
│   ├── about.js                        # About section interactions
│   ├── contact.js                      # Inquiry modal validation & mailto: handler
│   └── cad-viewer.js                   # Interactive CAD viewer logic
│
├── images/                             # Logos, UI graphics, product renders, customer logos
│   ├── customers/                      # technomekes-logo.png, rollcon-logo.png, enersys-logo.png
│   ├── products/                       # 14 industrial equipment 3D thumbnails
│   └── canva-assets/                   # Clean storyboard images & design-inputs-card.png for Canva/video
│
├── leaflets/                           # 13 downloadable technical PDF leaflets
└── videos/                             # MP4 videos (Earth-rotates.mp4, showcase/scripted MP4s, etc.)
```

---

## 2. What the Project Does & How It Works

### Routing Without a Backend
Static hosts (GitHub Pages, Netlify, Vercel, Nginx, `npx serve`) automatically serve `index.html` inside folders. Because of that:
- `/` loads `index.html`
- `/contact` loads `contact/index.html`
- `/applications/axial-fan` loads `applications/axial-fan/index.html`

> **Important:** All internal links and assets use root-relative paths (`/css/...`, `/js/...`, `/images/...`, `/applications/...`). Always preview via an HTTP server (never by double-clicking `index.html` as `file://`), and deploy to either a **custom domain** or a **`<username>.github.io` root repo**.

### Landing Page Sections (`index.html`)
1. **Hero:** Axial Fan design inputs preview + deliverables card + primary CTAs.
2. **Problem:** 5-step conventional engineering workflow (`Sketch` → `Design Calculations` → `3D Model` → `2D Drawing` → `BOM`).
3. **Solution (`answers.js`):** Interactive toggle comparing Conventional vs. DesignFoundry automation.
4. **Benefits (`impact.js` / `impact.css`):** Three value pillars (Respond faster, Standardize quality, Retain expertise).
5. **How It Works (`copilot.js`):** Embedded workflow video player (`#cpWorkflowVideo`) with fullscreen support + interactive demo.
6. **Applications (`foundation.js`):** 13 industrial engineering engines with "See More / Show Less", quick-view product modal (`<dialog id="pd">`), technical PDF leaflets, and links to `/applications/<slug>`.
7. **Customers (`customers.js`):** 3-card testimonial carousel featuring **TechnoMek Engineering Solutions**, **Rollcon Technofab**, and **Enersys Thermal Technologies**.
8. **About & Footer:** Company overview, contact card, and social links.

### Contact & Inquiry Flow (`js/contact.js`)
- Clicking **Discuss this Copilot** / **Book a Call** opens the Microsoft Bookings link (`https://outlook.office.com/bookwithme/`) or `/contact`.
- Submitting the **Direct Engineering Inquiry** modal (`#inquiryDialog`) validates CAD Platform, Target Equipment, and Email in the browser and opens a pre-filled `mailto:mail@aryamantechnologies.com` email.
- *(Optional)* To submit forms silently without opening an email client, replace the `mailto:` block in `js/contact.js` with a `fetch()` POST to a static form backend such as **Web3Forms** or **Formspree**.

### Changing the Copilot Video
1. Place your `.mp4` file in `videos/`.
2. Open `index.html` and update the `<source>` inside `<video id="cpWorkflowVideo">`:
   ```html
   <source src="/videos/YourVideoFile.mp4" type="video/mp4" />
   ```
3. *(Optional)* Update the `poster="..."` attribute on `<video id="cpWorkflowVideo">` to a custom thumbnail in `/images/`.

---

## 3. Running the Site Locally

### Option A: Node.js (`npx serve`) — Recommended
Supports HTTP `Range` requests (`206 Partial Content`), so **seeking/scrubbing the video timeline works properly**:

```powershell
cd D:\CODING\ARYAMAN\DesignFoundry-static
npx serve -l 3000
```

Open `http://localhost:3000` in your browser.

### Option B: Python (`http.server`)
```powershell
cd D:\CODING\ARYAMAN\DesignFoundry-static
python -m http.server 3000 -b 127.0.0.1
```

Open `http://127.0.0.1:3000`.
- *Note on port `8080` on Windows:* Port `8080` is often reserved by Windows/Hyper-V (`WinError 10013`), so use `3000`, `5500`, or `9000` bound to `127.0.0.1`.
- *Note on video seeking:* Python's built-in `http.server` does not support HTTP `Range` requests, so the `<video>` progress bar cannot be scrubbed locally under Python (it works normally once hosted or when using `npx serve`).

---

## 4. Deploying to GitHub Pages

*(See [Github-Deployment.md](Github-Deployment.md) for the full DNS table.)*

1. **Clean up unused media before pushing (optional):**
   - `images/canva-assets/` and any unused `.mp4` drafts in `videos/` are not referenced by `index.html`. Removing unused large videos keeps your Git repo fast and well under GitHub's file size limits (keep individual files under **100 MB**).
2. **Create a Public GitHub Repository:**
   - Go to [github.com](https://github.com) → **New repository** (e.g. `designfoundry-static`, **Public**, leave README/gitignore unchecked).
3. **Push from PowerShell:**
   ```powershell
   cd D:\CODING\ARYAMAN\DesignFoundry-static
   New-Item -ItemType File -Name ".nojekyll" -Force   # already present
   git init
   git add .
   git commit -m "Initial commit: DesignFoundry static site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
4. **Enable GitHub Pages:**
   - Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
5. **Connect Custom Domain & HTTPS:**
   - Under **Settings → Pages → Custom domain**, enter your domain (e.g. `yourdomain.com` or `www.yourdomain.com`) and click **Save**.
   - At your domain registrar, add the 4 GitHub Pages `A` records (`185.199.108.153` – `185.199.111.153`) for `@` and a `CNAME` (`www` → `<your-username>.github.io`).
   - Once DNS propagates and GitHub shows **DNS check successful**, enable **Enforce HTTPS**.
6. **Future Updates:**
   ```powershell
   git pull origin main   # pulls the CNAME file created by GitHub
   git add .
   git commit -m "Update site"
   git push
   ```
