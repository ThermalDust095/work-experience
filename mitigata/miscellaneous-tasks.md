# Mitigata: miscellaneous tasks

> Status: headings seeded from the resume (15 Dec 2026). Akhil will expand each one. **[GAP]** = needs input.
> Separate files: TPRM, Risk Register, Hypothesis hunting, Notification service.

Common context: Mitigata (Bengaluru), SDE-1, Sept 2025 to present.

## 1. Kafka-based async pipeline for bulk client data migration and AI analysis
From resume: engineered a Kafka-based asynchronous pipeline for bulk client data migration and ML/AI analysis, handling up to **300 files per client**, with individual files as large as **1 GB**, decoupling ingestion from resource-intensive AI workloads.
- Why it was needed: [GAP]
- Design (topics, consumers, partitions, retries, dead-letter handling, backpressure): [GAP]
- File handling for 1 GB files (streaming, chunking, storage, e.g. S3): [GAP]
- Tech stack: Kafka, [GAP]
- Timeline / ownership / team: [GAP]
- Challenges and results: [GAP]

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
- Agent design (steps, tools, decisions, LLM = Claude via Bedrock?): [GAP]
- Celery task design (queues, retries, timeouts): [GAP]
- Timeline / ownership / results: [GAP]

## 4. Other tasks
- Git workflow and cross-team collaboration across microservices (from resume): [GAP]
- Anything else (bug fixes, infra, reviews, mentoring, on-call): [GAP]

## Resume bullets (current, from resume)
- Kafka pipeline: see the section 1 summary above.
- SSL scanner and threat analysis workflow: see sections 2 and 3.
