# Flocci Pulse

**Run the room. Understand your people.**

Nine formats, one real-time platform: live polls, quizzes (MCQ), word clouds, surveys, forms, petitions, live presentations, Experience Management (XM with true eNPS), and branching persona assessments.

- **Live App:** [https://pulse.flocci.in](https://pulse.flocci.in)
- **Customer Guide & Docs:** [https://heyafsar.github.io/flocci-pulse/](https://heyafsar.github.io/flocci-pulse/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Free Credits:** [https://account.flocci.in/plans](https://account.flocci.in/plans) (Free to start: 1,000-credit Founders Gift + 500 free monthly credits; audience responses are always free)

![Cover](cover.png)

---

## A Day Inside Flocci Pulse

### Before Flocci Pulse: Four Tools, Broken Exports, Blank-Page Friction

On Monday morning, your HR lead opens Culture Amp to send a quarterly eNPS wave, exports CSVs to tag open-text comments by hand, and spends two hours writing a leadership summary. On Wednesday afternoon, your product speaker opens Mentimeter for an all-hands word cloud and Q&A, hits a participant cap, and asks attendees to switch to a separate Typeform link for post-session feedback. On Thursday, your L&D team builds a leadership competency quiz in yet another tool because Typeform cannot score Likert sums or check response consistency.

You pay four vendors, maintain four branding setups, and your audience still gets bounced between links.

### After Flocci Pulse: One Engine From Live Stage to Quarterly XM

On Monday morning, your HR lead launches an **XM wave** inside your organization workspace in **Flocci Pulse**. Because your team already researched your target cohort in **Flocci Leads** or **Flocci Workspaces** and wrote the research goal in **Flocci Library**, Pulse prefills the survey objective and audience automatically. As employees submit responses, Pulse runs 0-100 sentiment scoring, clusters verbatims by theme, and drafts an executive comparison narrative against last quarter's wave.

On Wednesday afternoon, you take the stage for a 200-person workshop. Attendees scan one **QR code** or type a **6-letter join PIN** with zero registration. You advance slides from your **phone remote**, draw live annotations onto the shared canvas, watch a **word cloud** swell in real time, and field **upvoted, moderated Q&A** without switching tabs.

On Thursday, your L&D team publishes a **Persona Intelligence** assessment with multi-level branching, consistency-pair reliability checks, and a team-compatibility grid, all on the exact same platform.

---

## Exhaustive Functional Guide

### 1. Nine Formats on One Polymorphic Engine

1. **Polls:** Instant single-choice or multi-choice voting with live result bars.
2. **Quizzes (MCQ):** Timed or untimed assessments with named sections, classic or focus participation modes, and automatic scoring.
3. **Word Clouds:** Real-time audience term aggregation that updates on stage as responses arrive.
4. **Surveys:** Multi-question structured feedback with conditional branching and adaptive one-question-at-a-time steppers.
5. **Forms:** Structured intake, event registrations, and lead capture.
6. **Petitions:** Public campaign pages with supporter signatures and shareable social previews.
7. **Live Presentations:** Full presenter-led decks with interactive slides, 6-letter join PINs, QR codes, mobile remote control, live drawing-canvas annotations, NTP-synchronized timers, and moderated, upvotable Q&A.
8. **Experience Management (XM):** Recurring survey waves under named XM programs for tracking true eNPS, wellness, and management-support indexes with driver analysis, 0-100 sentiment scoring, semantic verbatim clustering, and AI executive wave narratives.
9. **Persona Intelligence (PI):** Multi-level branching personality and competency assessments supporting Choice Tally, Likert Average, and Likert Sum scoring models, consistency-pair reliability checks, and team-compatibility grids.

### 2. Live Presentation & Audience Experience

- **Zero-Registration Participation:** Audience members never create an account or install an app. They join via a 6-letter PIN or QR code using temporary guest sessions.
- **Phone Remote Control:** Presenters control slide progression, open/close voting, and moderate incoming Q&A directly from their phone while the stage screen stays clean.
- **Live Canvas Annotations:** Draw directly over slides with real-time mirroring to projector and attendee screens.
- **Synchronized Timers:** Network-time-synchronized countdowns keep presenter, projector, and audience clients aligned even on uneven mobile connections.
- **Privacy-First Analytics:** Tracks timezone-inferred country, browser language, device class, UTM campaigns, and drop-off funnels without capturing raw IP addresses or requiring participant cookies.

### 3. Authoring, Agent-Native MCP & Exports

- **AI Magic Wand:** Describe what you need in plain English, or attach a PDF, DOCX, TXT, CSV, or image, and Pulse generates a validated, ready-to-launch poll, quiz, or branching journey.
- **Built-in MCP Server & OAuth 2.0:** Connect compatible AI assistants directly to Flocci Pulse to create, configure, deploy, and inspect polls, surveys, and XM programs programmatically.
- **Scoped API Tokens:** Issue scoped `fai_*` tokens for automated workflows and integrations.
- **Analytics & Exports:** Real-time response dashboards, wave-over-wave XM comparisons, and clean data exports for reporting.

### 4. Collaboration, Workspaces & Permission Model

- **Personal vs. Organization Plane Isolation:** Switching into an organization workspace scopes all content creation (polls, surveys, live sessions, XM waves, persona programs) to that organization. Organization content cannot be accidentally leaked onto public personal profiles.
- **Role-Based Co-Management:** Organization owners, org admins, and team leads can co-manage XM programs and shared content without sharing passwords.
- **Social & Engagement Controls:** User follows, threaded comments on public content, direct messages (scoped to co-members when inside an organization), and browser push notifications.

---

## Flocci Ecosystem Perspective

### Sibling Products Powering the Experience
- **Flocci Leads & Flocci Workspaces:** Audience segments you research in Leads or Workspaces flow into Pulse's survey authoring prompt automatically as ambient context cues.
- **Flocci Library:** Approved research objectives in Library hand off cleanly into Pulse's survey brief with one click.
- **Flocci Projects:** Research follow-up plans can be reviewed and executed across Pulse and sibling apps from Projects.
- **Flocci Chat:** Ask Chat about your own Pulse creation cadence, response volume, and live session frequency.

### Flocci Graph & Flocci Graph Search
- **Events Emitted:** Pulse emits `pulse.content.created`, `pulse.vote.submitted`, `pulse.session.started`, and `pulse.response.submitted`.
- **Strict Content Privacy:** Vote choices and free-text survey answers **never** enter Flocci Graph. Graph records only structural activity (that a poll was created, a vote occurred, or a live session started).
- **How Graph Search Surfaces Pulse:** Graph and Chat's `my_flocci_activity` layer let you answer questions like *"How many polls and surveys did I create this month, and how many were org-scoped?"*, *"How much participation does my content get?"*, and *"How often does my team run live presentation sessions?"*

### Flocci Intelligence
- **Magic Wand Authoring:** Classifies prompts, builds validated JSON structures for all nine formats, and validates forward-only branching graphs for XM and Persona journeys.
- **XM Sentiment & Clustering:** Automatically scores open-text responses (0-100), groups verbatims into semantic themes, and writes executive narratives comparing survey waves.

### Unified Flocci Account & Plans
- Sign in once via [Flocci Account](https://account.flocci.in) with personal or organization persona switching.
- Every creator starts free with a **1,000-credit Founders Gift** plus **500 free monthly credits** at [https://account.flocci.in/plans](https://account.flocci.in/plans).
- Audience participation is always free and never blocked by creator wallet limits.

---

## Competitor Comparison

| Capability | Flocci Pulse | Mentimeter | Typeform | Culture Amp / Qualtrics |
| :--- | :--- | :--- | :--- | :--- |
| **Supported Formats** | 9 formats in 1 engine (Polls, MCQ, Word Cloud, Survey, Form, Petition, Live Deck, XM, Persona) | Live polls, word clouds, Q&A, quizzes | Forms and branching surveys | Enterprise XM and eNPS surveys |
| **Live Stage Control** | 6-letter PIN, QR, phone remote, canvas annotations, moderated Q&A | PIN/QR and live slides | Not built for live stage | Not built for live stage |
| **XM & eNPS Intelligence** | Recurring waves, true eNPS, 0-100 sentiment, verbatim clustering, wave narratives | Basic word/poll export | Manual export/integrations | Full XM (enterprise pricing) |
| **Branching Assessments** | Multi-level DAG branching, consistency pairs, team-compatibility grids | No | Logic jumps (no psychometric scoring) | Separate modules |
| **Agent-Native (MCP)** | Built-in MCP server + OAuth 2.0 | No | No | No |
| **Pricing Model** | Shared credit wallet (1,000 Founders Gift + 500/mo free); responses always free | Per-presenter subscription | Per-seat + response caps | Annual enterprise contracts |

---

## Showcase

![Showcase](hero.png)

---

## Get Started

- Launch Flocci Pulse: [https://pulse.flocci.in](https://pulse.flocci.in)
- View Plans & Free Credits: [https://account.flocci.in/plans](https://account.flocci.in/plans)
- Read the Live Docs: [https://heyafsar.github.io/flocci-pulse/](https://heyafsar.github.io/flocci-pulse/)
- Explore the Ecosystem: [https://flocci.in](https://flocci.in)
