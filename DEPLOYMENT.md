# ZTechAI — Production Deployment Guide (VPS, Docker & Dokploy)

This guide provides step-by-step instructions for deploying the ZTechAI production web application on any standard Linux VPS using Docker and Dokploy.

---

## 1. Environment Variables Reference

Configure these variables inside your **Dokploy Application Dashboard → Environment Variables** tab:

| Variable | Type / Scope | Description | Example / Default | Secret? |
| :--- | :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_SITE_URL` | Public (Client) | Primary canonical domain | `https://voice.ztechai.us` | **No** |
| `NEXT_PUBLIC_CAL_BOOKING_URL` | Public (Client) | Cal.com booking link or event slug | `https://cal.com/YOUR_ACCOUNT/YOUR_EVENT` | **No** |
| `NEXT_PUBLIC_ZTECHAI_COST_PER_MINUTE`| Public (Client) | Voice operating rate ($/min) | `0.20` | **No** |
| `MAIL_TO` | Private (Server) | Lead notification destination | `zubair@ztechai.us` | **No** |
| `MAIL_FROM` | Private (Server) | Verified outbound sender email | `info@ztechai.us` | **No** |
| `SMTP_HOST` | Private (Server) | Outbound SMTP server | `smtp.gmail.com` | **No** |
| `SMTP_PORT` | Private (Server) | Outbound SMTP port | `465` | **No** |
| `SMTP_SECURE` | Private (Server) | TLS connection flag | `true` | **No** |
| `SMTP_USER` | Private (Server) | Authenticated email address | `info@ztechai.us` (or Gmail account) | **YES** |
| `SMTP_PASSWORD` | Private (Server) | 16-character Gmail App Password | `xxxx xxxx xxxx xxxx` | **YES** |
| `LEAD_WEBHOOK_URL` | Private (Server) | Optional Zapier/Make webhook | *(Optional)* | **YES** |

> [!IMPORTANT]
> **Zero Client Credential Exposure**: Server-side variables (`SMTP_*`, `MAIL_*`, `LEAD_WEBHOOK_URL`) are processed strictly inside Node.js server routes and are **never** bundled or transmitted to the client's browser.

---

## 2. Gmail / Google Workspace Outbound SMTP Setup

Since the domain `ztechai.us` uses Cloudflare email routing with Gmail for receiving/sending:

1. Log into the Google Account associated with `info@ztechai.us` or your primary administrator account.
2. Go to **Google Account Settings → Security**.
3. Enable **2-Step Verification** (if not already active).
4. Search for or navigate to **App Passwords**:
   - URL: `https://myaccount.google.com/apppasswords`
5. Create a new App Password:
   - App Name: `ZTechAI Production Website (Dokploy)`
6. Copy the generated **16-character passcode** (e.g. `abcd efgh ijkl mnop`).
7. Enter into Dokploy Environment Variables:
   ```env
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=465
   SMTP_SECURE=true
   SMTP_USER=info@ztechai.us
   SMTP_PASSWORD=your_16_character_app_password
   ```

---

## 3. Cal.com Booking Configuration

1. Log in to your Cal.com account at [https://app.cal.com](https://app.cal.com).
2. Create or verify your 15-minute discovery event (e.g., event slug `15min` or `discovery`).
3. Set your public environment variable in Dokploy:
   ```env
   NEXT_PUBLIC_CAL_BOOKING_URL=https://cal.com/your-username/15min
   ```
4. When configured, the embedded booking modal in the website automatically displays your live calendar. If unconfigured or offline, the website displays a graceful fallback screen with zero 404 errors.

---

## 4. Dokploy Deployment Steps

### Step 1: Connect Repository
1. In Dokploy, click **Create Application**.
2. Select your GitHub repository containing the ZTechAI codebase.
3. Branch: `main` (or production branch).

### Step 2: Build Settings
- **Build Type**: `Dockerfile` (or `Nixpacks` / `Node.js`)
- **Port**: `3000`

### Step 3: Configure Environment Variables
Paste the configuration from `.env.example` with your real production secrets into the Dokploy Environment panel.

### Step 4: Add Domain & SSL
1. In **Domains**, add: `voice.ztechai.us`
2. Ensure Cloudflare DNS has an `A` or `CNAME` record pointing to your VPS IP:
   - Type: `A`
   - Name: `voice`
   - Target: `YOUR_VPS_IP`
   - Proxy status: `Proxied` or `DNS Only`
3. Click **Generate Certificate** in Dokploy (Let's Encrypt SSL).

### Step 5: Deploy & Validate
1. Click **Deploy**.
2. Monitor build logs until:
   ```
   ✓ Compiled successfully
   ✓ Generating static pages (30/30)
   ✓ Next.js ready on port 3000
   ```

---

## 5. Post-Deployment Verification Checklist

1. [ ] **Homepage & Navigation**: Open `https://voice.ztechai.us` and verify "Integrations" is absent from header navigation while `/integrations` remains accessible.
2. [ ] **Light / Dark Mode**: Toggle theme and check contrast legibility on all text and cards.
3. [ ] **Cal.com Booking**: Click **"Book Your 15-Minute AI Discovery"** from navbar, hero, ROI calculator, and footer to verify modal opens smoothly.
4. [ ] **Contact Form Submission**:
   - Fill out the form with test data.
   - Verify button states: "Sending..." → Success screen.
   - Verify next-step "Book Your 15-Minute AI Discovery" CTA appears in success state.
   - Check `zubair@ztechai.us` inbox for email notification from `info@ztechai.us` with `Reply-To: visitor@email.com`.
5. [ ] **Mobile Responsiveness**: Verify layout and sticky bar behavior on iPhone/Android viewports (320px–414px).
