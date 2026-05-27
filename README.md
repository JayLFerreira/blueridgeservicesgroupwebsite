# Handoff: Blue Ridge Services Group — Marketing Landing Page

## Overview

A single-page, professional marketing site for **Blue Ridge Services Group LLC**, an intentionally industry-agnostic operational services company that pursues federal, state, municipal, and commercial service contracts.

The site communicates: *trustworthy, operational, stable, clean, government-contractor friendly, understated*. It deliberately avoids startup aesthetics, AI/crypto buzzwords, flashy motion, military/tactical clichés, and stock-photo overload. Wording across services and capabilities is kept intentionally broad to preserve SAM.gov flexibility — it must not appear to be a janitorial / landscaping / tech / construction / cybersecurity company.

The site has the following sections, in order: **Header → Hero → Trust Strip → Services → Capabilities (incl. stats) → About → Contact → Footer.**

## About the Design Files

The files in this bundle are **design references created in HTML** — a prototype showing intended look, structure, copy, and behavior. They are **not production code to copy directly**.

Your task is to **recreate this design in the target codebase's existing environment** (React / Next.js / Vue / Astro / Rails ERB / WordPress / native, etc.) using its established patterns, component library, and conventions. If no environment exists yet for this project, pick the most appropriate framework — for a static marketing site like this, **Next.js (App Router) with Tailwind CSS** or **Astro + Tailwind** are both excellent fits.

Treat the HTML as a spec, not as the implementation. Reach for the host project's existing primitives (Button, Card, Container, Section, Form fields, etc.) before introducing new ones.

## Fidelity

**High-fidelity (hifi).** The mock contains final colors, typography, spacing, copy, hover/focus states, and interactions. Recreate the UI as close to pixel-perfect as the target codebase's primitives allow.

Where the host codebase already has a design system, use its tokens — but match the *visual outcome* shown here (navy-dominant, restrained, government-contractor tone). If a token doesn't exist (e.g., the steel-blue accent), add it.

## Screens / Views

There is one screen — a single-page site — with the following sections.

### 0. Document chrome

- **Title:** `Blue Ridge Services Group — Reliable Operational Services`
- **Meta description:** `Blue Ridge Services Group delivers dependable service solutions supporting government agencies, municipalities, commercial organizations, and infrastructure operations.`
- **Favicon + apple-touch-icon:** `assets/blue-ridge-logo.png`
- **Fonts:** Google Fonts — `Schibsted Grotesk` (400, 500, 600, 700, 800) for all UI, plus `Newsreader` (italic 400, 500) for accent italics only.

### 1. Header (sticky)

- **Container:** sticky top, full-width, `z-index: 50`. Background `rgba(6,19,39,0.92)` with `backdrop-filter: saturate(1.2) blur(12px)`. Bottom border `1px solid rgba(255,255,255,0.12)`.
- **Inner:** max-width `1240px`, horizontal padding `clamp(20px, 4vw, 56px)`, height `72px`, flex row, `space-between` aligned.
- **Brand (left):** 36×36px circular logo + two-line wordmark.
  - Line 1: "Blue Ridge" — Schibsted Grotesk 700, 14px, white, letter-spacing 0.01em.
  - Line 2: "SERVICES GROUP" — Schibsted Grotesk, 10.5px, uppercase, letter-spacing 0.22em, color `#dee9f4` (steel-200).
- **Primary nav (center-right):** flex row, gap 36px. Items: `Services`, `Capabilities`, `About`, `Contact`. 14px / weight 500 / `rgba(255,255,255,0.78)` → white on hover. Animated underline (1px steel-500, scaleX 0→1, 250ms ease).
- **Header CTA (right):** white pill, 38px tall, 16px horizontal padding, 4px radius, font 13px/600 navy-800. Label: "Request a Capabilities Brief" + right-arrow icon. Hover background `#dee9f4`. `white-space: nowrap`.
- **Responsive:** below 1000px → primary nav hides, hamburger toggle appears, CTA label swaps to "Contact".

### 2. Hero

- **Background:** layered radial gradients (steel-blue glows at top-right and bottom-left, low alpha) over a navy linear gradient (`#061327 → #0a1c3a`). Overlaid 64×64px white grid pattern at 3.5% alpha, radially masked so it fades at the edges. Subtle, never dominant.
- **Layout:** two-column grid, `1.15fr / 1fr`, gap `clamp(40px, 6vw, 96px)`, vertical padding `clamp(64px, 9vw, 120px)` top, `clamp(80px, 10vw, 140px)` bottom.
- **Left column:**
  - **Eyebrow:** "EST. — Operational Service Solutions", 12px/600, uppercase, letter-spacing 0.16em, color `#6ea4df` (steel-400), preceded by a 28×1px rule.
  - **H1:** `clamp(40px, 5.4vw, 68px)`, line-height 1.04, weight 600, letter-spacing -0.025em, white. Copy: **"Reliable Operational Services Across Public & Private Sectors"**. The phrase "Public & Private" is wrapped in `<em>` styled with Newsreader italic 500 in steel-400.
  - **Lead paragraph:** max-width 52ch, font `clamp(16px, 1.25vw, 18px)`, color `rgba(255,255,255,0.74)`, line-height 1.6. Copy: *"Blue Ridge Services Group delivers dependable service solutions supporting government agencies, municipalities, commercial organizations, and infrastructure operations — built on responsiveness, accountability, and consistent execution."*
  - **CTA row** (36px top margin, 12px gap, wraps on small screens):
    - **Primary:** `Contact Us` → anchors `#contact`. Background steel-500 `#4a8fd9`, white text, 50px tall, 22px horizontal padding, 4px radius, 14.5px/600. Hover → steel-400. Right-arrow icon translates 3px on hover.
    - **Ghost:** `Capabilities` → anchors `#capabilities`. Transparent fill, white text, inset shadow `0 0 0 1px rgba(255,255,255,0.28)`. Hover bg `rgba(255,255,255,0.06)`, ring brightens to `0.6`.
  - **Email pill** (36px top margin): rounded-full, `rgba(255,255,255,0.06)` background, `1px solid rgba(255,255,255,0.12)` border, 10/10/10/14px padding. Contains a 28px circular steel-500 dot with a mail glyph, then `contracts@BlueRidgeServicesGroup.com` as a `mailto:` link. Hover lifts background to `0.10`.
- **Right column — logo medallion:**
  - Outer circular area, `min(440px, 100%)`, square aspect. Layered:
    - Radial fill: `radial-gradient(circle at 50% 38%, rgba(74,143,217,0.18) 0%, transparent 55%)` + a faint conic-gradient sweep.
    - Two concentric thin rings (inset 0 and inset -22px) at `rgba(255,255,255,0.08)` / `0.05`.
    - One dashed outer ring (inset -56px) at `rgba(255,255,255,0.06)`, animated `spin 60s linear infinite`. Subtle, easily missed — that's the point.
  - **Centered logo:** the BR logo PNG at 78% × 78%, `object-fit: contain`, `border-radius: 50%`, deep drop shadow `0 30px 80px -20px rgba(0,0,0,0.6)`.
  - **Status pill below logo** (absolute, `bottom: -28px`, centered): navy-700 `#0e2547` background, `1px solid rgba(255,255,255,0.10)`, pill-shaped, 12.5px text. Contents: a green pulse dot (`#6FE3A4`, 8px, pulsing box-shadow keyframe), "Accepting RFP & RFQ Inquiries", thin vertical separator, "SAM.gov Ready".

### 3. Trust strip (below hero, same dark section)

- Background `#061327` (navy-900), top border `rgba(255,255,255,0.12)`. Vertical padding 22px.
- Left: small uppercase label "OPERATING POSTURE" (11.5px, letter-spacing 0.22em, color steel-200).
- Right: flex row, gap 36px, wrap. Five badges, each: bold white word + muted descriptor.
  - **Federal** Contracting · **State & Local** Government · **Municipal** Services · **Commercial** Enterprise · **Infrastructure** Operations.
- Bold portion: white / 600. Descriptor: `rgba(255,255,255,0.62)`, 13px / 500.

### 4. Services section (`#services`)

- Background `--paper` `#fbfaf7`. Section vertical padding `clamp(80px, 9vw, 132px)`.
- **Section head** (two-column 1fr / 1.4fr, gap 48px, bottom-aligned, 56px bottom margin):
  - Eyebrow `SERVICES` (steel-500). Heading "A broad service portfolio, delivered with discipline." (`clamp(32px, 3.4vw, 48px)`, line-height 1.08, max-width 18ch).
  - Subhead paragraph (ink-500 `#5b6675`, 16.5px, max-width 56ch): *"We support recurring operations and project-based engagements across a wide range of environments. Engagements are scoped to fit the contract — from single-site support to coordinated, multi-location delivery."*
- **Grid:** 3 columns desktop / 2 tablet / 1 mobile. No gap — instead, every cell has a `1px solid #e6e3dc` right + bottom border, plus the grid itself has a top + left border, producing a continuous hairline lattice.
- **Card** (each): 36px top / 32px left+right / 40px bottom padding. Background paper → white on hover (250ms ease).
  - Numbered label top: "01 / Operations", "02 / Operations", … "06 / Operations" — 11.5px, letter-spacing 0.2em, color ink-400 `#8390a0`, tabular numerals. 28px bottom margin.
  - Icon tile: 44×44, 6px radius, background navy-800, color steel-400 (icon stroke). On card hover → background steel-500, color white. 24px bottom margin.
  - Title (h3): 22px / 600, letter-spacing -0.012em, ink-900. 14px bottom margin.
  - Body: 15px, ink-500, line-height 1.6.
  - Arrow chip top-right (28×28 circle, hidden by default, fades + slides in on card hover, steel-500). Decorative — cards are not links in this prototype, but **should be linked to a real services page / anchor** in production.
- **Six cards (title + copy):**
  1. **Facilities Support** — *"Day-to-day operational support for buildings, sites, and facility-wide programs across distributed portfolios."*
  2. **Administrative Services** — *"Back-office, records, scheduling, and coordination support that keeps programs and contracts running cleanly."*
  3. **Site Operations** — *"On-site teams supporting day-to-day execution, compliance routines, and continuity for active operational environments."*
  4. **Logistics Coordination** — *"Movement, staging, and resource coordination across schedules, locations, and contract milestones."*
  5. **Field Services** — *"Mobile and dispatched teams supporting recurring or scheduled work at distributed client locations."*
  6. **Vendor & Subcontractor Management** — *"Sourcing, oversight, and performance management of partner organizations across a delivery network."*

### 5. Capabilities section (`#capabilities`, dark)

- Background navy-900 `#061327`, white text. Same section padding rhythm as Services.
- Decorative radial glows at top-right and bottom-left (steel-blue, 14% / 10% alpha) — `pointer-events: none`.
- **Section head:** eyebrow `CAPABILITIES` (steel-400 on dark). Heading: "Built to operate where reliability is the contract." Subhead: *"Our capabilities are structured to flex across contract size, sector, and geography — supporting both standing programs and short-cycle, project-based engagements."*
- **Cap grid:** 3 columns desktop / 2 tablet / 1 mobile. Achieved with `gap: 1px` over a `rgba(255,255,255,0.08)` background — produces hairline dividers. Outer 1px border at same alpha.
- **Cap cell** (each): navy-900 base, navy-800 on hover. 32/28/36px padding. Contains:
  - Index — `i.` `ii.` `iii.` `iv.` `v.` `vi.` — Newsreader italic 500, 28px, steel-400, line-height 1.
  - Title (h4): 18px / 600 white.
  - Body: 14.5px, `rgba(255,255,255,0.66)`, line-height 1.6.
- **Six capability items:**
  1. **Operational Coordination** — *"Standing programs, escalation paths, and execution rhythms that hold up under audit and inspection."*
  2. **Project Support** — *"Bounded engagements with defined scope, schedule, and reporting — delivered to the agreed milestones."*
  3. **Service Delivery** — *"Repeatable service models tuned to the client's environment, with clear performance reporting."*
  4. **Multi-Vendor Management** — *"Coordinated oversight of subcontractors and partners so the prime relationship stays accountable."*
  5. **Scalable Support Services** — *"Capacity that scales up for surge work and down for steady-state operations without losing continuity."*
  6. **Government & Commercial** — *"Comfortable across federal, state, municipal, and commercial environments — and the documentation each requires."*
- **Stats row** (72px top margin, 4 columns desktop / 2 tablet / 1 mobile):
  - 32px top padding per stat, `1px solid rgba(255,255,255,0.10)` top border on the row, vertical dividers between cells.
  - Stat key: `clamp(36px, 4vw, 52px)`, 600, white, letter-spacing -0.03em, tabular numerals. Italic portions use Newsreader 500 in steel-400.
  - Stat value: 13.5px, `rgba(255,255,255,0.65)`, 10px top margin.
  - Four entries: **Multi-*sector*** / Public & private engagements · **24*/* 7** / Operational availability · **SAM*.gov*** / Registration-ready posture · **Nationwide** / Service delivery footprint.

### 6. About section (`#about`)

- Background cream `#f5f2ec`. Section padding rhythm as above.
- **Layout:** two columns `1fr / 1.2fr`, gap `clamp(40px, 6vw, 96px)`, top-aligned.
- **Left:** eyebrow `ABOUT`. Heading `clamp(34px, 3.6vw, 52px)`, line-height 1.06, letter-spacing -0.024em. Copy: "Quietly *operational.* Consistently dependable." — the word "operational." in Newsreader italic 500 steel-500.
- **Right:** 14px top padding to optically align with heading baseline.
  - **Kicker quote** (Newsreader italic 22px, navy-800, line-height 1.45, 18px left padding, 2px steel-500 left border): *"Blue Ridge Services Group provides operational and support services for public and private sector organizations with a focus on professionalism, responsiveness, and reliable execution."*
  - **Body paragraph 1:** *"We are organized around the work — not the marketing. Our teams are structured to understand the requirements of the contract, mobilize quickly, and deliver against documented commitments. We measure ourselves on continuity, follow-through, and the quality of the next conversation we have with our clients."*
  - **Body paragraph 2:** *"Our intentionally broad portfolio lets us serve a wide range of agencies and organizations — from facility-level support to coordinated, multi-vendor service delivery across distributed sites."*
  - **Sign-off** (28px top margin, flex row, 14px gap): 44px circular navy-800 seal showing "BR" in steel-400 (11px / 700 / letter-spacing 0.1em) + two-line caption: bold "Blue Ridge Services Group LLC" (ink-900 / 600 / 14px) above "Operational service solutions · Public & private sector" (ink-500 / 13.5px).

### 7. Contact section (`#contact`)

- Background paper. Two columns `1fr / 1.1fr`, gap `clamp(40px, 6vw, 88px)`, top-aligned.
- **Left — contact info:**
  - Eyebrow `CONTACT`. Heading "Start a conversation about your requirement." Subhead: *"Whether you're scoping a contract, preparing an RFP, or evaluating a new vendor relationship — we'd like to hear from you."*
  - **Contact card** (36px top margin, navy-900 background, white text, 4px radius, 28px padding). Three rows, divided by `1px solid rgba(255,255,255,0.10)`:
    1. Mail icon (36px tile, `rgba(255,255,255,0.06)`, steel-400 stroke) — "CONTRACTS & INQUIRIES" label + mailto link to `contracts@BlueRidgeServicesGroup.com` (hover → steel-400).
    2. Map-pin icon — "OPERATING REGION" / "Nationwide service delivery".
    3. Clock icon — "RESPONSE WINDOW" / "Within one business day".
- **Right — lead form (`<form id="leadForm" novalidate>`):**
  - White background, `1px solid #e6e3dc`, 4px radius, padding `clamp(28px, 3vw, 40px)`, soft shadow.
  - Underline-style fields (no boxes): label is 12px / 600 / uppercase / letter-spacing 0.12em / ink-500. Input is 15px ink-900 on transparent, padding 12px 0, bottom border `1px solid #e6e3dc`, focus border navy-800.
  - **Fields:**
    - Row 1 (two columns on desktop, single column ≤620px): `Name` (required), `Organization` (optional).
    - `Email` (required, type=email).
    - `Message` (required, `<textarea>`, rows=5, resize: vertical).
  - **Form footer:** flex row, wraps. Helper text *"Submissions are routed directly to our contracts inbox. We respond within one business day."* on the left; submit button on the right.
  - **Submit button:** navy-800 background, white, 50px tall, "Send Message" + right-arrow icon. Hover → navy-700.
  - **Success state:** on valid submit, button label swaps to "Sent" and a soft green confirmation panel appears below the footer: background `#eaf4ec`, color `#1e5a32`, `1px solid #c8e3cf`, 14px text. *"Thank you — your message has been received. A member of our team will follow up shortly at the email you provided."* After 4.2s, the form resets and the button label restores.

### 8. Footer

- Background navy-900. 64px top / 32px bottom padding. Top border `rgba(255,255,255,0.06)`.
- **Top row** (3 columns 1.4fr / 1fr / 1fr, gap 40px, bottom border 1px white-08, 40px bottom padding):
  - **Brand block:** 56×56px logo + two-line wordmark ("Blue Ridge Services Group LLC" / "OPERATIONAL SERVICE SOLUTIONS"). Below, 18px top margin: tag paragraph (14px, `rgba(255,255,255,0.55)`, max-width 38ch): *"Dependable service solutions for government agencies, municipalities, commercial organizations, and infrastructure operations."*
  - **Navigate column:** h5 "NAVIGATE" (11px / 600 / uppercase / letter-spacing 0.2em / steel-200) + links: Services, Capabilities, About, Contact. Links are 14px, `rgba(255,255,255,0.7)`, 6px vertical padding, hover white.
  - **Reach Us column:** h5 "REACH US" + links: `mailto:contracts@BlueRidgeServicesGroup.com`, "Submit an Inquiry" (#contact), "Request Capabilities Brief" (#capabilities).
- **Bottom row** (28px top padding, flex row, wraps, 12.5px / `rgba(255,255,255,0.45)`):
  - Left: `© {currentYear} Blue Ridge Services Group LLC. All Rights Reserved.` (year is set client-side).
  - Right (monospace): `NAICS` Multi-Sector · `UEI` Available on Request · `SAM.gov` Ready. Bold portions in `rgba(255,255,255,0.7)`.

## Interactions & Behavior

- **Smooth scroll** on `<html>` (`scroll-behavior: smooth`). All in-page nav uses `#anchor` hrefs.
- **Sticky translucent header** with `backdrop-filter`.
- **Nav underline:** 1px steel-500, `transform-origin: left`, `scaleX(0) → scaleX(1)`, 250ms ease on hover.
- **Service card hover:** background paper → white (250ms); icon tile fills steel-500 with white glyph; arrow chip fades in and slides from `translate(-6px, 6px)` to `0,0`.
- **Capability cell hover:** background navy-900 → navy-800 (250ms).
- **CTA buttons:** right-arrow icon translates +3px on hover (150ms ease).
- **Email pill / contact card / footer links:** background or color brightening on hover (200ms ease).
- **Reveal on scroll:** `.reveal` elements (each section head, services grid, cap grid, stats, about left/right, contact info, form) start at opacity 0 / translateY 14px. An `IntersectionObserver` with `threshold: 0.12` adds `.in` (opacity 1 / translate 0) and unobserves. 700ms ease transition.
- **Hero medallion ring:** dashed outer ring spins continuously, `60s linear infinite`. Background pulse dot uses a 2s `box-shadow` keyframe (`pulse`).
- **Form validation** (`leadForm`):
  - On submit (preventDefault), validate:
    - Name: `>1` character after trim.
    - Email: regex `^[^\s@]+@[^\s@]+\.[^\s@]{2,}$`.
    - Message: `>4` characters after trim.
  - Invalid fields get `.invalid` on the parent `.field`, which:
    - Turns the field's bottom border to error red `#c5462e`.
    - Shows an inline 12px error message (display: block).
  - Typing into a field clears its `.invalid` state.
  - On success: success panel slides in, button text → "Sent", 4.2s later form resets, panel hides, button label restores.
  - Production note: replace the client-side "success" simulation with a real submission to the contracts inbox (server route, Formspree, Resend, etc.). Add a honeypot / Cloudflare Turnstile to deter spam.
- **Responsive breakpoints:**
  - **≤ 1000px:** primary nav hides → hamburger toggle shows; header CTA label swaps to "Contact"; hero collapses to single column with medallion above text; section heads stack; services grid → 2 col; cap grid → 2 col; stats → 2×2 (vertical divider on first col only); about and contact stack to single column; footer top row → 2 columns. The hamburger in the prototype simply scrolls to `#services` — **wire this to a real mobile menu drawer / overlay** in production.
  - **≤ 620px:** services / cap grid / stats → single column; form row → single column; footer top row → single column; trust strip badges left-align.
- **Keyboard / a11y:**
  - All inputs have associated `<label>` (`for`/`id`). Required state via `required` attr + inline error text.
  - Brand link has `aria-label`. Decorative SVGs do not need labels; the spinning ring uses `aria-hidden="true"`.
  - Nav has `aria-label="Primary"`.
  - In production, ensure interactive elements have a visible focus ring that meets WCAG AA contrast — the prototype relies on browser defaults. Recommend a 2px steel-500 outline with 2px offset.
  - Honor `prefers-reduced-motion` — disable the medallion ring spin, pulse animation, and reveal transitions when set. (Not yet in the prototype — please add.)

## State Management

Almost all of the page is static markup. The only stateful surfaces are:

- **Lead form** — local component state:
  - Field values (name, organization, email, message)
  - Per-field `invalid` boolean
  - Submission status: `idle | submitting | success | error`
- **Header mobile menu** — `isOpen` boolean (the prototype stubs this; real impl needs a drawer/sheet).
- **Theme is single-mode** (light document with dark hero/capabilities/footer sections) — no dark-mode toggle.

No data fetching is required to render the page itself. The form submit is the only network call.

## Design Tokens

### Colors

| Token | Hex | Usage |
|---|---|---|
| `--navy-900` | `#061327` | Hero deepest, capabilities bg, footer bg, contact card bg |
| `--navy-800` | `#0a1c3a` | Hero gradient end, brand seal, service icon tile, button-dark |
| `--navy-700` | `#0e2547` | Hero status pill bg, capability cell hover |
| `--navy-600` | `#15315a` | (reserved) |
| `--steel-500` | `#4a8fd9` | Primary CTA, accent rule, eyebrow on light, link hover |
| `--steel-400` | `#6ea4df` | Italic accents, icon stroke on dark, eyebrow on dark |
| `--steel-200` | `#b8cfe5` | Brand subtitle, footer column headers |
| `--steel-100` | `#dee9f4` | Header CTA hover |
| `--cream` | `#f5f2ec` | About section bg |
| `--paper` | `#fbfaf7` | Body / services / contact bg |
| `--white` | `#ffffff` | Surface for cards, white text on dark |
| `--ink-900` | `#0c1320` | Headings on light |
| `--ink-700` | `#2a3344` | Body copy on light |
| `--ink-500` | `#5b6675` | Muted body |
| `--ink-400` | `#8390a0` | Tertiary labels, numbers |
| `--rule` | `#e6e3dc` | Hairline borders on light |
| `--rule-dark` | `rgba(255,255,255,0.12)` | Hairline borders on dark |
| Error | `#c5462e` | Form invalid border + text |
| Success bg / fg / border | `#eaf4ec` / `#1e5a32` / `#c8e3cf` | Form success panel |
| Status pulse | `#6FE3A4` | Hero status dot |

### Typography

- **Display / UI:** `Schibsted Grotesk`, fallback `"Helvetica Neue", Helvetica, sans-serif`. Weights used: 500, 600, 700.
- **Accent italic:** `Newsreader`, italic, weights 400 / 500. Used for: hero H1 emphasis, capability index numerals, stats italic fragments, about heading emphasis, kicker quote.
- **Monospace** (footer codes): `ui-monospace, "JetBrains Mono", Menlo, monospace`.
- **Type scale (fluid):**
  - H1 hero: `clamp(40px, 5.4vw, 68px)` / line-height 1.04 / -0.025em
  - Section H2: `clamp(32px, 3.4vw, 48px)` (services / contact) and `clamp(34px, 3.6vw, 52px)` (about) / line-height 1.06–1.08 / -0.022 to -0.024em
  - H3 (service title): 22px / 600 / -0.012em
  - H4 (capability title): 18px / 600 / -0.005em
  - Body (hero lead): `clamp(16px, 1.25vw, 18px)` / 1.6
  - Body (sections): 16.5px / 1.6
  - Small body (cards): 14.5–15px / 1.6
  - Eyebrows / micro-labels: 11–12px / 600 / uppercase / 0.12–0.22em letter-spacing
  - Stats key: `clamp(36px, 4vw, 52px)` / 600 / -0.03em

### Spacing

- Container max-width: **1240px**.
- Container horizontal padding: `clamp(20px, 4vw, 56px)`.
- Section vertical padding: `clamp(80px, 9vw, 132px)`.
- Hero vertical padding: `clamp(64px, 9vw, 120px)` top / `clamp(80px, 10vw, 140px)` bottom.
- Section head bottom margin: 56px.
- Card internal padding: 28–40px (varies per surface).
- CTA button height: 50px (hero), 38px (header).
- Form field vertical rhythm: 18px between fields, 12px input padding.

### Radii

- Buttons / cards / contact card / form: **4px** (`--radius`). Deliberately small — corporate, not friendly.
- Pills (status, email, trust badges): `999px`.
- Logo medallion + brand seal + brand image: `50%`.
- Service icon tile: `6px`.

### Shadows

- Soft surface: `0 1px 2px rgba(8,23,46,0.04), 0 8px 24px rgba(8,23,46,0.06)`.
- Card: `0 1px 0 rgba(8,23,46,0.04), 0 1px 2px rgba(8,23,46,0.05)`.
- Hero medallion logo: `0 30px 80px -20px rgba(0,0,0,0.6), 0 0 0 1px rgba(255,255,255,0.06)`.

### Motion

- Default ease: `cubic-bezier(.2,.7,.2,1)` (variable `--ease`).
- Hover transitions: 150–250ms.
- Reveal-on-scroll: 700ms.
- Medallion ring spin: `60s linear infinite`.
- Pulse: 2s on the easing curve, infinite.

## Assets

- **`assets/blue-ridge-logo.png`** — provided by the client. The Blue Ridge Services Group seal (navy circular badge with white mountains, "BLUE RIDGE" with the word "RIDGE" in steel-blue, and "SERVICES GROUP" beneath). Used in: header (36px), hero medallion (78% of 440px), footer (56px), favicon, apple-touch-icon. Always rendered as a circle. **Do not modify or recolor.** Recommend exporting an SVG version if available — for crispness at small (favicon) and large (medallion) sizes alike.
- **All icons are inline SVGs** drawn in the HTML — there is no icon library dependency. In production, swap these for the host project's icon set (Lucide / Phosphor / Heroicons / etc.) using equivalents:
  - Facilities Support → building / home-with-roof
  - Administrative Services → file-text / document
  - Site Operations → factory / construction-site
  - Logistics Coordination → truck
  - Field Services → globe / compass
  - Vendor & Subcontractor Management → users / users-round
  - Header / button arrows → arrow-right
  - Contact card → mail, map-pin, clock
- **No photography is used.** The brief explicitly avoids stock-photo overload. If photography is added later, prefer real operational scenes (sites, control rooms, field teams) over stylized stock — and never use military / tactical imagery.

## Files in this bundle

- `Blue Ridge Services Group.html` — the design reference. Single self-contained HTML file with inline `<style>` and inline `<script>`. All copy, color values, motion timing, and form behavior are present here.
- `assets/blue-ridge-logo.png` — the client logo.
- `README.md` — this document.

## Implementation notes for the developer

- **Componentization** — A reasonable React/Vue/Astro split:
  - `<SiteHeader />`, `<SiteFooter />`
  - `<Hero />` with `<Medallion />` subcomponent
  - `<TrustStrip />`
  - `<SectionHead eyebrow title subhead />` (reused 4×)
  - `<ServiceCard num icon title body />` (mapped from a data array)
  - `<CapabilityCard index title body />` (mapped from a data array)
  - `<StatGroup />`
  - `<About />`
  - `<ContactSection />` containing `<ContactInfoCard />` and `<LeadForm />`
- **Content as data** — Move all service / capability / stat copy into a typed data file (`content.ts`) so it's easy to edit without touching JSX.
- **Form submission** — Wire to a real backend. Suggested patterns:
  - Next.js: server action or route handler that posts to Resend / SendGrid, targeting `contracts@BlueRidgeServicesGroup.com`.
  - Add Cloudflare Turnstile or hCaptcha. Honeypot field is a cheap baseline.
  - Server-side validate name (1+), email (RFC-ish regex or a library), message (5+). Return 400 with field-level errors to mirror the client UX.
- **SEO** — Add Open Graph + Twitter tags (title, description, `og:image` using the logo on a navy background), JSON-LD `Organization` schema with `name`, `email`, `url`, `logo`. Sitemap + robots.txt.
- **Accessibility additions to make in production:**
  - Visible focus ring (2px steel-500, 2px offset) on all interactive elements.
  - `prefers-reduced-motion` respected — kill the medallion spin, pulse, and reveal transitions.
  - Mobile menu must be a real keyboard-trapped dialog/sheet, not a scroll-to anchor.
  - Color contrast spot-check — most pairings already exceed AA, but verify `rgba(255,255,255,0.55)` on navy-900 in the footer tag copy (it passes AA at body size but is close).
- **Performance:**
  - Subset Schibsted Grotesk + Newsreader to the weights actually used (listed above) and self-host with `font-display: swap`.
  - The logo PNG is large — recommend serving a properly sized version per usage (`assets/blue-ridge-logo@36.png`, `@56.png`, `@440.png`) or an SVG.
- **Tone discipline** — When extending the site (additional pages, blog posts, case studies), preserve the deliberately broad language. Resist temptation to lean into any single vertical (especially janitorial, landscaping, tech, construction, cybersecurity) — that constraint exists to keep SAM.gov classifications flexible.
