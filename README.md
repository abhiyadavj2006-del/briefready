# CodeAstra India 2026 — Round 2 Submission Pack (BriefReady)

Team: **abhiyadavj2006** (solo — Abhi Yadav, leader)
GOEL Institute of Technology and Management, Lucknow

## Working project link

https://abhiyadavj2006-del.github.io/briefready/

## Source-code repository link

https://github.com/abhiyadavj2006-del/briefready

## What BriefReady is

Paste a vague client project request (a WhatsApp message, an email, a note)
and BriefReady turns it into a clear draft brief: confirmed requirements
separated from unclear wording and missing decisions, the original request
quoted as evidence, a deliverables checklist, and prioritised questions to
send the client. The user can edit the brief and copy it (WhatsApp or email
format). It is a review tool, not a mind-reader — it never silently fills gaps.

## Completed features

1. Paste a request (or try one of 3 sample requests, incl. the R1 plan's
   bakery example and "Build a modern website quickly.").
2. Confirmed / Unclear / Missing grouping, with a readiness score.
3. Evidence-locked highlighting — tap any Confirmed or Unclear item and its
   exact words light up in the original request.
4. Editable draft brief (Goal, Deliverables, Features, Constraints, …);
   anything unresolved stays "To be confirmed".
5. Tickable deliverables checklist built from confirmed items only.
6. Prioritised client questions (Blocking / Important / Nice-to-have) with
   labelled suggested defaults.
7. Assumed / Suggested defaults — clearly labelled suggestions that never
   enter the checklist until the client confirms them.
8. Contradiction check (e.g. "ready ASAP" vs "no rush" is flagged).
9. Copy brief / checklist / questions (WhatsApp and email formats).
10. Vague-term detection (~20 words: modern, quickly, ASAP, flexible, …)
    with a plain explanation of why each is unclear.
11. Feature detection: online orders, payment, contact form, gallery, login,
    blog, booking, chat, map, search, admin, dashboard, portfolio,
    testimonials; quantity / date / money / content detection.
12. Works entirely in the browser — no server, no login, no tracking,
    nothing uploaded. Verified: no console errors, no overflow at 360px.

## Technology / implementation details

- Single self-contained `index.html` — vanilla HTML, CSS and JavaScript.
  No build step, no framework, no backend, no database.
- Rule-based engine (no AI model, no LLM): fixed plain rules extract
  deliverables, dates, quantities, money, responsibilities and vague words.
- Verifier: every "Confirmed" item must match a verbatim quote in the
  pasted text — no matching quote, no Confirmed label. Any quote containing
  a vague word is downgraded to Unclear.
- Data: no external data. All analysis runs client-side.

## Changes made to the original (Round 1) plan

1. **Stack changed: Next.js + TypeScript + Vercel → vanilla HTML/CSS/JS.**
   The engine logic is identical; a single self-contained file is easier
   for the author to maintain, demo and debug, and needs no build or
   hosting setup.
2. **LLM assist omitted.** The plan kept an optional LLM as a helper with a
   deterministic TypeScript verifier as gatekeeper. The rule-based core
   plus the quote verifier does the job on its own, honestly and
   deterministically — so the product ships rule-based only, with no AI
   claim.
3. **Samples:** the plan's two worked examples are built in as one-click
   samples, plus a third (bakery + online orders) to show feature
   detection.
4. **Copy modes added:** WhatsApp and email formats for the brief and
   questions (the plan only listed plain copy).

## Three major improvements planned for Round 3

1. **Domain presets** — web, mobile app, design and content presets that
   adjust which features, deliverables and questions the engine looks for,
   so a mobile-app request is not judged by website questions.
2. **Client-reply re-import** — paste the client's answers to the generated
   questions and BriefReady converts each answered question into a
   Confirmed item, updates the brief and raises the readiness score.
3. **Hinglish / Hindi input** — detect and handle Hindi and Hinglish
   requests (the plan's users write in Hinglish), with the same
   quote-verified grouping, plus a shareable link for the finished brief.

## Verification (5 Dec 2026)

- Local verification of the built product: console check clean (zero
  errors, no failed requests, no 360px overflow); 17/17 interaction
  checks passed (bakery sample groups + score, evidence highlighting,
  editable brief, copy with toast, quick sample low score, 360px layout).
- Live GitHub Pages link verified after deploy (see repo).
- Honest limits: mandi-style live data is not involved; this tool analyses
  text the user pastes. No login, no saved data.
