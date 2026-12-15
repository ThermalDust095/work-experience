# Mitigata: TPRM (Third-Party Risk Management) platform

> Status: filled from resume + Akhil's notes (15 Dec 2026). **[GAP]** = still open.

## Overview
- **Company:** Mitigata (Bengaluru)
- **Role:** SDE-1 (Sept 2025 to present)
- **Project:** Architected and revamped the company's whole TPRM platform. One of my first major tasks at Mitigata.
- **Scale:** 4,000+ vendors across multiple enterprise organizations
- **Timeline:** [GAP] when did it start and ship? How long?
- **Team:** [GAP] how many engineers? Your ownership vs others (backend owner? sole architect?)

## Context
TPRM lets an organization onboard its vendors, send them security/risk questionnaires, review the answers and get a risk picture of each vendor. [GAP] What was wrong with the old TPRM that required a revamp (monolith? hard to extend? missing features? performance)?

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
- Contributed to a **priority queue in the AI service** [GAP] what was prioritised and why (e.g. interactive generation ahead of background summaries)? How did Spring Boot talk to it (REST, Kafka, Celery)?
- Built with good design patterns and **[GAP] single responsibility principle / chain of responsibility pattern?** Which patterns and where (e.g. chain of responsibility for Excel row validation, strategy/factory for question types, state machine for questionnaire status)?
- **Redis** used for [GAP] caching? OTP storage and expiry? rate limiting? notifications?
- Questionnaire lifecycle states: [GAP] e.g. Draft -> Shared -> In progress -> Under review -> Completed
- Microservices and modular REST APIs and data models (from resume)

## Tech stack
Java, Spring Boot, MongoDB, Redis, Python (AI microservice), LLMs [GAP] which model/provider? REST APIs

## Impact and results
- Supports **4,000+ vendors** across multiple enterprise orgs
- [GAP] number of client orgs, questionnaires sent, time saved vs manual assessments, AI generation time, anything customers said

## Challenges and how I handled them
- [GAP] e.g. large Excel uploads and partial failure, designing a flexible questionnaire schema in Mongo, securing the external vendor portal, long-running AI jobs

## Resume bullets (draft)
- Architected and rebuilt Mitigata's Third-Party Risk Management platform in Java Spring Boot, MongoDB and Redis, serving 4,000+ vendors across enterprise clients, covering vendor onboarding, a configurable questionnaire builder, assessment cycles and a review workflow.
- Built a secure vendor portal with email OTP authentication, role-based section assignment, per-question clarification threads and notifications.
- Integrated a Python AI microservice to generate questionnaires from vendor contracts and produce vendor risk summaries asynchronously, and contributed a priority queue to schedule AI workloads.
- Designed bulk vendor Excel import that imports valid rows and retains failed rows for later resolution.

## Interview stories (STAR)
- **Situation:** [GAP]
- **Task:** [GAP]
- **Action:** [GAP]
- **Result:** [GAP]
