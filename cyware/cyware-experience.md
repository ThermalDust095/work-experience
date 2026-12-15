# Cyware Labs: SDET Intern

> Status: filled from resume + Akhil's notes (15 Dec 2026). **[GAP]** = still open.
> Positioning: Akhil is now a backend developer. On the resume, keep this role short and lean on the backend, API, CI/CD and infrastructure angles rather than "testing".

## Overview
- **Company:** Cyware Labs (cybersecurity company; threat intelligence and security automation products)
- **Role / title:** SDET Intern
- **Dates:** Jan 2025 to July 2025 (7 months)
- **Location:** Bengaluru, India
- **Product:** CSAP (Cyware Situational Awareness Platform)
- **Modules:** Alerts module (the product's most important module), Threat Defender Library (TDL)
- **Reporting to:** [GAP] (optional)

## Context
First industry role. CSAP is a Django-based cybersecurity product. My job was to own automation for whole features end to end so the team relied less on manual QA.

## What I did
- **API test automation (TDL):** wrote pytest API tests for features like the Threat Defender Library, validating backend behaviour across combinations of options.
- **UI test automation (Alerts):** built Selenium UI automation for the Alerts module, including the **page objects**, **XPath locators** and the tests themselves. Owned automation for the whole feature, not just individual cases.
- **Reliability work on flaky tests:** many failures came from intermittent issues like elements not fully loaded. Made page object functions more resilient by waiting for the exact elements needed instead of fixed sleeps, which stabilised the suite.
- **CI/CD:** integrated and maintained **Jenkins** pipelines that ran the suite daily across deployment environments.
- **Infrastructure:** **deployed the QA Kubernetes cluster on my own for the team**, and maintained and upgraded it. Also tested the clusters deployed via Kubernetes.
- **Debugging and deployments:** troubleshot backend issues using **Docker** and **AWS EC2** deployment commands.

## What I learned (first exposure)
- Jenkins and CI pipelines
- pytest and Selenium in depth (page object pattern, explicit waits)
- How an application is built and deployed end to end, including on Kubernetes
- How a Django application works
- Security domain: **threat intelligence, IOCs, MITRE ATT&CK, STIX/TAXII**, and related concepts

## Tech, tools and frameworks
Python, pytest, Selenium, Jenkins, Docker, Kubernetes, AWS EC2, Django, Git

## Impact and results
- **300+** automated test cases; coverage from **30% to 60%**
- Caught a **P1 bug in TDL**: example rule files came out empty for a specific combination of options
- Caught **many P2 functional bugs** in the Alerts module, the product's most important module
- Stabilised flaky UI tests with resilient page objects and explicit waits
- Stood up the team's QA Kubernetes cluster independently

## Challenges and how I handled them
- **Flaky tests:** intermittent failures from elements not loading fully. Fixed by making page object methods wait for the exact elements required, so failures reflected real bugs.
- **Combinatorial API behaviour:** the TDL P1 only showed up for a specific combination of options, so the tests covered option combinations, not just the happy path.

## Collaboration
- [GAP] (optional) who you worked with: developers, QA lead, DevOps

## Resume bullets: backend-leaning (suggested, 2 to 3 max)
- Automated API and UI testing for CSAP's Alerts and Threat Defender Library modules using Python, pytest and Selenium, writing 300+ tests that raised coverage from 30% to 60% and caught a P1 rule-generation bug before release.
- Deployed and maintained the team's QA Kubernetes cluster and Jenkins CI/CD pipelines for daily automated runs, troubleshooting backend issues with Docker and AWS EC2.

## Resume bullets (previous version)
- Developed 300+ comprehensive test cases using Python and Selenium over 7 months, increasing overall test coverage from 30% to 60% and reducing manual testing overhead through automated testing.
- Integrated and maintained Jenkins CI/CD pipelines for daily automation, supporting Agile, iterative development and consistent quality checks across deployment environments.
- Debugged and performed troubleshooting of backend application issues using Docker containerization and AWS EC2 deployment commands, ensuring minimal downtime across production environments.
- Maintained and performed regular upgrades of QA Kubernetes cluster, managing container orchestration and ensuring seamless instance scaling for testing environments.

## Interview stories (STAR)
### Catching the TDL P1
- **Situation:** CSAP's Threat Defender Library generated example rule files based on user-selected options.
- **Task:** Automate API coverage for the TDL feature.
- **Action:** Wrote pytest API tests covering combinations of options rather than just default paths.
- **Result:** Found that a specific option combination produced empty example rule files; logged as P1 and fixed before it reached customers.

### Fixing flaky UI tests
- **Situation:** Alerts module UI tests failed intermittently, eroding trust in the daily Jenkins run.
- **Task:** Make the suite reliable.
- **Action:** Traced failures to elements not fully loading; reworked page object methods to wait for the exact elements needed.
- **Result:** Stable daily runs, so failures pointed to real bugs (several P2s in Alerts). [GAP] rough before/after flake rate?
