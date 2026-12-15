# Mitigata: TPRM (Third-Party Risk Management) platform

> Status: mostly complete (15 Dec 2026). **[GAP]** = still open, mostly optional.

## Overview
- **Company:** Mitigata (Bengaluru)
- **Role:** SDE-1 (Sept 2025 to present)
- **Project:** Architected and revamped the company's whole TPRM platform. One of my first major tasks at Mitigata.
- **Scale:** 4,000+ vendors, ~20 client organizations, ~50 real-time users
- **Timeline:** about 2 months, Dec 2025 to Feb 2026
- **Team:** I was the **solo architect** of the platform; one other engineer worked on the AI service and one on backend.

## Context
TPRM lets an organization onboard its vendors, send them security/risk questionnaires, review the answers and get a risk picture of each vendor. Before this, client orgs assessed vendors by sending Google Forms ad hoc, and responses were stored in a very unstructured way. The old TPRM was bare-bones with very few features. I revamped it completely, both to raise code quality and to add the new features below.

## Feature map (end-to-end flow)
1. **Vendor management:** create and manage vendors per organization.
2. **Bulk vendor Excel upload with error retention:** valid rows are imported; invalid rows are kept on a separate "errored vendors" page so users can fix and resolve them later instead of re-uploading the whole file.
3. **Questionnaire builder:** Google Forms style builder; users create their own questionnaires with multiple sections and questions. [GAP] question types supported? templates? versioning?
4. **AI-generated questionnaires:** AI pipeline that generates a questionnaire from the vendor's **contract**.
5. **Sharing to vendors:** questionnaires are shared to the vendor.
6. **Vendor portal:**
   - **Email OTP-based authentication**
   - **Role-based access:** the vendor can assign specific sections of a questionnaire to members of their team
   - **Notifications**
7. **Review workflow:** the assignee/reviewer reviews answers and can request clarification through a **chat thread per question**.
8. **Completion:** reviewer marks the questionnaire as completed.
9. **AI vendor summary:** completion triggers a **background AI process** that produces a summary report of the vendor.
10. **Assessment cycles:** a set of questionnaires can be grouped into an assessment cycle to produce a holistic vendor report across multiple questionnaires.
11. **Criticality questionnaire:** internal teams answer a criticality questionnaire to determine how critical a vendor is.

## Architecture and design
- **Core service:** Java Spring Boot, MongoDB, Redis
- **AI work offloaded** to a separate **Python microservice** (questionnaire generation from contracts, vendor summary reports)
- Contributed to a **priority queue in the AI service**: **user-blocking AI features** (where a user is waiting, e.g. generating a questionnaire) are processed ahead of background jobs.
- **Single Responsibility Principle at the service level:** the flow is split into focused services, e.g. a **template service**, **vendor management service**, **questionnaire service**, **assessment service**, and so on, each owning one concern.
- **Redis:** caching for dashboard APIs, and storing OTP values for the vendor portal login.
- **Cron jobs:** several scheduled jobs across TPRM, e.g. **expiring questionnaires** past their deadline.

### Async AI pipeline (hardest part)
Questionnaire data across an assessment can be very dense, so AI summarisation runs as a guarded async job:
1. Spring Boot **initiates** the AI job.
2. The Python AI service **fetches the questionnaire data in pages** rather than in one huge payload.
3. The job is **queued** (with the priority queue) and has a **time threshold**: if it runs past it, it **fails automatically** instead of hanging.
4. While the job runs, **business rules are enforced** on the core side, e.g. **blocking creation of new assessments** for that vendor/cycle so data doesn't change underneath it.
5. On completion the AI service sends a **callback** with the results.
6. If the callback never arrives, the core service **falls back to polling** the AI service regularly, so no job is left stuck.
- Questionnaire lifecycle states: [GAP] e.g. Draft -> Shared -> In progress -> Under review -> Completed
- Microservices and modular REST APIs and data models (from resume)

## Tech stack
Java, Spring Boot, MongoDB, Redis, Python (AI microservice), Claude via AWS Bedrock, REST APIs

## Impact and results
- Supports **4,000+ vendors** across **~20 client organizations**, with **~50 real-time users**
- Replaced a bare-bones TPRM with a full-featured, modular platform
- **Before:** client orgs ran vendor assessments by sending Google Forms ad hoc, with responses stored in an unstructured way. **After:** every vendor, questionnaire, answer, clarification and report is captured in one structured system.
- Designed and shipped in about 2 months (Dec 2025 to Feb 2026)
- [GAP] (optional) AI job durations

## Challenges and how I handled them
- **Dense AI workloads:** multiple questionnaires produce large payloads. Solved with paginated fetching, a queued job with a hard time limit, business-rule locks during processing, and callback plus polling fallback for reliability.
- **Partial-failure Excel imports:** valid rows import, failed rows are retained for later resolution rather than failing the whole upload.

## Resume bullets (draft)
- As solo architect, rebuilt Mitigata's Third-Party Risk Management platform in Java Spring Boot, MongoDB and Redis, replacing ad hoc Google Forms with structured vendor assessments for 4,000+ vendors across ~20 enterprise clients, covering vendor onboarding, a configurable questionnaire builder, assessment cycles and a review workflow.
- Built a secure vendor portal with email OTP authentication, role-based section assignment, per-question clarification threads and notifications.
- Designed an asynchronous AI pipeline with a Python microservice that generates questionnaires from vendor contracts and summarises vendor risk with Claude on AWS Bedrock, using paginated data fetching, a priority queue for user-blocking requests, job timeouts and a callback-with-polling fallback for reliable processing of dense assessment data.
- Designed bulk vendor Excel import that imports valid rows and retains failed rows for later resolution.

## Interview stories (STAR)
### Reliable AI summaries over dense data
- **Situation:** Vendor summary reports needed AI analysis over many dense questionnaires, too large and slow for a synchronous call.
- **Task:** Make the AI summary reliable without blocking users or corrupting data.
- **Action:** Built an async flow: Spring Boot starts the job; the Python AI service pulls data page by page; jobs are queued with a time limit and auto-fail past it; new assessments are blocked while a job runs; results return by callback, with periodic polling as a fallback if the callback is lost.
- **Result:** Summaries complete reliably without stuck jobs. [GAP] (optional) typical job size or duration

### Revamping a bare-bones TPRM
- **Situation:** The existing TPRM had very few features and poor code quality.
- **Task:** Rebuild it as a full platform as one of my first major tasks.
- **Action:** Split the domain into single-responsibility services (templates, vendors, questionnaires, assessments), added the builder, vendor portal, review threads, assessment cycles and AI integration, with Redis caching and cron jobs.
- **Result:** Replaced ad hoc Google Forms with structured, centralised vendor assessments. Platform now serves ~20 orgs, ~50 real-time users and 4,000+ vendors.
