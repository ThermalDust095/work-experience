# Mitigata: Risk Register module

> Status: filled from resume + Akhil's notes (15 Dec 2026). **[GAP]** = still open.

## Overview
- **Company:** Mitigata (Bengaluru), SDE-1
- **Project:** Risk Register module for the company's risk management application
- **Timeline:** about 2 weeks, Aug 2026
- **Ownership:** built the backend solo, revamping a bare-bones earlier version.
- **Scale:** ~4-5 orgs actively using it

## Context
Lets organizations identify, assess, assign, mitigate and track risks through their lifecycle. It was a revamp of a bare-bones version. A risk register is a well-known feature in competitors' products, so building a solid one closed a competitive gap for Mitigata's own software.

## Features
- **Customizable 5x5 risk matrix:** each org builds its own matrix; risks are plotted across it. Likelihood x impact. [GAP] Can orgs rename levels, colours, score thresholds?
- **Inherent and residual scoring:** every risk is scored on the 5x5 likelihood x impact matrix twice: **inherent** (before controls) and **residual** (after mitigation).
- **Multiple risk registers** per organization.
- **Risk lifecycle:** identify, assess, assign, mitigate, track (from resume). [GAP] statuses? owners and due dates? notifications?
- **AI-assisted import:** an org can upload any Excel sheet or attachment as its existing risk register; AI identifies the columns that don't map to the standard schema, and those are added as **custom columns** matching the org's own register.
- **External APIs:** exposed the Risk Register APIs externally and built an **external API token authentication flow** for the first time. The external API controller has **strict per-organization rate limiting** to prevent brute-force attacks, and was tested by Mitigata's internal **VAPT team** to ensure no malicious usage.
- Mostly CRUD otherwise.

## Architecture and design
- Java Spring Boot, MongoDB
- REST APIs, design patterns and structured data access (from resume) [GAP] which patterns?
- **Caching** for heavy dashboard APIs and for loading the risk register matrix.
- **Custom columns:** each risk holds a **dynamic dictionary field of key-value pairs** for custom data; the risk register document holds an **array of all custom field names**.
- **AI import:** same Python AI service and Claude on Bedrock as TPRM; the user confirms the detected columns before import. The import call is **synchronous**.
- **Hardening:** the backend is resilient against invalid entities and rule-breaking requests, with **strict typing** maintained throughout.

## Tech stack
Java, Spring Boot, MongoDB, caching, REST APIs, API token auth, Python AI service, Claude via AWS Bedrock

## Impact and results
- Shipped in about 2 weeks
- Orgs can bring their existing registers in without reformatting them, thanks to AI column detection
- ~4-5 orgs actively use it
- External APIs passed internal VAPT testing
- Risk Register is a core part of compliance audit workflows for client orgs.
- Import counts and time saved are unknown, so don't quote numbers for them on a resume.

## Challenges and how I handled them
- **Arbitrary org-specific columns in a fixed schema:** solved with a per-risk dynamic key-value field and a per-register list of custom field names.
- **First external API and token auth flow:** had to make the backend reject awkward entities and rule violations, keep strict typing, and pass the internal VAPT team's review.

## Resume bullets (draft)
- Solo-built a Risk Register module in Java Spring Boot and MongoDB in two weeks, replacing a bare-bones version, with org-configurable 5x5 risk matrices, inherent and residual risk scoring, multiple registers per organization and full risk lifecycle tracking.
- Built an external API token authentication flow for the module's APIs, with strict per-org rate limiting against brute force, strict validation and typing, and had it cleared by the internal VAPT team.
- Added AI-assisted import that reads any uploaded Excel sheet or attachment, detects org-specific columns and maps them to custom fields, so organizations can migrate existing registers without reformatting.

## Interview stories (STAR)
### Importing any org's risk register
- **Situation:** Every org kept its risk register in its own Excel format with its own extra columns.
- **Task:** Let them import it without forcing a fixed template.
- **Action:** Used AI to identify non-standard columns in the uploaded file and created matching custom columns, stored as a dynamic key-value field per risk plus a custom-field list on the register.
- **Result:** Orgs bring their existing registers in without reformatting. [GAP] optional metric
