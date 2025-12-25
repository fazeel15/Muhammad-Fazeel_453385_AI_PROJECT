# Prodiasto Website Blueprint (WordPress + Elementor Pro)

This blueprint now includes **production-ready copy** for every page plus detailed Elementor build steps. Paste the content into Elementor Pro, promote repeating pieces to Global Widgets, and wire the forms to your CRM so the site ships quickly.

## Brand Foundations
- **Positioning:** "We design and deploy agentic AI workflows that automate decision-making, routing, and execution for your business." 
- **Tone:** Confident, concise, outcomes-first. Avoid jargon; highlight measurable gains (time saved, error reduction, revenue impact).
- **Visual language:** Futuristic but clean. Rounded cards, subtle gradients, and glow edges that echo the logo.

### Color System
- **Primary Navy:** `#0A1E3F` (body text, headings, nav background)
- **Signal Orange:** `#F26522` (CTA buttons, icons, progress highlights)
- **Gradient Accent:** Navy → Orange linear gradient (60°) for hero and buttons
- **Soft Slate:** `#0F2C55` (cards, section backgrounds)
- **Cloud:** `#F5F7FB` (contrast backgrounds)
- **Success Green:** `#3CCF91` (badges, checkmarks)

### Typography
- **Headings:** "Poppins" or "Space Grotesk", 700 weight.
- **Body:** "Inter" 400–500 weight for readability.
- **Buttons:** Uppercase, tight letter-spacing (2–4%).

### Buttons & Badges
- Primary CTA: Gradient background (navy→orange), white text, pill radius `999px`.
- Secondary CTA: Navy outline, text navy, hover to solid navy with white text.
- KPI badges: Small pill with navy text on Cloud background.

## Global Elementor Setup
- **Global header:** Logo left, menu right, CTA button "Book a Discovery Call". Mobile menu slides in from right; CTA stays visible.
- **Global footer:** Columns for About, Solutions, Resources, Contact; include social links and a newsletter form.
- **Global styles:** Set color palette + typography as above. Define card shadow `0 20px 50px rgba(10,30,63,0.08)` and radius `16px`.
- **Reusable widgets:** CTA banner, Testimonial card, KPI row, Step row, FAQ accordion, Pricing card, Contact form block.

## Site Map & Copy Blocks
Each section lists the widget composition and fully written copy. Replace placeholders like `<Client Name>` when real logos arrive.

### 1) Home
- **Hero (2-col):**
  - **Heading:** "Agentic AI that connects intelligence—and executes."  
    **Subtext:** "Prodiasto designs autonomous workflows that route data, decide with guardrails, and trigger actions across your stack."
  - **Buttons:** Primary **Book a Discovery Call** → Contact page. Secondary **See Use Cases** anchors to the Use Cases section.
  - **Right visual:** Lottie or static workflow map. Overlay KPI chips: "74% faster routing", "-38% manual ops", "<4 weeks to pilot".
- **Proof row:** Logos (placeholder greyscale). Badge: **"Pilots delivered in under 4 weeks"**.
- **Value pillars (3 cards):**
  1) **Diagnose the flow** — "We map the decisions, handoffs, and data contracts you actually use."  
  2) **Design agents + guards** — "Multi-agent graphs with deterministic checks, evals, and fallbacks."  
  3) **Deploy & monitor** — "Production runbooks, dashboards, and human-in-the-loop for safety."
- **Flagship use cases (6-card grid):**
  - **Lead triage agent:** "Routes by fit, intent, and risk; updates CRM instantly." CTA **See workflow**.
  - **Ticket intelligence:** "Auto-summarize, classify, and suggest next actions for support." CTA **See workflow**.
  - **RevOps enrichment:** "Pull firmographics, intent, and product signals into the account record." CTA **See workflow**.
  - **Inventory routing:** "Match orders to inventory and carriers; escalate exceptions." CTA **See workflow**.
  - **Risk alerts:** "Detect anomalies, trigger guardrails, and notify owners with context." CTA **See workflow**.
  - **Agentic RPA:** "Replace brittle scripts with tool-aware agents plus approval steps." CTA **See workflow**.
- **How it works (3 steps):** Discover (Week 1, Prodiasto) → Blueprint (Week 1–2, Joint) → Deploy (Week 2–4, Prodiasto + Client). Use arrows and microcopy beneath each.
- **Outcome metrics:** Two-column stats with supporting blurbs: **"61% faster triage"**, **"40% fewer handoffs"**, **"2.4x SLA compliance"**. Each blurb ends with **Talk to us** link.
- **Testimonials (slider):**
  - "Prodiasto shipped a pilot in 23 days and cut manual routing in half." — **Ops Lead, <Client Name>**
  - "Their guardrails made our legal team comfortable from day one." — **VP RevOps, <Client Name>**
- **CTA banner:** "Ready to build an agentic pilot?" Button **Book a Discovery Call**.

### 2) Services (Agentic Solutions)
- **Hero:** Heading "Agentic AI services built for revenue, support, and ops teams." Subtext: "From diagnostics to ongoing tuning, we deliver usable agents with safety and observability built-in." Buttons: **Schedule Blueprint** (Contact) and **View Pricing** (anchor).
- **Service cards (4):**
  - **Agentic Diagnostics (1 week):** "Journey map, failure modes, data audit, ROI model." CTA **Start Diagnostics**.
  - **Workflow Orchestration (2–4 weeks):** "Design agent graphs with deterministic policies, retries, and eval checkpoints." CTA **Orchestrate My Flow**.
  - **Data & API Fabric (2 weeks):** "Unify CRMs, ERPs, support tools; create tool schemas and contracts." CTA **Connect My Stack**.
  - **MLOps & Monitoring (ongoing):** "Eval harnesses, drift alerts, human approvals, audit logging." CTA **Add Guardrails**.
- **Tech stack strip:** Logos or text line for OpenAI, Anthropic, Gemini, LangChain, LlamaIndex, Zapier, n8n, Make, Airflow, Databricks, Snowflake, Postgres, Supabase.
- **Delivery model (tabs):**
  - **Fixed-scope pilots:** "1 workflow, 2–3 tools, eval harness, launch in <30 days."  
  - **Retainers:** "Monthly roadmap, optimization, incident response, SLA-backed."  
  - **Co-build with your team:** "Embed with your engineers; ship patterns and runbooks."  
- **Guarantee strip:** Badge **"Pilot delivered in 30 days or next month is free"** with small-print note "Scope must remain fixed".

### 3) Use Cases
- **Filters (Tabs):** Revenue | Support | Operations | Data/Risk.
- **Card template (use for each use case):**
  - **Title**
  - **Problem:** One sentence.
  - **Outcome:** One sentence.
  - **Triggers / Inputs:** Bullet list.
  - **Actions (tools):** Bullet list with tool names.
  - **Safety / guards:** Bullet list.
  - **CTA button:** **Discuss this flow**.
- **Revenue tab copy:**
  - **Lead routing agent:** Problem "Inbound leads stall or misroute." Outcome "Routes by fit and intent within 30 seconds." Triggers "Form fill, chat, demo request". Actions "Enrich in Clearbit, score, assign owner, create task". Safety "Rule-based overrides, sales capacity check".
  - **Proposal draft agent:** Problem "Reps spend hours assembling proposals." Outcome "Drafts tailored proposals with pricing blocks." Triggers "Opportunity stage change". Actions "Pull product SKUs, compose draft, route for approval". Safety "Template compliance, legal clause check".
  - **Expansion signals agent:** Problem "Signals buried across tools." Outcome "Flags churn/expansion risk weekly." Triggers "Usage drop, NPS, ticket volume". Actions "Summarize signals, email CSM, create play task". Safety "Thresholds + human approval".
- **Support tab copy:**
  - **Triage agent:** Problem "Tickets sit unprioritized." Outcome "Classifies, summarizes, and assigns instantly." Triggers "New ticket". Actions "Summarize, classify, route, suggest macros". Safety "PII mask, confidence threshold".
  - **Resolution co-pilot:** Problem "Agents search across tools." Outcome "Surfaces fix steps and links." Triggers "Agent request". Actions "Search KB, past tickets, code repos". Safety "Citations required, human final send".
  - **Post-resolution QA:** Problem "Inconsistent follow-up." Outcome "Checks sentiment, reopens if risky." Triggers "Ticket solved". Actions "Analyze tone, reopen or send survey". Safety "Negative threshold, audit log".
- **Operations tab copy:**
  - **Inventory routing:** Problem "Stock and shipping choices are manual." Outcome "Optimizes carrier + warehouse by SLA/cost." Triggers "New order". Actions "Check inventory, choose carrier, label, notify". Safety "Cost/SLA policy, exception queue".
  - **Vendor onboarding:** Problem "Docs and checks pile up." Outcome "Automates collection, validation, routing." Triggers "New vendor". Actions "Collect W-9, verify IDs, create profile". Safety "Compliance checklist, manual hold".
  - **Billing QA:** Problem "Invoices error-prone." Outcome "Compare POs, usage, and terms." Triggers "Invoice generated". Actions "Validate lines, flag variance, send to finance". Safety "Threshold rules, approval".
- **Data/Risk tab copy:**
  - **PII redaction:** Problem "Sensitive data leaks into logs." Outcome "Redacts and masks before storage." Triggers "Payload with PII". Actions "Detect entities, mask, log". Safety "Audit trail, deterministic regex + ML".
  - **Access policy guard:** Problem "Agent calls wrong systems." Outcome "Enforces role-aware access." Triggers "Tool call". Actions "Check policy, allow/deny, request approval". Safety "Role-based matrix, approvals".
  - **Fraud alert triage:** Problem "False positives swamp teams." Outcome "Ranks alerts and summarizes context." Triggers "New alert". Actions "Score, enrich, summarize, assign". Safety "Escalation paths, rate limits".

### 4) Process
- **Hero:** Heading "A predictable playbook for agentic deployments." Subtext: "We keep scope tight, ship fast, and leave you with runbooks you own." CTA **See Pricing**.
- **Timeline (4 steps):**
  1. **Discovery (Week 1):** Interviews, system audit, KPI alignment. Microcopy: "We pick one workflow with measurable upside."  
  2. **Blueprint (Week 1–2):** Journey map, agent graph, data contracts, eval plan. Microcopy: "You see the exact prompts, tools, and guardrails."  
  3. **Build (Weeks 2–4):** Agent graph, connectors, eval harness, UAT. Microcopy: "We demo weekly; you approve gating criteria."  
  4. **Launch & Monitor (Week 4+):** Observability, guardrails, retraining cadence. Microcopy: "Runbooks, alerts, and a safe rollback plan."  
- **Governance card:** Include RACI grid and badges "SOC2-ready posture", "PII minimization", "Audit logs".
- **FAQ accordion:**
  - How do you keep agents safe? → "Deterministic policies, eval harnesses, approvals, and audit logging."  
  - What if a tool is custom? → "We build connectors; expect 1–3 days to add a new tool."  
  - How do you measure success? → "Joint KPIs (time-to-resolution, SLA adherence, cost per task)."  
  - Who owns the IP? → "You own prompts, code, and artifacts built for you."  
  - What if we need training? → "We run enablement for your ops + engineering teams."  
  - Can you work with our security team? → "Yes—review architecture, data flows, and guardrails together."  

### 5) Pricing
- **Packages (3 cards):**
  - **Pilot — $6,000:** "1 workflow, up to 2 integrations, eval harness, 2-week hypercare." CTA **Start Pilot**.
  - **Growth — $12,000:** "2–3 workflows, up to 5 integrations, monitoring, monthly tuning, quarterly roadmap." CTA **Start Growth**.
  - **Scale — Custom:** "Unlimited workflows, dedicated architect, on-call SRE, compliance reviews." CTA **Talk to Architect**.
- **Comparison table rows to include:** Workflows, Integrations, SLO targets, SLA response time, Support hours, Reporting cadence, Enablement sessions, Compliance review.
- **FAQ snippet:** Billing terms, IP ownership ("you own artifacts"), data residency options.

### 6) About
- **Hero:** Heading "Agentic AI, built by operators." Subtext: "We’ve shipped automation across RevOps, support, and ops teams—now we’re applying agentic patterns with the same rigor." CTA **Meet the Team**.
- **Founding story block (copy):**
  "Prodiasto was founded to make agentic AI safe enough for real operations. We design agent graphs with deterministic guardrails, verify every tool call, and give your team observability and ownership."
- **Team strip:** Cards with headshots, roles, specialties. Microcopy examples: "<Name> — Architect — LLM safety & prompts", "<Name> — MLOps — evals & monitoring".
- **Principles list:** Reliability-first; Safety by default; Time-to-value; Human-centric design.
- **Certifications & partners:** Space for SOC2-in-progress, cloud partners.

### 7) Blog
- **Index layout:** Masonry/grid with category filters (Use Cases, Architecture, Safety, Ops).
- **Hero CTA:** "Get the Agentic Playbook" linking to a newsletter form.
- **Single post layout:** Title, date, author, hero image; content width ~700px; sidebar with CTA **Book a Call**, author bio, and related posts list.

### 8) Contact / Book a Call
- **Hero:** Heading "Tell us about your workflow — we’ll design the agent." Subtext: "Share your stack and success criteria; we’ll respond within one business day." CTA **Book a Discovery Call**.
- **Form fields:** Name, Work email, Company, Role, Workflow goal (textarea), Current tools (multi-select), Budget (dropdown), Timeline (dropdown), Optional file upload, Hidden fields for UTM + page source.
- **Sidebar:** Calendly/HubSpot embed + trust badges and a short blurb "Typical pilot timeline: <30 days".
- **Map/regions:** Text "Remote-first. Primary regions: North America & Europe." Optional map image widget.

## Elementor Widget Mapping
- **Hero:** Section with two columns; use Heading + Text Editor + Button widgets; add Gradient background overlay and floating metric chips (Icon + Text Editor).
- **Cards:** Icon or Image + Heading + Text Editor + Button inside an Inner Section; apply box shadow + `16px` radius; hover lift `-6px`.
- **Tabs & Accordions:** Elementor Tabs for Use Case filters; Elementor Accordion for FAQ. Use Global Style for active tab accent color (Signal Orange).
- **Sliders:** Elementor Slides for testimonials; autoplay 6s, show avatars if available.
- **CTA banner:** Full-width, gradient background, centered Heading + Button; add subtle glow shadow.
- **Workflow diagram:** Lottie widget or Image widget with hover tilt; add caption below.

## Forms & Automations
- **Lead capture (Contact + Home CTA):** Elementor Form actions: Email + Webhook to CRM (HubSpot/Pipedrive) + Google Sheet backup. Hidden fields: `utm_source`, `utm_medium`, `utm_campaign`, `landing_page`.
- **Calendly embed:** HTML widget or Elementor embed; redirect to a thank-you page with recap copy and a PDF download link.
- **Nurture sequence:**
  - Immediately: Send "Agentic Playbook" PDF and meeting link.
  - +1 day: Case study email on lead routing agent.
  - +3 days: Safety/guardrails explainer.
  - +7 days: "Pick your pilot" prompt with 3 suggested flows.
- **Slack alerts:** Webhook to `#inbound` with lead details, source, and selected workflow goal.
- **CRM fields:** Map to Contact properties (Lifecycle Stage=Lead, Source, Workflow goal notes, Budget, Timeline).

## Performance & SEO
- Set image sizes and lazy-load; prefer WebP.
- Enable critical CSS + preconnect to fonts.gstatic.com.
- Add schema: Organization, Service, and FAQ for FAQ sections; include Contact form schema on Contact page.
- Title format: "{Page Title} | Prodiasto"; Meta description 150–160 chars focused on outcomes.
- Open Graph defaults: Title = Page Title, Description = meta description, Image = hero illustration.

## Launch Checklist
- Upload logo + favicon to Site Identity; confirm light/dark variants if using transparent header.
- Set Home page to a static page; map blog index to Posts page.
- Create menus: **Primary**, **Footer**, and a CTA button pointing to Contact.
- Configure 404 and Privacy pages using a simplified Hero + CTA + footer links.
- Test all forms, webhooks, Slack alerts, and Calendly; verify email deliverability and UTM capture.
- Add analytics (GA4) + session replay (PostHog/FullStory) with consent banner.
- Run Lighthouse against Home, Services, and Contact; optimize images/fonts as needed.

## Optional Visuals to Build
- **Agent graph illustration:** Nodes: Trigger, Router, Agent, Tools, Guardrails, Human-in-the-loop. Use gradient strokes.
- **Metric chips:** Small pills with icon + percent improvement.
- **Timeline line:** Horizontal stepper with icons for each phase.

Use this blueprint as the production spec inside Elementor Pro. Drop in the sections with the suggested copy, convert repeating elements into Global Widgets, and connect forms to your CRM/automation stack so every visit can turn into a qualified lead.

## How to load this on WordPress.com (Elementor Pro)
Follow these steps if you're building on WordPress.com instead of self-hosted WordPress:

1) **Plan requirement:** Make sure your site is on the **Business** or **Commerce** plan so you can upload Elementor Pro and custom themes.
2) **Create the site:** In WordPress.com, create a new site, then go to **Settings → General** and set your Site Title and URL slug.
3) **Install theme:** Go to **Appearance → Themes → Upload Theme** and install a lightweight base theme compatible with Elementor (e.g., Hello Elementor). Activate it.
4) **Install Elementor Pro:** Upload the Elementor Pro ZIP (Plugins → Add New → Upload). Activate and connect your Elementor Pro license.
5) **Configure Site Identity:** In **Appearance → Editor** (or Customize), set logo, favicon, and color palette to match the Brand Foundations above.
6) **Set pages:** Create the pages listed in the Site Map (Home, Services, Use Cases, Process, Pricing, About, Blog, Contact). Under **Settings → Reading**, set Home to a static page and Posts page to Blog.
7) **Build with the blueprint:** Edit each page with Elementor, drop in the sections and copy from this document, and save repeating components as **Global Widgets**. Apply the Global Styles (colors, typography, button styles) once.
8) **Menus:** Go to **Appearance → Menus** (or Editor → Navigation) and create Primary and Footer menus. Add the CTA button linking to Contact.
9) **Forms & automations:** Use Elementor Pro Forms; in the form’s **Actions After Submit**, add Email + Webhook (to your CRM) + optional Slack/Google Sheets. Add hidden UTM fields. Embed Calendly/HubSpot on the Contact page.
10) **SEO/analytics:** Install an SEO plugin supported on WordPress.com (e.g., Yoast SEO) and add GA4/PostHog snippets via **Settings → Tools → Marketing** or with a header/footer script plugin.
11) **Performance:** Enable CDN/media optimization in WordPress.com settings. Upload WebP images and set lazy-load in Elementor. Run Lighthouse checks.
12) **Go live:** Map your custom domain in WordPress.com, issue SSL (automatic), and re-check all forms, menus, and OG/social cards before launch.
