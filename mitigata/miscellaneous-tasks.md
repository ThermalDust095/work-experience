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
- **What it is:** a **proof of concept** I conducted. The application already ran **4 types of security scans**; this would be a **5th scan type**.
- **What it checks (all retrieved via Python libraries):**
  - the domain's **SSL certificate** and its **root CA and the confidence** in it
  - **all encryption algorithms** the domain supports
  - **all subdomains** covered by the certificate
- **Architecture:** built as an **AWS Lambda function invoked via an API endpoint**; results are **delivered to the Java service via callback**. This let it **scale without queues or complex orchestration**.
- Tech: Python, AWS Lambda, shell scripting, open-source security tools
- **Tools:** the open-source **testssl** tool plus a few small Python libraries.
- **Scoring:** a scoring algorithm rates the domain's safety from its **root CA's confidence** and its **encryption methods**. [GAP] optional: weights/thresholds
- **Outcome:** the POC was **de-prioritised later** (a product priority call, not a technical failure). Frame it as a validated proof of concept on resumes and in interviews.
- Timeline / ownership: [GAP]

## 3. Agentic AI threat analysis workflow (phishing reports)
From resume: built with **FastAPI, Celery and MongoDB**; backend APIs orchestrate URL intelligence collection from sources like **AbuseIPDB**, run sandbox analysis via **ANY.RUN**, and use ML/LLM summarisation to generate phishing threat reports.
- **When:** one of my first tasks at the company.
- **Who uses it:** an **internal tool used by Mitigata's SOC team to triage phishing emails**.
- **How I built it:** first prototyped the AI pipeline architecture in **n8n** to learn how to build one, then wrote the code in a **Python repo**, using the n8n design as the backbone.
- **Pipeline design:**
  - Threat intel sources: **AbuseIPDB, VirusTotal, ANY.RUN** and other open-source tools.
  - **Gemini** generates the findings from those tools' results.
  - Each tool has its **own path**, with a **second agent per tool** that corrects syntactic errors and ensures the tool output is valid **JSON**. This was built **before LLMs were reliably good at structured output**.
- Tech: FastAPI, Celery, MongoDB, n8n (prototype), Gemini
- Note: this one used **Gemini**, not Claude on Bedrock.
- **Celery:** handles many jobs running at the same time. A single job takes nearly **2 minutes** because the ANY.RUN sandbox takes about 2 minutes, so Celery queues the tasks properly.
- **Email ingestion, two ways:** (1) a user connects their **Gmail account by giving subscription consent**; (2) manually uploading an **.eml file**.
- Final report contents: [GAP]
- Timeline / ownership / team: [GAP]
- **Impact:** phishing triage time dropped from **~20 minutes to ~5 minutes**. I designed it by consulting the SOC team on which tools they run an email through to decide whether it is malicious.

## 4. Threat Intel Indicators-based Hunting
Collaborated with a colleague (SDE-2) and an AI engineer to build this feature.
- **Core:** ingest threat **indicators from multiple feeds**, driven by each **tenant's settings**.
- **Checkpointing:** stores a checkpoint to know when indicators were last fetched, so each run fetches only new ones.
- **Hunting:** using the large ingested indicator list, **hunt for those indicators in the customer's systems via SIEM/EDR tools such as CrowdStrike, Microsoft Sentinel and Splunk**.
- Tech: **FastAPI (Python) and Java**
- **Split of work:** I worked mainly on **indicator ingestion**, **deduplication across feeds**, and **confidence-based scoring** that weighs the reliability of multiple feeds. A colleague (SDE-2) helped on the same, and an **AI engineer built the hunt-side mechanics**. I helped a little on both sides.
- **Feeds:** Feodo, a custom Mitigata TAXII feed, AlienVault, and a few others.
- **Expiry:** old indicators expire based on IOC type.
- **Dedup at DB level:** if a feed returns an IOC value that already exists, we factor in its attributes and **add the feed as an extra provider without overwriting**. Implemented as a **complex MongoDB upsert query**.
- **Scale:** **3.5 million+ (35 lakh+) indicators in production**; volume depends on the feed.
- **Scheduling:** feeds are fetched **every hour**; a **failed fetch is recorded**. [GAP] optional: retry behaviour
- **Hunt mechanics:** **AI generates queries per connector** (CrowdStrike, Sentinel, Splunk). Queries run over a **user-chosen time window, up to 90 days**. On an IOC hit, the **exact log is retrieved** to show where the IOC occurred.
- **Relationship to Hypothesis hunting:** a separate feature that extends this same module.
- Timeline / impact: [GAP]

## 5. GRC audit-based file export
- Built a feature to retrieve **all files of an organisation as a single zip**, for audits.
- **Memory-safe design:** a **smart read stream piped into a zip write stream**, so memory is never overused regardless of total size.
- **Storage and size:** zips are stored in **S3**; an export can approach **1 GB**.
- **Async processing:** handled through a **Kafka queue** with producer and consumer both in **Java Spring Boot**, as asynchronous jobs.
- **Why:** auditors need to see all policies and evidences in bulk.
- **Delivery:** in the UI the auditor sees **live progress of the export job** and **downloads the zip when done**.
- Timeline: [GAP]

## 6. Asset Inventory Context
Built in collaboration with a teammate.
- **What it is:** an org's **assets and inventory context**, imported via several integrations such as **ManageEngine, Azure, CrowdStrike** and others.
- **Pipeline:** entities are retrieved from all integrations and stored in **MongoDB**; a **reconciler** then picks them up and stores them in a **graph database (ArcadeDB)**.
- **Purpose:** map the **relationships and context between all devices and assets**, which helps **triage alerts better** using asset context.
- **My part:** helped build the **data fetching via the integrations**. [GAP] which integrations specifically?
- **Reconciler:** decides whether records from different integrations are the same asset using **specific identifiers such as MAC address, domain, etc.** [GAP] optional: conflict rules, schedule
- **Graph model:** nodes include **devices, users and networks**, with edges for their relationships. [GAP] optional: edge types
- How alerts use the context, scale, timeline, impact: [GAP]

## 7. Other tasks
- Git workflow and cross-team collaboration across microservices (from resume): [GAP]
- Anything else (bug fixes, infra, reviews, mentoring, on-call): [GAP]

## Resume bullets (current, from resume)
- Built an admin-portal GRC migration pipeline using Kafka, S3 and AI analysis (Claude on AWS Bedrock) that streams up to 300 files per client (up to 1 GB each) and suggests subcontrols for policies and evidences, cutting an org's migration from up to 3 weeks of manual upload to about 2 days.
- Prototyped a fifth scan type, an SSL security scanner, as a serverless AWS Lambda function (Python) that analyses a domain's certificate trust chain, root CA confidence, supported encryption algorithms and covered subdomains, returning results to the Java service via callback so it scales without queue orchestration.
- Built threat-intel indicator hunting across CrowdStrike, Sentinel and Splunk (FastAPI, Java) with per-tenant feeds and checkpointed ingestion (with a colleague), and a streaming zip export of all org files for GRC audits that keeps memory bounded.
- Helped build asset inventory context: entities imported from ManageEngine, Azure, CrowdStrike and more into MongoDB, reconciled into an ArcadeDB graph of asset relationships to improve alert triage.
- Built an agentic AI phishing-triage tool for the SOC team (FastAPI, Celery, MongoDB, Gemini) that gathers intel from AbuseIPDB, VirusTotal and ANY.RUN, with a validation agent per tool to guarantee well-formed JSON, and generates threat reports, cutting triage from about 20 minutes to 5.
