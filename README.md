# ZTechAI — Custom AI Voice Agents for US Local Businesses

Production-ready, cinematic, high-converting B2B SaaS website for **ZTechAI** ([voice.ztechai.us](https://voice.ztechai.us)).

Built with **Next.js 14 App Router**, **TypeScript**, **Tailwind CSS**, and **Framer Motion**, optimized for standalone Docker deployment on VPS via Dokploy, Coolify, or Docker Compose.

---

## 🌟 Key Features

- **Cinematic Interactive Hero**: Live animated Call → AI Intent → Calendar Booking → CRM Sync pipeline.
- **Interactive Voice AI Simulator**: Live audio waveform with speaking/listening states, real-time transcription, and multi-industry scenario switching (Dental, HVAC, Plumbing, Real Estate).
- **"Missed Call" Loss-Aversion Story**: Interactive comparison between losing calls to voicemail at 8:47 PM vs. capturing instant bookings with ZTechAI.
- **Dynamic ROI Calculator**: Interactive revenue-recovery model with customizable call volume, missed-call rates, and average job values.
- **8 Dedicated US Industry Solutions**: Deep-dive pages and interactive modals for Dental, Medical, HVAC, Plumbing, Roofing, Electrical, Landscaping, and Real Estate.
- **Labor & Cost Comparison Matrix**: Traditional hiring vs. 24/7 ZTechAI voice employee.
- **Verified Integration Ecosystem**: Grouped by CRM/Field Service, Calendar, Telephony, and Automation tools.
- **Lightweight Lead Capture Engine**: Server-side validated lead intake with spam honeypot and optional webhook forwarding.
- **Cal.com Modal & Fallback Booking**: Isolated environment-driven booking architecture (`NEXT_PUBLIC_CAL_BOOKING_URL`).
- **Comprehensive SEO Architecture**: 24 pre-rendered static routes, dynamic XML sitemap, robots.txt, and complete JSON-LD schema (`Organization`, `SoftwareApplication`, `Service`, `FAQPage`).
- **Accessible & Performance Optimized**: Full dark/light/system theme support, keyboard navigable, mobile drawer menu, and mobile sticky conversion bar.

---

## 🚀 Quick Start (Local Development)

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env.local` and set your configuration:
```bash
cp .env.example .env.local
```

### 3. Run Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser.

---

## 🐳 Production Deployment (Docker & Dokploy / VPS)

The project includes an optimized multi-stage `Dockerfile` with Next.js `output: 'standalone'`, keeping the image lightweight (<120MB) and fast.

### Option A: Deploy via Docker Compose
```bash
# Build and run the container in background
docker compose up -d --build
```
The application will listen on `PORT 3000`.

### Option B: Deploy via Dokploy or Coolify
1. Push this repository to GitHub.
2. In Dokploy, create a new **Application** and select **GitHub Repository**.
3. Set **Build Type**: `Dockerfile` (or `Nixpacks`).
4. Set **Port**: `3000`.
5. Add your environment variables (e.g. `NEXT_PUBLIC_CAL_BOOKING_URL`, `NEXT_PUBLIC_SITE_URL`).
6. Click **Deploy**.

---

## 🔑 Environment Variables Reference

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SITE_URL` | Base production URL | `https://voice.ztechai.us` |
| `NEXT_PUBLIC_CAL_BOOKING_URL` | Cal.com booking link | `https://cal.com/ztechai/15min` |
| `NEXT_PUBLIC_AI_DEMO_URL` | Optional live voice endpoint | `""` |
| `NEXT_PUBLIC_GA_ID` | Optional Google Analytics 4 ID | `""` |
| `NEXT_PUBLIC_META_PIXEL_ID` | Optional Meta Pixel ID | `""` |
| `CONTACT_EMAIL` | Company support email | `info@ztechai.us` |
| `CONTACT_PHONE` | Company phone line | `+1 (321) 499-8752` |
| `LEAD_WEBHOOK_URL` | Optional Zapier/Slack webhook | `""` |

---

## 📁 Repository Structure

```
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── next.config.mjs
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── README.md
├── SEO-AUDIT.md
├── CRO-AUDIT.md
│
├── public/
│   ├── icon.svg
│   ├── favicon.ico
│   └── robots.txt
│
└── src/
    ├── app/
    │   ├── layout.tsx              (Root layout, metadata, schemas, fonts)
    │   ├── page.tsx                (Cinematic conversion homepage)
    │   ├── sitemap.ts              (Dynamic XML Sitemap generator)
    │   ├── robots.ts               (Robots configuration)
    │   ├── api/lead/route.ts       (Server validated lead intake endpoint)
    │   ├── ai-voice-agents/page.tsx
    │   ├── ai-receptionist/page.tsx
    │   ├── ai-appointment-booking/page.tsx
    │   ├── ai-lead-qualification/page.tsx
    │   ├── ai-customer-support/page.tsx
    │   ├── industries/[slug]/page.tsx (SSG pages for Dental, Medical, HVAC, etc.)
    │   ├── how-it-works/page.tsx
    │   ├── integrations/page.tsx
    │   ├── case-studies/page.tsx
    │   ├── pricing/page.tsx
    │   ├── about/page.tsx
    │   ├── contact/page.tsx
    │   ├── faq/page.tsx
    │   ├── security/page.tsx
    │   ├── privacy/page.tsx
    │   └── terms/page.tsx
    │
    ├── components/
    │   ├── layout/                 (Navbar, Footer, MobileStickyCTA, ThemeToggle)
    │   ├── sections/               (Hero, LiveAiDemo, MissedCallStory, RoiCalculator, etc.)
    │   └── ui/                     (CalModal, IndustryModal, AudioWaveform, Logo)
    │
    ├── data/                       (siteConfig, industries, faqs, integrations, workflows)
    └── lib/                        (analytics tracking abstraction, utils)
```

---

## 🛡️ License & Credits
© 2026 ZTechAI Inc. All rights reserved.
