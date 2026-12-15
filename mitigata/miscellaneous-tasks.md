# Mitigata: miscellaneous tasks

> Status: headings seeded from the resume (15 Dec 2026). Akhil will expand each one. **[GAP]** = needs input.
> Separate files: TPRM, Risk Register, Hypothesis hunting, Notification service.

Common context: Mitigata (Bengaluru), SDE-1, Sept 2025 to present.

## 1. Kafka-based async pipeline for bulk client data migration and AI analysis
From resume: engineered a Kafka-based asynchronous pipeline for bulk client data migration and ML/AI analysis, handling up to **300 files per client**, with individual files as large as **1 GB**, decoupling ingestion from resource-intensive AI workloads.
- **What it is:** part of Mitigata's **GRC** product. I helped build an **admin portal feature for migrating a new org from another GRC platform (e.g. Scrut)**.
- **Flow:**
  1. The org's GRC data (evidences, policies, etc.) is uploaded in a **specific structure in Google Drive**.
  2. The application pulls it, **saves files to S3** and **creates the matching entities** in the platform.
  3. The platform runs **AI analysis on the policies and evidences** to **suggest subcontrols** each should attach to.
- **Why Kafka:** AI analysis over **hundreds of policies and evidences** per org is heavy, so jobs go through a **Kafka queue** and are processed at a controlled rate without overloading the AI service. Ingestion is decoupled from AI processing.
- Scale: up to 300 files per client, individual files up to 1 GB (from resume).
- **Kafka setup:** one topic, one producer, one consumer.
- **Result handling:** the AI service reports success or failure via a **callback**; a job is treated as **failed if it exceeds a time limit**.
- **Progress:** the admin can see **progress per migration**.
- **Large files:** read as a **stream** and written to S3 **chunk by chunk**, never holding more than a fixed threshold in memory, so 1 GB files don't affect application memory.
- Tech stack: Kafka, S3, Google Drive integration, AI service (Python, Claude via AWS Bedrock)
- Timeline / ownership / team: [GAP]
- Results: used for roughly 1-2 orgs so far (approximate, exact count unknown, so avoid quoting a number). **Impact:** the internal team used to take **up to 3 weeks** per migration, uploading everything manually; with this tool it takes about **2 days**.

## 2. SSL Security Scanner
From resume: built with **Python, AWS Lambda and Shell Scripting** plus open-source security tools, to automate domain SSL assessments: certificate trust chains, Root CA confidence, encryption algorithms, hashing standards and other indicators, producing actionable risk reports.
- Why it was needed / who uses it: [GAP]
- Open-source tools used: [GAP]
- Lambda design (trigger, timeouts, concurrency, output storage): [GAP]
- How the risk report and scoring work: [GAP]
- Timeline / ownership / results: [GAP]

## 3. Agentic AI threat analysis workflow (phishing reports)
From resume: built with **FastAPI, Celery and MongoDB**; backend APIs orchestrate URL intelligence collection from sources like **AbuseIPDB**, run sandbox analysis via **ANY.RUN**, and use ML/LLM summarisation to generate phishing threat reports.
- Why it was needed / who uses it: [GAP]
- Agent design (steps, tools, decisions, LLM = Claude via AWS Bedrock): [GAP]
- Celery task design (queues, retries, timeouts): [GAP]
- Timeline / ownership / results: [GAP]

## 4. Other tasks
- Git workflow and cross-team collaboration across microservices (from resume): [GAP]
- Anything else (bug fixes, infra, reviews, mentoring, on-call): [GAP]

## Resume bullets (current, from resume)
- Built an admin-portal GRC migration pipeline using Kafka, S3 and AI analysis (Claude on AWS Bedrock) that streams up to 300 files per client (up to 1 GB each) and suggests subcontrols for policies and evidences, cutting an org's migration from up to 3 weeks of manual upload to about 2 days.
- SSL scanner and threat analysis workflow: see sections 2 and 3.
