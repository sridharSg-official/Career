# Professional Summary

GTM Engineer / Revenue Systems Architect — ~5.5 years across Systems Architecture, Revenue Operations, and GTM Engineering. I build AI-first revenue systems and own the full tech-stack lifecycle: data architecture, automation, analytics, and the process design around them. I lean native-first (use the platform's own capabilities before writing custom code) and simple by design: when a fuller design and a simpler one both meet the requirement, I choose the one the team can run and maintain, and I write down what the simpler one gives up. I think in frameworks, flowcharts, and deterministic data models.

A running log of shipped work is at the top (newest first), followed by experience, selected implementations, skills, and certifications.

I use AI (Claude Code) to accelerate development and delivery. That shortens the build and puts more of my time into the work that decides whether a system is right: how it should be built and what it must never do, the edge cases that only show up if you know the domain and the tools, and checking the output before it reaches a team or a customer. From December 2026, each log entry lists those decisions and checks separately under **My calls and checks**.

---

## Recent work log

### Designed least-privilege access for an AI support agent across four systems, then paused it for a compliance review
**Dec 2026 · SecureW2 (GTM Engineering)** · *access design handed to the engineering lead; on hold for a compliance review*

The team wants an AI agent to draft the first response to every new support ticket, which an engineer reviews before anything reaches the customer. First, the agent reads the ticket and checks that the request is something the product does. Then it works through the knowledge base and FAQs, then resolved tickets for the same issue, and production logs from the time of the issue only when nothing else answers it. That touches four systems: the helpdesk, the issue tracker, the cloud account that hosts the product's logs, and the cloud platform the agent runs on. A support engineer's prototype already did this with their own logins, which an always-on agent can't use. The goal was to define exactly what access the agent needs in each system, so it can be reviewed and granted safely.

**Why it was designed this way**
- **One write, everything else read-only.** The agent's only write is a private internal note on the ticket that triggered it. It signs in to the helpdesk with a role that can only post private comments. The helpdesk enforces that itself, so even a bug or a manipulated ticket can't send anything to a customer.
- **No stored keys for production logs.** The log account trusts the agent's cloud identity directly, for short read-only sessions on five named log groups.
- **Ticket text can't widen access.** Code fixes which ticket the agent writes to and which customer's logs it can search. Access comes from identity, not the prompt, so a prompt injection has nothing to escalate.
- **"Trained on" means indexed.** A separate scheduled job indexes resolved tickets and knowledge-base articles. The agent only searches that index and never holds bulk-export rights.
- **Caps on the expensive step.** Log searches are limited by time window and data scanned. The largest log group grows by about 520 GB a day.

**My calls and checks**
- **Set the resolution order and the cost test.** Specified the order the agent works through and asked for single or multi-agent, whichever costs less. The design uses one agent that stops at the first source that answers, so most tickets never reach the log search. Sub-agents were rejected because they'd share the same identity, adding cost without narrowing access. The accepted limit is that log access isn't held by a separate identity. A second agent is the fallback if the review requires it.
- **Wrote for the reader.** Kept terminology explanations out of the handover document, since its readers (the helpdesk admin and the platform lead) already know them. Delivered it as an editable document.
- **Narrowed our role, then paused.** Agreed with the engineering lead that GTM Engineering will guide the support team through the build instead of building and running it ourselves, and that a compliance review comes first. Made a clean hand-off: attached the design to the epic and recorded the hold, and each work item's real state, on every ticket.

**Outcome**
- **An access design for four systems:** exact permissions and policies, a grant checklist by owner, and eight open questions.
- **Gaps found:**
  - Knowledge-base articles aren't in the data warehouse.
  - The engineering issue tracker holds security findings that must stay out of the agent's reach.
  - An open bug reports key material written to a log, so log excerpts are redacted before they're stored.
- **Impact:** the agent goes to compliance review with a concrete, least-privilege access plan, instead of broad access granted to get a pilot running.
- **Skills:** least-privilege IAM (AWS, Google Cloud), cross-cloud workload identity federation, Zendesk roles and OAuth scopes, Jira service accounts and issue security, CloudWatch Logs Insights, AI agent security (prompt injection, tenant isolation), retrieval design on BigQuery, technical documentation.

### Designed one opt-out model for three email tools, then cut it back to what the teams can run
**Dec 2026 · SecureW2 (GTM Engineering)** · *design written; going to stakeholders for approval*

The CRM recorded email opt-outs mainly as one all-or-nothing flag. A newer preference field was written by only one tool. Someone who wanted to stop sales emails had to stop everything, service notices included. An unsubscribe in one tool often never reached the others. The goal was a model where people can drop one kind of email, every tool honours it, and admins still get maintenance and renewal notices.

**Why it was designed this way**
- **Five email categories.** Four marketing and one for service notices. My first version had seven, and the review merged the newsletter and partner categories into promotions. Each one is a value of a single opt-out field in the CRM, and one unsubscribe group in the email platform. That field is the only source of truth, and every tool reads from it or writes to it.
- **Service notices can be opted out of, with two safeguards.** They go only to contacts at paying customers, and the customer's account manager gets a task if the last of those contacts opts out.
- **The old all-or-nothing flag is retired** and its values migrated, so there's one field to read instead of several.
- **The email platform and the CRM stay in step.** A change in either system reaches the other, and a new record picks up an earlier opt-out. A nightly check fixes any mismatch in favour of the opt-out.
- **The sales engagement and cold-email tools send marketing only.** An unsubscribe there opts the person out of every marketing category. Service notices always go through the email platform.

**My calls and checks**
- **Evidence first.** Had every email type actually sent from the three tools checked against the category list before fixing it. Added a partner category after confirming that partner emails really go out from these tools (later merged into promotions).
- **Opt-out service notices.** Made service notices something people can opt out of, based on who's in the contact base: finance and procurement contacts don't need maintenance notices, and renewal notices go to the IT and security teams who own the subscription. Added the safeguards so admins can't all drop off.
- **One tool at a time.** Worked through the design one system at a time (categories, then the email platform, sales engagement tool and cold-email tool), so no decision got buried in one large review.
- **Cut the custom service.** Reviewed a first sales-engagement design that added a custom enforcement service, and cut it. In its place: one CRM field synced into the tool and checked before every send, plus one native trigger per category. The limits this accepts are written into the design, each with a fallback.
- **A rule instead of two systems.** When the tools couldn't offer a per-category unsubscribe natively, I turned down both a custom service and a self-built preference page. I set a rule instead, confirmed with the engineering lead: these tools send marketing only, so their unsubscribe covers all marketing.
- **A document built for the people configuring each system.** Kept the analysis out of it, but kept every problem that needs fixing.

**Outcome**
- **A four-part design:** categories, the email platform, the sales engagement tool and the cold-email tool. It has diagrams, a migration order and tests for the CRM admin, the tool admins and the engineering lead.
- **Problems already causing harm:**
  - Every email-platform send used a legacy unsubscribe group the CRM ignored, so footer unsubscribes weren't reaching the CRM or the sales tool.
  - Opt-outs were lost when a lead was merged into an existing contact.
  - The cold-email tool's webhook had gone silent, recent cold emails carried no unsubscribe text, and its webhook secret was readable in the data warehouse.
- **Impact:** once built, an unsubscribe anywhere reaches every tool, people can drop one kind of email without losing the rest, and service notices reach the admins who run the product.
- **Skills:** consent and opt-out design, CAN-SPAM and Gmail/Yahoo sender requirements, Salesforce data model and Flow design, SendGrid unsubscribe groups and Event Webhook, Outreach and Smartlead configuration, cross-tool systems design, technical documentation.

### Reconciled 378 historical customer questionnaires against the CRM before backfilling them
**Dec 2026 · SecureW2 (GTM Engineering)** · *matched and reviewed; the CRM load is waiting on RevOps decisions*

Since October, the CRM stores every proof-of-concept (POC) and deployment questionnaire answer in its own field, so customer success, sales and reporting can see a customer's environment (device management, identity provider, network setup, POC goals) on the account itself. Everything collected before that was in PDFs and spreadsheet exports that nobody could filter, join or report on. The goal was to load that history into the same structure without creating duplicate records or attaching answers to the wrong deal.

**Why it was built this way**
- Answers are mapped with the questionnaire app's own field mapping, so a backfilled record looks exactly like a new one. On 11 PDFs that were already in the CRM, all 605 field values matched.
- Every deal link has a confidence rating and a one-line reason instead of a silent best guess, so reviewers only need to check the weak ones.
- Nothing is written to the CRM until the data owner has reviewed the full table. The 34 records that already exist are flagged for update, not re-creation.

**My calls and checks**
- Specified the extractor: a drop folder that processes each new PDF, output columns named after the CRM fields so the sheet loads straight in, a source-file column so every row traces back to its PDF, and deal matching by questionnaire date against when the customer's implementation deal was created.
- Knew from how the teams work that deployment questionnaires were sometimes sent during a POC to learn the customer's setup. Had every record checked against the deal's stage on the questionnaire date. That caught 3 records already in the CRM under the wrong type.
- Found a second source (older raw exports that were never posted to the shared channel), which grew the backfill from 34 PDFs to 378 records.
- Questioned why 115 records came back with no account or deal, and defined the breakdown (nothing in the CRM / lead only / account but no deal / account but no contacts). That turned a pile of "unmatched" rows into decisions someone can actually make.
- Left the edge cases to their owners. Whether to convert a lead or create an account is a RevOps and sales call, not a data-load call, so I took those cases to them instead of deciding them in a script.

**Outcome**
- 264 of 378 records (70%) link to an account and a deal. The other 114 are sorted into five groups, each with a named decision.
- Surfaced 77 people who completed a POC questionnaire but still exist only as leads (71 of them in nurture), and 8 who aren't in the CRM at all.
- Documented problems in the export (42 responses lost their device count, 142 are summary-only, 18 were read with an older form layout) instead of quietly loading partial data.
- **Impact:** the questionnaire history can be loaded without duplicates or wrong links, and every CRM gap it exposed now has an owner instead of being silently skipped.
- **Skills:** data reconciliation, entity matching with confidence scoring, PDF data extraction (Python), Salesforce data model, SQL/BigQuery, review gates before CRM writes, stakeholder escalation.

### Replaced hand-refreshed email lists with a daily sync that also removes people
**Dec 2026 · SecureW2 (GTM Engineering)** · *in production since Dec 11; signed off and documented*

Marketing's five core email audiences (customers, partners, open pipeline, recent leads, nurture) were refreshed by hand from warehouse exports, and nothing ever took anyone off a list. People who stopped qualifying, or had opted out on a duplicate record, stayed on until someone noticed. That was a deliverability and compliance risk on every send, and a manual step before every campaign.

**Why it was built this way**
- Each list is rebuilt daily as an exact copy of its warehouse definition, so removals happen as reliably as additions.
- Opt-outs are checked per email address, not per record, because some people opt out on a different record from the one that qualifies. Opt-out removals always go through, even when a safety guard pauses the rest of a list.
- Every run has guards (minimum list size, maximum share removed), so a broken query can't empty a list.
- It follows the pattern of the team's existing ad-audience sync, so there is one pattern to maintain.

**My calls and checks**
- Caught a gap in the requirement: it filtered on two older opt-out flags but missed the newer email-preference field the CRM now records. Had that field added to every list so it was visible in review, and flagged the 12 customer contacts it affected as a decision for the data owner.
- Asked for reviewable scripts before any cloud packaging, one per list, so the engineering lead and I could check each list's logic and output separately.
- Verified all five lists myself, then put them in one review workbook (each list, who was dropped and why, email preferences, names blanked) so the data owner could approve the data and not just the code.
- Set the release path: package it as a pull request, with the lead's approval as the gate to production.
- Signed off production only after six days of scheduled runs, not the first one: checked that every run succeeded, every list passed its safety guard and no alert fired. Then wrote the runbook the team uses to change, pause or roll it back.

**Outcome**
- In review, the engineering lead narrowed the lead lists to inbound form fills and set where alerts go, then deployed it.
- First run: 25,056 contacts across five lists, 1,412 new contacts added to the email platform, and 1,338 placeholder first names ("admin", "IT", "info") blanked so personalized greetings don't address anyone as "Admin".
- First six days in production: every run succeeded, and no list moved by more than 1% in a day.
- **Impact:** the lists stay current with no manual refresh, and people who opt out or stop qualifying come off automatically.
- **Skills:** Python, SQL audience design (BigQuery), SendGrid Marketing API, Cloud Run jobs and scheduling, opt-out compliance, data validation, code review through pull requests.

### Built the trigger for an AI support-reply agent: each new support ticket becomes a secure event
**Dec 2026 · SecureW2 (GTM Engineering)** · *built and tested; waiting on review and deployment*

The team is building an AI agent that drafts first replies for front-line (L1) support. Its only prototype ran on demand from an engineer's laptop, and nothing told an agent that a new ticket existed. This piece publishes an event to the shared message bus for every new customer ticket, so the support agent (and later agents) can act on tickets as they arrive. Everything after it in the chain, including the drafting agent and its customer pilot, depends on it.

**Why it was built this way**
- It only accepts calls that carry both a shared token and a valid signature from the help desk, sent within the last 15 minutes. The endpoint has to be public because the help desk can't sign in to the cloud platform, so every check happens in the app.
- Events carry only the ticket ID and organization ID, never the subject, body or email address, so no customer content ends up on the bus. A test enforces this.
- It uses the same noise rules as the warehouse's ticket table (meeting invites, automated notices), so the agent reacts to the same tickets the support metrics count. Over 90 days it agreed with the warehouse on all 3,509 tickets, about 18 real tickets a day.
- A repeated call for the same ticket gets the same event ID, so nothing is processed twice. If publishing fails, the help desk is told to retry and the team gets an alert.
- It ships with a setup guide for the help-desk admin, since creating the webhook needs admin rights.

**My calls and checks**
- Limited the first version to tickets customers raise themselves and left out tickets staff raise on a customer's behalf, to keep v1 simple and the agent's input clean.
- Built it as its own package rather than inside the agent platform, which was still waiting to be merged, so this piece didn't have to wait for it.
- Reviewed the code and the warehouse filter rules it copies before it went to review.

**Outcome**
- 42 automated tests pass, and a run of the real server returned the right response for every kind of request. It's waiting on the engineering lead's review, deployment, and the admin setup.
- **Impact:** the AI support-reply pipeline now has its event source, and the bus is safe to read because it never holds customer content.
- **Skills:** event-driven architecture (Pub/Sub), webhook security (HMAC signature checks), TypeScript/Node.js, Cloud Run, Zendesk triggers and webhooks, data minimization, parity testing against the warehouse.

### Automated customer implementation plans, with no estimates and no AI in the flow
**Dec 2026 · SecureW2 (GTM Engineering)** · *built and tested; on hold, may be replaced by a page in the customer success platform*

When a new customer signs, customer success writes an implementation plan from their deployment questionnaire: which setup sessions they need, how long each takes, and which of the customer's admins must attend. Every plan was written by hand. The goal is a draft plan generated automatically when the questionnaire comes in, which the customer success manager (CSM) reviews and sends.

**Why it was built this way**
- My first prototype labeled each session time as confirmed or estimated, with estimates for requests nobody had timed. The engineering lead liked the format but rejected the estimates: CS can't tell whether a generated line is accurate, and might forward it to the customer. The final design has no AI and no estimates. Every session time comes from support's own session list through a lookup, and a session with no match shows a blank time.
- A blank time is useful in itself. It means the questionnaire is missing a question, so the gap gets fixed at the source instead of being guessed over.
- The integration platform fills a document template. Nothing is sent automatically, and the CSM reviews every plan.

**My calls and checks**
- Pushed back on asking support to time 114 possible configurations. If the questionnaire doesn't offer an option, it shouldn't be on the list, and that cut it to 45. Also checked that nothing dropped could still come in through the questionnaire's free-text fields, or as a migration we handle.
- Worked out combination times from notes already in support's sheet (for example certificates + RADIUS + a specific device-management tool) instead of asking support again. Set a single product to the 15 minutes the pair takes together, since one product can't take longer than two.
- Caught a 30-minute item that had been entered as 90, and set the rule for the build: take values from the sheet, don't assume.
- Shaped the trigger from knowing the CRM. Plans are only for new customers, and the questionnaire is attached to the implementation deal, but the subscription details are on the latest closed-won deal, so the flow looks that deal up. For now that takes two lookups. Once it's live, CS will attach questionnaires to the right deal.
- Applied rules for customer-facing documents: no internal notes, and remove anything that isn't verified or isn't in the requirement. Never leave a row blank when we know the value, because a CSM will assume it's a bug and delete it. Only truly unknown values stay blank.
- Checked that test plans came from the real workflow, not a side script, so the test proves the production path.
- Held it back from publishing until support confirms the remaining times.

**Outcome**
- The workflow is built and tested on two real accounts. It was never published: during review, customer success suggested an onboarding page in their customer success platform instead, so it's on hold. The session rules and deal lookup can be reused there.
- **Impact:** in testing, every number in a plan traced back to data support approved, and questions missing from the questionnaire showed up as blanks instead of guesses.
- **Skills:** process design, Zapier (code steps, Google Docs templates), Salesforce data model and SOQL, document automation, negotiating requirements with support and CS, judging where AI does and doesn't belong.

### Diagnosed an automation-budget overrun and re-split work between the integration layer and the CRM
**Nov 2026 · SecureW2 (GTM Engineering)** · *diagnosis complete; one of four fixes live*

A survey-sending automation was using about a quarter of the team's monthly integration-platform allowance. The obvious fix was to trim steps. Traced where the allowance actually went first, and found three separate causes, each needing a different fix.

- **Retry waste:** CRM records locked by an approval process made an update step fail and retry, and malformed test responses failed their record lookup on every run.
- **Architecture waste:** survey records were queued before checking the contact-fatigue rule, so the daily run re-checked the same ineligible records forever, using allowance every day without sending anything.
- **Per-record cost:** a full survey cycle (send plus response) cost **17 billed steps**. Most of those steps only read or wrote CRM records, which native CRM automation can do at no per-step cost.
- Split the fix into four work items, each tied to the cause it removes. The integration layer **stays the orchestrator** for anything that crosses systems, and only CRM-only steps (response alerts, campaign enrollment and member-status updates) move into native CRM automation. **Once all of them have moved, a full survey cycle drops from 17 billed steps to 6, roughly 65% less per survey.** Closed superseded tickets with statuses that record what actually shipped, so the history stays accurate.
- Built the first of these, live since Dec 4: a record-triggered alert automation that posts each survey response to a team channel and @mentions the account's customer success and account managers. It checks for a missing account or owner before each lookup so no alert is lost, and does the external post asynchronously.
- Before go-live, audited the warehouse for the user records the alert depends on. Found one malformed chat ID and three accounts still assigned to inactive owners, which the alert would otherwise have tagged.
- **Impact:** a projected **~65% reduction in integration-platform usage per survey** (17 → 6 billed steps per full cycle). The actual saving hasn't been measured yet. Removing the retry and re-queue waste, still to be done, will stop usage that sent nothing at all. The existing integrations stay live throughout, so no responses are missed during the change.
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
- **Simple by design.** I'd rather ship a design a team can run with the tools it already has than a more complete one that needs a custom service to maintain. Every simplification ships with its known limits and a fallback written down, so a smaller design is a decision, not a gap.
- Cybersecurity domain expertise applied to GTM (e.g., breach intel → sales triggers).
- Build-vs-buy mindset with a track record of choosing "build" and delivering (replaced commercial CS and analytics tooling with custom systems).
- Migration specialist — production CRM migrations with zero business disruption.
- End-to-end ownership across ambiguity and time zones; comfortable from data model to stakeholder communication.
