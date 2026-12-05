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

## Advanced features (added 5 Dec 2026 after research on ReqBrief, Magnetic
briefin, ClientBrief AI and scope-creep guides)

13. Domain presets — Web, Mobile App, Design, Content; each changes which
    features, deliverables and questions the engine looks for.
14. In Scope / Out of Scope — exclusions detected in the text ("not
    included", "no need for X", "except") and any item can be marked out of
    scope; the brief shows both lists.
15. Must-have vs Nice-to-have — features split by priority words (must /
    should / optional / "nice to have").
16. Governance checks — approver (who signs off), success measure ("how
    will you know it worked"), and revision rounds are detected and flagged
    when missing.
17. Effort estimate — hour-range estimate per detected feature/page,
    totalled as a clearly labelled rough estimate (never a quote), with an
    optional user-set hourly rate for a cost draft. No rate is invented.
18. Kickstart task plan — confirmed deliverables converted into a phased
    task list (Discovery → Design → Build → Review → Launch) with an
    acceptance criterion ("done when…") per task.
19. Risk flags — no budget, no deadline, urgent deadline + big scope,
    approver missing, content/assets missing, unlimited-revisions language.
20. Client-reply re-import — paste the client's answers to the generated
    questions and each answered question becomes a Confirmed item, updating
    the brief and raising the readiness score.
21. Change-request checker (scope-creep guard) — paste a follow-up client
    message and each new item is labelled In scope / New addition / Unclear,
    with an impact note (extra hours, timeline effect) for additions.
22. Version history + approval status — brief versions saved in the browser
    (localStorage), status Draft / Sent to client / Approved by client, with
    a short "what changed" note per version.
23. Hinglish input — common Hinglish words (chahiye, jaldi, etc.) handled in
    vague/urgent detection.
24. Export — Markdown download, shareable brief file (.json) with
    paste-to-load, and a print-clean layout for a clean PDF via the browser.

## Advanced features, round 2 (added 5 Dec 2026 — second research round:
proposal/SOW templates, GoodFirms 2026 India rates, WhatsApp chat parsing,
timeline builders)

25. Full client-ready Proposal / Scope of Work generator — executive
    summary (goal in the client's words + outcome + headline timeline/price),
    Scope of Work (In Scope / Out of Scope), deliverables table with
    formats, timeline & milestones with dates, Investment with THREE-TIER
    pricing (Basic = must-haves only, Standard = must-haves + nice-to-haves,
    Premium = + extras), payment schedule (50% deposit / 25% midpoint / 25%
    on delivery), terms (revision rounds, IP transfers on final payment,
    proposal valid 30 days), next steps & acceptance line. Copy and Markdown
    download.
26. Indian market rate bands in the estimate — user picks a band (default
    Mid): Freelancer Junior ₹300–₹700/hr, Mid ₹700–₹1,500/hr, Senior
    ₹1,500–₹3,000/hr; plus project-type reference prices (basic 5–10 page
    site ₹10,000–₹30,000; landing page ₹15,000–₹50,000; e-commerce
    ₹1.2–₹5 lakh). Source shown in the UI: "GoodFirms 2026 survey,
    Apr–May 2026". Every price labelled a market-range estimate, never a
    quote.
27. WhatsApp chat import — paste a WhatsApp chat export (_chat.txt format
    "DD/MM/YY, HH:MM - Sender: message") and BriefReady parses it: strips
    timestamps and senders, groups the client's messages, skips
    "<Media omitted>" lines, and analyses the combined client text. Honest
    limit shown: voice messages cannot be read from an export.
28. Visual timeline (Gantt-lite) — from the Kickstart plan and a start date
    the user sets: phases as bars on a shared time axis, milestone diamonds
    (design sign-off, staging ready, launch), owner per row (Freelancer /
    Client / Both), "Needed from client" rows with due dates before the work
    that depends on them, and a "what could move the dates" list (late
    content, slow feedback, third-party).
29. Multi-brief dashboard — save many briefs in the browser (localStorage),
    list them with readiness score, status and date, open or delete any of
    them, search by text.
30. Client view — a clean read-only view of the brief (goal, scope,
    timeline, price range, questions) with the analysis internals hidden,
    for showing the client.
31. Red-flag fixes — every risk flag now carries a suggested fix ("how to
    fix it") with a ready question to ask the client.
32. Budget vs estimate comparison — when a budget is detected in the text,
    BriefReady compares it with the estimate range and states plainly
    whether it is under, within or over the estimate.

## Technology / implementation details

- Single self-contained `index.html` — vanilla HTML, CSS and JavaScript.
  No build step, no framework, no backend, no database.
- Rule-based engine (no AI model, no LLM): fixed plain rules extract
  deliverables, dates, quantities, money, responsibilities and vague words.
- Verifier: every "Confirmed" item must match a verbatim quote in the
  pasted text — no matching quote, no Confirmed label. Any quote containing
  a vague word is downgraded to Unclear.
- Data: no external data. All analysis runs client-side; brief versions
  are saved only in the visitor's own browser (localStorage).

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
5. **Advanced features added in Round 2** (items 13–32 above) in two research
   rounds — first on real brief tools (ReqBrief, Magnetic briefin,
   ClientBrief AI) and scope-creep guides, then on proposal/SOW templates,
   GoodFirms 2026 India rates, WhatsApp chat parsing and timeline builders.
   This includes the three improvements the R1 plan had reserved for Round 3
   (domain presets, client-reply re-import, Hinglish input), which are
   already built and working, plus the Indian rate bands and multi-brief
   dashboard that the R1 plan had also listed for Round 3.

## Three major improvements planned for Round 3

1. **Guided client interview** — a shareable link the client opens without
   any login, answering one question at a time (goal, audience, budget,
   deadline); answers flow back into the same brief and raise its score.
2. **Proposal acceptance flow** — the client approves the proposal from the
   shared client view; the acceptance is timestamped, the brief status flips
   to Approved, and every change after sign-off is recorded in a change log.
3. **Auto domain + industry detection** — the engine detects the project
   type and the client's industry from the request text and auto-selects the
   matching domain preset and rate band, with the detection shown plainly
   and overridable by the user.

## Verification (5 Dec 2026)

- Local verification of the built product: console check clean (zero
  errors, no failed requests, no 360px overflow); 17/17 interaction
  checks passed (bakery sample groups + score, evidence highlighting,
  editable brief, copy with toast, quick sample low score, 360px layout).
- Advanced upgrade verified 5 Dec: 40/40 checks passed on the real script
  (bakery sample 50% readiness, 3/2/4 counts, quote chips, risk flags,
  scope/priority/governance, 20–35h estimate, all five plan phases,
  Hinglish conflict detection, approver + "2 revisions" extraction, Blog as
  Nice-to-have, "no online payment" exclusion, reply import becoming
  Confirmed, change checker flagging Live chat as a new addition and Blog as
  in-scope).
- Second upgrade verified 5 Dec in the live render: proposal/SOW with
  executive summary, dated milestones with owners, three tiers and 50/25/25
  payment; Senior rate band updating the estimate to ₹30,000–₹1,05,000 with
  the GoodFirms 2026 source shown; WhatsApp export parsed with a sender
  picker ("Sharma Bakery, 3 messages") and a voice-note warning; Gantt-lite
  timeline with phase bars, milestone diamonds, owners and "what could move
  these dates"; dashboard entry saved ("Website — bakery · Readiness 53% ·
  Draft"); clean client view; risk flags with fixes; a ₹20,000 budget
  compared against a ₹22,400–₹84,000 estimate ("UNDER the estimate"). Zero
  console errors; no overflow at 1440px desktop or 390px mobile.
- Live GitHub Pages link verified after deploy (see repo).
- Honest limits: mandi-style live data is not involved; this tool analyses
  text the user pastes. No login, no saved data.
