# GitHub Pages Deployment Guide (DesignFoundry Static)

This guide covers deploying `DesignFoundry-static` directly via **GitHub Pages** with a custom domain (no Docker or Render required).

> **Note:** This static site uses root-relative paths (`/css/site.css`, `/js/site.js`, `/images/...`, `/contact`), which work out of the box when connected to a custom domain or a root `<username>.github.io` repository.

---

## 1. Create a New GitHub Repository

1. Sign in to [GitHub](https://github.com).
2. Click **`+`** (top-right) → **New repository**.
3. Configure the repository:
   - **Repository name:** `designfoundry-static` (or your preferred name)
   - **Visibility:** **Public** *(free GitHub Pages requires a public repo; private repos require GitHub Pro/Team/Enterprise)*
   - Leave **Add a README file**, **.gitignore**, and **License** unchecked.
4. Click **Create repository** and copy the repository HTTPS URL:
   `https://github.com/<your-username>/designfoundry-static.git`

---

## 2. Initialize & Push from Local Machine

Open **PowerShell** in `D:\CODING\ARYAMAN\DesignFoundry-static` and run:

```powershell
cd D:\CODING\ARYAMAN\DesignFoundry-static

# Prevent GitHub Pages from running Jekyll processing
New-Item -ItemType File -Name ".nojekyll" -Force

# Initialize Git and make the initial commit
git init
git add .
git commit -m "Initial commit: DesignFoundry static site"

# Push to GitHub
git branch -M main
git remote add origin https://github.com/<your-username>/designfoundry-static.git
git push -u origin main
```

---

## 3. Enable GitHub Pages

1. Open your repository on GitHub.
2. Go to **Settings** → **Pages**.
3. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and `/ (root)`
4. Click **Save**.

---

## 4. Add Your Custom Domain on GitHub

1. Stay in **Settings** → **Pages**.
2. Under **Custom domain**, enter your domain (e.g. `yourdomain.com` or `www.yourdomain.com`).
3. Click **Save**.
   *(GitHub automatically creates a `CNAME` file in the `main` branch.)*

---

## 5. Configure DNS Records at Your Domain Registrar

Log in to your DNS provider (GoDaddy, Namecheap, Cloudflare, Route 53, etc.), remove any conflicting `@` or `www` parking/redirect records, and add:

### Apex / Root Domain (`@` / `yourdomain.com`)

| Type | Host / Name | Value / Points To |
| --- | --- | --- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |

### `www` Subdomain (`www.yourdomain.com`)

| Type | Host / Name | Value / Target |
|---|---|---|
| `CNAME` | `www` | `<your-github-username>.github.io` |

> **Cloudflare users:** Set DNS records to **DNS only** (grey cloud) until GitHub finishes issuing the TLS/SSL certificate.

---

## 6. Enable HTTPS

1. Wait 5–30 minutes for DNS propagation.
2. Return to **Settings** → **Pages**.
3. Once **DNS check successful** appears, check **Enforce HTTPS**.

---

## 7. Verify & Future Updates

1. Verify both `https://yourdomain.com` and `https://yourdomain.com/contact` load cleanly with all styles and images.
2. Before pushing future edits locally, pull the auto-generated `CNAME` file once:

```powershell
git pull origin main
```

1. For subsequent updates:

```powershell
git add .
git commit -m "Update static site"
git push
```

GitHub Pages automatically redeploys within ~1 minute of each push to `main`.
