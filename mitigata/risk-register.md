# Mitigata: Risk Register module

> Status: filled from resume + Akhil's notes (15 Dec 2026). **[GAP]** = still open.

## Overview
- **Company:** Mitigata (Bengaluru), SDE-1
- **Project:** Risk Register module for the company's risk management application
- **Timeline:** about 2 weeks, Aug 2026
- **Team / ownership:** [GAP] solo? who did frontend/AI?
- **Scale:** [GAP] orgs using it, number of risks/registers

## Context
Lets organizations identify, assess, assign, mitigate and track risks through their lifecycle. [GAP] What did orgs use before (Excel sheets)? Was it a new module or a rebuild?

## Features
- **Customizable 5x5 risk matrix:** each org builds its own matrix; risks are plotted across it. [GAP] axes = likelihood x impact? Can orgs rename levels, colours, score thresholds?
- **Inherent and residual scoring:** every risk must carry an inherent probability (before controls) and a residual probability (after mitigation). [GAP] impact too, or probability only?
- **Multiple risk registers** per organization.
- **Risk lifecycle:** identify, assess, assign, mitigate, track (from resume). [GAP] statuses? owners and due dates? notifications?
- **AI-assisted import:** an org can upload any Excel sheet or attachment as its existing risk register; AI identifies the columns that don't map to the standard schema, and those are added as **custom columns** matching the org's own register.
- Mostly CRUD otherwise.

## Architecture and design
- Java Spring Boot, MongoDB
- REST APIs, design patterns, caching and structured data access (from resume) [GAP] which patterns? what was cached (matrix config? dashboard counts?) and where (Redis)?
- Custom columns: [GAP] how stored in Mongo (dynamic field map per risk? schema per register?)
- AI import: [GAP] same Python AI service and Claude on Bedrock as TPRM? sync or async? how do you handle wrong/unclear column guesses (user confirms mapping)?

## Tech stack
Java, Spring Boot, MongoDB, REST APIs, [GAP] Redis, Python AI service, Claude (Bedrock)?

## Impact and results
- Shipped in about 2 weeks
- Orgs can bring their existing registers in without reformatting them, thanks to AI column detection
- [GAP] adoption, number of imports, time saved vs manual entry

## Challenges and how I handled them
- [GAP] e.g. supporting arbitrary org-specific columns in a fixed schema, configurable matrix scoring

## Resume bullets (draft)
- Built a Risk Register module in Java Spring Boot and MongoDB in two weeks, with org-configurable 5x5 risk matrices, inherent and residual risk scoring, multiple registers per organization and full risk lifecycle tracking.
- Added AI-assisted import that reads any uploaded Excel sheet or attachment, detects org-specific columns and maps them to custom fields, so organizations can migrate existing registers without reformatting.

## Interview stories (STAR)
### Importing any org's risk register
- **Situation:** Every org kept its risk register in its own Excel format with its own extra columns.
- **Task:** Let them import it without forcing a fixed template.
- **Action:** Used AI to identify non-standard columns in the uploaded file and created matching custom columns for that org's register. [GAP] how the data model supported custom columns
- **Result:** [GAP]
