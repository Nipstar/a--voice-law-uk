# CLAUDE.md

## Project Overview

Marketing site for **AI Receptionist for Law Firms** — a UK-wide legal vertical from Antek Automation targeting the legal AI-receptionist / lawyer answering / client-intake search cluster.

**Live domain:** aireceptionistforlawfirms.co.uk
**Repo:** github.com/Nipstar/a--voice-law-uk

**Repo type:** UK-wide legal vertical site. NOT a location satellite. The legal sibling to aiforelectricians.co.uk (electricians) — both are SPOKES of the national receptionist hub at aivoiceagentreceptionist.co.uk.

## Tech Stack & Build

- Zero build step. Static single-page site.
- `index.html` is the entire site (~2,500 lines) with inline CSS + JS.
- Cloned from voice-ai-receptionist (which is itself cloned from aiforelectricians.co.uk) — keeps the Antek network design system (dark theme, Sora/DM Sans, blue/cyan/green palette) intact.

## Anti-Cannibalisation Rules (CRITICAL)

Three lanes must stay clean:

1. **National only.** No geographic targeting. Locality sites own places.
2. **Hub-and-spoke:** this is the LAW-FIRM SPOKE. The national receptionist hub (aivoiceagentreceptionist.co.uk) links to this domain from its "law firms" card. This site must NOT re-fight the generic "ai receptionist" head term — own the LEGAL terms.
3. **Legal vertical only.** Do not target electrician / dental / accounting / etc. terms — those belong to their own spokes (current or future).

## Legal Accuracy Guardrails (CRITICAL)

1. **The AI does NOT give legal advice.** This must be explicit in copy, FAQ + schema. The AI captures, qualifies, books and routes only.
2. **Do NOT claim SRA regulation/approval/compliance.** Antek is not a regulated legal body. The site can claim "confidential" and "UK GDPR-compliant" — nothing stronger. The footer + Why-Us card + FAQ all carry the explicit "not SRA-regulated; your firm remains the data controller" line.
3. **No invented law-firm client, case study, testimonial, or results figure.** The deployment-summary strip is generic ("the AI legal receptionist stack we deploy") with a TODO flag for Andy to add a real legal reference later. The PI demo number (+44 23 8256 0271) is a real live legal-intake configuration.
4. British English. No invented stats or certifications beyond "Certified Retell AI Partner".

## Architecture

`index.html` is organised:
1. `<head>` — meta, OG/Twitter, single `@graph` JSON-LD (Organization+ProfessionalService + Person), separate FAQPage JSON-LD, all CSS, Retell widget v2
2. Body sections (each with `id=`): `hero`, `pain-points`, `services`, `demo`, `how-it-works`, `who-we-help` (8 practice-area cards), `why-us`, `founder`, `faq`, `contact`
3. About-micro (SEO-dense paragraph)
4. Footer (Antek parent + hub + electricians sister site links)
5. Bolt demo modal + scripts at end of body

## Schema

ONE @graph in head — Organization+ProfessionalService node (@id `https://aireceptionistforlawfirms.co.uk/#organization`) + Person node (shared @id `https://www.antekautomation.com/#andynorman`, BYTE-IDENTICAL across every Antek site). FAQPage is a separate `<script type="application/ld+json">` block. Never create a second competing Organization.

## FAQ Parity

Every FAQ must appear identically in BOTH the visible accordion AND the FAQPage JSON-LD. Current count: 10 entries — all legal-specific (no legal advice, GDPR, practice-area qualification, urgent routing, CMS integrations, sole practitioner fit, replaces receptionist, live demo).

## Contact Form

Self-hosted n8n iframe — same shared form ID as the rest of the network: `https://auto.juxtarank.com/form/17d8ddcd-4860-4dde-bd4a-2de0adb518e2`. iframe min-height 1200px.

## Cal.com Booking

Same antek-automation/30min embed as rest of the network.

## Retell Widget

v2 widget in `<head>` with shared public key + agent ID. `data-dynamic` is `{"site": "law-firms", "domain": "aireceptionistforlawfirms.co.uk"}`. `#retell-widget-root` is pinned bottom-right via `!important` CSS override.

## Demo

Real legal-intake demo: **+44 23 8256 0271** (personal-injury intake configuration on Retell). Surfaced in hero CTA, demo section, case-study strip and FAQ. The Bolt chat-iframe modal is inherited from the template — TODO flag in markup for Andy to swap for a legal-specific chat demo when available.

## SEO Content Rules

- British English throughout (specialise, organised, colour, behaviour).
- Pricing stays vague — "book a call for a quote". No specific figures.
- "30+ years" is always attributed to **Andy Norman**, not to the company.
- Keep buyer terms in visible H2/H3: "AI receptionist for law firms", "legal AI receptionist", "lawyer answering service", "law firm answering service", "legal receptionist service", "law firm virtual receptionist", "ai voice agent for law firms", "legal client intake".

## .htaccess

Forces HTTPS, 301s `/index.html` → `/`, sets security headers (HSTS, X-Content-Type-Options, X-Frame-Options SAMEORIGIN, Referrer-Policy, Permissions-Policy with microphone for boltelectrical.uk iframe).

## Internal Linking

- Footer: Antek Automation parent + aivoiceagentreceptionist.co.uk (hub) + aiforelectricians.co.uk (sister vertical).
- DECISION pending for Andy: whether to cross-link calldella.com (US legal-intake product). Default: left OUT — different market, no SEO conflict, but only link if you want the association.

## Deployment

Static — push to any host. GitHub: `github.com/Nipstar/a--voice-law-uk`, branch `main`.
