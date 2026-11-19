# Professional Summary

GTM Engineer / Revenue Systems Architect — ~5.5 years across Systems Architecture, Revenue Operations, and GTM Engineering. I build AI-first revenue systems and own the full tech-stack lifecycle: data architecture, automation, analytics, and the process design around them. I lean native-first (use the platform's own capabilities before writing custom code) and think in frameworks, flowcharts, and deterministic data models.

A running log of shipped work is at the top (newest first), followed by experience, selected implementations, skills, and certifications.

---

## Recent work log

### Diagnosed an automation-budget overrun and re-split work between the integration layer and the CRM
**Nov 2026 · SecureW2 (GTM Engineering)** · *root causes closed, fixes in progress*

A survey-sending automation was using about a quarter of the team's monthly integration-platform allowance. The obvious fix was to trim steps. Traced where the allowance actually went first, and found three separate causes, each needing a different fix.

- **Retry waste:** CRM records locked by an approval process made an update step fail and retry, and malformed test responses failed their record lookup on every run.
- **Architecture waste:** survey records were queued before checking the contact-fatigue rule, so the daily run re-checked the same ineligible records forever, using allowance every day without sending anything.
- **Per-record cost:** a full survey cycle (send plus response) cost **17 billed steps**. Most of those steps only read or wrote CRM records, which native CRM automation can do at no per-step cost.
- Split the fix into four work items, each tied to the cause it removes. The integration layer **stays the orchestrator** for anything that crosses systems, and only CRM-only steps (response alerts, campaign enrollment and member-status updates) move into native CRM automation. **This alone cuts a full survey cycle from 17 billed steps to 6, roughly 65% less per survey.** Closed superseded tickets with statuses that record what actually shipped, so the history stays accurate.
- Built the first of these: a record-triggered alert automation that posts each survey response to a team channel and @mentions the account's customer success and account managers. It checks for a missing account or owner before each lookup so no alert is lost, and does the external post asynchronously.
- Before go-live, audited the warehouse for the user records the alert depends on. Found one malformed chat ID and three accounts still assigned to inactive owners, which the alert would otherwise have tagged.
- **Impact:** a projected **~65% reduction in integration-platform usage per survey** (17 → 6 billed steps per full cycle). On top of that, removing the retry and re-queue waste stops usage that sent nothing at all. The existing integrations stay live throughout, so no responses are missed during the change.
- **Skills:** cost/usage forensics, integration architecture (iPaaS vs. native CRM automation), Salesforce Flow, data-quality auditing (SQL/BigQuery), permission-model troubleshooting, change management.

### Work-tracking operating model: stage definitions, campaign lifecycle and retrospective automation
**Oct 2026 · SecureW2 (GTM Engineering)**

Follow-through on the tracker redesign. The new workflows were live, but a status name alone did not tell anyone when to move a ticket or what proof to leave behind. Defined the operating model around the workflows and encoded it in both the team's process documentation and the AI assistant that files and moves tickets.

- Captured stage-by-stage definitions for five work types: what happens in each status, the exit criteria, and the evidence required on each transition, including the rework loops (for example, a failed verification routes back to the fix when the cause is known, and back to investigation when it is not).
- Modelled each outbound campaign as an epic with typed children (list build, launch, batch loads, retrospectives) instead of sub-tasks. Batch loads only exist above 10,000 leads and are sized by the leads remaining.
- Designed a native, scheduled automation that opens 60- and 90-day campaign retrospectives from status history, with a label-based duplicate guard and a trigger shape that only consumes automation allowance on days with matches.
- Caught that a workflow change had silently broken the retrospective trigger (the status it listened for no longer existed) and had flipped the meaning of the batch automation (finished vs. live). Redesigned the first, and put the second on hold behind a missing field with an interim manual procedure.
- Traced why acceptance criteria and story points could never be written programmatically (the fields were missing from shared screens) and surfaced it as an admin change instead of working around it.
- Published the result as a formal, numbered process specification.
- **Impact:** a status now means the same thing to the person doing the work, the reviewer and the automation acting on it, and campaign follow-ups no longer depend on someone remembering them.
- **Skills:** process design, workflow architecture, Jira automation (JQL, smart values), AI-assistant skill authoring, change-impact analysis, technical writing.

### Re-approach segment built from an untagged event cohort
**Sep 2026 · SecureW2 (GTM Engineering)**

A year-old industry-conference lead cohort needed re-working, but nothing in the warehouse identified it — no campaign membership synced, and no lead field anywhere contained the event's name. Reconstructed the cohort structurally from the data instead, then proved the reconstruction was right before anyone acted on it.

- Isolated event badge-scan uploads by source + empty marketing detail, clustered them into discrete same-day upload batches, and kept only the batches falling in the show window — excluding two neighbouring conferences whose batches looked identical by source.
- **Independently confirmed** the cohort against logged activity subjects, every one of which named the event. Verification was a separate step from derivation, not an assumption baked into it.
- Tiered 124 leads by *actual* contact coverage rather than status: 20 with literally zero activity ever, 12 shallow-touch, 88 worked-then-dropped, 2 closed-lost — plus 24 stranded on a deactivated owner and one excluded for sitting on a live open deal.
- Shipped as a six-tab, brand-styled, filterable workbook sales could act on directly, with the SQL and build scripts committed so the whole thing reproduces.
- **Impact:** turned a cohort the CRM could not even name into a prioritized working list, and surfaced two failure modes nobody had flagged — never-contacted leads from a paid event, and leads orphaned on an inactive owner.
- **Skills:** SQL / warehouse analysis, cohort reconstruction, data forensics, segmentation, reproducible analysis, sales enablement.

### Removed a paid-tier dependency from the survey response pipeline
**Sep 2026 · SecureW2 (GTM Engineering)**

Survey response intake ran on a vendor webhook whose auth token expired every ~90 days; a permanent token required a plan tier we did not have. The accepted conclusion was that the pipeline was blocked on procurement. Re-examined the premises and found both were wrong.

- The integration platform's own connector authenticates through **its** deployed app, not ours — so the API was reachable with no token of ours and no expiry at all.
- The custom parsing code existed because the platform flattens the vendor's nested JSON. But both lookups the parse actually needs are flat dictionaries with globally unique keys, so the flattening cost nothing. The private-app requirement was an artifact of solving the wrong problem.
- Rebuilt the chain on the vendor's **native** trigger plus two authenticated API-request steps, with an AI step resolving the response against lookups it builds at runtime. Custom code removed; task cost roughly neutral.
- Deliberately **rejected** hardcoding the question map into the prompt: surveys change without notice, and a stale map fails silently — every answer below an inserted question would attach to the wrong question and reach the CRM as confidently wrong data. Added a non-optional integrity check downstream of the AI step, and wrote up the accepted trade-offs (per-survey triggers, polling latency, input-size limits) rather than leaving them to be discovered.
- **Impact:** killed a recurring 90-day breakage and an unbudgeted plan upgrade; pipeline runs on supported, native paths with no credential of ours to expire.
- **Skills:** native-first integration design, requirements re-derivation, AI-in-the-loop design, failure-mode analysis, technical writing.

### Work-tracking system redesign for a GTM engineering team
**Sep 2026 · SecureW2 (GTM Engineering)** · *design complete, build in progress*

Designed a replacement for an ad-hoc team-managed tracker that could not represent how GTM engineering work actually moves — implementation, data operations, and campaign work each have different real lifecycles that a single generic flow flattened.

- Specified a company-managed project with 3 purpose-built issue types, 19 statuses across 5 distinct workflows, and the issue-type/workflow schemes binding them, plus board columns, custom delivery fields, campaign-batch automation, and a rolled-up effort field.
- Planned the migration off the legacy project as an explicit phase, with status mapping treated as a migration decision rather than a silent default.
- Produced a phased working-session runbook (.docx with rendered flowcharts) that **carries contradictions between sources into an explicit "Open items" section** instead of quietly reconciling them.
- **Impact:** gives each work type a lifecycle that matches reality, so status means the same thing to the person reporting on it as to the person doing it.
- **Skills:** process design, workflow architecture, requirements documentation, migration planning, admin configuration.

### GTM automation: auto-create tracking tickets from team conversations
**Sep 2026 · SecureW2 (GTM Engineering)**

Designed and shipped an internal tool that detects when new work is surfaced in GTM team conversations and turns it into correctly-typed, pre-scoped tracking tickets automatically — removing the manual step of translating discussions into structured work.

- Recognizes actionable work (migrations, campaigns, data tasks, research, bugs), classifies it into the right issue type, and pre-fills scope from the discussion.
- Applies standard project defaults so tickets land consistent and ready to action.
- **Impact:** anyone on the team can turn a conversation into a well-formed ticket without knowing the tracker's conventions; fewer dropped follow-ups.
- **Skills:** workflow automation, requirements mapping, internal tooling, process design.

---

## Experience

### GTM Engineer — SecureW2 (PKI / identity security) · Apr 2026 – present
Full-funnel analytics ownership across the marketing/sales/CS stack (CRM, warehouse, product analytics, multi-touch attribution); runs KPI reviews. Selected work:

- **Voice-of-Customer survey system (flagship):** architected a lifecycle-triggered survey program captured natively in the CRM so responses join to account, opportunity, and renewal data. Four survey types with automated send + reminders; free-text scored for sentiment/NPS/CSAT/themes by an AI step in the loop. Orchestrated across CRM (lifecycle detection + custom store), an integration layer, an email delivery platform, and a survey host with webhook write-back.
- **Post-support CSAT program:** monthly automated CSAT to contacts whose support tickets closed the prior month; negative responses auto-create a CS follow-up, every response posts to a team channel.
- **Email-activity ↔ CRM sync:** design to capture every marketing/transactional send as a native CRM activity with field-level open/click tracking, campaign membership, and opt-out sync back to the CRM for compliance/deliverability — using deterministic record resolution (stamped IDs) over fragile email matching.
- **Deployment questionnaire pipeline:** end-to-end automation of a multi-step web intake (form runtime + CRM lookup + enrichment + conditional fields + write-back) feeding ticket creation downstream, with data-minimization (pre-fill from CRM, enrich the rest, only ask what can't be derived).
- **Customer sentiment analysis:** sentiment-scored ~38 customers across ~296 external calls (30-day window) using the data warehouse plus a transcript vector index, surfacing churn/renewal red flags and bright spots with verbatim evidence.
- **Account prioritization + personalized outbound:** built an account-ranking methodology and enrichment/personalization prompts to fix generic outreach and lift conversion.
- **GTM metrics audit:** reviewed a 111-metric KPI inventory for sufficiency, ownership, and product fit; recommended collapsing to a focused 15–25 active metrics adapted to an infrastructure/PKI product.
- **Marketing email builds:** built and brand-styled the survey/CSAT email templates, including cross-client HTML debugging.

### Lead, Revenue Operations — Securin Labs (US-HQ'd cybersecurity SaaS) · Feb 2021 – Apr 2026
Built the entire GTM tech stack from scratch (zero-to-one) for **73 users across 8 departments** (Sales, CS, Product, Finance, Marketing, Projects, Support, Partnerships). Operated effectively as a one-person RevOps team.

**Systems & data engineering**
- Led two CRM migrations, including a full **production CRM migration with zero data loss / downtime** — data mapping, custom-object recreation, workflow rebuilds, API integrations, and phased training.
- Built a **unified data layer** (custom SQL) connecting 10+ isolated systems (CRM, ticketing, PM, billing).
- Engineered a **translation-records system** (interconnected serverless functions) mapping complex deal structures (bundles, multi-year, variable pricing) for Finance/Analytics.
- Architected **270+ data objects** syncing hourly between CRM and the analytics warehouse.
- Owned stack **evaluation & procurement** (vendor negotiation, ROI, build-vs-buy) — **saved $100K+**.
- Designed an **automated project-creation engine** generating projects/tasks from closed-won deals — gave management delivery visibility, helped prevent significant annual debooking, and surfaced over-delivered scope for billing recovery.

**Sales efficiency & automation**
- Integrated CRM + prospecting + enrichment tooling for automated research — **cut manual research ~40%**.
- Deployed conversation-intelligence AI — near-100% CRM hygiene with no rep effort.
- Built a **one-click account view** for AEs — eliminated 15+ min per account lookup.
- Built breach-intelligence automation turning real-time prospect security incidents into sales triggers.
- Built product↔CRM contact-sync closing a 10x contact gap that had blinded CSMs to key personas.
- Built self-signup detection flagging sign-ups from domains not yet in CRM for outreach.
- Implemented **role-based access control** across the GTM stack.

**Customer success operations**
- Designed a custom **Customer 360 platform** replacing a commercial CS tool — **saved $40K+/yr** — plus a CSM book-of-business dashboard as a single source of truth.
- Built a support desk from scratch (ticket workflows, SLA, escalation, routing) with predictive field automation.
- Created a **dynamic health-scoring engine** (weighted NPS by persona, ticket volume, usage, login frequency) for churn detection.
- Built **automated renewal workflows** (120-day pre-expiry trigger; upsell/cross-sell/flat categorization) — **95%+ forecast accuracy**.
- Deployed L1-support AI chatbots — **cut ticket volume ~65%**.
- Defined automated NPS dispatch post-delivery with low-score follow-up and high-score advocacy asks.

**Revenue reporting & financial ops**
- Built a master business-review dashboard (LTV, CAC, retention cost, NDR).
- Designed automated commission calculators — **comp cycle 5 days → same-day**.
- Automated CRM-to-invoice billing reconciliation for Finance.

**Channel & partner ops**
- Rebuilt the partner ecosystem (portal + technical training), and designed territory + deal-registration workflows to prevent channel conflict.
- Ran churn-recovery campaigns segmented by reason — **recovered ~20% of lost customers and ~50% of lost partners**.

### Security Analyst & Operations Engineer — Securin · Oct 2020 – Feb 2021
- Optimized vulnerability-scanning infrastructure (multi-threading, throughput) — **60%+ faster scans**.
- Built pre-scan validation workflows aligning technical output with billing contracts.

---

## Technical skills

- **CRM & GTM platforms:** Salesforce (solution design — custom objects, Flow-based automation; working toward Admin certification), HubSpot (admin/architect, full migration), Zoho CRM + Zoho One suite (advanced admin/architect).
- **Sales engagement & prospecting:** Outreach, Smartlead, Clay, Apollo.io, LinkedIn Sales Navigator, Default (inbound forms, routing, enrichment), Sybill AI (conversation intelligence).
- **Marketing & customer-feedback tooling:** SendGrid (Dynamic Templates, Marketing Campaigns, unsubscribe groups, Event Webhook), SurveyMonkey, Webflow.
- **Support & work management:** Zendesk, Jira (company-managed projects, workflow schemes, automation), Confluence, Slack.
- **Automation & integration:** Zapier (primary orchestrator — multi-step Zaps, native app triggers, webhooks, API-request and AI steps), Make, n8n, Zoho Flow, custom API integrations, webhooks.
- **Data & analytics:** SQL (joins, CTEs, window functions), BigQuery, Looker Studio, Zoho Analytics, Amplitude, Pinecone (vector search over call transcripts), star-schema design, ETL architecture, multi-touch attribution.
- **Development:** Deluge (advanced, production functions), Python, JavaScript (read/debug), REST APIs, JSON/XML, Git/GitHub.
- **AI tooling:** Claude Code (agentic workflows, custom skills, MCP tool integrations), LLM integration, chatbot development, conversation intelligence, AI-in-the-loop text analysis (sentiment/NPS/CSAT/themes).
- **RevOps:** deal desk, pipeline, forecasting, territory/quota planning, commission automation, health scoring, churn prediction, renewals.

## Key differentiators
- Cybersecurity domain expertise applied to GTM (e.g., breach intel → sales triggers).
- Build-vs-buy mindset with a track record of choosing "build" and delivering (replaced commercial CS and analytics tooling with custom systems).
- Migration specialist — production CRM migrations with zero business disruption.
- End-to-end ownership across ambiguity and time zones; comfortable from data model to stakeholder communication.
