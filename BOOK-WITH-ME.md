# Microsoft "Book with me" Setup & Integration Guide

This guide explains how to create your **Microsoft 365 "Book with me"** scheduling link, where to paste it in `DesignFoundry-static`, and how it works for visitors.

---

## 1. How It Works on This Website

Because `DesignFoundry-static` is a 100% frontend static site, scheduling is handled directly by **Microsoft Book with me** (included with Microsoft 365 Outlook):

- **Direct Booking CTAs** (*"Discuss your design flow"*, *"Discuss this Copilot"*, and *"Book a Call Directly →"* inside the inquiry modal) open your Microsoft Book with me page in a new tab (`target="_blank"`).
- **Navbar "Book a Call" button** (`#navBookCallBtn`, `#mobileBookCallBtn`, `#mobileDrawerBookBtn`) opens the `#inquiryDialog` popup (`js/contact.js`), where visitors can either:
  1. Fill in their **CAD Platform + Equipment + Email** and click **Send Inquiry** (opens a pre-filled `mailto:mail@aryamantechnologies.com` email), **or**
  2. Click **Book a Call Directly →** to jump straight to your Microsoft Book with me calendar.

Currently, all booking links use the placeholder URL:
```text
https://outlook.office.com/bookwithme/
```
Replace that placeholder with **your personal/company Book with me URL** before going live.

---

## 2. Step-by-Step: Create Your Microsoft Book with me Link

1. **Open Outlook on the Web:**
   - Sign in at [https://outlook.office.com](https://outlook.office.com) using your Microsoft 365 work account (e.g. `mail@aryamantechnologies.com` or the engineer's M365 account whose calendar should receive bookings).
2. **Open Bookings with me:**
   - Click the **Calendar** icon in the left sidebar.
   - Look for **Go to my booking page** (or **Create booking page**) above or beside your calendar grid.
3. **Create a Public Meeting Type:**
   - Click **`+`** under **Public** *(important: choose **Public**, not Private, so website visitors don't need a link/invite to see it)*.
   - **Title:** e.g. `DesignFoundry CAD Automation Demo`
   - **Duration:** `30 minutes` (recommended)
   - **Teams meeting:** Toggle **ON** (automatically generates a Microsoft Teams meeting link for every booking).
   - **Schedule / Availability:** Set your working days/hours (e.g. Mon–Fri, 10:00 AM – 6:30 PM IST) and add a `10–15 min` buffer if desired.
   - Click **Save**.
4. **Copy Your Shareable Link:**
   - On the meeting card, click **Share → Copy link**.
   - Your URL will look similar to:
     ```text
     https://outlook.office.com/bookwithme/user/abc123...@aryamantechnologies.com?anonymous&ep=plink
     ```
   - Make sure **`?anonymous`** is included (Outlook adds it automatically for Public pages so external visitors can book without signing in).

---

## 3. Where & How to Paste the Link in `DesignFoundry-static`

The placeholder `https://outlook.office.com/bookwithme/` appears in:
- `index.html`
- `404.html`
- All 13 `applications/<slug>/index.html` pages
- `js/site.js` (line 163 fallback)

### Option A: Using VS Code (Fastest)
1. Open the `D:\CODING\ARYAMAN\DesignFoundry-static` folder in VS Code.
2. Press **`Ctrl + Shift + H`** (Find and Replace in Files).
3. **Find:**
   ```text
   https://outlook.office.com/bookwithme/
   ```
4. **Replace:**
   Paste your copied link, e.g.:
   ```text
   https://outlook.office.com/bookwithme/user/YOUR_ID@aryamantechnologies.com?anonymous&ep=plink
   ```
5. Click **Replace All** (`Ctrl + Alt + Enter`).

### Option B: Using PowerShell
Run this inside `D:\CODING\ARYAMAN\DesignFoundry-static` (replace `YOUR_BOOKING_URL` with your copied link):

```powershell
$newUrl = "https://outlook.office.com/bookwithme/user/YOUR_ID@aryamantechnologies.com?anonymous&ep=plink"
$oldUrl = "https://outlook.office.com/bookwithme/"

Get-ChildItem -Path "D:\CODING\ARYAMAN\DesignFoundry-static" -Recurse -Include *.html,*.js | ForEach-Object {
    $content = Get-Content $_.FullName -Raw -Encoding UTF8
    if ($content.Contains($oldUrl)) {
        $content.Replace($oldUrl, $newUrl) | Set-Content $_.FullName -NoNewline -Encoding UTF8
        Write-Output "Updated: $($_.FullName)"
    }
}
```

---

## 4. How to Test & Use It

1. **Test in Incognito / Private Window:**
   - Run `npx serve -l 3000` in `D:\CODING\ARYAMAN\DesignFoundry-static`.
   - Open `http://localhost:3000` in an **Incognito/Private** browser window (so you're not logged into Microsoft 365).
   - Click **Discuss your design flow** (or **Book a Call → Book a Call Directly →**).
   - Confirm your public booking slots load **without** asking the visitor to sign in.
2. **Book a Test Slot:**
   - Pick a time slot and enter a personal test email.
   - Verify that both you (Outlook Calendar) and the visitor receive the calendar invite with the Teams meeting link.
3. **Managing Availability Later:**
   - You never need to edit the website when your schedule changes — simply block time on your Outlook Calendar or adjust your **Book with me** hours in `outlook.office.com`, and available slots on the website update automatically in real time.

---

## Troubleshooting

- **Visitors are asked to sign in:** Make sure the meeting type is set to **Public** (not Private) and that `?anonymous` is at the end of the URL, and check with your Microsoft 365 Admin that external calendar sharing / Bookings with me is enabled for your tenant.
- **"Book with me" option missing in Outlook:** Your Microsoft 365 admin may need to enable **Bookings with me** (`Set-OrganizationConfig -BookingsWithMeEnabled $true` in Exchange Online PowerShell) or assign a supported Microsoft 365 Business/Enterprise license.
