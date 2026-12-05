# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
- Visitors to mythcorp.org arriving from a link Weibao shares (a LinkedIn banner and OG share card exist). The site does not say who they are. [inferred]
- Readers of the one open paper, "AI cybercrime" (`/wc/papers/ai-cybercrime`).
- Weibao as builder and learner: the site is "also the notebook" and doubles as a portfolio.
- [open] Intended evaluator: recruiters, graduate programs, AI-safety or security peers, or all of them?

## Product Purpose
A personal site by Will (Weibao) Chen, an undergrad in CS focused on AI safety and cybersecurity. "Half portfolio, half art installation", and a place to learn modern web tech (Next.js, three.js, Cloudflare Workers). It also hosts long-form writing that fits nowhere else.
Stated success: not looking like every other personal site. [open] Any goal beyond that, such as being contacted or cited?

## Positioning
Not a portfolio template. Visitors land in a "holding installation": a live system whose readout reports real values (Chicago time, the sun's actual position, the visitor's own movement). The site shows how it is built, with interactive walkthroughs and a canvas bench that run the real components. Papers are revised in public with a dated amendments log.

## Operating Context
- Public today: only `/`, the AI cybercrime paper, and the legacy upload and delete links (`/a/<id>`, `/d/<token>`, `/api/*`). Everything else is behind a site lock (`src/siteLock.ts`); lifting it is Weibao's decision.
- Locked but built: a 3D simulation lab (`/experience`), `/wc/learn` walkthroughs, `/wc/lab/canvas`, the `/og` back room of intentionally unfinished sketches (draft banners, soft-hidden from search), `/about`, `/wc/about`, and a contact stub with no form.
- Dev flow: `NEXT_PUBLIC_SITE_UNLOCK=1 npm run dev` shows the full site; `npm run check` is the commit gate; nothing goes straight to `main`; Cloudflare Workers deploys need Weibao's yes (currently blocked by an OpenNext/Next 16 choice).

## Capabilities and Constraints
- Next.js 15, React 19, Cloudflare Workers via OpenNext. Four themes (cyberpunk, luxury, paper, plain); plain is the holding mode.
- Privacy: `/api/sky` returns only a rounded sun position and timezone and never returns or logs coordinates. The hidden-behaviour ledger stays in the visitor's browser.
- Image uploads are closed (HTTP 410); existing image and delete links still work.
- Known gaps: `/og/orbit` breaks on phones, the 3D lab has no low-power mode, mobile not checked on a real phone.
- Some canvas effects need a Chrome origin trial that only covers mythcorp.org.
- Third-party assets need a known license before use (`docs/HOLD_MODEL_ONBOARDING.md`). Canvas effects come from Canvas UI (MIT + Commons Clause); Geist Mono is OFL; `/fmhy` is a snapshot of fmhy/edit.
- Open product decisions (STATUS.md): how projects appear on the site, which OOPS media is public-safe, whether and when the lock opens, whether the fourth-theme flagship is still wanted. Projects are shown directly, without company role-play.

## Brand Commitments
- Name: MYTHCORP. A personal site presented as a cinematic megacorp: deadpan surface, human underneath. About-page line: "The fiction is corporate. The work is personal."
- Copy is whimsical and warm, never snarky. No em dashes anywhere (hard repo rule).
- Visual rules live in DESIGN.md and are not repeated here.

## Evidence on Hand
- One published paper with a source list (`paperSources.ts`), evidence timeline, forecast models and dated amendments log.
- A shared OG card, a 1584 x 396 LinkedIn banner export, an installation screenshot (`docs/assets/installation.png`) and audits in `docs/`.
- Not on hand, do not fabricate: testimonials, client logos, pricing, usage metrics, visitor counts, a working contact form.

## Product Principles
1. Show the work and how it is built, and let the visitor interact; walkthroughs run the real components.
2. Real data over decoration: readouts report measured values.
3. Honest status: unfinished work is labelled a sketch; paper claims are revised openly with dates.
4. Respect visitor privacy: no location returned or logged; local state stays local.
5. Locked is the default: nothing opens to the public without Weibao's explicit decision. [inferred from STATUS.md]

## Accessibility & Inclusion
- Animations honor `prefers-reduced-motion`. The paper offers keyboard and tap access to glossary terms. A list view is the fallback for the orbit sketch.
- [open] Target standard such as WCAG AA? STATUS.md lists accessibility passes as upcoming.
