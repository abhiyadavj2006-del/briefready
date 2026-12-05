# BriefReady — CodeAstra India 2026, Round 2 submission

## Team
- Team name: abhiyadavj2006
- Leader (solo entry): Abhi Yadav
- Event: CodeAstra India 2026 (We Code Coders), Round 2 — 5 Dec 10:00 AM to
  8 Dec 10:00 AM IST

## Links
- Live demo (GitHub Pages, v24 FINAL): https://abhiyadavj2006-del.github.io/briefready/
- Repo: https://github.com/abhiyadavj2006-del/briefready
- Vercel mirror (redeploy from the final build): https://briefready-we-code-coders.vercel.app/
- Submission pack (PDF, 98+ pages): codeastra-r2-briefready-project.pdf
  in this folder

## What it is
BriefReady turns a vague client request into a clear, honest brief: what is
Confirmed (with a verbatim quote for every item), what is Unclear, what is
Missing, and the questions to ask the client. Nothing is invented.
Analysis runs entirely in the browser — nothing is sent to a server.
No login, no backend, rule-based only.

## What is in the final build (v24 FINAL)
- The brief analyser (paste a request → Confirmed/Unclear/Missing,
  readiness score, editable draft brief, deliverables checklist, grouped
  client questions, copy buttons).
- 192 numbered tools across 24 build rounds, organised in collapsible
  groups with a hub search box: pricing and money systems, client
  communication, proposals and contracts, marketing and growth, systems
  and planning, and India-specific tools (GST, 44ADA tax, registration,
  insurance).
- Round 2 demo: the 3-minute demo button analyses the e-commerce sample
  live (76% Brief Readiness) and the 9-item readiness checklist ticks
  live on the page.
- Honest labelling throughout: suggested defaults never enter the checklist
  until confirmed; figures are researched estimates with sources; not
  legal/financial/tax advice where applicable.

## Verification
- Full live cross-verification of v1–v23 in headless Chromium (Playwright):
  every feature exercised with real inputs, layout checked at desktop and
  390px, zero page errors. Two real defects were found and fixed in v23
  (Portfolio SEO keyword builder duplicate id; retainer rounding label).
- Final clean re-run 41/42 (the one failure was a probe artifact — the
  voice-note element is hidden by default; proved live with
  SpeechRecognition removed). Retainer fix confirmed with a live
  screenshot. v23 deployed to GitHub Pages and verified live
  (hub "192 tools", demo 76%, 9-item checklist all ticked).
- v24 (final merge) verification: pending — same live checks after the
  build, then GitHub Pages deploy + live-site verification.

## Demo video
[TO RECORD — link to be added after recording; script in DEMO.md]

## Changes vs the Round 1 plan
- Round 1 planned a Next.js/TypeScript app. Round 2 shipped as a single
  self-contained HTML file (no server, no login) so it runs anywhere —
  GitHub Pages and Vercel — with zero backend cost.
- The early Next.js build (briefready-we-code-coders repo) contributed the
  easy first screen, the honest-limitations note, and the evaluation
  discipline; the v23 single-file build contributed all 192 tools, the
  demo hub and the submission pack. The final merges the best of both.

## Round 3 improvements (if selected)
1. PWA offline app (installable, works without network).
2. Invoice + payment tracking linked to the brief.
3. Hindi-first UI.
