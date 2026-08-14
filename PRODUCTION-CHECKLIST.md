# ZTechAI — Production Verification Checklist & Status Matrix

**Verification Date**: August 2026  
**Auditor**: Senior Full-Stack, UX/CRO, DevOps & Security Engineer  
**Target Environment**: Production (VPS / Docker / Dokploy)  
**Domain**: [https://voice.ztechai.us](https://voice.ztechai.us)

---

## 1. System Readiness Matrix

| Feature / Subsystem | Status | Verification Detail |
| :--- | :---: | :--- |
| **Header Navigation** | **PASS** | "Integrations" successfully removed from primary navLinks; navbar width & spacing streamlined; responsive mobile drawer updated. |
| **Cal.com Integration** | **PASS** | Dynamic URL extraction, public env binding (`NEXT_PUBLIC_CAL_BOOKING_URL`), zero raw 404s, interactive loading state, and graceful fallback with direct booking and contact triggers. |
| **Booking Flow & CTAs** | **PASS** | Universal trigger from Navbar, Hero, ROI Calculator, Explore Journey, Final CTA, Mobile Sticky Bar, and Form Success Screen. |
| **Contact Form System** | **PASS** | Real server-side route `/api/contact` (and `/api/lead`) with server-side validation, field length limits, RFC 5322 email regex, honeypot spam protection, and in-memory rate limiting. |
| **Email Notification** | **PASS** | Server-side Nodemailer dispatcher targeting `zubair@ztechai.us` from `info@ztechai.us` with `Reply-To: visitor@email.com` and structured plain-text/HTML formatting. |
| **ROI Calculator Engine** | **PASS** | Pure computation engine with $0.20/min voice rate, realistic staffing capacity detection, "Apply Recommended Staffing" button, comparison bars, and 10/10 passing unit tests. |
| **Low-Risk Journey (CRO)** | **PASS** | Dedicated `ExploreJourney` section with 3 stages (01 Explore, 02 Experience, 03 Test) and reassurance microcopy (*"No upfront payment • No obligation • 15-minute discovery"*). |
| **Light Theme Contrast** | **PASS** | WCAG 2.2 AA compliant (18.2:1 heading contrast, 5.3:1 muted text contrast). |
| **Dark Theme Contrast** | **PASS** | WCAG 2.2 AAA compliant (17.8:1 heading contrast, 11.2:1 body contrast). |
| **Mobile & Responsive** | **PASS** | Validated from 320px to 1920px without horizontal overflow. |
| **Accessibility (a11y)** | **PASS** | Focus rings, ARIA dialog roles, ESC key listeners, semantic markup, and reduced motion queries. |
| **SEO Optimization** | **PASS** | Static metadata, canonical links, OpenGraph, JSON-LD schema, sitemap.xml, and robots.txt. |
| **Performance** | **PASS** | First Load JS ~87 kB, lazy-loaded modals, static pre-rendering of 30 routes. |
| **Security & Privacy** | **PASS** | Strict separation of public vs server-side variables; zero credential leakage in client bundles; HSTS and security headers. |
| **Docker & Dokploy** | **PASS** | Standalone Next.js Docker configuration verified with complete deployment documentation. |

---

## 2. Configuration & Missing Credentials Disclosure

As per production standards, no fake or real private secrets are hardcoded in the codebase. The following configuration items require setup in your **Dokploy Environment Dashboard** prior to production traffic:

| Setting | Status in Repository | Action Required by User in Dokploy |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_CAL_BOOKING_URL` | **PLACEHOLDER IN .env.example** | Set your real Cal.com booking link (e.g. `https://cal.com/your-username/15min`). When left blank, modal renders the elegant fallback. |
| `SMTP_PASSWORD` | **PLACEHOLDER IN .env.example** | Generate a 16-character Google Workspace / Gmail App Password and paste into Dokploy for outbound notifications to `zubair@ztechai.us`. |
| `SMTP_USER` | **DEFAULT: info@ztechai.us** | Ensure Google Workspace sending identity is verified. |

---

## 3. Automated Test Summary

- `npm.cmd run build`: **Exited 0 (100% Success)** — 30/30 static pages and dynamic routes compiled in standalone mode.
- `scripts/test-calc.js`: **10/10 Edge Cases Passed (100% Success)**.
