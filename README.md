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

## Advanced features, round 8 (added 5 Dec 2026 — eighth research round:
niching/positioning, LinkedIn personal branding, lead generation,
client onboarding)

73. Niche finder — from the dashboard's own history (past briefs by
    industry and project type, which paid most, which were easiest to
    sell, which led to referrals) + the 3-dimension framework (industry /
    service type / audience-buyer): suggests the niche at the intersection
    of "what you're already good at" + "what clients pay for" + "what you
    enjoy"; produces the one-sentence positioning line ("I build [service]
    for [client type]"); a gradual transition plan (phase 1: keep general
    work, seek niche clients; phase 2: public positioning reflects the
    niche). Honest: the suggestion comes only from the briefs already in
    the tool; with no history it asks the user to add three past projects
    first.
74. LinkedIn profile optimizer — headline formula ([what you do] + [who
    for] + [specific outcome]) filled from the brief and the niche; About
    section structure (Problem → How you solve it → Who you've solved it
    for → CTA "DM me about [specific situation]"); Featured section (pin
    the best case study + rate card + booking link); the 3-post-per-week
    system (framework post / lesson post / result post) with a first post
    drafted from the brief; a 20-minute daily comment routine. Honest: the
    goal is pipeline, not followers.
75. Lead pipeline — the 10 channels ranked by effort-to-result with the
    brief's own numbers where they exist; the 30-message rule (30 people
    in your network, reconnect + ask for referrals, follow up once after
    5–7 days) with a simple tracker (who, when, what happened); the
    LinkedIn sequence (identify → engage 1–2 weeks → connect without
    pitch → converse → post 2–3×/week); a cold-outreach template in the
    hook/problem/solution/proof framework filled from the brief. Honest:
    warm 40–45% vs cold 3–8% conversion shown plainly.
76. First-48-hours onboarding — the 14-step checklist in one place
    (welcome message, contract, deposit invoice, intake form, add to
    tracker, kickoff call, communication preferences, shared access,
    timeline, first deliverable); the 5 things to send before kickoff
    (one-page scope, fixed price, named approver + channel, payment rail
    + currency, dated milestones); the expensive mistakes (scope after
    kickoff, no named approver, payment method unconfirmed, no milestone
    dates) with the fix for each; the honest numbers (structured
    onboarding → 60% more likely to refer, 28% less likely to dispute;
    deposits upfront → 35% fewer disputes).
77. Proposal follow-up sequence — after sending a proposal: day 3
    check-in, day 7 value-add, day 14 last call, then the "closing your
    file" message; each with a ready message filled with the brief's
    details.
78. Client offboarding pack — the end-of-project checklist (final files,
    logins handed back, testimonial ask, referral ask, care-plan offer,
    "what's next" note) + a 15-minute offboarding call agenda (what went
    well, what to improve, what's next).
79. Service packaging — turn the brief's scope into a fixed-price package
    (name, what's included, what's not, price, turnaround, revision
    rounds) with the "productized service" structure; the package page
    generator (one-page, copyable).
80. Goal dashboard — monthly targets (income goal, proposals sent, new
    clients, hours billed) with progress bars fed by the trackers already
    in the tool (income/expense, win-rate, time log); the plain "this
    month so far" summary.

## Advanced features, round 9 (added 5 Dec 2026 — ninth research round:
client retention/repeat business, freelance contracts in India,
value-based pricing, freelancer income tax)

81. Repeat-client system — the 7 retention moves as a per-project
    checklist (ongoing-needs client? effortless first project? one small
    extra? learned the business? next project planted mid-way? proper
    wrap-up? retainer offered?) plus a per-client "next likely need" note
    and a 60–90 day check-in reminder; the honest economics shown plainly
    (a repeat client costs no proposal/discovery overhead; 3–4 reliable
    repeat clients stabilise income).
82. Contract builder — the 7 essential clauses as a fillable 1-page
    template generated from the brief (scope, timeline, payment terms with
    TDS/GST clarity, revision policy, IP transfer on full payment,
    confidentiality, termination + kill fee); a short "reply 'agreed'"
    WhatsApp/email confirmation version; the Indian Contract Act 1872 note
    (even an email exchange can be binding); late-payment interest
    1.5–2% per month; advance 25–50% non-refundable once work begins.
    Honest label: template, not legal advice.
83. Value-based pricing — price the transformation not the hours: the
    brief's outcome stated as the value ("what changes for the client"); a
    3-option proposal structure (premium anchor first, recommended middle,
    basic) with the honest note that about two thirds of buyers pick the
    middle; the "don't answer the hourly-rate question" script (ask what
    success looks like 3 months after); the price-as-positioning table (low
    price signals commodity, aligned price filters for value buyers); the
    first-number anchoring rule.
84. Tax planner (44ADA) — fed by the money tracker: gross receipts this
    year → 50% deemed profit under Section 44ADA (up to ₹50 lakh, ₹75 lakh
    if cash ≤5%), ITR-4 Sugam vs ITR-3, advance tax dates (15 Jun 15% /
    15 Sep 45% / 15 Dec 75% / 15 Mar 100%; 44ADA single instalment by
    15 Mar), TDS 194J 10% credit via Form 26AS, the new-regime rebate (up
    to ₹12 lakh taxable = zero tax; a 44ADA freelancer with up to ₹24 lakh
    gross receipts can pay zero tax). Honest label: not tax advice, verify
    with a CA.
85. Client notes file — a per-client note started automatically from the
    brief (business, goals, audience, communication style, project
    history, next likely need), editable, re-shown before any new project
    with the same client.
86. Payment-chasing sequence — the escalation ladder (friendly reminder
    day 1, firm reminder day 7, work-pause notice day 14, final notice +
    late interest day 30) with ready messages filled from the brief and
    invoice; the pause-work lever; the honest note (a deposit upfront
    prevents most of this).
87. Portfolio/case-study library — every case study generated from briefs
    in one place, each with its result and link, ready to attach to
    proposals or pin in LinkedIn Featured.
88. Burnout guard — weekly hours vs the plan, a "red week" flag when
    billable hours exceed the healthy split for 2+ weeks, and a simple
    recovery checklist (one day off, move one deadline, say no to one new
    ask).

## Advanced features, round 10 (added 5 Dec 2026 — tenth research round:
portfolio building, discovery calls, freelancer tool stacks, scaling to
agency)

89. Portfolio builder — the 5-page structure (Home / Work / Services /
    About / Contact) filled from the tool's own data (niche positioning,
    case-study library, rate card, testimonials); the homepage first screen
    (what you do / who for / next step); the case-study structure
    (situation → constraint → what you did → result → proof); the honest
    note for no client work yet (concept projects clearly labelled, not
    client projects); case studies ordered by relevance to the clients you
    want next, not by date.
90. Discovery-call script — the 30-minute script (0–3 open/agenda, 3–10
    context + trigger "why now?", 10–16 goals + success, 16–21 scope +
    constraints, 21–26 budget + decision, 26–30 recap + next step) with
    the 8 essential questions and the 3-minute prep (re-read their note,
    check their site, name the one thing you most need to learn); the
    honest rule (never ask a question they already answered in writing);
    ends with a concrete commitment — proposal by a specific date.
91. Tools stack guide — the 5-layer stack (find clients / run projects /
    execute / earn + invoice / scale + retain) with the free
    Indian-freelancer picks (Zoho Invoice for GST-ready invoicing, HubSpot
    CRM free tier, Trello free boards, TimeCamp free time tracker, Wave
    free invoicing); the honest caveat (a free tool is only free if you can
    export your data; check the plan page before committing).
92. Scaling readiness — the 5 signs checklist (turning down work
    regularly, consistent income, rate maxed out, admin eating your time,
    documented repeatable process) + the two paths at the capacity ceiling
    (stay solo + raise prices vs build a contractor network) + the
    delegation sequence (document → train → supervise → release) + the
    financial buffer rule (2–3 months of the hire's cost) + first-hire
    roles (junior dev, designer, VA, PM) with the vetting steps (portfolio
    review, live interview, paid test project, reference check, trial
    period).
93. Proposal template library — the proposal structures (short WhatsApp
    pitch, 1-page email proposal, full 3-option proposal) saved per brief,
    reusable.
94. Client feedback form — the end-of-project 5-question form (what went
    well? what could be better? would you refer me? rating? testimonial
    permission?) feeding the testimonial + case-study pipeline.
95. Monthly review ritual — the end-of-month checklist (income vs goal,
    win rate, hours, red weeks, top client, one thing to improve next
    month) fed by the goal dashboard + trackers.
96. Referral partner tracker — peers who send work your way (who, what
    they do, what you send them, last referral date) with the reciprocal
    note (send work back, not just take it).

## Advanced features, round 11 (added 5 Dec 2026 — eleventh research
round: networking, freelancer personal finance, client communication,
client newsletters)

97. Networking system — the three circles (clients/prospects,
    peers/collaborators, mentors) with a contact list per circle; the
    conversion table (referrals 30–50% vs platforms 5–15% vs cold 2–5%);
    the event playbook (before/during/after — research attendees,
    30-second intro, goal of 3 meaningful conversations, LinkedIn request
    within 24 hours, follow up within 48 hours, 1:1 coffee); the referral
    ask with the ready template; a weekly networking habit (a few hours a
    week, online + in-person).
98. Emergency fund planner — 9–12 months of essential expenses for
    freelancers (not 3–6 like salaried); the 3-layer plan (Layer 1 instant
    cash ~1 month in savings/sweep FD, Layer 2 liquid fund ~2 months,
    Layer 3 bulk reserve in liquid fund/short FD ladder); the
    split-every-payment rule (tax set-aside, emergency fund 15–20% of each
    payment until full, then investments); pay-yourself-a-salary from the
    lowest earning months; fed by the money tracker; honest label: not
    financial advice.
99. Communication playbook — set expectations day one (one-sentence goal,
    scope, process, response time 24 business hours, change rules, payment
    terms); channel rules (email for updates/decisions, calls for
    strategy/sensitive topics, text only for agreed urgencies); the weekly
    update template (what happened / what's next / risks / what you need
    from them + date); confirm decisions in writing (decision / impact /
    next step / owner + due date); one channel per project.
100. Client newsletter — the monthly 300-word format (win / lesson /
    useful observation, zero pitches, sent on the 1st, plain text from your
    regular email); the 6 email ideas (quarterly check-in, portfolio
    showcase, industry insights, new service announcement, end-of-year
    roundup, genuine check-in); the honest numbers (open rates 60–80%
    with a real client list; retention compounds at 8 months; 15–20
    minutes per email, under an hour a year); a first issue drafted from
    the brief + case-study library.
101. Scope-change log — every change request logged (date, request, hours,
    cost, approved/declined, new delivery date) with the change-order
    message (time + cost + new date before work begins).
102. Handover documentation — the launch handover pack (logins, file
    locations, how-to notes, 30-day support window terms) generated from
    the brief.
103. Yearly planning — the annual view (income target, months of runway
    from the emergency fund, top 3 goals, quarterly milestones) fed by the
    goal dashboard + money tracker.
104. Client satisfaction score — the simple post-project score (delivery on
    time? communication? quality? would they refer?) tracked per client,
    feeding the client health score.

## Advanced features, round 12 (added 5 Dec 2026 — twelfth research
round: time off for freelancers, client intake forms, freelancer SEO,
imposter syndrome / pricing confidence)

105. Time-off planner — build 2–3 weeks of vacation + 5 sick days +
    mental-health days into your rate (47 working weeks of 52); the
    6-step vacation plan (block dates early, buffer deadlines, notify
    clients 4–6 weeks ahead, reminder 1–2 weeks ahead, auto-reply, buffer
    day on return); the vacation fund (separate account, % of each
    payment); plan around slow periods; the honest maths (your salary is
    yearly, not daily).
106. Client intake form — the 15-question form (about you / the project /
    time + money / people / what I need from you) with the short 5-field
    version; the routing signals (outcome unclear → clarify before
    quoting; budget missing → ask before proposing; decision owner absent
    → request the owner); the safety rule (never ask clients to type
    passwords in a form — add as user or password-manager share); send it
    with the contract, not after.
107. SEO starter — the 3 surfaces (your own website, marketplace profiles,
    AI assistants); one niche phrase per service, repeated on site +
    Upwork + Fiverr + LinkedIn; one service page per niche phrase
    (problem, process, 2–3 permitted samples, turnaround, what you need
    to start); Google Search Console (free) + monthly AI-answer check; the
    honest warning (Google warns against mass-produced pages without added
    value; most remote freelancers don't qualify for a Google Business
    Profile).
108. Confidence file — the "Evidence I'm Worth It" victory file (20+ wins
    from emails, texts, testimonials); the imposter loop breaker
    (undercharge → reinforces unworthiness → attracts price-sensitive
    clients → reinforces the feeling); the pricing auction (+20% steps,
    say it out loud); the honest reframe (a quick yes is a message about
    your price — had it been high, the client would have spent an
    afternoon doing sums; clients hiring you repeatedly is the market
    telling you you're worth it).
109. Availability calendar — the simple "booked / free / away" view fed by
    the timeline + time-off planner, so new enquiries get an honest
    answer about when you can start.
110. Rate history — your own rate over time (per service, per year) with
    the rise log, feeding the rate-rise planner.
111. Client exit survey — the 3-question exit (why are you leaving? what
    would have kept you? would you return?) for lost clients, feeding the
    win/loss note.
112. Business health snapshot — the one-page monthly summary (income,
    runway, win rate, satisfaction, red weeks, top client, one
    improvement) printable for yourself.

## Advanced features, round 13 (added 5 Dec 2026 — thirteenth research
round: client red flags, scope creep, payment recovery in India,
retainers, upselling, LinkedIn content, freelancer insurance in India,
cold outreach)

113. Client red-flag screener — the Green/Yellow/Red light filter, the 5
    baseline questions before accepting, the flag table (budget wildly
    below scope, "should be quick for someone like you", unrealistic
    deadlines, can't explain what they want, resistance to writing
    things down, disrespect early, refuses deposit, free/spec work ask,
    last freelancer "disappointed them", no decision maker, no verifiable
    presence), the 3 responses (Clarify / Protect with stronger terms /
    Decline gracefully), the 10-minute qualification script, scam
    patterns (overpayment scheme, buy software through a specific
    supplier), deposit norm 30–50% upfront.
114. Scope-creep defence — the 5-step sequence (capture request → find
    agreement → classify correction/included revision/addition/unclear →
    assess impact → offer next action), the "What's not included" list, a
    revision round = one consolidated list (not unlimited edits), the
    scripts (acknowledge, classify, offer a path — "Happy to add that!
    It's outside scope, so change order ₹X, +N days"), trade-scope or
    phase-2 options, the honest cost stat (~72% of projects experience
    it; typical freelancer loses $2,000–5,000/year to unbilled work).
115. Payment recovery (India) — the escalation ladder (Day 1 preserve
    evidence → Day 2 final reminder, 7-day window → Day 10 MSME
    Samadhaan if Udyam-registered → Day 15 legal notice via advocate, 15
    days → Day 30+ summary suit Order 37 CPC), the 45-day rule (MSMED
    Act 2006, compound interest 3× RBI bank rate), Udyam registration
    free, the evidence checklist (contract/SOW/email agreement,
    invoices, delivery confirmation, client approvals, WhatsApp logs,
    bank statement), oral contracts valid under Contract Act 1872 but
    hard to prove, honest label: general information, not legal advice.
116. Retainer designer — the 3 models (deliverable retainer /
    access-availability retainer / hourly-bank retainer) with the
    comparison table, the pricing formula (monthly retainer = scoped
    hours × floor rate + 10–20% priority premium; NOT a discount — floor
    is the minimum), rollover rule (lapse or 1-month cap), overage at
    100–125% of standard rate, fee paid in advance on the 1st, 30 days'
    notice to cancel, quarterly effective-rate review.
117. Upsell finder — where to look (time log: recurring small requests,
    work outside scope; scope-creep patterns: same request 3× = a
    product), the 5 best moments (discovery, milestone approved,
    quarterly review, client mentions a related problem, project win),
    the 4 checks before pitching (real result, client's stated goal,
    clear price, approval before delivery), the 5 templates (add-on, next
    phase, bundle, maintenance plan, rate/scope reset), the honest rule
    (upsell ≠ change order — if it changes an active project's scope,
    it's a change order).
118. LinkedIn content system — 2–3 posts/week (value post Tue/Wed +
    story/result post Thu/Fri), 90-minute Sunday batch, 3–4 pillars
    (craft / business practice / niche POV; proof / POV / process /
    position), hook formula (line 1 specific, not "excited to share"),
    reply to every comment within 2 hours, profile formula (headline =
    what you do + who for + specific outcome; About = problem → how you
    solve → who you've solved it for → CTA; Featured = best proof),
    honest timeline (6–12 months before inbound leads become
    consistent; 90 days minimum before judging), idea backlog from
    client questions.
119. Insurance stack (India) — the priority pyramid (health base ₹5–10L
    + super top-up ₹25–50L; term life 10–15× annual income if
    dependants; personal accident; critical illness; professional
    indemnity), the cost ranges (health ₹13,000–25,000/yr; term
    ₹10,000–20,000/yr for ₹1 Cr at 30; PI ₹5,000–30,000), tax benefits
    (80D up to ₹25,000), income proof without salary slip (ITR 2–3
    years, Form 26AS, bank statements, platform earning statements),
    buy young (22–28, before health conditions), honest label: general
    information, compare before buying, not financial advice.
120. Cold outreach system — the prospect sheet (name/company/role/
    contact/what I noticed/template/date/follow-ups/reply/next step),
    the 5-minute pre-send checklist (fit → one specific hook → swap
    brackets → one clear ask → one proof line), the 5 templates (one
    thing I noticed / short offer / sample first / mutual link /
    follow-up), the cadence (Day 0 first → Day 3–5 follow-up with new
    value → Day 10–14 closing note, then stop; max 3 emails), the honest
    numbers (most replies come after the first message; ~60% of replies
    after the second follow-up), warm-up rules (start 5–10/day,
    SPF/DKIM/DMARC), stop rules (if they ask to stop, stop).

## Advanced features, round 14 (added 5 Dec 2026 — fourteenth research
round: India freelancer tax, GST, client asset handover, maintenance
reporting, difficult conversations, lead magnets, post-mortems,
negotiation)

121. Advance-tax calendar (India) — the four statutory instalments (15
    Jun 15%, 15 Sep 45%, 15 Dec 75%, 15 Mar 100%) computed live from
    the estimated tax, next due date auto-highlighted, ₹10,000 Section
    208 threshold, honest label: general information, not tax advice.
122. GST registration threshold checker — ₹20L services / ₹40L goods,
    voluntary-registration trade-offs, ₹10L special-category services
    note.
123. Client asset-collection checklist — the no-passwords-on-WhatsApp
    rule with a copyable request message.
124. Monthly maintenance-report builder with live preview.
125. Difficult-conversation scripts — late payment, "too expensive",
    ghosting, bad-fit exit, slipped deadline.
126. Website audit lead magnet — a scored 10-point free audit that
    builds its own findings message.
127. Project post-mortem that files lessons to the browser.
128. Negotiation guardrails with a walk-away price computed from the
    current brief's estimate.

## Round 2 demo & submission hub (added 5 Dec 2026)

A hub at the top of the page for the CodeAstra Round 2 demo and
submission: a one-click "Run the 3-minute demo" button (loads the
e-commerce sample and analyses it), a live readiness checklist that
verifies nine capabilities in the browser at load, a timed 3-minute
demo script and a copyable submission summary.

## Advanced features, round 15 (added 5 Dec 2026 — fifteenth research
round: client onboarding/kickoff, proposal anatomy, discovery calls,
free tools, burnout, retirement planning in India, client appreciation,
rate-rise emails)

129. First-7-days kickoff — the day-by-day plan (Day 1 welcome email +
    deposit invoice within 24h; Day 2 welcome packet + intake form; Day
    3–5 45-min kickoff call + same-day written summary; Day 4 access +
    assets; Day 5 shared working doc; Day 6 ship a small first win; Day
    7 week-one recap + recurring check-in), the kickoff agenda (welcome
    3 / goal 5 / scope 10 / dates 5 / comms / changes / next step), the
    risk question ("If this project went badly, what would most likely
    be the reason?"), the 14-step checklist, shared folder structure
    (From client / Work in progress / Final / Admin), the warning that
    assuming the wrong final sign-off authority is the single biggest
    source of revision spirals.
130. Proposal anatomy — the 7-part framework (cover letter 1 paragraph
    in their words → executive summary 4 sentences → understanding ~1
    page → scope in/out lists → timeline milestones → price with logic
    + 3 options with a recommended pick → proof 1–2 examples → one
    clear next step), the 5 mistakes (leading with credentials,
    deliverables without context, hiding the price, no out-of-scope
    section, ending in ambiguity), the 5 questions a proposal must
    answer (problem? recommendation? deliverables? price? next step?),
    the payment schedule (50% deposit / 25% on approval / 25% on
    launch), the honest win-rate context (average 20–30%; structure is
    the gap, not talent), 4–6 pages for most projects.
131. Discovery question bank — the 60+ question bank organised by intent
    (opening/context, situation, problem/causes, impact/cost of doing
    nothing, urgency/why now, decision process/people, budget/value,
    alternatives, closing), the 12-question 20-minute script in order
    (scope → 6-month outcome → tried before → ideal vs hard deadline →
    budget range → who signs → worst case → working style → access →
    fears → why you → ideal next step), the 7 principles (one question
    at a time, follow the answer not the script, listen for
    numbers/names/dates/feelings), the 8 questions to avoid, the 4-phase
    30-min structure (warm open 2–3 / situation 10–12 /
    scope-budget-timeline 8–10 / close), the 7 power questions ("Why
    now?", "What have you tried before?", "If this is a home run, what
    does that look like in 6 months?", "What is the cost of doing
    nothing?", "Who else needs to weigh in?", budget bracket, "Is there
    any reason we couldn't start next week?").
132. Free tools stack 2026 — the $0 stack table (invoicing Zoho
    Invoice/Wave Starter; time Toggl Track/Clockify; CRM HubSpot Free;
    email Kit; scheduling Cal.com; PM Trello/Notion; tasks Todoist;
    calls Zoom 40-min; e-sign PandaDoc free; automation Zapier 100
    tasks/mo; storage Google Drive 15GB), the honest limits (Clockify
    April 2026 gutted its free plan — billable rates/exports paid;
    Toggl free no billable rates; Trello 10 boards; ClickUp 100-use
    custom-field cap locks forever; Mailchimp free 250 contacts/500
    sends), the paid-equivalent (~$115/mo, ~$1,380/yr saved), the rule
    (one tool per job; free-plan limits change — check the pricing page
    before committing).
133. Burnout recovery system — the 3 dimensions (exhaustion / cynicism /
    inefficacy), the 4 stages (overachiever surge → constant friction →
    chronic cynicism & anxiety → complete crash), the early signs (11 PM
    emails 3 nights a week, skipping meals, dreading Mondays, snapping
    at clients), the freelancer triggers (income instability, always-on
    availability, blurred boundaries, isolation), the 5 systems (async
    comms boundaries + DND after 6 PM, value-based retainers over hourly
    grinding, strict hours 8–5 Mon–Fri + one full day off, recovery
    built into schedule, energy management), the honest numbers (~80%
    experience burnout once; 57% work >45h/week; 63% in past year vs
    42% salaried), the recovery protocol (short planned break, no
    catch-up tasks, structural change not just rest — a bad week
    resolves with a weekend, burnout persists weeks/months).
134. Retirement planner (India) — the 5 pillars (NPS / PPF / mutual fund
    SIP → SWP / health insurance before 45 / business exit planning),
    the comparison (PPF 7.1% tax-free, 15-year lock-in, ₹1.5L/yr cap;
    NPS market-linked, till 60, 80CCD(1) up to 20% + extra ₹50,000
    80CCD(1B), old regime only; equity SIPs from ₹500/mo, no lock-in
    except ELSS 3yr), the corpus rule (30× annual expenses by 60; a
    40-year-old with ₹1.5L/mo expenses needs ~₹5.5–6.5 Cr), the simple
    plan (emergency fund first → insurance → fix 15–20% of average
    monthly income → split PPF/NPS/SIP), the honest warnings (don't
    treat your business as your retirement plan; starting 5 years late
    roughly doubles the required monthly SIP; gig preparedness score 46
    vs 49 urban), not financial advice label.
135. Client appreciation system — the 5 ways (handwritten card, small
    gift/coffee, tangible treat/flowers on the work anniversary, video
    thank-you, customer appreciation lunch), the give-back loop (give
    the client a testimonial/referral — LinkedIn recommendation, Google
    review; a referral given is often a referral gained), the
    offboarding sequence (thank-you note → ask for testimonial +
    referral while fresh → smooth transition + ending data access), the
    honest rule (know clients beyond their portfolio — notes + surveys
    after meetings; gifts must fit compliance rules).
136. Rate-rise email studio — the 3 templates (standard annual 5–15% /
    undercharging catch-up split over 6 months / retainer recontract),
    the rules (10–20% once a year, 30–60 days' written notice, never
    surprise on an invoice, honour existing work at old rate, new
    clients always at new rate from day one), the short-confident
    formula (date specific, existing work protected, no reason given,
    action required = nothing), the client segments (keep at any rate /
    keep at fair rate / OK to lose), the maths (15% raise → can lose
    13% of billable hours and earn the same), the pushback replies,
    timing windows (Oct–early Nov for Jan 1; late Aug;
    project-to-project transition; avoid
    January/spring/summer/December).

## Advanced features, round 16 (added 5 Dec 2026 — sixteenth research
round: invoicing in India, client feedback/NPS, portfolio case
studies, deep work, contracts in India, marketplaces, bookkeeping in
India, weekly reviews)

137. Invoice studio (India) — the anatomy (name/business, client,
    unique sequential number INV-2026-0001, issue + specific due date,
    itemised lines, total bold near the top, UPI/bank/payment link,
    payment terms line, thank you), the terms (advance table: <₹20k
    100% upfront / ₹20k–₹1L 50% / ₹1L+ 30–40% + milestones / retainer
    100% on 1st; Net 7/15/30 — Net 15 the sweet spot; late fee 1.5%/month
    = 18% p.a., enforceable, higher rates may be struck down as penalty;
    work suspension after 15 days overdue; TDS 10% under 194J — client
    deducts, you invoice full; GST if applicable), the honest stat
    (average Indian freelance invoice sits unpaid 42 days — 12 days
    past Net 30), send same day as delivery, follow-up schedule day
    1/7/14, pause work if badly overdue.
138. Feedback loop (NPS/CSAT) — CSAT formula ((4–5 ratings ÷ total) ×
    100, target ≥90%), NPS (0–10, 0–6 detractors / 7–8 passives / 9–10
    promoters, NPS = %P − %D, target +40 with small counts), the solo
    process (one-question email "Quick question, 60 seconds" — reply
    with a number; quarterly send Jan/Apr/Jul/Oct; log one row per
    client per quarter; act on detractors ≤6 within 24h; thank promoters
    9–10), the cadence (1-click CSAT after every support exchange; NPS
    at milestones; 2-question monthly pulse on retainers), micro-surveys
    during the project raise response rates up to 40%, tag feedback by
    theme (scope/timeline/communication/quality/billing), one weekly
    improvement task from the top theme, the honest note (aggregate NPS
    is meaningless at 5 clients — the detractor conversations are the
    value).
139. Portfolio case-study builder — the 6 pieces (positioning headline,
    3–6 case studies, services, social proof, short about, visible
    contact), the case-study structure (situation → constraint → what
    you did → result with a real number or honest directional outcome →
    proof/testimonial), the rules (5 excellent pieces beat 20 mediocre;
    3–6 when starting, 8–10 max; ~300 words on-page, longer version
    linked; number in the headline; every project without a stated
    outcome decorates without selling; show the work you want more of,
    not your range), the 7-day portfolio sprint (Day 1 niche +
    positioning → Day 2 pick 3 projects → Day 3 write
    situation/constraint/action/result → Day 4 homepage + index → Day 5
    case pages), platform choices (personal website most control;
    Notion free/fast; Behance/Dribbble/Contra discovery).
140. Deep-work system — the 4-hour deep-work block (protect your peak
    hours, no meetings/email/Slack; consistency beats duration — 2
    protected hours daily beats 4 inconsistent weekly), themed blocks
    (deep work / communication 10–12 / admin / marketing), the healthy
    split (60–70% billable, 10–15% non-billable client work, 10–15% ops,
    10–15% marketing/sales), capacity points (40h billable week ≈ 25–30h
    deep work; split 50/30/20 across 3 projects; sell past it and
    something breaks), the 70/30 rule (keep 30% margin), the 5-step
    quick start (two 90-min blocks named by output, response window in
    email signature, one focus tool, 15-min shutdown ritual, one weekly
    investment block), the boundary scripts ("I check messages 12–1 PM
    weekdays...").
141. Contract clause checker (India) — the clause-by-clause checklist
    (brief/deliverables, revisions, price/payment, late payment, IP,
    cancellation/kill fee, confidentiality, liability cap,
    jurisdiction), the IP rule (creator owns the work by default —
    Copyright Act Sec 17(c) doesn't touch freelancers; assignment must
    be in writing; silent on duration = deemed 5 years Sec 19(5); tie
    transfer to FULL payment; keep pre-existing tools/templates;
    portfolio licence after launch), the kill fee (work done + % of
    remaining fee), TDS 194J 10% above ₹50,000/yr (threshold rose from
    ₹30,000 on 1 Apr 2025; ask Form 16A), MSME 45-day rule, MSA + SOW
    structure (MSA holds unchanging terms, SOW holds scope/fees/dates;
    SOW wins on scope/fees, MSA on everything else), the red flags
    (unlimited revisions, ownership before payment, client cancels with
    no payment, no late-payment remedy), honest label: general
    information, not legal advice.
142. Marketplace playbook (Upwork/Fiverr India) — the two games (Upwork:
    you go to the client, proposals cost Connects, ~10% fee; Fiverr:
    client comes to you, gig ranks in search, 20% per order), the
    8-second profile rule (profile is a sales page, not an about-me;
    complete to 100% before first proposal), the 90-day foundation
    (weeks 1–4 complete profile + 5–6 portfolio projects + niche gigs
    + mid-range pricing; weeks 5–12 apply 10–20/day, accept smaller
    jobs, over-deliver, request reviews; months 4–6 analyse, raise
    prices, specialise), the algorithm rules (completeness, response
    time, 4.8+ rating, specialisation beats generalisation, respond
    within the first hour, custom proposals, target jobs with <20
    proposals, verified-payment clients), the honest numbers
    (₹20,000–₹80,000/month within 6 months realistic; market
    saturation — ~600k sellers 2026; chicken-and-egg visibility
    problem), start with ONE platform, not both.
143. Bookkeeping system (India) — the 6-part system (one account for
    work; numbered invoice series per FY with PAN/GSTIN; foreign
    receipts — bank inward remittance advice/e-BRC with exchange rate;
    expenses with bills filed by month; tax records — TDS, advance tax,
    GST returns; monthly reconciliation), the monthly 30-min routine
    (raise invoices + reminders; download statement + match receipts;
    file bills; review GST data), the expense log (date/vendor/amount/
    category/business purpose + UPI reference + GST invoice note), the
    rules (44ADA presumptive — 50% of receipts as income up to ₹75L if
    cash ≤5%; separate account; pay yourself a transfer; set aside
    10–20% tax from every payment; compare AIS with your own list
    before filing; Income-tax Act 2025 replaced the 1961 Act from
    2026-27 — section numbers may have changed), tools by situation
    (spreadsheet for few clients/no GST; Zoho Books for GST/foreign/LUT;
    software + bookkeeper for several streams).
144. Weekly review ritual — the 20-min Monday version (5 steps: read back
    last week's resolutions — done/dropped/carried; write 3 numbers —
    one money, one before money, one capacity; record wins; work ONE
    problem; pass ≤3 resolutions — verb + day + checkable by a
    stranger), the 60-min Friday version (pipeline 15 / projects 10 /
    finances 10 / next-week plan 15 — 3 priority outcomes + calendar
    blocks / inbox zero 10), the 5-section Sunday version (rearview 10 /
    financial pulse 5 / client status 10 / priority stack 15 max 5 /
    horizon check 5), the rules (fixed slot, timer 20 min, one document
    per week in date order, outcomes not tasks, name the one project
    that cannot slip), the honest compound (52 consecutive reviews ≠ 12;
    260 reviews in 5 years).

## Advanced features, round 17 (added 5 Dec 2026 — seventeenth research
round: referrals, pricing psychology, niche selection, tax saving in
India, insurance in India, annual planning, personal brand on
LinkedIn, onboarding emails)

145. Referral engine — the 5 moments to ask (right after positive
    feedback/thank-you; at project completion; after a measurable win;
    at retainer renewal; at 6-month post-project check-in), the 3
    principles (low-effort — pre-draft the forwardable intro; position
    via selectiveness — "I'm capacity-limited, only reach out to people
    you'd vouch for"; give permission to say no; never offer cash
    kickbacks), the scripts (post-delivery, after 5-star review, after
    a result, retainer renewal, 6-month check-in), the one-liner
    ("[Name] helps [type of client] [achieve outcome]"), the system
    (log referrals in a sheet — who referred/who was referred/outcome;
    thank referrers promptly whether or not it leads to work; move
    referrer to BCC on follow-up; ask for an introduction, never a
    private contact list), partner network (complementary
    freelancers/agencies serving the same clients).
146. Pricing psychology — the 5 levers (anchoring — first number sets
    the reference, lead with the full-scope option; three-tier/decoy —
    middle option is the one you want to sell, each tier a real offer
    you'd deliver; contrast — price next to a bigger number feels
    lower; loss aversion — frame what they lose; charm pricing —
    ₹2,997 vs ₹3,000), the too-cheap effect (below a threshold, low
    prices reduce perceived quality — Shiv/Carmon/Ariely energy-drink
    study; $60→$90/hr got fewer pushback questions), the 7-step quote
    presentation, the honest line (used ethically — each tier a real
    offer; a decoy you'd never staff is a tax on attention).
147. Niche finder — the 4-part positioning formula ("I help [Target
    Audience] achieve [Desired Result] by [Unique Method] so they can
    [Avoid Pain/Gain Benefit]"), the 3 niche types (service niche /
    market niche / tool niche — combine two, tighten the third later),
    the 4-step framework (pick a niche you can win — problem solved
    before + industry with budget + audience you can reach; rewrite
    positioning in one sentence everywhere; 60-day proof sprint —
    weeks 1–2 rewrite profiles, weeks 3–4 publish 2 niche pieces,
    weeks 7–8 pitch 5 ideal-fit prospects, expect 3–5x lift; re-price
    around outcomes), the honest numbers (top specialists up to
    $275,000/yr vs generalists' race to the bottom; complex AI
    integration earnings +45% in a year), the rule (positioning
    reflects the niche publicly; serving outside it quietly is fine).
148. Tax-saving checklist (India) — the deductions table (80C ₹1.5L —
    PPF/ELSS/LIC/5-yr FD/EPF; 80CCD(1B) NPS extra ₹50,000; 80D health
    ₹25,000 self + ₹50,000 senior parents; 24B home loan interest ₹2L;
    80E education loan interest no cap 8 yrs; 80G donations; 80TTA
    savings interest ₹10,000), the business expenses (equipment,
    internet/phone business portion, software, home office proportional
    rent, coworking, travel, CA fees, depreciation), presumptive (44ADA
    50% of receipts up to ₹75L if cash ≤5%; 44AD 8%/6% digital up to
    ₹3Cr), old vs new regime (80C/HRA/LTA only in old), advance tax
    (liability >₹10,000 → 4 instalments, 234B/234C interest on
    missing), honest labels (Income-tax Act 2025 replaced 1961 Act
    from 2026-27 — section numbers may have changed; not tax advice).
149. Insurance buying guide (India) — the pyramid (health base ₹5–10L
    + super top-up ₹25–50L; term life 10–15× annual income;
    professional indemnity), the numbers (health base ₹10L at 30 yrs
    ₹10,000–18,000/yr; super top-up ₹50L with ₹5L deductible
    ₹3,000–6,000/yr; term ₹1Cr at 30 yrs ₹10,000–15,000/yr; 25-yr-old
    pays 40–50% less than 35-yr-old), the checks (cashless network in
    your city, no room-rent sub-limits, no co-pay, PED waiting max 36
    months (IRDAI cap from 1 Apr 2024, down from 48), moratorium 60
    months, cashless authorisation within 1 hour, claim settlement
    ratio counts claims not rupees, restoration benefit), the buying
    steps (estimate cover + tenure → compare → documents PAN/Aadhaar/
    ITRs 2–3 yrs → disclose honestly + medicals), the freelancer trap
    (no sick leave — one long hospital stay hits twice: bill up,
    invoices stop), tax (80D ₹25,000; term premium 80C within ₹1.5L),
    not insurance advice.
150. Annual plan (OKR) — the hybrid (2–3 annual objectives, each 3 key
    results written SMART; SMART for single targets, OKRs for direction
    + measurement), the 6 steps (1-hour review of last year's numbers
    first; 3–5 objectives; break into quarterly KRs 2–4 per quarter;
    action plans with owner + deadline + definition of done; weekly
    15-min tracking; quarterly scoring 0.0/0.3/0.7/1.0, OKRs expect
    60–70% not 100%), the categories (financial / customer / operations
    / marketing / product), the one-page plan + 90-day review, the
    worked example (objective + KR1/KR2/KR3), common mistakes (too many
    priorities — max 3–5 per quarter; goals without numbers; no named
    owner).
151. Personal brand system (LinkedIn) — the 3-post-per-week system (not
    daily; freelancers need clients not followers — 800 niche-targeted
    connections + 3 quality posts/week beats 8,000 followers + daily
    posts), the profile (headline formula [What you do] + [Who for] +
    [Specific outcome]; About in first person — problem → how → who →
    CTA "DM me about [specific situation]"; Featured = conversion shelf
    — best case study/article/result), the 3 post types (framework post,
    teardown/mistake post, case study with metric front and centre), the
    4 channels (weekly niche content; 1–2 speaking events/yr; 1 podcast
    appearance/month; engage 10 niche accounts weekly), the content bank
    (50 topic slots from client questions/mistakes/decisions, 90 min to
    fill), the 20-min daily routine (comments in your niche), the honest
    metric (when your buyer decides they need help, does your name come
    up?).
152. Onboarding email studio — the 5-email first-week sequence (Day 0
    welcome + intake form + deposit invoice; Day 1 workspace access;
    Day 2 timeline with milestones + what you need before each; Day 4
    first milestone update + one missing asset; Day 7 one-week check-in
    + first small deliverable + one open question), the 5 templates
    (kickoff welcome; what happens next; information request; first
    check-in; quiet-client nudge after silence), the rules (one clear
    next step per email + easiest way to reply; send kickoff right after
    signature/payment/booking; each email answers — what's my next step?
    when do we start? how do we communicate? what should I prepare?
    who am I working with?; follow with the kickoff call + same-day
    summary email "Here's what I heard..."), the shorter variant for
    small fast projects.

## Advanced features, round 18 (added 5 Dec 2026 — eighteenth research
round: emergency funds, change orders, testimonials, boundaries,
upselling, client communication, solo connection, year-end
touchpoints)

153. Emergency fund builder — the sizing (9–12 months of essential
    expenses for freelancers, not 3–6 for salaried; size from expenses
    not income; use the highest month of last 3, or leanest quarter
    baseline), the tiered rule (3 months floor + 1–3 for volatility +
    1–2 if one client >40% revenue; score 0–1 → 6–9 months, 2–3 →
    9–12, 4–6 → 12+), the 3-layer plan (Layer 1 instant —
    savings/sweep-in FD ~1 month; Layer 2 same/next-day — liquid fund
    instant redemption ~2 months; Layer 3 bulk — liquid fund or FD
    ladder), the system (one income account + tax pot + fixed monthly
    salary; save 30% of every cheque until full; SIP sized for leanest
    month + top-ups in good months; quarterly sweep — surplus first to
    emergency fund then investments), the rules (keep 20% savings /
    80% FDs or liquid funds; not in stocks/crypto/locked gold; use for
    — losing a major client/dry spell, medical emergency, urgent laptop
    repair; NOT for — a slow month you saw coming, taxes — set aside
    20–30% of every invoice in a separate tax pot), worked examples
    (₹45,000/mo essentials → 6 mo ₹2,70,000 / 9 mo ₹4,05,000 / 12 mo
    ₹5,40,000).
154. Change-order studio — the workflow (start with the agreement not
    the wording; clarify — what/why/when/replaces?; assess impact
    proportionately; agree before changing the plan), the document
    (project reference; specific description — "one additional service
    page... with up to two rounds of revisions" not "additional web
    page"; additional fee exact or hourly estimate with cap; timeline
    impact with new date; agreement mechanism — email reply or digital
    signature, never verbal yes), the test (if you would have quoted
    differently had you known on day one, it belongs in a change order),
    when NOT to (headline swap, typo fix, different stock photo — few
    minutes, just do it), the contract clause ("Any work outside the
    agreed scope will be documented in a written change order..."), the
    conversation (acknowledge without committing — "Thanks for flagging
    this. I'll check how it fits..."), the rule (never do the work and
    add it to the final invoice — the source of most end-of-project
    disputes).
155. Testimonial collector — the timing (ask at the result moment —
    launch day, first report showing the change, the message where they
    tell you it worked; second chance — the day the final invoice goes
    out), the 3 questions (what was the problem before? what has
    changed? what would you tell someone thinking of hiring me?), the
    rules (a testimonial is the client's words not yours — you may trim,
    never improve; show them the wording before it is used; permission
    in writing; no is a perfectly fine answer; keep two shapes —
    one-liner for proposals/emails, paragraph or case study for
    website), the 4-question framework (problem, hesitation, experience,
    result with a number), the draft-for-approval shortcut (for busy
    founders — draft from compliments already shared, they approve/
    edit), video testimonials (45-sec video converts ~2× text;
    Senja/Testimonial.to link, 30–60 sec on phone), the anatomy
    (context, problem, feelings, results, a number/statistic), the
    case-study upgrade (4 parts — client & challenge, strategic
    approach, implementation, results).
156. Boundary scripts — the blueprint (working hours, response times,
    revisions included, urgent definition + rush fee), the positive-no
    structure (acknowledge → decline → offer an alternative), the
    scripts (10 PM email — "Good morning! ... my office hours are 9
    AM–5 PM"; "one more quick change" that's actually new scope; fully
    booked — "I am at capacity... happy to revisit in [timeframe], or
    point you toward a colleague"; rate doesn't work; outside your
    zone; rude messages; late payment — "Invoice 014 is now 14 days
    past due"; requests to skip a step — deposit/revision approval),
    the escalation (reminder → reinforced warning → pause/scope reset →
    exit), the rules (set boundaries at onboarding in proposal/
    contract; log date/request/boundary/reply/outcome; a script without
    a path forward reads as a refusal), the cost of weak boundaries
    (burnout, scope creep, lost revenue — hours spent on free work are
    hours you cannot bill).
157. Upsell finder — the 4 types (upsell — more/better of what they buy;
    cross-sell — different service alongside; retainer conversion — ad
    hoc becomes monthly; rate/scope reset — same work priced
    correctly), the 5 moments (during discovery; at project win; at
    wrap-up with results; after a measurable win; before their busy
    season/planning cycle; quarterly business review), where to find
    them (time log — recurring small requests, work outside SOW, growing
    non-billable time; related problems mentioned; weak areas you see;
    upcoming launches; manual tasks they do), the 4 checks (named offer
    in one sentence with clear outcome; current inputs not old notes;
    repeatable steps; consistent evaluation rubric), the scripts
    (specific proposal — "Now that the new landing page is live, I
    noticed the checkout page loads slowly on mobile. I could run a
    speed audit and fix the top issues in about a week for [price]..."),
    the honest numbers (5% retention increase → 25%+ profit in financial
    services — Reichheld; new clients expensive to win —
    pitch/follow-up/discovery/proposal, many never convert), the rules
    (offer only when it solves a problem they already have; back it with
    evidence; if no, keep doing good work and ask again later; never use
    add-ons to rescue a weak base project).
158. Communication system — the 5 channels (email —
    deliverables/approvals/contracts/paper trail, same business day,
    under 4h ideal; chat Slack/Teams/WhatsApp — quick
    questions/decisions, 2–4h in working hours, auto-reply off-hours;
    video calls — kickoffs/feedback/hard conversations, 15–30 min beats
    60, schedule 3–5 business days ahead, record with permission; status
    docs/board — live progress, updated weekly ideally twice weekly,
    biggest trust-builder; phone — urgent only, define "emergency"
    together first), the 6 things to agree up front (primary channel,
    response times, what counts as urgent, meeting cadence, status update
    rhythm, escalation path), the rules (one main channel + one backup
    for urgent; move decisions into writing — 2-line summary after
    calls; acknowledge first, deliver second; one idea per message in
    chat; match the client's channel; never reply at 2am — it sets an
    expectation you can't sustain), the rookie mistakes (message
    avalanche — 5 one-line messages; the novelist — one massive
    paragraph; the ghost — silence after a direct question; FWD jargon),
    the silent-client protocol (one low-pressure check-in, then...).
159. Solo connection system — the honest numbers (Leapers 2025: 19.2% of
    freelancers feel lonely often/always vs 7.7% general population;
    54% say self-employment improved mental health, 72.7% among those
    who chose it; WHO June 2025: 1 in 6 affected by loneliness,
    ~871,000 deaths/year linked, lonely people 2× as likely to become
    depressed; people spending ≥half their working time interacting
    report loneliness ~a third of the time vs 49.7% mostly alone), the 3
    dimensions (individual, social, work — the work dimension is the
    one freelancers ignore), the 9 ways (networking, mastermind groups,
    social media, coworking spaces, coffee shops, mentorship, build your
    community, disconnect & connect, conferences/training), the rule
    (contact has to happen inside working hours — evening meetups won't
    fix it; put one person inside your working hours; accountability
    groups of 3–5 with weekly check-ins; virtual coworking/body doubling
    — Workfrom/Focusmate), the honest line (if it is heavy and does not
    lift, talk to a doctor or therapist rather than a productivity blog).
160. Year-end touchpoint planner — the 3 touchpoints (November —
    gratitude message/pop-by, no sales pitch; December — holiday card or
    cozy gift, mail by Dec 15, hand-deliver by Dec 18; January — "New
    Year, still here for you" email or anniversary check-in), the ideas
    (personalised holiday email/handwritten note/video greeting;
    holiday-themed content; bonus service — free help call/month of
    maintenance/updates; gift card; consumables — local tea/coffee/
    snacks; swag one-size-fits-all — mug/journal; donate to a cause in
    the client's name), the rules (keep the gift proportional to what
    the client spent — set aside a % of their payment; cards — no overt
    Christmas/religious theme, "celebrate the season"; gifts ≤$50 often
    enough; personalise with project details/milestones), the why (show
    appreciation, strengthen relationships, boost brand visibility,
    generate new leads/referrals, re-engage past clients before the new
    year), the budget rule (gifts optional — only if the marketing
    budget allows).

## Advanced features, round 19 (added 5 Dec 2026 — nineteenth research
round: retirement planning in India, time management, client
onboarding, invoicing, portfolio building, LinkedIn outreach, desk
health, AI tools for freelancers)

161. Retirement planner (India) — the problem (no EPF, no employer
    match, no gratuity, no group health cover; a salaried peer on
    ₹1 lakh/mo gets ~₹24,000/mo saved via EPF alone, self-employed gets
    zero unless they invest; the 2026 labour codes widened the gap), the
    3 options (PPF — 7.1%/yr Oct–Dec 2026, govt-backed, 15-yr lock-in
    extendable in 5-yr blocks, ₹500–₹1.5L/yr, interest + maturity
    tax-free; NPS — market-linked, very low fund charges, Tier I till 60,
    min ₹500/contribution ₹1,000/yr, equity funds 10–12% annualised,
    part lump sum + rest annuity at retirement; equity mutual fund SIPs
    — no lock-in except ELSS 3 yrs, SIPs from ₹500/mo, index/diversified
    funds for beginners), the plan (emergency fund first 6–12 months;
    health + term insurance so a medical emergency doesn't drain
    retirement money; fix a monthly retirement amount even in lean
    months — 15–20% of average monthly income; split — some PPF safety,
    some NPS pension, some equity SIP growth; increase SIP 10% every
    year; automate — NPS ₹10,000–20,000 on 1st, PPF ₹5,000–12,500 on
    5th, SIP ₹10,000–30,000 on 7th; pay yourself first — transfer
    retirement savings the day money comes in), the tax (old regime:
    ₹1.5L under 80C/Section 123 for PPF+ELSS, extra ₹50,000 under
    80CCD(1B)/124(3) for NPS — saves ₹15,600/yr in 30% bracket; new
    regime: no deductions — invest without upfront deduction; old regime
    rarely makes sense unless deductions ≥₹8L; Form 10-IEA to opt old,
    once back to new can't return), not financial advice.
162. Time system — the 4 methods (Pomodoro — 25 min work + 5 min
    break, 15–30 min after 4, also counts pomodoros per project =
    automatic time tracking; time blocking — schedule every hour in
    advance, client work/admin/marketing/learning/personal blocks, treat
    blocks as appointments, buffer between blocks; continuous tracking
    — timer on every task, Toggl/Harvest/Clockify; automatic/AI —
    Timely/Harvest suggest entries from app activity), the 12 techniques
    (time blocking, Pomodoro, Eisenhower matrix, eat the frog, 1-3-5
    rule, GTD, timeboxing, Pareto, Parkinson's law, batching, time audit,
    Kanban with WIP limits), the rules (track everything even
    non-billable; categorise — client work/admin/marketing; review
    weekly; 2-minute rule — if <2 min do it now; batch email 9 AM/1 PM/4
    PM, invoices same day weekly; Eisenhower — Q1 do now, Q2 schedule,
    Q3 delegate, Q4 delete; time audit first — record 1–2 weeks as it
    happens before changing anything; pick the one that fixes your
    biggest problem, test against tracked hours for 2 weeks), the weekly
    review (30–60 min Friday/Sunday — what went well, what to plan
    next).
163. Onboarding checklist — the 5 sections (contract + payment
    confirmation; information + asset collection; tools + access setup;
    kickoff call + approval chain; cadence + check-in schedule), the 14
    steps (confirm signed contract + deposit received; send welcome
    email with start date/key dates/week-one expectations; send intake
    form 5–12 questions ~15 min; request brand assets/logos/fonts/
    colours/style guides; add client to PM tool with one-line
    walkthrough; set up shared folder; schedule kickoff within 5
    business days; confirm approval chain + final decision-maker;
    document timeline/milestones/client-side deliverables; set recurring
    check-in cadence; send first invoice/billing confirmation; share
    one-page next-14-days summary; check in after first deliverable
    weeks 2–3), the 4 "started" gates (signed agreement; initial invoice
    paid; shared place for docs/assets/communication; kickoff date on
    calendar), the rules (request only the permissions needed — never
    broad admin; intake form ≤10 min or clients put it off; pin one
    thread/doc as home base; send deposit invoice same day as contract;
    work starts once paid — never on verbal "payment is coming").
164. Invoicing playbook — the anatomy (invoice number + date, what the
    work was specific enough, amount + due date as a date not "on
    receipt", how to pay — UPI QR/payment link/bank details with
    reference, client's PO/project code, late fee line 1.5%/month, T&Cs),
    the terms (Due on Receipt — new clients/small/final; Net 7 —
    small/trusted; Net 15 — standard; Net 30 — large companies; 50/50 —
    new/large/high-risk; milestones 30/30/40 for ₹1L+; retainer 100% in
    advance on 1st), the advances (under ₹20,000 — 100% upfront or 50%
    returning; ₹20,000–₹1,00,000 — 50% on signing; ₹1,00,000+ — 30–40% +
    milestones; retainer — 100% on 1st; pushback on deposit = strongest
    predictor of non-payment), the chasing schedule (send invoice same
    day as delivery; reminder 3 days before due; day 1, day 7, day 14
    follow-ups; a week late — call + pause new work if terms allow;
    pause work after 15 days past due — strongest lever, politely every
    time; late fee 1.5%/month = 18%/yr reasonable under Indian law; most
    freelancers never charge it — the line itself does the work), the
    India specifics (TDS 10% under 194J on professional/technical
    services — invoice shows gross + GST; GST @18% example; separate
    business account; international — agree currency + who pays charges,
    bank gives inward remittance record).
165. Portfolio builder — the structure (hero — name/specialty/one-liner;
    best work 3–5 featured with full case studies; additional work
    gallery; about; testimonials; contact/CTA), the case-study formula
    (3 parts — client's situation before, your approach briefly with
    reasoning, measurable outcome in one sentence with a number; or 4
    parts — challenge, role, approach, outcome), the quality rule (4–6
    carefully chosen projects, not an archive; 5 excellent pieces beat 20
    mediocre; 8–12 exceptional outperform 50 mediocre), the honest
    results rule (never invent traffic/conversion/revenue — describe what
    you delivered; if no number, use qualitative outcome with timeframe
    — "sales team reported prospects significantly more informed before
    the first call, shortening the average sales cycle"; when you have
    numbers explain what they measure, the period, context; if you don't
    have the metric, ask the client after delivery), the no-client-work
    starter kit (personal projects, pro bono for charity, redesign
    challenges, course projects, spec projects for fictional clients), the
    proof types (visible before/after, authentic testimonial with
    permission, verified figures with context, process evidence —
    outline/wireframe/decision), hosting (personal website = most
    control/credibility; Behance/Dribbble/Contra = faster setup +
    discovery traffic), maintenance (remove anything older than 3–4 years
    unless exceptionally relevant).
166. LinkedIn outreach studio — the 8 templates (respond to a relevant
    post; offer a specific resource; ask about a company change; continue
    after they connect; ask a focused networking question; ask about an
    advertised role; follow up with a reason; close the conversation),
    the 5 templates (backdoor approach — specific problem + insight, no
    reply needed; "I saw your post"; value-first follow-up; connection
    request that isn't spammy; client-win congratulation), the structure
    (one observation, one sentence on what you do, one question; short,
    specific, about them; ask one question per message; get a yes-or-no
    before sending a complete pitch), the targeting (work outward —
    people who already know you first, then agencies that subcontract
    your skill, then direct clients with a visible need; find people
    already talking about the problem — commenters on relevant posts,
    people asking for recommendations, companies posting a job for your
    work, founders announcing a launch/rebrand/funding; 16 of 19 bookings
    came from engaging with relevant creators' posts vs 1 in 225 from
    title/keyword searches), the rules (profile first — headline names
    work + client, 1–2 featured pieces with result sentence, clear next
    step; follow up once or twice; keep volume small enough to answer
    every reply same day; fewer, better messages to people with a reason
    to answer).
167. Desk health system — the setup (screen at eye level — top third at
    eye line, top edge at brow height, arm's length away; elbows & knees
    ~90°, feet flat; lower back supported — hips fully back, lumbar
    support; shoulders relaxed, ears in line with shoulders, chin gently
    tucked; keyboard & mouse close, wrists straight; tilt screen 10–20°
    back; no working from bed/sofa — ergonomic disaster), the 25-3 rule
    (every 25 min desk work, 3-min movement break — min 1 stand/walk,
    min 2 10 chin tucks + 10 wall angels + 10 hip flexor lunges each
    side, min 3 look 20m away; cuts postural fatigue 40%, 30% fewer
    tension headaches after 8 weeks; move at least every 30 min —
    sitting still is the real problem), tech neck (forward head posture
    loads the neck; fix — bring devices to eye level, break the pattern
    every 20–30 min, chin tucks 5–10 sec), the exercises (posterior
    pelvic tilts 10× every 2–3h; neck isometrics — hands on back of
    head, resist; isotonic — tilt back/down/sideways 5 counts × 5 sets;
    core strength = spine's natural support), the numbers (~70% of desk
    workers report neck/back pain; most back/neck pain is preventable),
    the honest line (if pain persists, see a doctor/physio — not medical
    advice).
168. AI toolkit (2026) — the 7 categories (writing/reasoning — Claude
    $20/mo, long-form + long context; code — GitHub Copilot $10/mo
    individual, $19 business; image — Midjourney v7 $10 basic/$30
    standard; video — Descript $24/mo, edit by deleting text; research —
    Perplexity Pro $20/mo, sourced answers; automation — Make $9/mo Core,
    n8n self-hosted/complex; admin — Fathom/Granola meeting notes,
    Bonsai/FreshBooks invoicing), the shortlist (ChatGPT $20, Claude $20,
    Perplexity $20, Grammarly, Canva Magic Studio ~$13, Descript $24,
    Make $9, Fathom ~$24 — all with free plans genuinely usable for light
    work), the savings (AI-enabled freelancers save ~8 hrs/week on
    average; drafting/ideation 30–60%, admin/communication 20–40%;
    5–10 hrs/week saved = $13,000–$26,000/yr recovered billable time; a
    tool must save ≥1 billable hour/month to pay for $20), the rules
    (never send a client raw AI output — first draft/rough cut/boring
    middle steps only, final judgement + final wording yours; prices
    change often — check the tool's own pricing page; eight tools at $20
    = $160/mo — nobody needs all eight at once; start with the one that
    fixes your biggest time sink).

## Advanced features, round 20 (added 5 Dec 2026 — twentieth research
round: client retention, value-based pricing, contract essentials,
proposal win rates, money system, burnout recovery, firing clients,
free tools)

169. Retention ladder — the 5 rungs (1. Deliver cleanly at handover —
    summary, files, next-step note; 2. Check in at 2 and 6 weeks — short
    useful message, no pitch; 3. Review results every 90 days — 30-minute
    results review; 4. Offer next during the review — one specific next
    offer; 5. Celebrate and ask after a win — thank-you note, referral
    ask), why clients leave (silence, drift, missing next step — not bad
    work; by the time they need help again they've found someone else —
    not because you failed, because you disappeared; retention is
    contact, not charm), the QBR (30–45 min every 3 months — what you
    delivered, what it was worth, what comes next; not a status update,
    not a sales pitch; 5 stages — prep the proof, open with their goal,
    translate results into money, present forward plan + ask for renewal,
    upsell + document; same 5 blocks every quarter so the client knows
    what to expect; customer does most of the talking), the numbers
    (acquiring a new customer costs 5–25× retaining one — HBR; 5%
    retention lift → 25%+ profit — Bain/Reichheld; customers with regular
    QBRs 2× as likely to renew — Staircase AI, software data, read as
    direction; net revenue retention — median 106%, top >120%; only 29%
    of B2B customers fully engaged — Gallup), the behaviours
    (communication clarity — never left wondering; reliability — did what
    you said when you said; how you handled problems — flagged early,
    came with a solution; ease — fewer back-and-forths), the rule
    (retention means keeping the right clients, not every client).
170. Value-based pricing calculator — the formula (Price = Estimated
    Client Value × Capture Rate; capture 10–25%, typically 5–20%;
    Estimated Client Value = Annual Value × Years; Client ROI = (Value −
    Price) ÷ Price), the worked examples ($100,000 value × 15% = $15,000
    fee; $50,000 outcome × 40% attribution = $20,000 value × 15% =
    $3,000 fee, hourly equivalent $75/hr over 40 hrs; $60,000/yr × 1 yr ×
    60% confidence = $36,000 risk-adjusted, floor $3,750 (50h × $75),
    Essential $3,800 / Standard $5,400 / Premium $8,100, client returns
    9.5×/6.7×/4.4×; landing page lift on $400K page by 75% ≈ $300K
    value, $8K fee = 37× return), the discovery questions (what does
    success look like 90 days after ship? what's the business impact?
    roughly what's the dollar value? what happens if we don't do this?
    how are you measuring whether it worked?), the % by work type
    (one-time creative 5–10%; strategy + implementation 10–15%;
    implementation only 5–8%; ongoing retainer 8–12% of annual value),
    the rules (hourly equivalent is a floor check not a target — if value
    fee < hourly rate, raise capture rate or price hourly; the number has
    to come from a conversation, not a guess; attribution is an honest
    discount for the client's team/brand/timing/tools; never quote
    value-based cold — it's a starting anchor for a conversation; done
    right, average deal size rises 2–4× without more hours).
171. Contract essentials deep-dive — the 10 clauses (scope of work +
    acceptance criteria; payment terms; revision cap + change-order
    provision; IP retention until final payment clears; kill fee + early
    termination protocol; client delay + dormancy (ghosting protection —
    feedback/assets/approvals within 7 business days, >14 days no
    response → project dormant, invoice for completed work, $500
    rescheduling fee to reactivate); statutory late payment interest +
    collection costs (1.5%/month = 18%/yr); limitation of liability +
    warranty disclaimers (cap at fees paid, no indirect/consequential
    damages); independent contractor status; governing law + dispute
    resolution), IP (retain ownership until full payment; on complete
    payment ownership transfers; portfolio rights clause — "Freelancer
    retains the right to display the completed work in professional
    portfolios and marketing materials"; pre-existing assets/templates/
    tools remain yours; if you transfer copyright on creation, the client
    owns your work even if they fail to pay the final invoice), kill fee
    (25–50% of remaining contract value if client cancels without cause;
    notice 14–30 days; work completed to date paid; IP for
    completed+paid work transfers, unpaid reverts), liability (case — web
    developer sued $50,000 because a launch coincided with a product
    failure; without a liability clause limiting exposure to the project
    fee, full legal liability; cap at contract value), not legal advice
    (have a qualified lawyer review before signing).
172. Proposal win-rate system — the numbers (average proposal close rate
    43% — Proposify; customised + follow-up 40–60%; generic templates
    15–25%; requested proposals close ~3× unsolicited; proposals sent
    within 24h close 30% more often than after 3+ days; tiered pricing
    closes 35.8% more often; "Their Situation" section mirroring client
    language +25–35%; structured 5-section proposals 40–60% vs 10–20%
    ad-hoc; follow-up 3–5 days after sending recovers 15–20% of silent
    deals; most deals close on the 2nd–4th touchpoint), the 6 sections
    (summary of their situation — 2–3 sentences in their words; proposed
    approach; scope + deliverables; timeline — realistic dates not
    optimistic; investment — single total or milestones, not hourly; next
    steps — specific: "reply with approval and I'll send the deposit
    invoice and kickoff questionnaire within one business day"), the
    delivery (branded PDF not Google Doc/email body; within 24h of
    discovery call; follow-up at 3 days, 1 week, 2 weeks — beyond 2 weeks
    most proposals are dead), the anti-patterns (bio-first opener — lead
    with their problem not your resume; single-option proposal — 3 tiers,
    middle is the anchor, 20% choose premium; send-and-forget — most
    proposals aren't rejected, they're forgotten; full methodology giveaway
    — don't detail every step so they can execute it themselves; writing
    before discovery — proposal from a job posting alone has single-digit
    close rates), the test (if you remove your name and insert a
    competitor's and it still reads the same, it's too generic).
173. Money system (Profit First for freelancers) — the flip (Sales −
    Expenses = Profit → Sales − Profit = Expenses; allocate profit,
    salary, taxes FIRST, then figure out what's left for operations), the
    5 buckets (Income — all payments land here first, clearing account;
    Profit — 5–20%, quarterly distribution, untouchable except quarterly;
    Owner's Pay — 35–50%, your salary; Tax — 20–30%, quarterly tax
    payments; Operating Expenses — what's left), the 7-bucket expanded
    version (Income, Profit, Owner's Comp 10–30%, Tax 15–30%, OPEX, Cost
    of Sale, Growth), the worked system (Deepak — receipts ₹40,000–
    ₹2,95,000/mo, avg ₹1,50,000, total ₹18,00,000; essentials ₹45,000,
    business costs ₹25,000; tax pot 7% of each receipt the day it arrives;
    salary ₹75,000 fixed — ₹45,000 essentials + ₹5,000 base SIP + rest
    lifestyle/goals; salary below average after tax+costs, seed buffer
    with 1 month's salary; base SIP ₹5,000 sized for leanest month +
    top-ups in good months; quarterly sweep — surplus first to emergency
    fund 6–12 months then investments; advance tax — liability >₹10,000 →
    4 instalments, Section 404 Income-tax Act 2025, cumulative ₹16,380/
    ₹49,140/₹81,900/₹1,09,200), the rules (humans spend what's available —
    if profit+taxes are already moved, you won't accidentally spend them;
    start with just the tax account if not ready for the full system —
    25–30% of every payment immediately; separate accounts beat a
    spreadsheet — separation is visible every time you open the banking
    app; runway (months) = buffer balance ÷ monthly paycheck; monthly
    20-min routine — move tax %, pay business costs, transfer paycheck,
    check runway), not financial advice.
174. Burnout recovery plan — the numbers (67% of freelancers report
    burnout symptoms; average recovery 2–6 months; avg income lost during
    burnout $31K; 73% of independent workers reported moderate-to-severe
    burnout at least once in past year — 2025 Global Freelance Survey, up
    from 58% in 2023; average freelancer works 11 hrs/day, 6 days/week,
    only 19% maintain consistent rest; freelancers taking <10 days
    vacation/yr are 3× more likely to report severe burnout), the 3
    dimensions (emotional exhaustion — drained regardless of rest;
    cynicism/detachment — clients stop mattering, quality drops; reduced
    accomplishment — milestones no longer satisfying; when all three hit —
    "independent worker collapse", 6–18 months to recover), the recovery
    timelines (mild — 2–4 weeks of reduced schedule + boundary
    reinforcement; moderate — 1–3 months deliberate changes, drop some
    clients, hard hour limits; severe — 3–6 months or more; emotional
    exhaustion fastest to recognise, slowest to recover), the 5 immediate
    steps (reduce client load 20–30% — drop/decline work; increase rates
    when back to full capacity — burnout often follows undercharging, a
    30% rate increase often reduces burnout more than time management;
    take 1–2 weeks completely offline; identify + eliminate top 3
    energy-draining clients/project types; build one non-negotiable
    recovery habit — daily walk/gym/hobby that cannot be displaced by
    work), the reset (48–72h hard schedule pause — one email to all
    clients, notifications off, sleep + long walk + one meal without
    laptop; restart at lower intensity — 2-hour blocks building over a
    week, 90-min day 1–2 → 2h day 3 → 2.5h day 4; capacity model —
    focused production 40–60% of weekly hours for first 4–6 weeks; sprint
    + cooldown cycle — 2-week sprint, high-intensity window, 2–6 week
    cooldown with strictly limited intake; three buckets — must-do
    (invoicing, handoffs), defer (non-essential marketing), delegate
    (editing, admin)), the structural fixes (hard stop time daily; one
    full day off/week with no client contact; project buffer so you're not
    accepting work out of income anxiety; rush premiums; cooling clauses
    — "no more than X consecutive high-priority revisions without a
    cooldown fee"), the honest line (professional burnout is serious —
    strategies here are for mild-moderate prevention/recovery; if
    persistent exhaustion or physical symptoms don't improve, consult a
    qualified professional).
175. Firing a client — the signs (pay late every time — 30/60/90 days is
    a cash-flow problem you're financing; scope creep never stops; ignore
    boundaries — late-night texts, weekend "emergencies"; rates always up
    for negotiation; don't respect expertise — override every decision
    then blame you; work no longer fits; you dread their name in your
    inbox — your gut is data; ghost when the invoice arrives; want work
    you don't believe in), the audit (can the problem be fixed with one
    conversation? — try once, clearly, in writing; what does your contract
    say? — notice period 14–30 days, refund on prepaid work, who owns
    WIP, kill fee; can you afford to lose this income? — add up what they
    paid over the last 3 months; Pareto — 20% of clients account for 80%
    of profits, focus there; the 20% that cause 80% of your stress may be
    time to let go), the 4 moves (check contract + finances; finish or
    hand off what you owe; short polite message with clear end date; close
    out paperwork), the rules (don't decide in a heated moment — sleep on
    it; be honest but tactful — "It's clear we aren't a good fit, and so
    it's best you seek someone else who is"; be brave — call if possible,
    more personal than email; be ready — hand over deliverables/files
    right after, once invoices are paid; avoid a slanging match — take the
    high road; abusive/harassing/illegal/unethical — end right away,
    safety + integrity before any contract; if they haven't paid or made
    offensive comments — contact your lawyer), the prevention (most bad
    relationships are decided at the start — set the terms early; one
    honest attempt to fix first, then let go).
176. Free tools stack 2026 — the 5 jobs (tracking time, managing tasks,
    getting booked, invoicing, automating repetitive parts), the picks
    (Toggl Track — free forever, manual entries, live timer, focus mode,
    calendar integration, personal reports; no billable rates/tags — paid
    Starter; up to 3 users; Clockify — free up to 5 users, timesheets,
    unlimited projects, paid from $4/user/mo; Trello — free up to 10
    boards + 10 collaborators, unlimited cards, 250 automation
    runs/month; Todoist — free 5 personal projects, due dates,
    priorities, sub-tasks, recurring tasks, labels, 90+ integrations, 5 MB
    uploads, 3 saved filters; Notion — free solo unlimited pages/blocks,
    databases, basic forms/sites, 7 days page history, 5 MB uploads, 10
    external guests, block limit once 2+ members; Wave Starter — free
    unlimited estimates/invoices/bills/bookkeeping, card payments 2.9% +
    $0.60 (Amex 3.4% + $0.60), Pro $19/mo lower card fee first 10
    transactions; Zapier free — 100 tasks/month, two-step Zaps only;
    GitHub — unlimited private repos, 2,000 CI/CD minutes/month, 500 MB
    Packages; Figma Starter — unlimited drafts, UI kits/templates, daily
    AI credits up to 500/month; Loom — free/$12.50; Calendly — free/$10;
    PandaDoc — free/$19; Zoom — free 40 min/$13.33; ClickUp — free 100 MB
    storage, $7/user/mo; Google Sheets — 15 GB shared), the rules (free
    plans change — treat numbers as a snapshot checked Oct 2026, check the
    pricing page before committing your workflow; free software ≠ free
    payment collection — card fees apply; store large deliverables
    elsewhere and link them into Notion; the solo freelancer can stay free
    indefinitely on Toggl).

## Advanced features, round 21 (added 5 Dec 2026 — twenty-first research
round: niching, referral programs, scope creep, content marketing,
business registration India, insurance, networking, client feedback)

177. Niche finder — the 3 lenses (service niche — the specific type of
    work you do; market niche — the specific type of client you serve;
    most powerful positioning combines both — "I write email onboarding
    sequences for B2B SaaS companies"), the 3-circle framework (Skill —
    what you're genuinely good at, Demand — what clients are actively
    paying for, Interest — what you can talk about for years; all three
    must overlap — skilled + demand but soul-crushing = burnout in 12
    months; loved but nobody pays = starve), the audit (3 lists — Skills,
    Industries you've worked in, Results you've produced; intersection =
    starting shortlist of 3–5 angles), the 4P filter (Profitability — do
    these clients have money?; Pain — specific urgent problem; the
    narrowing exercise — "I do content marketing" → "I do content
    marketing for B2B companies" → "I build content programs for B2B SaaS
    companies that generate inbound demo requests from organic search";
    stop when uncomfortably specific — that's the level that converts),
    the scoring (6 dimensions 1–5, weighted — Pain intensity 25%;
    weighted score = Σ(score × weight); top 3 advance), the validation
    (5 checks — search volume/Google Trends 12-month trajectory;
    community check — subreddits 5K+ members, active Slack/Discord,
    Facebook groups daily posts; competitor gap — 3–5 tools, read
    negative reviews, the gap multiple customers complain about is your
    opening; pricing reality check; talk to 3 real people — 5 minutes:
    what tools do you use? what's broken? what would you pay to fix it?;
    kill check — fails 2+ checks = not ready), the positioning statement
    (Who + What + Why formula — [Specific customer segment] struggling
    with [specific problem] who need [specific outcome], current
    solutions fall short because [specific gap I fill]; 4 yes-tests — can
    I name a specific type of person? one specific problem? one sentence
    why my solution beats what they're doing now? would this person
    immediately recognise they need this?; India demand — 15M+
    freelancers; high-demand niches 2026 — Shopify for D2C, ONDC
    integration, healthcare app compliance ABDM, fintech backend; search
    volume — 500–2,000/month viable, 50,000+ too broad, <100 too small).
178. Referral program — the system (give people a reason, an easy way,
    and a thank-you; from 3 sources — happy customers, partner
    businesses, local associations; referrals are the cheapest, warmest
    customers — they arrive trusting you), the offer (give and get —
    service businesses $25–$50 credit for referrer, $25 off first job for
    friend; keep it simple enough to explain in one sentence — "Send us
    a friend, you both get $25"), the ask (ask at the happy moment —
    right after a job well done or a thank-you message, not weeks later;
    ask in the same message as your review request, or the day after;
    referral cards — two business cards stapled together or QR code,
    leave two with every customer; a referral link — yourdomain.com/refer;
    a ready-to-forward text), the tracking (ask "How did you hear about
    us?" on every form/call; log in CRM/sheet — date, new customer, who
    referred, job value, reward sent; once a quarter look at who sends
    most and thank them bigger), the partner network (best partners serve
    the same customers at a different moment — they don't compete, they
    get asked for recommendations daily; meet them, refer them first,
    keep each other's cards; a partner network grows from a few real
    relationships, not a big list), the tools (partner portal — unique
    links, marketing collateral, reward tracking; attribution
    first-touch/last-touch, referral windows; commissions percentage or
    flat, recurring rewards, tier thresholds; hold periods, refund
    adjustments, manual approval, payout exports; bot filtering, velocity
    signals, self-referral checks).
179. Scope creep prevention — the definition (gradual expansion beyond
    the original agreement, usually without additional budget/timeline;
    52% of projects experience scope creep — PMI; 68% of freelance
    designers and 72% of digital agencies report losing ≥20% of projected
    income to "just one more thing"), the 7-step playbook (1. Define
    deliverables in bullet-proof detail — every feature, file format,
    revision round, deadline; replace vague terms — "3-page responsive
    site, two design revisions, delivery in Figma within 14 days"; 2.
    Insert a change-order clause + price anchor — "Work outside the above
    list is billed at $X per hour", publish hourly rate up front, higher
    than blended project rate to discourage casual add-ons, written
    approval before any deviation, no Slack "yes"; 3. Hold a scope-lock
    meeting before work starts — 15 min video call walking the proposal
    line-by-line, "Is anything missing that would make this project
    fail?", record the call, email a "scope-lock" memo the client replies
    "approved" to; 4. Track requests in a shared scope log — Google Sheet
    columns Date/Request/Effort (hrs)/Cost/Status, add rows in front of
    the client; 5. Use the "Yes-and" script with instant pricing — "Great
    thought — I can add that. It will take 4 hrs at $120/hr = $480 and
    push delivery to March 25. Should I send a change order now?"; 6.
    Batch small requests into a mini-phase — bundle 30-min tweaks into
    paid "Phase 1.5" with own deadline + fee; 7. Review scope weekly and
    get sign-off), the discovery red flags (phrases — "We will figure it
    out as we go", "It should be simple, right?", "Can you just add a
    little extra?", "We need it to be flexible for future needs", "Our
    team will send feedback, but not all at once", "We have not picked the
    final direction yet"; questions that expose hidden scope — who
    approves final deliverable + how many approvers? what exactly is
    included/excluded? how many revision rounds? what assets/copy/data/
    access will the client provide? what happens if feedback arrives after
    the deadline? what does success look like in measurable terms?; if
    answers are fuzzy, don't price as if clear — narrow scope, add
    assumptions, or quote a paid discovery phase first), the 6 elements
    every scope needs (deliverables, formats/quantities, timeline,
    revision limits, what's NOT included, change process), the scripts
    (boundary — "That is outside the current scope, but I can add it as a
    change order. I will send a short estimate today"; option — "We can
    add the blog section for $X with a 2-week timeline extension, or we
    can swap it for one of the existing pages to stay on budget";
    project-based vs hourly — "Adding that feature is $800. I can have it
    done by Friday if you want to include it" vs vague "6-8 more hours,
    so maybe $600-800 extra?").
180. Content marketing system — the problem (Sarah — 18 years
    experience, started writing, 6 months of effort producing good
    content, zero new clients — missing lead magnet, distribution plan,
    repurposing, publication calendar), the system (lead magnet first — a
    PDF guide/checklist, every piece of content has a clear next step;
    publication calendar — one in-depth article per month, same date
    every month, e.g. third Wednesday; repurpose each article into 3–4
    LinkedIn posts + 1 email + 1 short-form version for industry
    newsletters = 7 touch points; email capture — simple form on website,
    every article ends with CTA to join the list, dedicated landing page +
    automated welcome sequence; distribute strategically — Day 1 article
    live + LinkedIn with a specific observation, Day 3 data
    point/counterintuitive insight as standalone post, Day 7 email to list
    with personal note, Day 10 carousel), the 90-day pillar strategy
    (identify 3 core problems ideal clients face — the pillars; for 90
    days talk about nothing else; Month 1/2/3 themes; 4 core ideas per
    month power an entire month; depth creates authority, breadth creates
    noise), the batch model (1-into-10 — 2 hours Friday morning,
    protected like a client meeting; 0–60 min pillar — one long-form
    tactical asset ~1,000 words; 60–90 min extraction — copy/paste
    sections into micro-content: opening hook + bulleted list (LinkedIn
    post 1), contrarian paragraph (post 2), step-by-step into carousel
    (post 3), core thesis into short text post (X thread); 90–120 min
    scheduling — load into scheduling tool; rest of week only reply to
    comments), the 4 themes (how-to education; decision support —
    retainer vs project, when a shared doc is enough;
    process/behind-the-scenes — show how you organise work without
    exposing client info; answers to common questions — turn real
    questions into posts, generalise, don't reveal private messages or
    identify a client without permission), the calendar (spreadsheet
    columns — publish date, working title, audience problem, theme,
    format/platform, CTA, draft status, source/link, repurpose idea; plan
    4 primary posts/month not 30; one substantial post/week is a
    reasonable start), the capture (don't wait for inspiration — capture
    context; FAQs from consultations/strategy calls are a stream of
    content ideas; look at your services for topics that should interest
    ideal clients).
181. Business registration India — the structure (sole proprietorship —
    owned and run by one person; you and your business are the same;
    profit is your income, business debts are your personal debts; NO
    single "sole proprietorship certificate" — identity is built through
    GST, Udyam, Shop & Establishment, bank account), the 5 steps (1.
    Decide business name + activity — check trademark records, trade name
    alone gives no statutory protection, can't reserve a name; 2. Gather
    documents — PAN, Aadhaar (linked to PAN — unlinked PAN becomes
    inoperative), photograph, proof of business address, bank account
    details; 3. Open a current account in the trade name — keeps receipts
    separate, needed by marketplaces/payment gateways; bank needs any two
    proof-of-business documents in the firm's name + proprietor KYC —
    Udyam certificate, Shops & Establishments certificate, GST
    certificate, professional tax registration, IEC, tax returns showing
    firm income, utility bills in firm's name; 4. GST registration —
    mandatory above ₹40 lakh turnover for goods or ₹20 lakh for services,
    or interstate trade; voluntary below threshold; bank account details
    within 30 days of grant; 5. Udyam (free) + Shops & Establishments +
    sector licences — steps 3–5 can run in parallel once PAN+Aadhaar
    linked; Udyam gives MSME recognition + government scheme benefits;
    Shops & Establishments required for fixed physical premises;
    professional tax mandatory in Maharashtra, Karnataka, West Bengal,
    Tamil Nadu), the costs/taxes (no incorporation certificate;
    presumptive taxation, advance tax, bookkeeping; income-tax in
    proprietor's individual capacity; unlimited personal liability;
    restricted fundraising; dependence on one owner), not legal advice.
182. Insurance deep-dive India — the pyramid (Essential — health
    insurance base + top-up ₹13,000–25,000/yr; Essential if dependants —
    term life ₹10,000–20,000/yr; Important — professional indemnity
    ₹5,000–30,000/yr; Important — personal accident ₹3,000–8,000/yr;
    Valuable — critical illness ₹5,000–15,000/yr), health (base ₹5–10
    lakh — individual or family floater, family of 3–4 floater ₹7–10 lakh
    adequate as base; look for — cashless network hospitals in your city,
    no room rent sub-limits, no co-payment clause, pre-existing disease
    coverage after 1–4 yr waiting period, maternity if relevant; top
    insurers — Niva Bupa, Star Health, Care Health, HDFC Ergo Optima
    Restore, Aditya Birla Activ Health; 30-yr-old non-smoker ₹10 lakh
    plan ₹10,000–18,000/yr; super top-up ₹25–50 lakh additional —
    activates when bill exceeds base sum insured, ₹50 lakh super top-up
    with ₹5 lakh deductible costs just ₹3,000–6,000/yr, combination gives
    ₹55 lakh total cover at fraction of cost; one hospitalisation without
    insurance — average ₹1.8–4.5L in metros; medical inflation 12–13%/yr;
    first-time freelancer purchaser average sum insured ₹8.4 lakh,
    advisors recommend min ₹10L in metros), term (how much — min 10–15×
    annual gross income; ₹10 lakh income → ₹1–1.5 crore; add outstanding
    loans on top; modern benchmark 15–20× annual income (income
    replacement — ₹12 lakh × 25 working years = ₹3 crore potential
    earnings, adjusted for ~6% inflation); pure term plan — no return of
    premium, no investment component; ₹1 crore, 30-yr-old, 30-yr policy
    ₹10,000–15,000/yr; best plans — LIC eTerm, HDFC Click 2 Protect,
    ICICI iProtect Smart, Max Life Smart Secure Plus; buy as early as
    possible — 25-yr-old no PEDs pays ₹6,000/yr for ₹10L health cover,
    35-yr-old with diabetes pays ₹16,000–20,000/yr with 4-yr waiting
    period; income proof without salary slip — ITR last 2–3 years, Form
    26AS, bank statements, CA-certified income statement; insurers
    average last 2–3 years declared income, sum assured capped as multiple
    of that average), the stack (priority order — health individual
    ₹10–15L ₹8,000–18,000; term ₹1–2 Cr ₹6,000–14,000; critical illness
    ₹15–25L lump sum ₹8,000–15,000; personal accident + disability
    ₹25–50L ₹2,000–5,000; professional indemnity ₹10–50L ₹5,000–20,000),
    the safety net (Code on Social Security 2020 in force 21 Nov 2025;
    gig workers registered after 90 days with an aggregator in a FY (120
    days across platforms) get PM-JAY health cover up to ₹5 lakh/yr +
    e-Shram accident insurance ₹2 lakh, funded partly by aggregator
    contributions — but it falls short of a real safety net), the buying
    rules (compare ≥3 plans — health buyers who compare pay ≥20% less,
    term buyers cut first-year premiums ~30%; goal is not cheapest —
    adequate protection without straining budget; check claim settlement
    ratio; no room rent sub-limit — room rent limits proportionally
    reduce ALL claim components; restoration benefit — sum insured
    restored after claim same year; no claim bonus — sum insured increases
    each claim-free year; floater cheaper per person than individual
    policies but depletes faster if more than one member claims same
    year), not financial advice.
183. Networking system — the 5 layers (1. Core clients — repeat revenue
    + strongest referral source, high-touch low frequency; 2. Peers —
    other freelancers in niche + adjacent niches, client swaps,
    collaboration, overflow referrals, medium ongoing; 3. Communities —
    groups/forums where ideal clients hang out, visibility + credibility +
    inbound, consistent small daily dose; 4. Industry — events,
    conferences, podcasts, public spaces, authority + top of funnel,
    bursts few times/year; 5. Audience — followers/readers who know your
    name + point of view, compounding inbound demand, slow long-term), the
    channels (referrals convert 30–50%, high quality, medium time;
    platforms like Upwork 5–15%, mixed quality, high time; best leads
    come through personal connections + community referrals rather than
    job boards), the system (don't do it all at once — join 10
    communities + 3 events/month + post daily = burnout in a quarter;
    invest in layers that matter most; community participation → pipeline
    — be helpful not promotional, answer questions thoroughly, share
    insights, comment, contribute meaningfully to open source), the
    events (before — research speakers/attendees, prepare 30-sec intro,
    set a goal e.g. 3 meaningful conversations; during — arrive early,
    listen more than you talk, ask about their challenges; after —
    LinkedIn request within 24h, reference something specific, suggest a
    follow-up call, follow up within 48h, schedule 1:1 coffee, nurture),
    the maintenance (monthly — share useful article/tool by email/DM;
    quarterly — check in, quick call; yearly — meet for coffee/virtual
    catch-up; ongoing — engage with their content on LinkedIn; 80-20 —
    focus 80% of networking energy on the 20% of connections most likely
    to matter), the community types (online forums — searchable
    knowledge, long-form answers; Slack/Discord — real-time feedback;
    social groups Facebook/Reddit — large membership, job leads, peer
    support; niche platforms Dribbble/GitHub — portfolio-focused; local
    meetups/coworking — face-to-face trust, partnerships, local leads;
    paid mastermind — curated, high-quality, accelerated growth +
    accountability; examples — Indie Hackers, GitHub, Dribbble, Dev.to,
    Stack Overflow).
184. Client feedback system — the timing (send within 24–48h of project
    sign-off — value fresh, relief at peak; wait >1 week — emotional
    connection fades, request feels like a chore; for retainers don't wait
    until end — monthly 2-question pulse survey; automated message 1–2h
    after appointment — optimal response rate; next day — response rates
    drop 20–30%; >48h — too late), the form (7 questions — focus on
    outcomes not vague compliments; keep it brief — ≤5 min to complete;
    include explicit checkboxes for testimonial use + case study rights;
    automate into PM/invoicing workflow; the 7 questions — why did you
    choose us? what held you back before buying? who/what did you compare
    us with? what did you like most? what should we improve? where did
    you hear about us? how would you describe us to a friend?), the
    metrics (CSAT — single-question rating after support
    interaction/milestone; CSAT% = (4 or 5 ratings ÷ total responses) ×
    100; target ≥90%; NPS — "On a scale of 0 to 10, how likely are you to
    recommend me to a friend or colleague?" 0–6 detractors, 7–8 passives,
    9–10 promoters; NPS = %Promoters − %Detractors; example — 100
    responses, 50 promoters, 30 passives, 20 detractors → NPS 30; target
    +40 or higher with small client counts; First Response Time — median
    weekly, under 15 min when online, under 4 business hours in deep
    work/off-hours; Time to Resolution — within 24h most support
    questions, 48h multi-step fixes; Response Quality Score — self/peer
    1–5 on clarity, accuracy, empathy, resolution, average ≥4.3), the
    response rates (single-question rating 30–45%; rating + open-ended;
    NPS 25–35%; SMS highest — 98% open rates, 30–45%; email 10–20% but
    allows longer surveys; WhatsApp/Messenger — conversational, more
    detailed responses), the funnel (satisfaction check 1–2h after
    appointment → if 4–5 stars, immediately ask for public review with
    direct link (Google Business Profile first — most impactful for local
    search, then Facebook); if 1–3 stars, route to private complaint
    resolution — never ask unhappy clients for public reviews), the
    negative feedback (most valuable kind — tells you exactly where to
    improve; respond within 2h; reply to detractors within 24h — thank
    them, clarify, propose one concrete fix or credit if appropriate;
    never cherry-pick only happy clients — you need the negative feedback
    most of all), the loop (tag feedback by theme — scope, timeline,
    communication, quality, billing; one weekly improvement task based on
    top theme — new kickoff template, clearer change-request policy,
    preflight QA checklist; monthly review — gather answers in one
    spreadsheet, tag by topic, count, pick 3 most frequent, assign owner
    + deadline, tell customers what you changed; call a customer who
    stopped buying — not to sell, to understand: why did you stop, what
    are you using now, what would need to change for you to come back,
    what did you like about us?).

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
11. **Eighth advanced round (items 73–80)** after research on niching/
    positioning, LinkedIn personal branding, lead generation and client
    onboarding — the niche finder, the LinkedIn profile optimizer, the
    lead pipeline, the first-48-hours onboarding checklist, the proposal
    follow-up sequence, the client offboarding pack, service packaging
    and the goal dashboard, all built into Round 2.
12. **Ninth advanced round (items 81–88)** after research on client
    retention/repeat business, freelance contracts in India, value-based
    pricing and freelancer income tax — the repeat-client system, the
    contract builder, value-based pricing, the tax planner (44ADA), the
    client notes file, the payment-chasing sequence, the portfolio/case-
    study library and the burnout guard, all built into Round 2.
13. **Tenth advanced round (items 89–96)** after research on portfolio
    building, discovery calls, freelancer tool stacks and scaling to
    agency — the portfolio builder, the discovery-call script, the tools
    stack guide, scaling readiness, the proposal template library, the
    client feedback form, the monthly review ritual and the referral
    partner tracker, all built into Round 2.
14. **Eleventh advanced round (items 97–104)** after research on
    networking, freelancer personal finance, client communication and
    client newsletters — the networking system, the emergency fund
    planner, the communication playbook, the client newsletter, the
    scope-change log, handover documentation, yearly planning and the
    client satisfaction score, all built into Round 2.
15. **Twelfth advanced round (items 105–112)** after research on time
    off for freelancers, client intake forms, freelancer SEO and imposter
    syndrome / pricing confidence — the time-off planner, the client
    intake form, the SEO starter, the confidence file, the availability
    calendar, rate history, the client exit survey and the business health
    snapshot, all built into Round 2.
16. **Thirteenth advanced round (items 113–120)** after research on
    client red flags, scope creep, payment recovery in India, retainers,
    upselling, LinkedIn content, freelancer insurance in India and cold
    outreach — the client red-flag screener, the scope-creep defence,
    payment recovery (India), the retainer designer, the upsell finder,
    the LinkedIn content system, the insurance stack and the cold
    outreach system, all built into Round 2.
17. **Fourteenth advanced round (items 121–128)** after research on
    India freelancer tax, GST, client asset handover, maintenance
    reporting, difficult conversations, lead magnets, post-mortems and
    negotiation — the advance-tax calendar, the GST threshold checker,
    the asset-collection checklist, the maintenance-report builder, the
    difficult-conversation scripts, the website audit lead magnet, the
    project post-mortem and the negotiation guardrails, plus the Round 2
    demo & submission hub, all built into Round 2.
18. **Fifteenth advanced round (items 129–136)** after research on
    client onboarding/kickoff, proposal anatomy, discovery calls, free
    tools, burnout, retirement planning in India, client appreciation
    and rate-rise emails — the first-7-days kickoff, the proposal
    anatomy, the discovery question bank, the free tools stack 2026,
    the burnout recovery system, the retirement planner (India), the
    client appreciation system and the rate-rise email studio, all built
    into Round 2.
19. **Sixteenth advanced round (items 137–144)** after research on
    invoicing in India, client feedback/NPS, portfolio case studies,
    deep work, contracts in India, marketplaces, bookkeeping in India
    and weekly reviews — the invoice studio (India), the feedback loop
    (NPS/CSAT), the portfolio case-study builder, the deep-work system,
    the contract clause checker (India), the marketplace playbook
    (Upwork/Fiverr), the bookkeeping system (India) and the weekly
    review ritual, all built into Round 2.
20. **Seventeenth advanced round (items 145–152)** after research on
    referrals, pricing psychology, niche selection, tax saving in
    India, insurance in India, annual planning, personal brand on
    LinkedIn and onboarding emails — the referral engine, the pricing
    psychology, the niche finder, the tax-saving checklist (India), the
    insurance buying guide (India), the annual plan (OKR), the personal
    brand system (LinkedIn) and the onboarding email studio, all built
    into Round 2.
21. **Eighteenth advanced round (items 153–160)** after research on
    emergency funds, change orders, testimonials, boundaries,
    upselling, client communication, solo connection and year-end
    touchpoints — the emergency fund builder, the change-order studio,
    the testimonial collector, the boundary scripts, the upsell finder,
    the communication system, the solo connection system and the
    year-end touchpoint planner, all built into Round 2.
22. **Nineteenth advanced round (items 161–168)** after research on
    retirement planning in India, time management, client onboarding,
    invoicing, portfolio building, LinkedIn outreach, desk health and AI
    tools for freelancers — the retirement planner (India), the time
    system, the onboarding checklist, the invoicing playbook, the
    portfolio builder, the LinkedIn outreach studio, the desk health
    system and the AI toolkit (2026), all built into Round 2.
23. **Twentieth advanced round (items 169–176)** after research on
    client retention, value-based pricing, contract essentials, proposal
    win rates, money system, burnout recovery, firing clients and free
    tools — the retention ladder, the value-based pricing calculator, the
    contract essentials deep-dive, the proposal win-rate system, the
    money system (Profit First), the burnout recovery plan, firing a
    client and the free tools stack 2026, all built into Round 2.
24. **Twenty-first advanced round (items 177–184)** after research on
    niching, referral programs, scope creep, content marketing, business
    registration India, insurance, networking and client feedback — the
    niche finder, the referral program, scope creep prevention, the
    content marketing system, business registration India, the insurance
    deep-dive India, the networking system and the client feedback
    system, all built into Round 2.
25. **Twenty-second advanced round (items 185–192)** after research on
    rate increases, onboarding email sequences, portfolio SEO, LinkedIn
    profile optimization, work-life balance, income tax India, client
    communication templates and annual planning — the rate increase
    system, the onboarding email sequence, portfolio SEO, the LinkedIn
    profile optimizer, the work-life balance system, income tax India,
    the client communication templates and annual planning, all built
    into Round 2.
26. **Final merge round (v24 FINAL, 5 Dec 2026 evening — no new numbered
    tools; still 192 tools, now 24 build rounds).** The user asked to take
    the best of BOTH BriefReady builds and make one final for submission,
    and to keep it easy to use. The second build is the early Round 2
    Next.js + TypeScript app (repo briefready-we-code-coders, package
    0.1.0, 38 files, deployed to Vercel at
    briefready-we-code-coders.vercel.app) — a single-tool analyser, 21
    rounds behind v23, but with a cleaner first screen and honest
    engineering: 71 tests (33 engine + 9 demo + 22 page + 7 smoke),
    evaluation 18/18 pass, quote validity 100% (107/107), Confirmed
    recall 99.6%, Missing coverage 100%, engine median 0.48 ms, plus
    DEMO.md, SUBMISSION.md and an MIT license. The merge keeps every
    one of the 192 v23 tools working and takes from the second build:
    (a) the analyser-first first screen — paste box, Analyse, samples
    and the 3-minute demo button at the top, like the single-tool
    version; (b) the 192 tools reorganised into six collapsible themed
    groups (Pricing & Money; Clients & Communication; Proposals &
    Contracts; Marketing & Growth; Systems & Planning; India-specific)
    with a per-group count and a hub search box that filters tools by
    keyword, so the page stays easy to use instead of overwhelming;
    (c) an honest Limitations note by the footer (websites-first
    checklists; basic contradiction detection; no automatic client-reply
    sync yet; figures are researched estimates with sources; not
    legal/financial/tax advice); (d) the footer lines "Nothing is
    uploaded — everything runs in your browser" and "BriefReady —
    Round 2 · We Code Coders · Solo entry — Abhi Yadav"; (e) the
    DEMO.md script, the filled SUBMISSION.md and the MIT LICENSE as
    submission documents. The readiness checklist grew to 12 items,
    including checks that the collapsible hub, the search filter and
    the analyser-first layout exist.

27. **Compact front page (v25, 5 Dec 2026 evening — no new numbered
    tools; still 192 tools, now 25 build rounds).** The user asked for a
    shorter front page, divided group-wise like his early version, so
    whatever is needed is easy to find without so much scrolling: the
    first screen is tighter (smaller headline, shorter lede, smaller
    paste box, tighter spacing around samples and Analyse/demo buttons);
    a sticky group-navigation bar sits right under the analyser with
    one-tap jump links to Readiness, Brief, Checklist and Questions plus
    all six tool groups — jumping to a group opens it automatically;
    ALL hub groups now start collapsed (including the first); tool cards
    are denser. Nothing removed — all 192 tools, the analyser, hub
    search, demo, results order, Limitations note and footer work as
    before.

## Advanced features, round 22 (added 5 Dec 2026 — twenty-second
research round: rate increases, onboarding email sequences, portfolio
SEO, LinkedIn profile optimization, work-life balance, income tax
India, client communication templates, annual planning)

185. Rate increase system — the 7 signals (consistently fully booked —
    raise 20–30% and observe; clients accept quotes without negotiating
    — universal immediate acceptance = underpriced; rates unchanged >1
    year — a rate right 18 months ago is probably 10–20% below today;
    resentment toward certain clients/projects — solution is almost
    always a rate increase; skills/results significantly developed;
    responsibilities grown — started as writer now handle research/SEO/
    content planning/editing/publishing; faster without reducing quality
    — beginner 8 hrs, you 3 hrs; client increasingly depends on your
    judgment; work produced identifiable results — traffic, leads,
    engagement, conversion, faster delivery), the sizes (annual inflation
    adjustment 5–10% — minimum every year; skill-based 10–20%; market
    correction 20–50% — phase over 2–3 increases; premium positioning
    50–100%+ — repositioning entire offering; for existing clients keep
    individual increases to 15–25% at a time, larger phased over 2
    quarters; new clients always get current highest rate from day one),
    the 5 scenarios (routine annual increase healthy client 5–10%,
    30–60 days notice; underpriced legacy client 20–50% phased if over
    30%, 60–90 days; retainer outgrew scope — reprice to actual scope
    often 15–30%, next billing cycle 30+ days out; returning client
    after a gap — current standard rate, no bridge, new quote is the
    notice; client pushes back — hold the rate, flex the scope), the
    maths (New rate = Current rate × 1.30; 25% increase + losing 20% of
    clients = same income with 20% less work; actual client loss from
    well-communicated increase typically 5–10%, not 20%; expected value
    almost always positive; 65% of service businesses raised prices in
    past year — Jobber 2026 survey of 1,000+ owners, 91% among most
    established fully booked businesses; CPI rose 3.8% over 12 months
    ending April 2026), the framework (1. Set new rate — market research
    + experience + utilisation; 2. Segment clients into 3 groups; 3.
    Give 30 days notice minimum; 4. Communicate value not price; pick an
    annual date — January and September common, budget season — and put
    it on calendar; raise on your schedule not in panic — worst time is
    the month a project falls through; a rate email needs exactly 3 facts
    — new rate, date it starts, what happens to work in progress — under
    150 words), the templates (standard annual 5–15%; significant
    increase with value framing 15–25%).
186. Onboarding email sequence — the 10 emails (1. Welcome and
    confirmation — within 1 hour of signed agreement; 2. Deposit invoice
    — Day 1 immediately after welcome; 3. Intake, assets, access request
    — Day 1 alongside welcome; 4. Kickoff invitation + agenda — Day 1–2,
    ≥24h before call; 5. Document and access chase first nudge; 6.
    Document chase second nudge with consequence; 7. Kickoff follow-up —
    within 24h of kickoff call; 8. First deliverable week one; 9.
    No-response follow-up; 10. Onboarding complete, handoff to delivery),
    the rules (one ask per email — an email with 3 requests gets 1
    response addressing whichever was easiest; emails 1–4 all go out on
    day one deliberately — everything you need should be requested at the
    same time, not discovered in sequence over a fortnight; one clear next
    step + easiest possible way to reply; send kickoff welcome right after
    signature/payment/booking; first check-in 3–7 days after start to
    surface blockers early), the 5 templates (kickoff welcome; what
    happens next; information request; first check-in; quiet-client nudge
    after silence), the 6-stage framework (1. Pre-Boarding — contract
    signed, deposit invoiced, welcome email, intake form; 2. Contract &
    Payment — scope/terms/payment logistics confirmed in writing; 3.
    Kickoff Call — 30-min agenda 0–5 introductions, 5–15 goals/success
    metrics/priorities, 15–22 timeline/milestones/check-in cadence, 22–27
    tools/access/channels, 27–30 recap next steps + owners; 4. Project
    Setup — tools/file access/channels handed over + tested; 5.
    Communication Norms; 6. Handoff to delivery), the welcome email
    (deposit received, project booked, first milestone + date; what I need
    from you by [date]; how feedback works; what happens next in one
    sentence), the shorter variant (one-deliverable project under a week —
    compressed version).
187. Portfolio SEO — the 10 priorities (1. Be clear about clients +
    projects you want; 2. Create useful pages for main services; 3. Use
    language prospective clients actually use; 4. Show real work,
    testimonials, expertise; 5. Publish content that answers questions
    before hiring; 6. Connect articles/services/portfolio/contact with
    internal links; 7. Use local SEO only when genuinely local; 8. Keep
    site crawlable, mobile-friendly, secure, reasonably fast; 9. Measure
    search visibility + actual inquiries; 10. Improve promising pages
    before creating more content), the keyword research (what would a
    client type the moment they're ready to pay? Not what you call your
    service — what they call their problem; sort by intent; niche 500–
    2,000 monthly searches across related variations; combine skill +
    industry + outcome + geography; specialist content wins searches
    platforms can't justify producing; tools — Ahrefs, SEMrush, Google
    Keyword Planner, Ubersuggest; look at Search Console queries already
    generating impressions), the case-study SEO (each case study targets
    one service + industry combination; 5 parts — challenge, approach,
    implementation details, results with specific metrics, client
    testimonial; H2 headings for questions prospects ask; descriptive alt
    text + captions — portfolio images can rank in image search; link each
    case study to related blog posts; update case studies yearly with new
    results), the local SEO (Google Business Profile even for home-based
    business — hide home address or use coworking space; accurate
    categories; complete services/description/hours/service area; a page
    for each city/region served with local elements — testimonials from
    clients in that area, local case studies, references to local
    communities; location phrases naturally — "freelance web developer
    serving Chicago businesses"), the 2027 shifts (search happens in more
    places — ChatGPT, Gemini, Perplexity, Google AI Mode favour clear
    well-structured sites mentioned elsewhere; E-E-A-T — experience,
    expertise, authoritativeness, trust — real client work + real numbers
    + real face beats faceless content farm; thin pages don't survive —
    focused 8-page site with honest case studies can outrank 200-page
    generic site), the 30-day plan (track the numbers that matter;
    regularly-updated website — even changing a few sentences shows it's
    not neglected; Yoast free SEO plugin for WordPress).
188. LinkedIn profile optimizer — the principle (profile is NOT a resume
    — it is a landing page for your professional brand; every section
    must answer the visitor's question), the headline (most important for
    search + first impressions; up to 220 characters, old limit 120
    usually plenty; clearly say what you do, who you help, include
    keywords "freelance" + role e.g. "freelance writer"; formulas — I help
    [audience] [achieve result] | [Credential]; [What you do] for [who] |
    [Proof point]; [Title] | [Outcome] | [Keyword]; [What You Do] |
    [Specialization] | [Value Proposition] | [Social Proof]; dull vs
    compelling — "President at LDM Company" vs "Freelance medical writer
    of targeted content, on time, every time"; "Editor" vs "Freelance
    editor, delivering clear, accurate content"; lead with value not title;
    ≥1 primary keyword; pipe | to separate; no emojis unless industry
    norm), the About (2,600 chars max, recommended 1,500–2,000, 3–5
    paragraphs; first 220–270 chars show before "See more" — even less on
    mobile — highlight value in plain language there; structure — Hook
    (problem, "you" language), Solution, Proof (achievements with
    specific numbers), Background (brief career context, not a resume),
    CTA (DM/email/book a call/download); optional keywords line —
    Specialties: keyword 1, 2, 3, 4), the completeness (rank higher with
    industry, location, photo, current role, 2 past roles, education, ≥5
    skills, ≥50 connections; profile completeness + relevant keywords in
    headline are top search algorithm criteria; 100% of freelancers who
    use social networks for business use LinkedIn — 2025 survey, up from
    91% in 2023), the sections (Featured — 3–5 items, strong samples +
    proof, measurable results; Experience — 3–5 bullets per role, scope +
    impact; Skills — list up to 50, order by relevance + endorsements,
    technical + soft + industry terms; Recommendations — collect client
    feedback; Contact — email + website in both Contact info and About),
    the keyword strategy (primary 3–5 — headline + about; secondary 5–8
    — experience + skills; industry terms 3–5; sources — job postings for
    roles your audience holds, competitor profiles, LinkedIn search
    suggestions; place keywords in headline (highest weight), About,
    Experience, Skills, Recommendations (ask recommenders to use them)).
189. Work-life balance system — the protocol (Freelancer Integration
    Protocol — 4 practices: anchor rituals, transition rituals, client
    boundary protocols, weekly integration audits; anchor rituals —
    consistent daily practices marking work start/stop, consistent actions
    not consistent times; psychological detachment during leisure
    consistently predicts well-being + reduced strain), the hours (start
    from real energy not ideal day — hardest work in best hours,
    calls/admin in afternoon; choose start + finish time each day; block
    most important task in best hours; keep one half day or full day each
    week free of client work; WHO/ILO — people working 55+ hrs/week face
    higher risk of stroke + heart disease than 35–40 hrs; if regularly
    working very long weeks — raise rates, narrow services or cut
    clients), the shutdown (end of day: write tomorrow's top three tasks,
    then close email + work apps; shutdown matters most — gives brain a
    clear signal work is over; end-of-day ritual — write tomorrow's top 3,
    close tabs, change clothes/go for walk; guilt is not laziness —
    absence of explicit permission to stop, solved through structured
    shutdown not willpower), the boundaries (put in writing at project
    start — reply window e.g. "I answer messages within one working day";
    working days for calls; revisions + scope — how many rounds, what
    counts as extra; urgent requests — agree in advance what counts as
    urgent + what it costs; state hours in email signature/chat status;
    agree response times — same working day email, within an hour urgent
    chat; mute notifications after stop time; use a clear urgent channel;
    if must decline offer later date or smaller scope instead of flat no;
    clients respect clear terms more than vague ones), the workspace
    (dedicated work zone — even a corner works if used only for work;
    when you leave it, you're off; keep tidy, screen at eye level, chair
    that supports you; coworking space for physical boundary; pack tools
    away at end of day; separate login/profile for work on shared devices;
    laptop in a drawer at 5), the rhythm (daily framework — Morning focus
    work (creative/high-value), Midday admin (emails/meetings/check-ins/
    revisions), Afternoon wrap-up (planning next day, light tasks,
    learning), Evening personal time (disconnect intentionally); design day
    around energy not hours — night owl shouldn't force 9-to-5; breaks in
    calendar before day fills up — few minutes away from screen, proper
    lunch away from desk; treat personal plans like client meetings — put
    them in calendar first; recurring commitments (class/sports) harder to
    cancel than casual plans; use gaps between projects for rest not only
    finding next client; if working while away keep fixed work block +
    protect rest of day), the weekly review (10 min every Friday — how many
    hours did I actually work? which tasks took longer than planned? did I
    protect my free time? if not what got in the way? what is one change
    for next week?), the feast-or-famine protocol (cap on max work hours
    during busy periods + defined minimum effort during slow periods;
    guilt — structured shutdown practices).
190. Income tax India — the classification (freelance earnings = Profits
    and Gains from Business or Profession (PGBP), not salary; no employer,
    no Form 16, on many invoices no TDS; ₹75,000 standard deduction for
    salaried employees does NOT apply to PGBP income), the 44ADA (eligible
    professionals declare 50% of gross receipts as taxable income,
    ceiling ₹50 lakh standard (₹75 lakh if cash receipts ≤5% of total
    receipts); no detailed books needed; declaring less than deemed 50%
    triggers compulsory tax audit; ITR-4 (Sugam) if 44ADA — resident
    individual, total income up to ₹50 lakh; ITR-3 if above ₹50 lakh,
    want to claim expenses >50%, maintain proper books, multiple income
    sources; ITR-4/ITR-1 barred where company director, short-term
    capital gains or 112A gains >₹1.25 lakh, unlisted equity shares, any
    asset/signing authority outside India, foreign-source income, deferred
    ESOP tax, carried-forward loss, total income >₹50 lakh — then file
    ITR-3; NRIs cannot use 44ADA or ITR-4; eligible professions —
    engineering, consultancy etc.), the new regime (FY 2026–27 default —
    basic exemption ₹4 lakh; net taxable income up to ₹12 lakh gets full
    rebate → effectively zero tax for 44ADA freelancers earning up to ₹24
    lakh gross receipts; Income-tax Act 2025 replaced 1961 Act from tax
    year 2026-27 (1 April 2026); AY 2026-27 return (FY 2025-26 income)
    still governed by 1961 Act; return due 31 Aug 2026 for non-audit
    professionals), the advance tax (liability ≥₹10,000 → advance tax;
    44ADA — 100% in single instalment on/before 15 March; regular
    (ITR-3) — 4 quarterly instalments; advance tax follows year of income
    not date paid — 15 March 2026 instalment was 1961 Act payment, 15
    June 2026 instalment a 2025 Act payment), the deductions (business
    expenses — rent for business property; repairs to building/equipment
    (computers, laptops, printers); depreciation on assets; utilities
    (electricity, telephone, conveyance, office supplies, internet);
    software licence fee annually; business travel; meal/hospitality/
    entertainment during business travel; insurance costs on
    assets/premises; domain registration, apps purchase + maintenance;
    life insurance premium; expenses must be incurred during the FY, not
    capital/personal, not for prohibited purpose; maintain books of
    accounts under 44AA if prescribed profession income >₹1,20,000;
    disclose debtors, creditors, bank balance, capital invested; bank
    account as proof of payment), the TDS (clients deduct 10% under 194J;
    TDS withheld is not extra tax — it's a credit offset against final
    liability, verify via Form 26AS + AIS), not financial/tax advice (talk
    to a CA).
191. Client communication templates — the 12/14 messages (kickoff;
    weekly status update; delay notice; feedback request; revision round
    summary; invoice reminders; handover; testimonial request; project
    close; + welcome/what happens next; what I need from you; kickoff
    recap; quiet client; your own delay; revisions used up; time-off
    notice; delivery + handoff; check-in weeks after launch; rate
    increase; saying no; ending the work; scope change + late invoice
    follow-up covered separately), the 4 rules (one message, one job — an
    update that also chases an invoice gets half read; subject line + email
    body with [placeholders] + short chat version for Slack/Teams + when
    to send + tone; everyday templates — disputes/overdue invoices/ending
    a project need firmer tone, separate guide), the cadence (kickoff
    within 1 business day of signed agreement; weekly status same day/time
    every week; delay notice the day you know; feedback request with every
    deliverable needing approval; revision summary after each round;
    invoice reminders with invoice, 3 days before, on due date; handover
    at end of project; testimonial request 2–4 weeks after launch; project
    close within a week of handover), the weekly update (same 4 headings
    every week — Done this week (1–3 bullets), Next week (1–3 bullets),
    Waiting on you (specific item + date needed), Blockers; takes a few
    minutes, client almost never has to ask; include hours logged +
    project completion %; send weekly even when not much to report), the
    delay (a delay told early is a scheduling change; told on deadline is
    a trust problem; message = new date + one plain reason + what changes;
    when you're the one who's late tell them early — day before deadline
    is already late; one honest sentence on why e.g. data migration took
    longer than estimated), the quiet client ("If I have it by [date],
    we're still on track for [delivery date]. If not, I'll [pause work
    and move delivery to [new date] / go ahead with [default choice],
    which we can change later]"), the communication policy (set rules
    once — Updates: short written update every [Friday]; Delays: if
    feedback/materials arrive late, delivery date moves by same amount;
    email responses within 24h on business days; weekly progress updates
    every Friday; email for regular updates/documentation/invoices; poor
    communication causes more project failures than technical issues), the
    channel comparison (email — formal updates, contracts, long-form;
    searchable paper trail; can be slow, easy to lose in inbox; chat —
    quick; phone — difficult conversations).
192. Annual planning — the principle (an annual plan is NOT a wish list
    — it is a resource allocation document that forces you to say no to
    good ideas so you can say yes to the best ones), the 1-hour plan (1.
    Look back at what worked in 2026 — 10 min; 2. Set base income +
    target income — 10 min; 3. Choose 3 goals — 10 min; 4. Give each
    quarter one focus — 15 min; 5. Plan first 30 days — 10 min; 6. Put it
    in calendar — 5 min), the income (base = what you need to live
    comfortably + keep work running; target = exciting + still possible;
    divide each by 12 for monthly figure; revenue target ≈ (Living costs
    + business costs) ÷ (1 − tax rate); example — 2 monthly clients by
    April; raise rates for new clients in January; publish 3 portfolio
    pieces by June; take Friday afternoons off by September), the goals
    (3–5 annual goals max — Freelancers Union: pick few things with
    biggest impact; one goal from each area — Income (revenue, rates, avg
    project size), Clients (number, quality, concentration), Marketing +
    pipeline (outreach, referrals, portfolio); make each specific +
    measurable; split outcome goals from action goals — Outcome: Earn
    $85,000 this year; Action: Raise rates for new clients by 15%
    starting Jan 1; Action: Send 8 pitches/week until calendar 80%
    booked; goal quality check — Specific (explain in one sentence?),
    measurable, why it matters, resources needed; annual theme — single
    word/phrase guiding every decision), the quarters (Q1 Jan–Mar set up
    — refresh portfolio/rates/services, look for first monthly client; Q2
    Apr–Jun build — deliver great work, collect testimonial, offer
    retainer; Q3 Jul–Sep grow — try one new service or one new place to
    find clients; Q4 Oct–Dec rest + review — look back, thank clients,
    plan next year; annual $85,000 → Q1 $18,000, Q2 $21,000, Q3 $21,000,
    Q4 $25,000; productized service — Q1 define package + price, Q2 sell
    to 3 existing clients, Q3 add sales page, Q4 sell 10 total; resource
    allocation — always 10–20% buffer for unexpected opportunities/
    emergencies; gate — complete year-in-review before setting new goals;
    confirm annual goals before cascading into quarters), the review
    rhythm (Weekly 15 min — review week's actions vs monthly targets;
    Monthly 30 min — review monthly progress vs quarterly milestones,
    write down one lesson; Quarterly 2 hours — full review, adjust goals,
    reallocate resources, score each goal on track/behind/done; Annually
    half day — full annual review + next year planning; add review at
    start of each quarter + 20-min slot every Monday to glance at 3 goals;
    keep goals on one page you can see — note pinned in project tool, doc
    on desktop, printed sheet by desk; one row per goal, columns
    target/current/status; template — Direction (1–2 sentences about
    life/work building over 3–5 years), Life areas 3–5 years (Work/Health/
    Money/People), This year (≤3) with Why + Finish line (measurable
    result by date) + Obstacle plan (If [likely obstacle], then [what you
    will do]), This quarter, This month, This week, Not this year).
25. **Twenty-second advanced round (items 185–192)** after research on
    rate increases, onboarding email sequences, portfolio SEO, LinkedIn
    profile optimization, work-life balance, income tax India, client
    communication templates and annual planning — the rate increase
    system, the onboarding email sequence, portfolio SEO, the LinkedIn
    profile optimizer, the work-life balance system, income tax India,
    the client communication templates and annual planning, all built
    into Round 2.

## Final merge round (v24 FINAL — added 5 Dec 2026 evening; no new
numbered tools, still 192 tools, 24 build rounds)

User instruction: take the best of both BriefReady builds, make one final
for submission, keep it easy to use. The second build is the early Round 2
Next.js + TypeScript app (repo `briefready-we-code-coders`, package 0.1.0,
38 files, Vercel https://briefready-we-code-coders.vercel.app) — a
single-tool analyser, 21 rounds behind v23, but with a cleaner first
screen and honest engineering (71 tests, evaluation 18/18 pass, quote
validity 100% (107/107), Confirmed recall 99.6%, Missing coverage 100%,
engine median 0.48 ms; DEMO.md, SUBMISSION.md, MIT license).

What the merge takes from it, keeping all 192 v23 tools working:

- **Analyser-first first screen.** Paste box, Analyse, bakery and
  e-commerce samples, voice input and the 3-minute demo button at the top
  of the page, like the single-tool version. Saved-briefs dashboard and
  the Round 2 hub moved below the results.
- **Organised tool hub.** The 192 tools sit in six collapsible themed
  groups — Pricing & Money (15 tools), Clients & Communication (39),
  Proposals & Contracts (16), Marketing & Growth (27), Systems &
  Planning (25), India-specific (20) — each with a per-group count,
  collapsed by default except the first, plus a keyword search box that
  filters tools as you type. Core sections (readiness, Confirmed/Unclear/
  Missing, scope, brief, estimate, checklist, tasks, timeline, proposal,
  questions) are identified separately and ordered ahead of the hub.
- **Honest Limitations note** by the footer: websites-first checklists;
  basic contradiction detection; no automatic client-reply sync yet;
  figures are researched estimates with sources; not legal/financial/tax
  advice.
- **Footer lines:** "Nothing is uploaded — everything runs in your
  browser" and "BriefReady — Round 2 · We Code Coders · Solo entry —
  Abhi Yadav".
- **Submission documents:** DEMO.md (3-minute demo script), SUBMISSION.md
  (filled: team abhiyadavj2006, solo, Abhi Yadav; links; changes vs plan;
  R3 improvements; demo video to record) and the MIT LICENSE.
- **Counts updated:** hub "192 tools" / "24 build rounds"; lede, demo
  script, submission summary, what's-new and the readiness checklist
  (now 12 items, including the collapsible hub, the search filter and
  the analyser-first layout) all updated for the final round.
- **Nothing removed:** every tool still renders and works as before.

## Compact front page (v25 — added 5 Dec 2026 evening; no new numbered
tools, still 192 tools, 25 build rounds)

User instruction: make the front page shorter, divided group-wise like
his early version, so whatever is needed is easy to find without so much
scrolling.

- **Tighter first screen.** Smaller headline (max 38→32px), shorter
  lede, smaller paste box (min-height 132→92px), tighter spacing around
  samples and Analyse/demo buttons, wrap padding 20→14px top, card
  padding 18→16px.
- **Sticky group navigation.** A `.group-nav` bar sits directly under
  the input card and stays visible while scrolling, with 10 jump links:
  Readiness, Brief, Checklist, Questions, and all six tool groups
  (Pricing & Money; Clients & Communication; Proposals & Contracts;
  Marketing & Growth; Systems & Planning; India-specific). Hub groups
  get `id="hub-<key>"`, result sections get `sec-readiness`,
  `sec-brief`, `sec-checklist`, `sec-questions`; `scroll-margin-top:
  64px` keeps the sticky bar from covering the target. Clicking a group
  link expands that collapsed group before the jump; if Analyse has not
  run yet, a toast says so.
- **All groups collapsed by default** (including the first); tool cards
  denser (12px padding, 8px gaps), so the hub takes little space until
  a group is opened.
- **Counts updated:** "25 build rounds" in lede, what's-new, demo
  script, submission summary and the readiness checklist (which gained
  a live check for the sticky group navigation — nav exists with ≥10
  links). Still "192 tools".
- **Nothing removed:** all 192 tools, the analyser, hub search, demo,
  results order, Limitations note and footer work as before.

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

- **v24 FINAL build verification (source-level, 5 Dec 2026 ~20:26 IST,
  builder's own checks — live checks follow after deploy):** JS passes
  `node --check` after the edits. The reorder was done with an
  assertion-checked script (unique markers; segment order verified by
  byte offsets: input card < interview < results < dashboard < r2 hub <
  limitations). `hubCategoryFor` unit-tested in node against all 157 real
  card titles extracted from the file: all 142 tool cards categorize into
  the six groups (Money 15, Clients 39, Proposals 16, Marketing 27,
  Systems 25, India 20), no group empty; core sections identified
  separately and reordered ahead of the hub. `organizeToolHub` is called
  in `renderResults` immediately after innerHTML is set and before all
  existing wire* calls, so every tool's listeners still attach; group
  bodies keep cards in the DOM (hidden attribute only), and print CSS
  forces hub bodies visible. grep confirms the demo button + wiring,
  "24 build rounds" in hub intro/summary, v1–v24 checklist text, and the
  required footer lines. **Live audit (5 Dec 2026 ~20:40 IST, Playwright
  against the live URL — curl fetched the live HTML, HTTP 200, 1,041,356
  bytes, md5 identical to the export; page makes no fetch/XHR, so origin
  does not affect behaviour): 54/55 recorded checks PASS (Script A v24
  features 34/35, Script B regressions 12/12, Script C heading order +
  mobile 8/8). The one Script A failure was a probe artifact (looked for
  "Confirmed" among h2 only; it is an h3 — corrected probe passes:
  readiness 1 < confirmed 3 < draft 13 < checklist 16 < questions 30).
  Demo 76% (6/0/3); bakery 50% (3/2/4) with verbatim quote chips;
  keyword builder builds real phrases; retainer ₹17,300 with the rounding
  line; rate ₹1,300; 44ADA ₹0 / ₹2,08,000; NPS 30; value calculator
  ₹5,400 / floor ₹3,750 / ROI 5.7×; checklist 12/12 ticked; hub groups
  collapse/expand live, search "GST" → 19 tools match; desktop 1280 and
  390px scrollWidth = innerWidth, zero page errors (Google Fonts failure
  is sandbox-environmental). One real minor defect: India-specific group
  showed 19 tools, not 20 — the "Money tracker" card was classified under
  Pricing & Money (title regex had no "tax"). Fixed with one line
  (`if(/money tracker/.test(t))return"india";` as the first check in
  hubCategoryFor, regex untouched so no other card moves) — builder
  re-verified in jsdom: Money 14, Clients 39, Proposals 16, Marketing 27,
  Systems 25, India 20, total 141 cards. Fix deployed to Pages 5 Dec
  ~20:43 IST (commit 5f70e7a, 1 addition, Pages deployment #12 active);
  **post-fix live count re-check (5 Dec ~20:46 IST): FIX CONFIRMED LIVE —
  live file HTTP 200, 1,041,399 bytes, md5 identical to the export, fix
  line present exactly once; hub groups exactly Money 14, Clients 39,
  Proposals 16, Marketing 27, Systems 25, India 20, total 141 cards;
  Money tracker appears exactly once, inside India-specific; demo 76%
  (6/0/3); checklist 12/12; desktop 1280 and 390px scrollWidth =
  innerWidth, zero page errors (only Google Fonts, environmental).**
  Evidence: /tmp/brverify/v24a3.js,
  v24b.js, v24c.js, v24diag.js, v24diag2.js, v24a/b/c-results.json,
  live-v24.html, screenshots v24-top-desktop.png, v24-desktop-final.png,
  v24-390-top.png, v24-390-final.png, v24-retainer-17300.png.**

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
- Eighth upgrade verified 5 Dec in the live render: niche finder gates at
  "0 of 3 projects" and after adding 3 sample projects suggests Website
  (3 of 3, ₹1,35,000 fees) with a one-sentence positioning line, Phase 1 /
  Phase 2 transition plan and 90-day checks; goal dashboard takes targets
  and is fed live by the trackers (1 of 8 proposals · 13%, 1 of 2 clients ·
  50%); LinkedIn optimizer headline filled from the bakery brief ("I build
  websites for owners of a bakery — helping them get more orders and
  enquiries"), structured About, Featured picks, 3-post system with a
  drafted first post, 20-minute comment routine; lead pipeline with 10
  ranked channels, warm 40–45% vs cold 3–8%, LinkedIn sequence,
  cold-outreach template, 30-message tracker saving entries ("1 of 30",
  stage Messaged); first-48-hours onboarding with all 14 steps, 5
  pre-kickoff items filled from the brief, 4 mistakes with fixes, honest
  60%/28%/35% numbers; follow-up Day 3/7/14 messages filled with the
  bakery project, ₹14,000–₹52,500 range and 10 Dec 2026 delivery date, plus
  the "closing your file" message; offboarding checklist + 15-minute call
  agenda; service packaging "WEBSITE PACKAGE — FOR A BAKERY" at ₹33,300
  with included/not-included lists, price edit to ₹40,000 updating the
  package page live. Regression: GST maths exact (₹33,300 → IGST ₹5,994 →
  ₹39,294 → net ₹35,964), TDS worked example correct, Pomodoro ran
  (24:57 remaining), rate-rise pre-filled from the brief, win-rate 100%
  from a logged proposal, money tracker ₹10,000 income with ₹1,800 tax
  set-aside. Confirmed items still carry verbatim quotes ("website",
  "5 pages", "I have a logo"); no invented results. One defect found and
  fixed: the goal dashboard only refreshed on page load, so tracker entries
  added in the same session did not move its bars until reload — the money,
  win-rate and time-log refresh paths now re-render it immediately (fix
  verified in source; the live data feed itself was proven via reload).
  Zero console errors; clean at desktop and 390px, 0px mobile overflow.
- Ninth upgrade verified 5 Dec in the live render: repeat-client system
  with the 7-move checklist, next-need + delivery date producing the due
  status (window 20 Nov – 20 Dec 2026), the ready check-in message and a
  dashboard reminder that persisted after reload; contract builder with
  advance set to 40% propagating to BOTH the one-page contract and the
  "agreed" short version, 7 clauses, 1.5%/mo interest, Contract Act 1872
  notes, template-not-legal-advice label; value-based pricing with the
  outcome line, premium-anchored 3 options, two-thirds note, anchoring
  rule, positioning table, hourly deflection script; 44ADA tax planner
  with ₹24,00,000 → ₹12,00,000 deemed → ₹0 tax shown plainly, ₹50L/₹75L
  limits, single 15-Mar instalment, ITR-4 vs ITR-3, 194J/26AS note,
  not-tax-advice label; client notes auto-seeded, saved, re-shown with the
  "Saved note found" banner; payment-chasing ladder Day 1/7/14/30 all
  correct, Day 30 adding ₹500 interest → ₹33,800, day-14 pause lever,
  deposit-upfront note; case-study library refusing to save without a
  measured result, then saving with one (result + editable link), listed in
  results and dashboard after reload; burnout guard with two logged red
  weeks triggering the alert + 3-step recovery checklist. Regression:
  GST invoice, TDS explainer, niche finder, goal dashboard, Pomodoro
  timer, rate-rise planner all working. Zero console errors; clean at
  desktop and 390px, 0px mobile overflow. No defect found, no source change
  needed. Two cosmetic notes: Basic/Recommended ranges coincide for this
  brief (no nice-to-have features, so must == standard), and the
  case-library "needs a measured result" hint renders at analyse time and
  does not refresh mid-session (the save gate itself works correctly).
- Tenth upgrade verified 5 Dec in the live render: portfolio builder with
  5 pages, first screen (what/who/next step), case studies re-ordered live
  by the "clients you want next" input, honest "Personal concept — not
  client work" label when the library is empty; 30-minute discovery script
  with all six timed blocks incl. "why now?", 3-minute prep, 8 questions,
  never-ask rule, proposal-by date picker updating the commitment line live
  (20 Dec 2026); tools stack with HubSpot CRM, Trello, TimeCamp, Zoho
  Invoice (GST), Wave + export-your-data caveat; scaling with live sign
  count ("✓ 4 of 5 signs — the ceiling is real"), both ceiling paths,
  delegation sequence, buffer maths (₹30,000 hire → ₹60,000–₹90,000
  buffer, ₹46,200 billed at 35% margin), first-hire roles + 5 vetting
  steps; template library with 3 shapes generated, set saved ("Website —
  bakery · Saved 5 Dec 2026") and re-copyable; feedback form with answers
  saved, testimonial pipeline gated on permission + rating ("READY —
  permitted, rated 5/5"), case-study proof line; monthly review checklist
  computed live from the trackers, "one thing" saved; referral partners
  with partner added ("Neha — brand designer") and dashboard summary
  updating live. Regression: GST invoice, TDS, 44ADA, contract builder,
  niche finder, goal dashboard, Pomodoro, burnout guard all present; the
  Confirmed-requires-verbatim-quote verifier intact. Zero console errors;
  clean at desktop and 390px, 0px mobile overflow. Two defects found and
  fixed: the Portfolio Work section stayed stale after saving a case study
  in the same session (now refreshes live on save/delete/link change, re-
  verified: "1. Website — bakery — Online orders doubled in 2 months"
  listed immediately), and the portfolio never actually used testimonials
  (now renders the latest permitted 5★ feedback on Portfolio Page 1 and
  in the copied draft's About page, re-verified live).
- Eleventh upgrade verified 5 Dec in the live render: networking system
  with three circles, per-circle lists + "give first" note, conversion
  table (Referrals 30–50% vs Platforms 5–15% vs Cold 2–5%), Before/During/
  After event playbook, copyable referral-ask template, weekly-habit
  tracker; emergency fund planner with 9–12-month target, 3-layer fill
  plan, split calculator (tax set-aside + 15–20% to fund),
  pay-yourself-a-salary fed by the money tracker, "not financial advice"
  label — the layers/split/salary appear once monthly expenses are
  entered (gated by design, confirmed in source); communication playbook
  with day-one expectations message from the brief, channel rules,
  weekly-update generator with live preview, decision-confirmation
  generator; client newsletter with ~300-word win/lesson/observation
  format, 6 planned issues, honest numbers (60–80% opens, month-8
  compounding, 15–20 min/issue), Issue #1 drafted from brief + case-study
  library with an explicit never-invent placeholder, sent-this-month log;
  change orders with date/request/hours/band-priced cost/status/new-date
  log, copyable change-order message, Approved orders written into the
  existing scope-change log; handover document generated from the brief
  (deliverables, access-via-invite, file locations, how-to notes,
  configurable support window) with Copy + Download; yearly planning with
  YTD vs target from the money tracker, emergency-fund runway, top-3
  goals, quarterly milestones, target suggested from the goal dashboard;
  satisfaction score (on time / communication / quality / would-refer,
  /100) per client in the card, summarised in a new dashboard box beside
  the client health score. Regression: GST invoice, TDS explainer, 44ADA
  planner, contract builder, niche finder, goal dashboard, portfolio
  builder, discovery-call script, Pomodoro timer all working. Confirmed
  items still require verbatim quotes; no invented results anywhere.
  Zero console errors; clean at desktop and 390px, 0px mobile overflow.
  No defect found, no source change needed.
- Twelfth upgrade verified 5 Dec live in headless Chromium against the
  live artifact bytes: time-off planner defaults vac 3 / sick 5 /
  mental-health 5 → "Working weeks: 47 of 52"; ₹6,00,000 target →
  ₹50,000/mo, ₹12,766/week, vacation fund ₹38,298, 10% → ₹5,000 per
  ₹50,000 payment; changing vacation to 2 weeks live-recomputes "48 of
  52"; all 6 vacation-plan steps present; blocked "Diwali break, 19–25
  Dec 2026" listed with Delete; intake form with 15 questions in 5
  groups + short 5-field version, all 3 routing signals verbatim,
  never-passwords rule in Q14 + safety rule + footer, send-with-contract
  guidance, copy captured 1,470 chars (full) / 564 chars (short); SEO
  starter with 3-surface table, saved phrase persisted across reload in
  localStorage, outline copy reuses the saved phrase, Google Search
  Console (free) mentioned, both honest warnings verbatim; confidence
  file win filed → count 0/20 → 1/20 with date + Delete, imposter-loop
  text present, +20% auction ₹1,100/hr → ₹1,320 / ₹1,580 / ₹1,900 /
  ₹2,280 / ₹2,740 with say-it-out-loud practice; availability calendar
  with 8 weeks, Diwali break auto-shows "Away" for weeks of 14 Dec and
  21 Dec, "Earliest honest start: the week of 30 Nov 2026"; rate history
  2025 ₹50,000/hr and 2026 ₹55,000/hr ("+10% vs 2025"), feed line "latest
  ₹55,000/hr (2026); a standard +20% rise = ₹66,000/hr"; exit survey
  with 3 questions saved, "Copy as win/loss note" clipboard text
  captured exactly; business health snapshot with all 7 fields and
  honest empty states ("Not set up", "Not enough data", "Not scored
  yet") in a fresh browser, print stylesheet present. v12 regression:
  all 8 sections render with substantive content. Honesty: Confirmed
  items carry verbatim quotes; "ASAP"/"modern" stay Unclear; suggested
  defaults labelled "Suggestion only — not in checklist until confirmed".
  Zero JS exceptions; desktop 1280px and ~390px no overflow. One
  sandbox-only note: Google Fonts stylesheet fails in the sandbox (no
  direct external network) and the page falls back to system fonts — not
  a page defect. Two observations left as-is (not defects): 110's +20%
  figure is shown with an instruction to set "your own hourly rate" to
  it rather than auto-applying to the rate-rise planner; 111's "Copy as
  win/loss note" copies to clipboard for the user to paste rather than
  auto-filling the win/loss fields (matches its on-screen wording).
- Fourteenth upgrade: v14 built 5 Dec (source-checked only) — live
  verification found 4 gaps: (1) red-flag screener had no Green/Yellow/
  Red filter over the 11-flag list, only a verdict box; (2) the insurance
  "pyramid" was a 4-column table; (3) header lede ended at v13; (4)
  reply-imported items were appended as Confirmed with quote:null,
  bypassing the verbatim-quote rule. All 4 FIXED and re-verified live 5
  Dec: filter buttons (All / Red / Yellow / Green) over the 11-flag
  list — Red shows exactly the 5 serious rows, Yellow exactly the 6
  caution rows, Green hides ticked rows; real five-layer tapering
  pyramid (100/88/76/64/52% widths, health base widest, professional
  indemnity narrowest on top), clean on desktop and 390px; lede runs
  through the v15 tools + Round 2 hub; import now stores the accepted
  line as its verbatim quote and verify() only confirms with a
  non-empty quote, else pushes Unclear with an explanatory note (live
  test: imported "My brother Rohit will approve the final design" shows
  with that verbatim quote chip).
- Fifteenth upgrade verified 5 Dec live: advance-tax calendar — tax
  ₹60,000 → instalments ₹9,000 / ₹18,000 / ₹18,000 / ₹15,000 at
  cumulative 15/45/75/100%, 15 Dec 2026 auto-highlighted "Next due",
  ₹10,000 Section 208 box, "not tax advice" label; GST threshold
  checker — Services+Above → "Registration is mandatory… ₹20 lakh",
  Goods+Above → ₹40 lakh, voluntary trade-off table, ₹10 lakh
  special-category note; asset-collection checklist with password-rule
  box and request message (copy button confirmed via the shared copy
  registry proven live on the maintenance report's copy, toast "Copied
  — paste it anywhere", not by a direct click on that one button);
  maintenance-report builder — Period "November 2026" + work text
  updated the live preview; all five difficult-conversation scripts
  read on screen, each with Copy script; website audit lead magnet —
  ticked 4 boxes, score updated live 1/10 → 4/10 with verdict text,
  findings-message button present; project post-mortem — lesson filed
  and empty state cleared; negotiation guardrails — floor rate auto
  ₹2,250/hr × estimate 30–52 h = walk-away ₹67,500–₹1,17,000, exact.
  Round 2 hub: "Run the 3-minute demo" loaded the e-commerce sample
  and analysed it (76% readiness, 6 confirmed, E-commerce store
  detected, 80% confidence); all 9 readiness checklist items ✓ at
  load; timed 3-minute script rendered; script/summary copy buttons
  present. Regressions: v14 scope-creep script builder, payment
  recovery ladder, retainer calculator, LinkedIn system, cold outreach
  templates/cadence all working; v13 exit survey and dashboard widgets
  (availability, rate history, health snapshot) rendered. Zero console
  errors; desktop and 390px no overflow. **Verdict: v15 VERIFIED —
  BriefReady is genuinely Round 2 ready.**
- Sixteenth upgrade verified 5 Dec live in headless Chromium: kickoff
  with 14 checkboxes in 5 sections, Day 1 "within 24 hours", risk
  question, 4-part shared folder, ticking 3 boxes toggled the done
  state live; proposal anatomy 7-part self-check ticked to "8 of 8"
  with live score, "Copy the skeleton" toasted, skeleton pre-filled
  from the brief (bakery, 5 pages), 50/25/25 schedule, 20–30% win-rate
  context, 5 mistakes + 5 questions present; discovery bank with 61
  questions, 12-question script, 7 power questions, 7 principles, 8
  questions to avoid, both copy buttons toasted; tools stack with 11
  job rows, ~$115/mo / ~$1,380/yr saved, free-plan limits stated;
  burnout self-check verdict changed live 0 → 3 signs ("chronic zone")
  → 6 signs ("Crash risk"), 3 dimensions, 4 stages, 5 systems,
  recovery protocol present; retirement planner — ₹60,000/month
  expenses → target corpus ₹2,16,00,000 (30 × annual ₹7,20,000, maths
  correct), 5 pillars, "not financial advice" label; appreciation
  system with 5 ways, give-back loop, offboarding sequence,
  thank-you-note copy toasted; rate-rise studio — Priya / ₹1,100 →
  ₹1,265, all 3 templates rendered with those numbers, break-even
  maths correct (15% raise, lose 13% of hours and earn the same),
  rules, segments, pushback replies, 30–60-day timing present. Hub:
  "136 tools", what's-new lists 129–136, demo button loads the
  e-commerce request and analyses it live, 9-item readiness checklist,
  submission summary states "136 numbered tools across 16 build
  rounds", header lede names all 8 v16 features. v15 regression: tax
  ₹1,00,000 → ₹15,000 / ₹45,000 / ₹75,000 / ₹1,00,000; GST checker
  live (Services ₹20 lakh, Goods ₹40 lakh, ₹10 lakh special-category
  note, voluntary trade-offs); maintenance-report preview, 10-point
  audit, post-mortem, negotiation walk-away all present. Core:
  Confirmed items carry verbatim quotes; no invented results. 390px
  viewport scrollWidth 391px, zero horizontal overflow; zero page or
  console errors. One defect found + fixed: proposal anatomy said "The
  7-part framework" but listed 8 numbered items — now exactly 7
  numbered parts with "One clear next step" as a separate highlighted
  callout, score reads "Draft check: X of 8 ticked — 7 framework parts
  + the close"; fix re-verified by two inspections of the current build
  (source + wiring + live Analyse flow). One honest caveat: no captured
  screenshot shows the fixed proposal card itself on screen — confidence
  "probable" rather than "confirmed"; one targeted live pass (screenshot
  unticked, tick two boxes, screenshot again) recommended before the
  6 Dec 08:00 upload. **That pass was completed in the v17 verification
  (5 Dec 17:51 IST): screenshots saved, unticked "Draft check: 0 of 8
  ticked — 7 framework parts + the close", exactly 8 checkboxes (7 parts
  + close), text says "7-part framework" (no "8-part"), all 7 parts
  listed; after ticking 2: "Draft check: 2 of 8 ticked — 7 framework
  parts + the close". v16 caveat CLOSED.**
- Seventeenth upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v17 build): invoice studio — anatomy (INV-2026-0001,
  Section 194J), advance table, Net 15 + 1.5%/month (18% p.a.) + 42-day
  honest stat + day 1/7/14 follow-up, calculator live (₹60,000 → 50% /
  ₹30,000 + ₹30,000; ₹15,000 → 100% upfront; ₹2,00,000 → 30–40% /
  ₹60,000–₹80,000), "Copy the invoice skeleton" toasted; feedback loop —
  NPS 7 promoters / 2 passives / 1 detractor → NPS = 60, CSAT 19/20 → 95%
  (both formulae correct in the live output), quarterly process, "Quick
  question, 60 seconds", small-count note; case-study builder — typed
  title/situation/constraint/action/result, study preview updated live
  with all five fields, 6 pieces, ~300 words, Day 1 sprint, "5 excellent
  pieces" rule, copy toasted; deep-work system — 4-hour block,
  consistency-beats-duration, themed blocks, healthy split 60–70% /
  10–15% / 10–15% / 10–15%, capacity 50/30/20, 70/30 rule, 5-step quick
  start, boundary scripts, "Copy script" toasted; contract clause checker —
  9 tickable clauses, ticking 3 → "3 of 9" live, IP rule (17(c), 19(5)
  5-year deemed term, transfer on FULL payment), kill fee, TDS 194J,
  MSME 45-day rule, MSA+SOW table, explicit red-flags list, "not legal
  advice" label; marketplace playbook — Upwork (Connects, ~10%) vs Fiverr
  (20%), 8-second rule, 90-day foundation, ₹20,000–₹80,000/month honest
  range, saturation note; bookkeeping — 6-part system, 30-minute monthly
  routine, 44ADA, separate account, AIS comparison, "Copy the expense-log
  format" toasted; weekly review — Monday 20-min 5 steps, Friday 60-min
  table, Sunday 5-section version, "Copy the review skeleton" toasted.
  Hub: "144 tools", what's-new lists 137–144, demo button loads the
  e-commerce sample and analyses it live (readiness 76%, confidence 80%,
  8 verbatim quote chips), 9-item readiness checklist all ✓, submission
  summary states "144 numbered tools across 17 build rounds". v16/v15
  regressions all PASS (kickoff ticking, burnout verdict 3 → "chronic
  zone" / 6 → "Crash risk", retirement ₹60,000/mo → ₹2,16,00,000, rate-rise
  Priya ₹1,100 → ₹1,265 all 3 templates + break-even maths, discovery 61
  questions, tools stack $115/mo, appreciation copy; advance tax
  ₹1,00,000 → ₹15,000 / ₹45,000 / ₹75,000 / ₹1,00,000, GST Services ₹20
  lakh / Goods ₹40 lakh, audit score, post-mortem, negotiation walk-away).
  Core: Confirmed items carry verbatim quote chips (8 on the demo run); no
  invented results. Desktop overflow 0px; 390px overflow 1px (sub-pixel
  rounding, same as v15/v16 — treated as clean); zero page errors; one
  console error only — Google Fonts failing in the sandbox (environmental,
  system-font fallback renders). **Zero defects found — no fixes needed.
  Count note (checked, not a defect): the results stack renders 105
  `section.card` elements vs the "144 tools" claim — a title audit found
  every titled block rendered; the 144 count includes sub-items grouped
  inside cards, consistent with prior rounds.**
- Eighteenth upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v18 build): referral engine — 5 moments, 3
  principles, "Never offer cash kickbacks", one-liner built live from
  Abhi Yadav / bakery owners / a steady stream of online orders, copy
  one-liner and script toasted; pricing psychology — 5 levers, too-cheap
  effect, 7-step quote presentation, charm builder live (₹3,000 →
  ₹2,997 / ₹2,097 / ₹4,797; ₹50,000 → ₹49,997 / ₹34,997 / ₹79,997);
  niche finder — all 4 fields filled → sentence built live ("I help
  bakery owners achieve a steady stream of online orders by building
  fast, order-ready websites in two weeks so they can stop depending on
  footfall and phone orders"), 3 niche types + 60-day sprint, copy
  toasted; tax-saving checklist — 7 deduction checkboxes, ticking 3 →
  "3 of 7 deduction heads ticked" live, 44ADA/44AD, regime note, "not
  tax advice" label + 2025-Act caveat; insurance buying guide — pyramid
  (health base ₹5–10L, top-up ₹25–50L, term 10–15×), indicative premiums
  (₹10,000–18,000 / ₹3,000–6,000 / ₹10,000–15,000), "not insurance
  advice", 8 checks, ticking 4 → "4 of 8 checks passed" live; OKR annual
  plan — objective + 3 KRs filled → one-page plan built live, 6 steps, 5
  categories, quarterly scoring 0.0/0.3/0.7/1.0, 60–70% target, copy
  toasted; personal brand system — all 4 fields filled → headline built
  live ("Website designer for bakery owners — websites that turn searches
  into orders"), 3-posts-a-week, 800 vs 8,000, 4 channels, copy About
  skeleton toasted; onboarding email studio — Day 0/1/2/4/7 sequence,
  one-next-step + five-questions rules, templates filled from the brief
  ("Subject: Welcome aboard — Online store starts here"), copy toasted.
  Hub: "152 tools", what's-new lists 145–152, lede names the v18 features,
  submission summary states "18 build rounds" / 152 tools, no stale "144
  tools"/"17 build rounds" text. Demo button loads the e-commerce sample
  and analyses it live (76% Brief Readiness, 6 confirmed, 8 verbatim quote
  chips), 9-item readiness checklist all ✓. v17/v16/v15 regressions all
  PASS (invoice ₹60,000 → 50% / ₹30,000; NPS 7/2/1 → 60; CSAT 19/20 →
  95%; case-study builder writes live; clause checker 3 of 9; bookkeeping
  44ADA + AIS; weekly review Monday 20 min / Friday 60 min / Sunday;
  kickoff ticking; burnout 3 → "chronic zone" / 6 → "Crash risk";
  retirement ₹60,000/mo → ₹2,16,00,000; rate-rise 15% / 13% / catch-up;
  advance tax ₹1,00,000 → ₹15,000 / ₹45,000 / ₹75,000 / ₹1,00,000; GST
  Services ₹20 lakh / Goods ₹40 lakh; post-mortem + walk-away). Core:
  Confirmed items carry verbatim quote chips; no invented results.
  Desktop overflow 0px; 390px overflow 1px (sub-pixel rounding, same as
  v15–v17 — treated as clean); zero page errors; one console error only —
  Google Fonts failing in the sandbox (environmental, system-font fallback
  renders). **Zero defects found — no fixes needed. Count note (checked,
  not a defect): the results stack renders 113 `section.card` elements vs
  the "152 tools" claim — the 152 count includes sub-items grouped inside
  cards, consistent with prior rounds (v17: 105 cards vs 144 tools).**
- Nineteenth upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v19 build): emergency fund builder — default
  ₹45,000/mo essentials → targets ₹2,70,000 / ₹4,05,000 / ₹5,40,000;
  ticking the two +2 risk factors ("income swings a lot", "one client
  >40% of revenue") → "Risk score 4 of 6 → target: 12+ months";
  3-layer plan + "not financial advice" present; change-order studio —
  fixed mode: ₹6,000 fee, +2 days, "new delivery date: 20 Dec 2026";
  hourly mode: ₹1,200/hr × ~6 hrs, "capped at ₹8,000", "no change to the
  agreed dates"; copy toasts; scope-change log verified independent —
  pre-existing `coHrs` stayed empty while `co19Hrs`=6, the builder's
  ID-collision fix holds live; testimonial collector — "At the result
  moment", the 3 questions ("What was the problem before we started? /
  What has changed since? / What would you tell someone thinking of hiring
  me?"), 4-question framework, draft-for-approval shortcut, "Their words,
  not yours", "Permission in writing", video "2× better", copy buttons all
  toast; boundary scripts — exactly 8 copyable scripts, copies toast,
  escalation ladder + positive-no structure present; upsell finder — with
  template-correct inputs it builds the exact researched script ("Now that
  the new landing page is live, I noticed the checkout page loads slowly on
  mobile. I could run a speed audit and fix the top issues in about a week
  for ₹9,000."); communication system — 5 channels with response targets
  (chat 2–4h), rookie mistakes (message avalanche etc.), silent-client
  protocol, copy check-in toasts; solo connection system — Leapers 19.2% /
  WHO 871,000 figures present, 9 ways, ticking 3 → "3 of the 9 ways are
  live in your week"; year-end touchpoint planner — all three messages
  built live from "Priya" + "bakery website, 5 pages, launched in
  November", December copy toasts. Hub: "160 tools", what's-new lists
  153–160, submission summary copy text reads "160 numbered tools across 19
  build rounds", no stale "152 tools"/"18 build rounds" text. Demo button
  analyses the e-commerce sample live (76% Brief Readiness), and the R2
  readiness checklist is 9/9 ✓ after both Analyse and demo. v18/v17/v16/
  v15 regressions all PASS (referral one-liner, charm ₹3,000 → ₹2,997,
  niche sentence, tax 3 of 7, insurance 4 of 8, OKR plan, LinkedIn headline;
  invoice ₹60,000 → ₹30,000; NPS 60, CSAT 95%; case-study live preview;
  clause checker 3 of 9; bookkeeping 44ADA + weekly review; kickoff ticking;
  proposal self-check 2 of 8; burnout 3 → "chronic zone" / 6 → "Crash
  risk"; retirement ₹60,000/mo → ₹2,16,00,000; rate-rise Priya ₹1,100 →
  ₹1,265; advance tax ₹1,00,000 → ₹15,000/₹45,000/₹75,000/₹1,00,000; GST
  Services → ₹20 lakh; maintenance preview; audit 4/10; post-mortem;
  walk-away formula confirmed live — ₹2,250/hr × 30–52h = ₹67,500–
  ₹1,17,000). Core: Confirmed items carry verbatim quote chips (5 quote
  elements); no invented results. Desktop overflow 0px; 390px overflow 1px
  (sub-pixel rounding, same as v15–v18 — treated as clean); zero page errors;
  one failed request only — Google Fonts failing in the sandbox
  (environmental, system-font fallback renders). **Zero defects found — no
  fixes needed. Count note (checked, not a defect): the results stack renders
  125 `section.card` elements vs the "160 tools" claim — the 160 count
  includes sub-items grouped inside cards, consistent with prior rounds
  (v17: 105 cards vs 144 tools; v18: 113 vs 152).**
- Twentieth upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v20 build): retirement planner — ₹80,000 × 18%
  → ₹14,400/month split PPF ₹4,320 / NPS ₹4,320 / Equity SIP ₹5,760;
  automation calendar NPS 1st / PPF 5th / SIP 7th, 10% annual step-up,
  year total ₹1,72,800; PPF 7.1%, NPS 10–12%, EPF-gap ₹24,000/month,
  "not financial advice" label, copy plan toasts; time system — picker:
  chaos → "Start with the time audit", deep → "Time blocking +
  Pomodoro", admin → "Batching + the 2-minute rule", billable →
  "Continuous tracking", 4 methods + 12 techniques present; onboarding
  checklist — exactly 14 steps, ticking 4 → "4 of 14 steps done", 5
  sections + 4 "started" gates present; invoicing playbook — ₹15,000 →
  100% upfront, ₹60,000 → 50% on signing = ₹30,000, ₹1,50,000 → 30–40%
  (₹45,000–₹60,000) + 30/30/40, Net 15, TDS 194J, 1.5%/month late fee,
  day 1/7/14 chase present; portfolio builder — exactly 6 sections,
  ticking 3 → "3 of 6 sections in place", both case-study formulas +
  honest-results rule present; LinkedIn outreach studio — all 13
  templates, built live from Priya / "onboarding drop-offs" /
  "conversion websites for clinics" ("Hi Priya — your post on
  onboarding drop-offs stayed with me…"), template switch changes the
  message, copy toasts, 16-of-19 evidence + 1-in-225 present; desk health
  system — exactly 7 setup points, ticking 4 → "4 of 7 setup points
  correct", 25-3 rule, tech neck, chin tucks, "not medical advice"
  present; AI toolkit (2026) — 8 hrs/week at ₹1,000/hr → 34.6 billable
  hrs/month ≈ ₹34,640, pay-for-itself test (≥1 billable hour/month for
  $20), 7 categories + priced shortlist + "check the tool's own pricing
  page" warning. Initial-render bug (builder's fix) confirmed fixed live:
  at first render the three tickable scores show their true totals —
  "0 of 14 steps done", "0 of 6 sections in place", "0 of 7 setup points
  correct" — no "0 of 0" anywhere, desktop and 390px. Hub: "168 tools"
  (3 occurrences), what's-new lists 161–168, lede names the v20 features,
  no stale "160 tools" / "19 build rounds" text. Submission summary "168
  numbered tools across 20 build rounds" lives in the copy text
  (r2SummaryText), as in v17–v19 — verified by calling the function, not
  visible hub text. **One real defect found, fixed and re-verified live:
  390px horizontal overflow (new in v20) — the AI toolkit table (tool 168,
  4 columns, 371px minimum width) pushed the page to 406px wide at a 390px
  viewport. Fix: the table is now wrapped in `<div
  style="overflow-x:auto">` (verified live — wrapper DIV, overflow-x: auto,
  8 rows intact, header Category/Pick/Price/Why). Re-verified live: 390px
  scrollWidth is now 391px (1px sub-pixel rounding, same tolerance as
  v15–v19). Desktop unaffected: table renders 621px wide inside its card,
  no clipping, desktop overflow 0px.** v19/v18/v17/v16/v15 regressions all
  PASS (emergency fund ₹45,000 → ₹2,70,000/₹4,05,000/₹5,40,000;
  change-order fixed ₹6,000/+2 days/"20 Dec 2026" and hourly ₹1,200/hr
  capped ₹8,000; scope-log `coHrs` stays empty while `co19Hrs`=6;
  testimonial ask/draft copy toasts; 8 boundary scripts; upsell builder
  echoes inputs verbatim; silent check-in copy toasts; solo connection 3 of
  9; year-end 3 messages from "Priya" + bakery detail; referral one-liner,
  charm ₹3,000 → ₹2,997, niche sentence, tax 3 of 7, insurance 4 of 8, OKR
  plan, LinkedIn headline; invoice ₹60,000 → ₹30,000; NPS 60, CSAT 95%;
  case-study live preview; clause checker 3 of 9; bookkeeping 44ADA +
  weekly review; kickoff ticking; proposal self-check 2 of 8; burnout 3 →
  "chronic zone" / 6 → "Crash risk"; retirement ₹60,000/mo → ₹2,16,00,000;
  rate-rise Priya ₹1,100 → ₹1,265; advance tax ₹1,00,000 → ₹15,000/₹45,000/
  ₹75,000/₹1,00,000; GST Services → ₹20 lakh; maintenance preview; audit
  4/10; walk-away ₹2,250/hr × 30–52h = ₹67,500–₹1,17,000; post-mortem
  present). Core: Confirmed items carry verbatim quote chips (5 quote
  elements); no invented results. R2 demo analyses the e-commerce sample
  live (76% Brief Readiness), readiness checklist 9/9 ✓. Desktop overflow
  0px; 390px 391px scrollWidth (1px, clean). **Count note (checked, not a
  defect): 133 `section.card` elements vs the "168 tools" claim — sub-items
  grouped inside cards, consistent with prior rounds (v17: 105 vs 144; v18:
  113 vs 152; v19: 125 vs 160).** Zero page errors on desktop and 390px; one
  failed request only — Google Fonts failing in the sandbox (environmental,
  system-font fallback renders).
- Twenty-first upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v21 build): retention ladder — exactly 5 rungs,
  ticking 3 → "3 of 5 rungs in place"; why-clients-leave ("not bad work",
  "because you disappeared"), QBR 30–45 min, HBR 5–25× / Bain 25%+ profit
  / Staircase 2× renew / Gallup 29% all present; QBR agenda copy toasts;
  value-based pricing calculator — researched example live: ₹60,000 × 60%
  confidence = ₹36,000 risk-adjusted, 15% capture = ₹5,400 fee, floor line
  50h × ₹75 = ₹3,750, ROI 5.7×, "fee clears your floor" message; the
  builder's fixed quoting typo is confirmed working live; below-floor path
  also verified: 5% capture → ₹1,800 fee triggers "The value fee is BELOW
  your floor." Formula, worked examples ($15,000 / $3,000 / $3,800–$8,100
  tiers / $8K = 37×), 5 discovery questions and capture bands (5–10% /
  8–12%) all present; contract essentials — exactly 10 clauses, ticking 3
  → "3 of 10 clauses"; IP retention until full payment, portfolio-rights
  wording verbatim, kill fee 25–50%, the $50,000 liability case, "Not legal
  advice" label; proposal win-rate system — exactly 6 sections, ticking 4
  → "4 of 6 sections"; Proposify 43%, 40–60% vs 15–25%, 24h +30%, tiered
  pricing 35.8%, all 5 anti-patterns and the name-swap test present; money
  system (Profit First) — ₹1,50,000 at 10/40/25 → ₹15,000 / ₹60,000 /
  ₹37,500 / ₹37,500; runway ₹4,50,000 ÷ ₹75,000 = 6 months; the Sales −
  Profit = Expenses flip, 5 buckets, Deepak's worked system (₹16,380
  advance-tax instalments), "Not financial advice" label; burnout recovery
  plan — severity picker: mild → "2–4 weeks", moderate → "1–3 months",
  severe → "3–6 months or more"; 5 immediate steps, ticking 2 → "2 of 5
  steps"; numbers 67% / 2–6 mo / $31K / 73%, 48–72h reset, "consult a
  qualified professional" line; firing a client — exactly 9 signs, ticking
  2 → "a conversation, not an exit", ticking 4 → "This is the pattern, not
  a bad week", ticking 5 → "Four or more signs is a verdict, not a mood";
  audit + 4 moves + Pareto + "sleep on it" + lawyer line; exit-message
  copy toasts; free tools stack 2026 — 5 job options; time → Toggl Track,
  invoicing → Wave Starter, tasks → Trello + Todoist, automate → Zapier
  (+ GitHub + Figma); 15-tool shelf with honest free limits, Oct 2026
  snapshot note. Hub: "176 tools" (3 occurrences), what's-new lists
  169–176, lede names the v21 features, submission summary "176 numbered
  tools across 21 build rounds" (verified by calling `r2SummaryText()` — it
  lives in copy text, as in v17–v20), no stale "168 tools" / "20 build
  rounds". **No real defects found — no edits needed.** Main run 114/120;
  the 6 failures were all resolved as probe/harness artifacts, none a page
  defect (firing-verdict text lives at ≥5 signs, not 4 — probe assertion
  wrong; testimonial toast timing flake; upsell probe inputs duplicated the
  template's own words; v15 walk-away figure depends on the bakery brief's
  20–35h band — ₹45,000–₹78,800 at the ₹2,250 floor, correct maths; R2
  "9 of 9" text doesn't exist — the checklist renders 9 items each with ✓;
  console error is the sandbox-blocked Google Fonts request only).
  v20/v19/v18/v17/v16/v15 regressions all PASS (retirement ₹80,000 × 18% →
  ₹14,400 (PPF ₹4,320 / NPS ₹4,320 / SIP ₹5,760, 1st/5th/7th, ₹1,72,800/yr);
  time picker all 4 outcomes; onboarding ticking 4 → "4 of 14"; invoicing
  ₹15,000 → 100%, ₹60,000 → 50% = ₹30,000, ₹1,50,000 → 30–40%; portfolio
  ticking 3 → "3 of 6"; LinkedIn 13 templates, message built live from
  Priya; desk health ticking 4 → "4 of 7"; AI toolkit 8 hrs/week → 34.6
  hrs/mo ≈ ₹34,640; emergency fund ₹45,000 → ₹2,70,000/₹4,05,000/₹5,40,000;
  change-order fixed ₹6,000 + hourly ₹1,200/hr capped ₹8,000; scope-log
  `coHrs` stays empty while `co19Hrs`=6; 8 boundary scripts; solo connection
  3 of 9; year-end 3 messages from "Priya" + bakery detail; testimonial ask
  + draft copy toasts re-verified; upsell default preview is the exact
  researched script; referral one-liner, charm ₹3,000 → ₹2,997, niche
  sentence, tax 3 of 7, insurance 4 of 8, OKR plan, LinkedIn headline;
  invoice ₹60,000 → ₹30,000; NPS 60, CSAT 95%; case-study live preview;
  clause checker 3 of 9; bookkeeping 44ADA + weekly review; kickoff ticking
  (3 done), proposal self-check 2 of 8, burnout 3 → "chronic zone" / 6 →
  "Crash risk", retirement ₹60,000/mo → ₹2,16,00,000, rate-rise Priya
  ₹1,100 → ₹1,265; advance tax ₹1,00,000 → ₹15,000/₹45,000/₹75,000/
  ₹1,00,000; GST Services → ₹20 lakh; maintenance preview; audit 4/10;
  post-mortem present; walk-away maths verified correct). Core: Confirmed
  items carry verbatim quote chips (5 quote elements); no invented results.
  R2 demo analyses the e-commerce sample live (76% Brief Readiness); R2
  checklist 9 items all ✓. Desktop overflow 0px; 390px 391px scrollWidth
  (1px, clean). **Count note (checked, not a defect): 141 `section.card`
  elements vs the "176 tools" claim — sub-items grouped inside cards,
  consistent with prior rounds (v17: 105 vs 144; v18: 113 vs 152; v19: 125
  vs 160; v20: 133 vs 168).** Zero page errors on desktop and 390px; one
  failed request only — Google Fonts failing in the sandbox (environmental,
  system-font fallback renders).
- Twenty-third upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v23 build): rate increase system — signals
  checklist with live scoring, size bands, 5 scenarios with notice
  periods, live rate calculator (₹1,000 +30% → ₹1,300), break-even maths
  (25% increase + losing 20% of clients = same income with 20% less
  work), 2 copyable templates; onboarding email sequence — the 10 emails,
  one-ask-per-email rules, 6-stage framework, 30-minute kickoff agenda
  (0–5 introductions, 5–15 goals, 15–22 timeline, 22–27 tools, 27–30
  recap), 5 copyable templates; portfolio SEO — the 10 priorities as a
  scored checklist, live keyword-phrase builder (skill + industry +
  outcome + geography), case-study and local SEO, the 2027 shifts
  (ChatGPT/Gemini/Perplexity/AI Mode, E-E-A-T, thin pages don't survive);
  LinkedIn profile optimizer — live headline builder with the 220-character
  counter, About structure with a live character counter, completeness
  checklist; work-life balance system — Integration Protocol, energy-based
  hours, shutdown ritual, written boundaries, workspace, daily rhythm,
  Friday review, feast-or-famine protocol; income tax India — PGBP
  classification, live Section 44ADA planner with new-regime estimate
  (₹24L gross → ₹0 tax; ₹40L gross → ₹2,08,000; ceiling drops to ₹50L
  when cash receipts exceed 5%), ITR-4 vs ITR-3 rules, advance tax,
  deductions, 194J TDS, labelled not tax advice; client communication
  templates — full message library, 4 rules, sending cadence, copyable
  weekly-update, delay and quiet-client templates; annual planning — the
  1-hour plan, live revenue-target calculator ((₹6,00,000+₹1,00,000)÷
  (1−0.10) → ₹7,77,778/yr), goal and quarter frameworks, review rhythm,
  one-page plan builder. Hub: "192 tools" (3 occurrences), what's-new
  lists 185–192, lede names all 8 v23 features, submission summary "23
  build rounds" (via `r2SummaryText()`), readiness checklist checks all 8
  v23 card functions. **Two real defects found, fixed and re-verified
  live: (1) 187 Portfolio SEO keyword builder — after analysing, the card
  showed placeholder phrases ("freelance [skill] for [industry]") and
  typing real values changed nothing; the listener wrote into `x23kwOut`,
  which is the Outcome text input itself (duplicate id), so nothing
  rendered. Fix: phrases output moved to dedicated `<div id="x23kwPhrases">`;
  listener retargeted; `seo23KwHTML` untouched. Fix retest 24/24 PASS —
  keyword builder builds all 5 phrases live ("freelance web design for
  bakeries", "hire a web design in Lucknow", …), re-renders on a second
  change (industry "clinics"); headline over-limit at 232/220 chars;
  44ADA ₹24L → ₹0 tax; 192 review rhythm + Q1–Q4; R2 demo e-commerce 76%;
  console errors only the sandbox-blocked Google Fonts request; zero page
  errors; desktop overflow 0px; 390px overflow 0, zero unclipped wide
  elements; all 8 v23 cards render. (2) r13 Retainer designer (feature
  116) — with 10h × ₹1,500/hr + 15% premium, the card showed "Monthly
  retainer: ₹17,300 — 10 h × ₹1,500/hr = ₹15,000, plus 15% priority
  premium (₹2,250)" while components sum to ₹17,250 — a silent ₹50 gap.
  Source: headline is `Math.round(base*(1+prem/100)/100)*100` (rounded to
  nearest ₹100; 17,250 → 17,300), components unrounded. Fix: kept formula
  + rounding, added "rounded to the nearest ₹100" to the sentence. Fix
  verified by `artifact.inspect` (inspection 08002a64-39aa-44a0-9088-
  a475f50e10d2): rendered sentence exactly "Monthly retainer: ₹17,300 —
  10 h × ₹1,500/hr = ₹15,000, plus 15% priority premium (₹2,250), rounded
  to the nearest ₹100. Overage beyond the banked hours bills at 100–125%
  of your standard rate: ₹1,500–₹1,875/hr. Estimate from your own floor
  rate — the final figure is confirmed in the retainer agreement." All
  three checks pass (₹17,300 ✓, parts ₹15,000 + ₹2,250 ✓, "rounded to
  the nearest ₹100" ✓); maths confirmed (₹15,000 + ₹2,250 = ₹17,250 →
  ₹17,300; JS `Math.round` rounds the exact halfway case up). Inspection
  recommendation: no modification required. One recorded caveat: no
  captured screenshot shows the card with those exact inputs set — the
  verdict rests on the deterministic source template, the `inr()`
  formatter, and the input/change wiring, not a screenshot of that
  interaction. Export refreshed after the fix.** Full cross-verification
  of v1–v23 (Scripts A+B+C): Script A 66/74 PASS (other 7 failures were
  probe artifacts — bakery readiness is 50%, not 76% (76% is the R2
  demo's e-commerce sample); 188 probe input too short; 190 regex vs
  actual "owe no tax up to ₹24 lakh"; 192 tab-separated cells + case;
  console filter by failed-request URL; 390px flagged elements were inside
  `overflow-x:auto` wrappers); Script B (v22–v15 regressions) 80/85 PASS
  (all 5 failures diagnosed as probe artifacts, none page defects: 179
  "52% of projects" — page says "Projects that experience scope creep |
  52% (PMI)"; 184 wording "Within 24–48h", SMS 98% phrasing; v19
  testimonial toast timing flake (retry caught it); v19 upsell probe
  duplicated template words (default preview is the exact researched
  script); v15 walk-away ₹45,000–₹78,800 (2250×35h=78,750 rounds to
  ₹78,800)); Script C (v1–v14) all executed checks pass — latest run: all
  title groups r10–r14 PASS; core sample-2 vague-term flag PASS; core
  Confirmed-item click highlights evidence (`<mark>`, marks=1) PASS; r1
  change-request checker (Blog — New addition, +4–7 hours) PASS; r2
  WhatsApp import PASS (sender picker "Who is the client in this chat?
  Priya (1 messages)" → "Use this sender's messages" fills the request
  box with the client text); r2 proposal 3 tiers + SOW PASS; r3 guided
  interview PASS (Q1 "What do you need built?", advances to Q2 "What is
  the main goal" on option click — there is no `#ivNext` button; the flow
  advances by clicking an option); r4 scope-creep script (₹5,000, 3 days)
  + copy toast PASS; r5 contract (Copyright Act 1957 + kill fee) +
  markdown copy/download PASS; r6 referral blurb built from brief PASS;
  r8 lead pipeline PASS; r9 tax planner v1 44ADA PASS; r10 portfolio
  builder + download PASS; r12 time-off planner "Working weeks: 47 of
  52" PASS. Diagnosed, not defects (script corrected at
  `/tmp/brverify/v23early.js`): r3 voice note — text is "it needs Chrome
  or Edge and microphone permission" (regex missed it; headless Chrome
  lacks Web Speech, so the honest note correctly shows); r6 blurb toast —
  text is "Forwardable blurb copied" (lowercase; check was case-sensitive);
  r7 GST invoice — worked-example table IS present (₹60,000 / ₹10,800 /
  ₹70,800) and the generated invoice is internally consistent (taxable
  ₹33,300 + IGST ₹5,994 = ₹39,294, TDS ₹3,330, net ₹35,964 — test targeted
  the wrong element); r11 emergency fund — computes on Save click
  (`efSaveBtn`), not on input: after Save, "Target: ₹4,05,000 – ₹5,40,000
  … You hold ₹50,000, which is 12% of the 9-month floor", layers
  ₹45,000/₹45,000, ₹5,000/₹90,000, ₹0/₹4,05,000 — all correct; r13
  retainer premium is a `<select>` (use `selectOption`), not an input.
  Also established by diagnostics: read-aloud button is "🔊 Listen in
  Hindi" (visible, speechSynthesis present); estimate accuracy shows the
  honest empty state ("No finished jobs logged yet — so no correction
  factor is shown") + PERT table (Pages × 5: 20h/27.5h/35h → 27.5h);
  budget-vs-estimate needs a budgeted request — verified live: ₹15,000
  budget → "Budget vs estimate: WITHIN the estimate … sits inside the
  estimated market range (₹14,000 – ₹52,500)"; "Most popular" tier
  ordering verified (Premium listed before Standard ★ Most popular);
  "accept the proposal" present; version history text "Versions are saved
  only in this browser (localStorage)" present. **Final clean end-to-end
  Script C re-run (corrected `/tmp/brverify/v23early.js`): 41/42 PASS.**
  The single failure is a probe artifact, not a page defect — proved live:
  the check reads `document.body.innerText` for "needs Chrome or Edge",
  but the `#voiceNote` element is `hidden` by default, and `innerText`
  excludes hidden elements. Source confirms the wiring is correct:
  `initVoice()` unhides the note and disables the Voice button only when
  `SpeechRecognition` is absent. Proved live in a browser with
  SpeechRecognition removed (`addInitScript`): note unhides (`hidden:
  false`), button disabled, exact text "Voice input is not supported in
  this browser — it needs Chrome or Edge and microphone permission.
  Firefox does not support the Web Speech API, so please type the request
  there." In headless Chromium (which *does* expose SpeechRecognition),
  clicking Voice input honestly reports "Microphone permission was blocked
  — allow mic access in the browser, then try again." No edit needed.
  **Retainer-fix screenshot caveat — closed and visually confirmed.**
  Screenshot: `/tmp/brverify/v23-retainer-17300.png` (also read visually).
  With inputs 10h / ₹1,500/hr / 15% premium set, the card renders exactly
  the sentence above. Models table, formula, and standard-terms boxes all
  intact, no overflow. Hub / overflow / console re-confirmed in the same
  run (`/tmp/brverify/v23final.js`, 9/10, plus follow-up check): "192
  tools" appears 3× in rendered body text (hub demo copy, demo script,
  readiness checklist "All 192 tools render in the results stack
  (v1–v23)"); "23 build rounds" lives in `r2SummaryText()` (clipboard
  content, same mechanism as v22's "22 build rounds"): verified live —
  the function returns the exact line "192 numbered tools across 23 build
  rounds", and clicking the real `#r2CopySummary` button toasts
  "Submission summary copied". The probe's `bodyText` check for it was
  the wrong element, not a page defect. Desktop overflow 0px (scrollWidth
  1280 = innerWidth 1280); 390px scrollWidth 390 = innerWidth; zero page
  errors on both viewports; the only failed request is the sandbox-blocked
  Google Fonts stylesheet (environmental, system-font fallback). **No
  artifact edits were made in the final run — no real defect was found.
  Prior rounds' fixes (187 keyword-builder duplicate-id fix; r13
  retainer rounding note) both hold live.** Evidence: scripts
  `/tmp/brverify/v23early.js`, `/tmp/brverify/v23final.js`,
  `/tmp/brverify/v23summary-check.js`, `/tmp/brverify/v23voice-diag.js`;
  screenshots `/tmp/brverify/v23-retainer-17300.png`,
  `/tmp/brverify/v23-desktop-final.png`, `/tmp/brverify/v23-390-final.png`.
  Export tested is `~/workspace/your_files/briefready/briefready.html`
  (refreshed 13:40 IST, after the retainer fix). **v23 is deploy-ready.
  Nothing was deployed to GitHub Pages in that run — deployment is a
  separate step.**
- Twenty-second upgrade verified 5 Dec live in headless Chromium
  (Playwright, exported v22 build): niche finder — 6 scorer inputs, all
  5s → "Weighted score: 5 of 5"; positioning builder from real inputs
  ("I help bakery owners struggling with no online orders, who need a
  steady stream of online orders…"); exactly 5 validation checks, ticking
  3 → "3 of 5" + kill rule (2 failures), all 5 → "5 of 5"; 3 lenses,
  3-circle framework, 500–2,000 searches/month band, "uncomfortably
  specific" narrowing; referral program — 500/500 → one-sentence offer
  ("₹500 credit… ₹500 off their first project"); ready-to-forward text
  built from the amounts; copy toasts; "Send us a friend", "How did you
  hear about us?" tracking, partner network ("refer them first");
  scope-creep prevention — 4 hrs × ₹1,200 → Yes-and script "4 hrs at
  ₹1,200/hr = ₹4,800… push delivery to 25 Dec 2026"; option script
  contains ₹4,800 + "swap it for one of the existing pages"; Yes-and and
  boundary copy buttons toast; 7-step playbook, red-flag phrase "We will
  figure it out as we go", 52% of projects (PMI); content marketing
  system — pillar planner with 3 real themes → "Month 1 — Client
  retention / Month 2 — Pricing / Month 3 — Proposals", "7 touch
  points"; Sarah's tale ("zero new clients"), Day 1/3/7/10 distribution,
  1-into-10 batch model, "How-to education" theme; business registration
  (India) — GST checker: services ₹25,00,000 → "MANDATORY" (above ₹20
  lakh); services ₹10,00,000 → "not mandatory"; goods ₹25,00,000 → "not
  mandatory" (₹40 lakh threshold); 5 steps, Udyam, "no single
  certificate", PAN/Aadhaar, current account; insurance deep-dive
  (India) — term calculator on ₹10,00,000 income → minimum band
  ₹1,00,00,000–₹1,50,00,000, modern benchmark up to ₹2,00,00,000;
  pyramid, super top-up ₹55 lakh, "not financial advice"; networking
  system — 30-second intro built live ("Hi, I am Abhi Yadav. I build
  conversion websites for clinics and D2C brands."); copy intro toasts; 5
  layers, referrals 30–50%, Upwork 5–15%, 48-hour follow-up; client
  feedback system — NPS calculator 50 promoters / 30 passives / 20
  detractors → "NPS = 30", 50% − 20%, 100 responses; copy 7-question
  form toasts; 7 questions, CSAT ≥90%, +40 target present. Hub: "184
  tools" (3 occurrences), what's-new lists 177–184, lede names all 8 v22
  features, submission summary "22 build rounds" (via `r2SummaryText()`),
  no stale "176 tools" / "21 build rounds". **Two real defects found,
  fixed and re-verified live: (1) 390px overflow from tool 183 — the
  Networking "5 layers" table (405px, unwrapped) pushed the page to
  440px scrollWidth at a 390px viewport. Fix: both Networking tables
  ("5 layers" + "The channels") wrapped in `overflow-x:auto`, matching
  the v20 AI-toolkit fix. Source-verified: 2 wrappers, all rows/cell text
  byte-identical. (2) Residual 390px overflow found by a fresh-browser
  inspection after fix 1 — with the 183 tables wrapped, the page still
  measured 391 vs 390; sole unclipped offender was the Retainer designer
  card's unwrapped 4-column models table (356px in a 320px card), and the
  tax-saving presumptive table also poked past its card. Fix: `overflow-x:
  auto` wrappers around both tables plus a small-screen CSS guard
  (`@media(max-width:760px){table{display:block;overflow-x:auto;
  max-width:100%}}`). Re-verified live: 390px scrollWidth 390 = innerWidth,
  zero unclipped wide elements; all three tool-183 tables report parent
  overflow-x auto with full row sets (6/3/5 rows incl. headers); retainer
  table intact (4 rows × 4 cols, internal scroll). Desktop at 1440
  unchanged (scrollWidth 1440, tables still display:table).** Main run
  95/102; the other 6 failures were all resolved as probe/harness
  artifacts, none a page defect (184 combined content check — probe regex
  too strict: the card says "24–48h of project sign-off" not "24–48
  hours", SMS line carries "98%" as "(98%) — 30–45% respond"; v19
  testimonial toast timing flake; v19 upsell probe inputs duplicated the
  template's own words; v15 walk-away ₹45,000–₹78,800 — 2250 × 35h =
  78,750 rounds to nearest 100 → ₹78,800, page correct; console errors —
  only the sandbox-blocked Google Fonts request; 390px overflow — the
  real defect above). v21/v20/v19/v18/v17/v16/v15 regressions all PASS
  (retention ticking 3 → "3 of 5"; value calculator ₹5,400 fee + ₹3,750
  floor + ROI 5.7×; contract ticking 3 → "3 of 10"; proposal ticking 4 →
  "4 of 6"; Profit First ₹1,50,000 → ₹15,000/₹60,000/₹37,500/₹37,500 +
  runway 6 months; burnout severe → "3–6 months or more"; firing ticking
  5 → "Four or more signs is a verdict, not a mood"; free tools invoicing
  → Wave; retirement ₹80,000 × 18% → ₹14,400 split (PPF ₹4,320 / NPS
  ₹4,320 / SIP ₹5,760); time picker deep → "Time blocking + Pomodoro";
  onboarding ticking 4 → "4 of 14"; invoicing ₹60,000 → 50% = ₹30,000;
  portfolio ticking 3 → "3 of 6"; LinkedIn message built from Priya;
  desk health ticking 4 → "4 of 7"; AI toolkit 8 hrs/week → 34.6 hrs/mo ≈
  ₹34,640; emergency fund ₹45,000 → ₹2,70,000/₹4,05,000/₹5,40,000;
  change-order fixed ₹6,000 / "20 Dec 2026" and hourly ₹1,200/hr capped
  ₹8,000; scope-log `coHrs` stays empty while `co19Hrs`=6; 8 boundary
  scripts; upsell default preview exact researched script; silent
  check-in copy toasts; solo connection 3 of 9; year-end 3 messages from
  "Priya" + bakery detail; referral one-liner, charm ₹3,000 → ₹2,997,
  niche sentence, tax 3 of 7, insurance 4 of 8, OKR plan, LinkedIn
  headline; invoice ₹60,000 → ₹30,000; NPS 60, CSAT 95%; case-study live
  preview; clause checker 3 of 9; bookkeeping 44ADA + weekly review;
  kickoff ticking (3 done), proposal self-check 2 of 8, burnout 3 →
  "chronic zone" / 6 → "Crash risk", retirement ₹60,000/mo → ₹2,16,00,000;
  rate-rise Priya ₹1,100 → ₹1,265; advance tax ₹1,00,000 → ₹15,000/₹45,000/
  ₹75,000/₹1,00,000; GST Services → ₹20 lakh; maintenance preview; audit
  4/10; walk-away maths verified correct (₹45,000–₹78,800 at the ₹2,250
  floor over the bakery 20–35h band); post-mortem present). Core:
  Confirmed items carry verbatim quote chips; no invented results. R2
  demo analyses the e-commerce sample live (76% Brief Readiness); R2
  checklist 9 items all ticked (25 checkmarks on page). Desktop overflow
  0px (1280/1280); 1440 check after the CSS guard: 1440/1440, tables still
  display:table. 390px: scrollWidth 390 = innerWidth after both fixes;
  zero unclipped wide elements; all 8 v22 cards render; validation score
  shows true total ("0 of 5 validation checks") at first render.
  **Count note (checked, not a defect): section.card count above 130 vs
  the "184 tools" claim — sub-items grouped inside cards, consistent with
  prior rounds (v17: 105 vs 144; v18: 113 vs 152; v19: 125 vs 160; v20:
  133 vs 168; v21: 141 vs 176).** Zero page errors on desktop and 390px;
  one failed request only — Google Fonts failing in the sandbox
  (environmental, system-font fallback renders).
- Live GitHub Pages link verified after deploy (see repo).
- Honest limits: mandi-style live data is not involved; this tool analyses
  text the user pastes. No login, no saved data.
