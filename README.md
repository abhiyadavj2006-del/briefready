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

## Advanced features, round 3 (added 5 Dec 2026 — third research round:
guided interviews, e-signature routines for Indian freelancers, Web Speech
API, keyword-matrix detection)

33. Guided client interview — one question at a time with a progress bar
    (Typeform-style): goal, audience, main action a visitor should take,
    must-have features, budget, deadline, approver, references/examples.
    Each question offers options with a recommended one first, plus "type
    your own" and "to discuss" (never guess). Answers assemble into the
    brief text and run through Analyse; contradictions and tight
    budget/deadline combos are surfaced at the end.
34. Proposal acceptance flow — from the Client view, the client can accept
    the proposal with a typed name and date; the acceptance record (name,
    date, brief version, document fingerprint) is stored with the brief and
    the status flips Draft → Sent → Approved. Any change after approval is
    logged in a scope-change log with date and impact. Honest label in the
    UI: this is a simple in-browser acceptance record, not a legally
    qualified e-signature.
35. Auto domain + industry detection — a keyword matrix over the request
    text classifies the project type (website, e-commerce, mobile app,
    logo/brand, content, dashboard) and the industry (food/bakery,
    education, health, retail, services and more) with a confidence score
    and the evidence words shown; it auto-selects the matching domain
    preset and rate band; the user can override; when ambiguous it shows
    the top 2 and asks the user to pick.
36. Voice input — a mic button on the request box using the Web Speech API
    (hi-IN Hindi and en-IN English toggle, continuous listening, live
    interim results); spoken words append to the request text. Honest note
    shown when the browser does not support it (Firefox): voice input needs
    Chrome or Edge and mic permission.
37. Scope-change log — every addition or change after a brief is marked
    Approved is recorded (date, what changed, impact on hours/price) and
    shown on the brief and in the dashboard.
38. More real samples — three extra sample briefs: an e-commerce store with
    online payment, a food-delivery mobile app, and a logo/brand design —
    so the demo covers more than websites.
39. Read-aloud for the brief — a speaker button that reads the draft brief
    aloud in Hindi (speechSynthesis, hi-IN), so the freelancer can check
    the brief by ear.
40. Client-reply quick actions — from the client-reply import, one-tap
    "Accept all answers" and per-answer accept buttons that move answers
    into Confirmed and re-score the brief.

## Advanced features, round 4 (added 5 Dec 2026 — fourth research round:
discovery calls / client triage, pricing psychology, scope-creep scripts,
Indian SMB clients)

41. Client triage / red-flag score — from the analysed brief, score the
    client/project on the three core checks (clear need, decision
    authority, budget) and detect red flags in the text (vague goal, "just
    gathering quotes", rush timeline, no content ready, unlimited revisions,
    "check with the boss"); show a verdict — Green (take it), Amber
    (clarify first), Red (walk away or charge a discovery fee) — with the
    reasons listed. Honest label: a heuristic based on the words present,
    not a judgement of the person.
42. Discovery-call script generator — a 10-step call agenda (30–45 min)
    built from the brief's gaps: frame, business goal, audience, current
    site, content, references, who decides, budget + timeline, feedback
    process, next steps + decision date — with the exact questions to ask,
    and the "say the range out loud" prompt. Copyable.
43. Price presentation order — the Proposal now follows scope → timeline →
    investment (price last, never first), presents the highest tier first,
    marks the middle tier "Most popular", and shows a per-day breakdown of
    the price ("₹X over Y days ≈ ₹Z/day"). Plus ready objection replies:
    "too expensive" (ask "compared to what?"), "can you do it cheaper"
    (swap scope, not price), "we'll think about it" (ask for a decision
    date).
44. Scope-creep scripts — ready-to-send messages for the 4 common
    situations, filled with the brief's real numbers (rate, timeline):
    first out-of-scope request ("Happy to add that! It's outside scope —
    change order ₹X, +Y days"), mid-project additions (add / swap / phase 2
    choices), revision limit reached, post-delivery tweaks (name the project
    closed, small standalone job).
45. WhatsApp-first sharing — a "Send on WhatsApp" flow: the brief/proposal
    exports as a short WhatsApp-ready message (summary + link + payment
    line), with a pre-filled message the freelancer can paste into
    WhatsApp; plus a quick-reply template ("Thank you for writing! My
    sessions, prices and times are here: <link>").
46. Payment terms for Indian clients — a UPI payment line in the proposal
    (UPI ID placeholder the user fills), 50% advance before work starts,
    "work pauses if a milestone is 15+ days overdue" and "final files only
    after final payment" (SMBs routinely pay 30–90 days late), GST invoice
    note. Honest: the UPI ID is a placeholder the user fills with their
    own.
47. Revision-round tracker — define what a round is (one consolidated list,
    one message) in the proposal; track rounds used vs included per
    deliverable; when the limit is reached, show the "extra round at your
    rate" message.
48. Mid-project check-in generator — the 4-question check-in message
    (progress as expected? anything to adjust now? waiting on anything from
    me? anything unclear?) with the brief's details filled in, ready to
    send halfway through.

## Advanced features, round 5 (added 5 Dec 2026 — fifth research round:
estimate accuracy, Indian freelance contracts, mobile-first India,
client onboarding)

49. Estimate accuracy tracker — per brief, record estimated vs actual hours
    when the project finishes; compute the user's personal correction factor
    (actual ÷ estimate, per project type and per client); show it on new
    estimates ("your past 5 website projects took 1.2× the estimate —
    adjusted range shown"). PERT three-point estimate per phase (optimistic
    / most likely / pessimistic → expected + spread). Honest: the factor
    comes only from the user's own logged jobs; with no history, no factor
    is shown.
50. Simple Indian contract generator — from the accepted proposal, generate
    a plain-language freelance agreement draft: parties, countable scope +
    exclusions, milestones with amounts/dates, late-payment interest,
    revision limit, IP transfers on full payment (Copyright Act 1957),
    confidentiality, termination + kill fee, governing law + named city,
    TDS (194J/194C) + GST note. Copy + Markdown download. Honest label in
    the UI: a draft template, not legal advice; get a lawyer to review for
    big projects; e-signature valid under IT Act 2000.
51. Onboarding pack generator — the 5 ready emails (kickoff welcome, what
    happens next, information request, first check-in 3–7 days,
    quiet-client nudge) + the onboarding checklist (paperwork → deposit →
    assets → working rules → kickoff), all filled with the brief's real
    dates, names and deliverables; copyable in WhatsApp and email formats.
52. India-ready website checklist — for web projects, a checklist the
    freelancer can add to the brief: mobile-first (test on 3-year-old
    Android, 2 GB RAM), LCP < 2.5s, WhatsApp + tap-to-call buttons, UPI
    checkout, Hindi/regional pages, OTP autofill, trust signals (phone,
    address, reviews), light pages for slow data. Each item tickable, with
    the "why" in one line.
53. Quiet-client nudge + follow-up reminders — from the dashboard, a brief
    with unanswered questions shows a "nudge" button that drafts the
    follow-up message (with the unanswered questions listed + easy reply
    options); also a "decision date" field per brief with a plain reminder
    line.
54. Time log per brief — a simple start/stop timer + manual hour entries per
    phase (Discovery/Design/Build/Review/Launch), split billable vs
    non-billable (briefing, revisions, admin, chasing payment); actual
    hourly rate shown (fee ÷ all hours); feeds the accuracy tracker.
55. Reference-job comparison — when estimating, show the 3 most similar past
    briefs (same project type) with their estimated vs actual hours, so the
    new estimate is anchored on real history ("like the bakery site:
    estimated 20h, took 24h").
56. Kickoff call agenda — a 45-minute agenda built from the brief (goals,
    roles, dates, content plan, feedback rules, decision-maker), with the
    exact first questions; copyable.

## Advanced features, round 6 (added 5 Dec 2026 — sixth research round:
portfolio case studies, testimonial collection, maintenance retainers,
referral systems)

57. Case-study generator — from the finished brief + logged hours + results,
    generate a STAR-M case study (Situation, Task, Action, Result,
    Maintenance): headline leads with the result, 400–800 words,
    before/after, the lesson, and a call to action ("Have a similar
    challenge? Book a free 20-minute call"). Permission checkbox: "I have
    the client's permission to share this" — without it the case study is
    marked "private draft". Honest: if no result numbers exist, the case
    study is labelled "not ready yet — collect the result first" and no
    numbers are invented.
58. Testimonial request — the 3-question ask (situation before / what changed
    / would you recommend) as a ready message, sent at the right moment
    (delivery day, after a win, on renewal — the tool suggests the moment
    from the brief's status); plus the draft route — BriefReady writes a
    draft testimonial in the client's voice from the brief's real results
    for them to approve/edit. Honest label: never fabricate, never pay for
    positive reviews, never publish without permission.
59. Maintenance / care-plan retainer — 3 tiers for Indian SMBs (Essential
    ₹1,500/mo, Growth ₹3,500/mo, Priority ₹6,500/mo) with what each covers
    (hosting, backups, updates, uptime monitoring, minor edits, response
    SLA), annual billing 2 months free, unused-hours rule (lapse, or capped
    rollover of 5 hours), monthly summary line, overflow billed at the
    normal rate after approval, +18% GST note. Offerable from an accepted
    proposal ("offer a care plan" button).
60. Referral ask — ready scripts for the 4 peak moments (after delivery,
    after a win, during offboarding, after a testimonial) + a forwardable
    2-line blurb built from the brief ("[Name] helps [client type] [achieve
    outcome]"); a simple referral log (who referred, who was referred,
    outcome); thank-the-referrer reminder. Honest: no payment for positive
    reviews.
61. Handover pack — the final delivery checklist (files delivered, logins
    shared — with the "never send passwords by email" warning, how-to
    notes, warranty period, maintenance offer) and a "project closed"
    message ready to send.
62. Rate card / services page generator — from the brief's rate band and
    project types, a one-page rate card (services, starting prices, what's
    included, turnaround) with the honest label "starting prices — final
    quote after the brief".
63. Win/loss note — after a proposal is accepted or declined, a short note
    stored with the brief (why it was won/lost, what the client said, what
    to change next time).
64. Quarterly client check-in — for past clients in the dashboard, a
    4-question check-in message (anything new? anything broken? anything
    planned? anything I can help with?) with a simple "last contacted" date
    per client.

## Advanced features, round 7 (added 5 Dec 2026 — seventh research round:
GST/TDS/invoicing for Indian freelancers, time management, difficult
clients and boundaries, raising rates)

65. GST-ready invoice generator — from an accepted proposal or milestone,
    generate a tax invoice: sequential invoice number (FY series), date,
    your name/address/PAN, client name/address/GSTIN, SAC code 998314 for
    IT/software, line items, taxable value, 18% GST split CGST 9% + SGST 9%
    (same state) or IGST 18% (different state), total, UPI ID + bank
    account + IFSC, due date and late-fee policy; the worked example
    (₹60,000 + ₹10,800 GST = ₹70,800, TDS ₹6,000 → ₹64,800 received) shown
    as a sample; honest labels — "not tax advice, verify with a CA", GST
    threshold ₹20 lakh (₹10 lakh special states), exports zero-rated under
    LUT.
66. TDS explainer — a plain card that explains why the payment is smaller
    than the invoice: 10% professional / 2% technical, starts after
    ₹50,000/year from one payer, calculated on the amount before GST,
    credited to your PAN (Form 26AS), counts against the tax you owe; the
    invoice shows gross, the payment shows net.
67. Weekly time plan — a time-blocking template built from the brief's
    phases: deep work first 2 hours, communication blocks 2–3 times a day,
    admin on Friday, marketing 3–5h/week; the 1-3-5 daily rule (1 big, 3
    medium, 5 small tasks); Pomodoro 25/5 timer note; Eisenhower matrix
    applied to the kickstart tasks; the healthy split (60–70% billable)
    shown against the brief's own logged hours.
68. Boundary scripts — the 5 answers to any extra ask (absorb / price it /
    swap it / defer it / decline it) as ready messages filled with the
    brief's real scope and numbers, plus scripts for after-hours messages,
    urgent/same-day demands, late payment, rude messages and skipping
    steps; the escalation ladder (reminder → warning → pause → exit); a
    boundary log (date, request, boundary touched, reply, outcome).
69. Rate-rise planner — the math from the brief's own rate and client list:
    a +15–25% raise, the break-even client loss, the expected outcome (~70%
    accept, ~15% lock old rate once, ~10% negotiate, ~5% walk); the 4 signs
    checklist (booked 6+ weeks out, no pushback, skills advanced, costs
    up); a ready 3-sentence rate-rise email with a grandfather date and an
    out.
70. Client health score — per client in the dashboard: payment speed,
    response speed, revision count, scope-change count → a simple score with
    a "keep / watch / let go" flag.
71. Proposal win-rate tracker — proposals sent vs accepted, by project type
    and by client; shows the close rate with the honest note (target 50–70%
    of qualified leads; a 100% close rate usually means underpriced).
72. Expense + income tracker — a simple monthly log (income per client,
    expenses — tools, hosting, internet — and a GST/TDS set-aside) with a
    plain "this month" summary and a tax-set-aside reminder.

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
6. **Third advanced round (items 33–40)** after research on guided client
   interviews, e-signature routines for Indian freelancers, the Web Speech
   API and keyword-matrix detection — this builds the guided client
   interview, the proposal acceptance flow and auto domain + industry
   detection into Round 2 itself, since Round 3 is only reachable by
   winning Round 2.
7. **Fourth advanced round (items 41–48)** after research on discovery
   calls / client triage, pricing psychology, scope-creep scripts and
   Indian SMB clients — the triage verdict, the discovery-call script, the
   scope → timeline → investment price order, ready scope-creep replies,
   WhatsApp-first sharing, UPI payment terms, the revision-round tracker
   and the mid-project check-in, all built into Round 2.
8. **Fifth advanced round (items 49–56)** after research on estimate
   accuracy, Indian freelance contracts, mobile-first India and client
   onboarding — the estimate accuracy tracker with PERT, the Indian
   contract draft, the onboarding pack, the India-ready website checklist,
   quiet-client nudges, the time log, reference-job comparison and the
   kickoff agenda, all built into Round 2.
9. **Sixth advanced round (items 57–64)** after research on portfolio case
   studies, testimonial collection, maintenance retainers and referral
   systems — the STAR-M case-study generator, the testimonial request, the
   care-plan retainer, the referral ask, the handover pack, the rate card,
   the win/loss note and the quarterly client check-in, all built into
   Round 2.
10. **Seventh advanced round (items 65–72)** after research on GST/TDS/
    invoicing for Indian freelancers, time management, difficult clients
    and boundaries, and raising rates — the GST-ready invoice generator,
    the TDS explainer, the weekly time plan, the boundary scripts, the
    rate-rise planner, the client health score, the proposal win-rate
    tracker and the expense + income tracker, all built into Round 2.

## Three major improvements planned for Round 3

1. **Installable offline app (PWA)** — BriefReady installs on the phone and
   works fully offline, with all briefs saved on the device, so a freelancer
   can build a brief on the go without internet.
2. **Invoice + payment tracking** — from an accepted proposal, generate a
   GST-ready invoice (milestone-wise 50/25/25, UPI details) and track which
   payments are received and which are pending, with reminders.
3. **Hindi-first interface** — a complete Hindi UI toggle for clients who
   prefer Hindi, so the whole brief, proposal and questions read in Hindi,
   not just the input.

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
- Third upgrade verified 5 Dec in the live render: guided interview ran
  all 9 questions (progress bar, Recommended first, type-your-own and
  to-discuss both exercised; answers assembled and analysed); proposal
  accepted in Client view (name Priya Sharma, date 2026-12-05, fingerprint
  #e428624f, status "Approved by client"); auto-detection e-commerce 80%
  Retail & shopping with evidence words, food-delivery Mobile app 64%,
  logo 75% Design preset; three new samples analysed (e-commerce 76%,
  food-delivery 71%, logo 70%); scope-change log recorded a post-approval
  addition (Live chat, +3–6 h, ₹4,500–₹18,000); client-reply accepts
  re-scored the logo brief 70% → 85%. Zero console errors; clean at 1440px
  and 390px. One fix: the dashboard scope-change summary now renders on
  page load from the persisted log.
- Fourth upgrade verified 5 Dec in the live render: triage card (Clear
  need Pass, Decision authority Missing, Budget Missing, 1 red flag — no
  budget, verdict Amber 51/100); 10-step discovery script, gap-aware, with
  a working Copy button; proposal order scope → timeline → investment,
  Premium ₹17,500–₹66,000 first, Standard "★ Most popular"
  ₹14,000–₹52,500, per-day view ₹2,333–₹8,750 over 6 working days; all 4
  scope-creep scripts with real figures (change order ₹2,800–₹12,000,
  extra round ₹1,400–₹4,500, close date 10 Dec 2026); WhatsApp card with
  copyable summary and wa.me link; payment table 50% advance
  ₹7,000–₹26,250, UPI line, GST note, 15+ days overdue pause clause;
  revision tracker 0 → 2 of 2 rounds with the priced extra-round message
  at the limit; mid-project check-in generated. Zero console errors; clean
  at desktop and phone width. No defect found, no source change needed.
- Fifth upgrade verified 5 Dec in the live render: PERT table with correct
  math (Pages ×5: O 20h, M 27.5h, P 35h, Expected 27.5h, spread 2.5h) and
  the explicit "no correction factor" state with no history; contract draft
  with all 9 elements under a "Draft template — not legal advice" label,
  Copy + Markdown download; onboarding pack with all 5 emails + 5-stage
  checklist, each with email and WhatsApp copy buttons; India-ready
  checklist with all 8 tickable items + one-line reasons; dashboard "Nudge
  client" button + decision-date field (nudge expands with its own copy
  button); time log timer start/stop, a manual 2h non-billable entry
  splitting totals correctly, fee ₹10,000 → actual rate ₹5,000/hr; 45-min
  kickoff agenda generated with Copy button. Saved brief, time-log entry
  and fee persisted across reloads. Zero console errors; clean at 1440px
  and 390px, PERT table fits without sideways scrolling. No defect found,
  no source change needed.
- Sixth upgrade verified 5 Dec in the live render: STAR-M case study shows
  "Not ready yet — collect the result first" with no invented numbers, then
  generates a headline-led 425-word case study once a measured result is
  entered, marked PRIVATE DRAFT until the permission checkbox is ticked
  (then "Permission recorded"); testimonial card with the 3-question ask,
  draft-for-approval route and never-fabricate label; care plan with all 3
  tiers + GST, annual ₹15,000/₹35,000/₹65,000 (2 months free), rollover
  capped at 5 hours, Offer button; referral scripts for all 4 peak moments,
  forwardable 2-line blurb, log entry saved ("Gupta Sweets · Referred by
  Sharma Bakery · Outcome: Introduced"); handover checklist with the
  "Never send passwords by email" warning and "project closed" message;
  rate card with the "Starting prices" label; win/loss note saved and
  redisplayed ("✓ Proposal won"); quarterly check-in with all 4 questions,
  "Mark contacted today" set "Last contacted: 2026-12-05" and cleared the
  due flag. Zero console errors; clean at desktop and 390px. One fix: the
  testimonial draft, referral blurb and referral scripts now refresh live
  as the result or your name is typed (they previously kept the "add the
  measured result" placeholder).
- Seventh upgrade verified 5 Dec in the live render: GST invoice with Rule
  46 fields, SAC 998314, due date (+14 days), UPI/bank/IFSC printing on
  the invoice, CGST ₹2,997 + SGST ₹2,997 when supplier and client states
  match (IGST 18% otherwise), worked example ₹60,000 + ₹10,800 = ₹70,800,
  TDS ₹6,000 → ₹64,800, "not tax advice" label; TDS explainer with 10%/2%,
  ₹50,000 threshold and a live gross-vs-net table (₹33,300 fee → ₹35,964
  net); weekly time plan with deep-work-first template, 11 am/4 pm comms
  blocks, Friday invoicing + admin, 1-3-5 day from the brief's tasks,
  Eisenhower matrix, Pomodoro timer counting 25:00 → 24:53 with working
  stop; boundary scripts with all 5 answers filled with the brief's scope,
  prices and launch date, 6 situation scripts, 4-step escalation ladder;
  rate-rise planner switching live (+20% ₹1,100 → ₹1,320, break-even 16.7%;
  +25% ₹1,375, break-even 20%) with the 4-signs checklist and email;
  client health scored live 100/100 "Keep" and 2/100 "Let go"; win-rate
  tracker with an Accepted + a Declined proposal → 50% close rate with
  by-type table; money tracker with ₹10,000 income updating the this-month
  summary and the ₹1,800 tax set-aside reminder. Zero console errors; clean
  at desktop and 390px, 0px mobile overflow. No defect found, no source
  change needed.
- Live GitHub Pages link verified after deploy (see repo).
- Honest limits: mandi-style live data is not involved; this tool analyses
  text the user pastes. No login, no saved data.
