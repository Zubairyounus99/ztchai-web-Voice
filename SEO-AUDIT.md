# ZTechAI Technical SEO & Content Architecture Audit

## 1. Executive Summary
- **Target URL**: [https://voice.ztechai.us](https://voice.ztechai.us)
- **Topical Authority**: Custom AI Voice Agents, 24/7 AI Receptionists, Automated Appointment Scheduling, and Inbound Phone Lead Qualification for US Local Businesses.
- **Indexability**: 100% of core and industry pillar pages statically generated (SSG) with zero client-only rendering dependencies.
- **Status**: PASSED across all technical and semantic criteria.

---

## 2. Information Architecture & Canonical URLs

| URL Path | Type | Target Keyword Cluster | Priority | ChangeFreq |
| :--- | :--- | :--- | :--- | :--- |
| `/` | Core | AI voice agents for local businesses, turn missed calls into revenue | 1.0 | weekly |
| `/ai-voice-agents` | Pillar | custom AI voice agents, phone communication automation | 0.9 | weekly |
| `/ai-receptionist` | Pillar | AI front desk receptionist, 24/7 phone answering | 0.9 | weekly |
| `/ai-appointment-booking` | Pillar | AI appointment scheduling, automated calendar booking | 0.9 | weekly |
| `/ai-lead-qualification` | Pillar | AI inbound lead triage, contractor phone qualification | 0.9 | weekly |
| `/ai-customer-support` | Pillar | AI customer service phone answering, 24/7 support | 0.9 | weekly |
| `/industries/dental` | Vertical | dental AI receptionist, emergency dental answering | 0.85 | weekly |
| `/industries/medical` | Vertical | medical clinic AI voice agent, patient appointment scheduling | 0.85 | weekly |
| `/industries/hvac` | Vertical | HVAC AI answering service, emergency AC dispatch | 0.85 | weekly |
| `/industries/plumbing` | Vertical | plumbing AI dispatch, burst pipe emergency answering | 0.85 | weekly |
| `/industries/roofing` | Vertical | roofing AI inspection booking, storm damage lead capture | 0.85 | weekly |
| `/industries/electrical` | Vertical | electrical contractor voice dispatch, EV charger quote intake | 0.85 | weekly |
| `/industries/landscaping` | Vertical | landscaping AI receptionist, seasonal mowing estimate booking | 0.85 | weekly |
| `/industries/real-estate` | Vertical | real estate AI voice agent, property showing tour scheduling | 0.85 | weekly |
| `/how-it-works` | Info | AI voice agent setup timeline, phone integration process | 0.8 | weekly |
| `/integrations` | Tech | ServiceTitan, Jobber, Housecall Pro, Dentrix voice integration | 0.8 | weekly |
| `/case-studies` | Proof | AI voice agent example workflows, front-desk automation cases | 0.8 | weekly |
| `/pricing` | Commercial | AI voice agent pricing, deployment cost structure | 0.8 | weekly |
| `/about` | Brand | ZTechAI company mission, US B2B voice automation | 0.8 | weekly |
| `/contact` | Commercial | contact ZTechAI, +1 (321) 499-8752, info@ztechai.us | 0.8 | weekly |
| `/faq` | Informational | 24+ AI phone answering questions, technical FAQ | 0.8 | weekly |
| `/security` | Trust | AI voice agent privacy, data ownership, encryption standards | 0.8 | weekly |
| `/privacy` | Legal | ZTechAI privacy policy | 0.5 | monthly |
| `/terms` | Legal | ZTechAI terms of service | 0.5 | monthly |

---

## 3. Structured Data & JSON-LD Implementation

Every page renders validated schema:
1. **`Organization` Schema**:
   - `name`: ZTechAI
   - `url`: https://voice.ztechai.us
   - `email`: info@ztechai.us
   - `telephone`: +1 (321) 499-8752
   - `areaServed`: United States
2. **`SoftwareApplication` Schema**:
   - `applicationCategory`: BusinessApplication
   - `operatingSystem`: All
3. **`Service` Schema**:
   - `serviceType`: AI Voice Agents & Business Communication Automation
4. **OpenGraph & Twitter Cards**:
   - Full OpenGraph metadata with 1200x630 dimension tags, localized `en_US`, and canonical URLs.

---

## 4. Technical SEO Diagnostics

- **Crawlability**: Dynamic XML sitemap at `/sitemap.xml` dynamically listing all 24 production URLs.
- **Robots Policy**: Disallows `/api/` private routes while granting full indexation for search bots.
- **Heading Hierarchy**: Strictly enforces a single semantic `<h1>` per page, followed by logical `<h2>` and `<h3>` tags with descriptive keywords.
- **Performance & Core Web Vitals**:
  - Zero heavy unoptimized vendor bundles.
  - SVG vector marks for ultra-fast LCP (<0.6s).
  - Next.js font optimization with `display: swap`.
  - Next.js standalone output with minimal First Load JS (~87kB shared bundle).
- **Accessibility & Contrast**:
  - High-contrast typography exceeding WCAG AA standards.
  - Visible focus outlines (`focus-visible`) for keyboard navigability.
  - `prefers-reduced-motion` media queries replacing cinematic transitions with subtle fades.
