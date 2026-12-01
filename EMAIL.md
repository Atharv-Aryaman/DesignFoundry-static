# Silent Email Options for the Inquiry Form (`#inquiryDialog`)

Right now, submitting `#inquiryDialog` in `js/contact.js` uses `mailto:mail@aryamantechnologies.com`, which opens the visitor's email client (Gmail / Outlook).

Because `DesignFoundry-static` is a **100% static frontend site** (e.g. hosted on GitHub Pages), browsers cannot open direct SMTP connections to Microsoft 365. Below are the best ways to make the inquiry popup **submit silently in the background** without opening an email app.

---

## Comparison at a Glance

| Option | Free Tier | Backend Needed? | Setup Time | Best For |
|---|---|---|---|---|
| **1. Web3Forms** *(Recommended)* | 250 submissions / mo | No | ~1 min | Fastest drop-in for GitHub Pages |
| **2. Formspree** | 50 submissions / mo | No | ~2 min | Built-in dashboard + spam filter |
| **3. EmailJS** | 200 emails / mo | No | ~5 min | Custom HTML email templates sent via your own M365/SMTP |
| **4. Cloudflare Worker / Vercel Function** | 100k req / day | Tiny 1-file function | ~15 min | Full control / Microsoft Graph or SMTP with zero 3rd-party form branding |

---

## Option 1: Web3Forms *(Recommended)*

Works directly from GitHub Pages using a public `access_key` and delivers leads straight to `mail@aryamantechnologies.com` with `replyto` set to the visitor's email.

### Setup Steps
1. Go to [https://web3forms.com](https://web3forms.com).
2. Enter **`mail@aryamantechnologies.com`** and click **Create Access Key**.
3. Copy the **Access Key** sent to your inbox.
4. *(Recommended)* In the Web3Forms dashboard, restrict the key to your custom domain and enable spam protection / honeypot.

### Code to Use in `js/contact.js`
Replace the `window.location.href = "mailto:..."` block inside `btnSend`'s click handler with:

```javascript
try {
    var response = await fetch("https://api.web3forms.com/submit", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Accept": "application/json"
        },
        body: JSON.stringify({
            access_key: "YOUR_WEB3FORMS_ACCESS_KEY",
            subject: "[DesignFoundry Lead] " + eqVal + " — " + chosenCad,
            from_name: "DesignFoundry Website",
            replyto: emailVal,
            cadPlatform: chosenCad,
            equipment: eqVal,
            email: emailVal
        })
    });

    var result = await response.json();
    if (!response.ok || !result.success) {
        throw new Error(result.message || "Submission failed");
    }

    btnSend.innerHTML = '<i class="bi bi-check-circle-fill"></i> Sent Successfully!';
    btnSend.style.background = "#10b981";
    btnSend.style.borderColor = "#10b981";
    if (eqInput) eqInput.value = "";
    if (emailInput) emailInput.value = "";
    if (otherCadInput) otherCadInput.value = "";

    setTimeout(function () {
        if (inqDialog && inqDialog.close) inqDialog.close();
        btnSend.disabled = false;
        btnSend.innerHTML = originalContent;
        btnSend.style.background = "";
        btnSend.style.borderColor = "";
    }, 1800);
} catch (err) {
    alert("Could not send inquiry automatically. Opening email client...");
    window.location.href =
        "mailto:mail@aryamantechnologies.com?subject=" +
        encodeURIComponent("[DesignFoundry Lead] " + eqVal + " — " + chosenCad) +
        "&body=" +
        encodeURIComponent("CAD Platform: " + chosenCad + "\nTarget Equipment: " + eqVal + "\nReply Email: " + emailVal);
    btnSend.disabled = false;
    btnSend.innerHTML = originalContent;
}
```

---

## Option 2: Formspree

Very similar to Web3Forms with a web dashboard to view past submissions and export CSVs.

### Setup Steps
1. Create a free account at [https://formspree.io](https://formspree.io).
2. Click **New Form**, set recipient to `mail@aryamantechnologies.com`, and copy your endpoint (`https://formspree.io/f/YOUR_FORM_ID`).
3. In `js/contact.js`, `fetch("https://formspree.io/f/YOUR_FORM_ID", { method: "POST", headers: { "Content-Type": "application/json", "Accept": "application/json" }, body: JSON.stringify({ _subject: ..., _replyto: emailVal, cadPlatform: chosenCad, equipment: eqVal, email: emailVal }) })`.

---

## Option 3: EmailJS (Send Through Your Own Mailbox)

Useful if you want emails sent *from* your own Microsoft 365 / Gmail account using a custom HTML template without hosting a server.

### Setup Steps
1. Sign up at [https://www.emailjs.com](https://www.emailjs.com).
2. Connect your **Outlook / Office 365** email service under **Email Services**.
3. Create an **Email Template** using variables `{{cadPlatform}}`, `{{equipment}}`, `{{email}}`.
4. Add the EmailJS browser script in HTML and call `emailjs.send(SERVICE_ID, TEMPLATE_ID, { cadPlatform: chosenCad, equipment: eqVal, email: emailVal })` in `js/contact.js`.

---

## Option 4: Cloudflare Worker / Vercel Function (100% First-Party Control)

Best if you want **zero third-party form services** and want all credentials/SMTP/Microsoft Graph calls kept private on your own serverless endpoint while keeping the website itself on GitHub Pages.

### How It Works
1. Deploy a single serverless endpoint (e.g., `https://api.yourdomain.com/inquiry` on Cloudflare Workers, Vercel Functions, or Azure Functions).
2. Allow CORS from your custom domain (`Access-Control-Allow-Origin: https://yourdomain.com`).
3. Point `fetch("https://api.yourdomain.com/inquiry", ...)` in `js/contact.js` to that endpoint.
4. The serverless function validates the payload and sends the email via **Microsoft Graph API** or **Resend / Postmark / SendGrid**.

---

## Recommendation

- Start with **Option 1 (Web3Forms)** for a 1-minute setup with zero infrastructure and `mailto:` fallback on error.
- Switch to **Option 4** later only if inquiry volume exceeds 250/month or company policy requires strict first-party email routing.
