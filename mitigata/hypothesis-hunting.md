# Mitigata: Hypothesis hunting feature

> Status: seeded from Akhil's notes (16 Dec 2026). **[GAP]** = still open.
> Related: an extension of the same module as Threat Intel Indicator-based Hunting (see miscellaneous-tasks.md, section 4).

## Overview
- **Company:** Mitigata (Bengaluru), SDE-1
- **Feature:** threat hunting driven by user-written hypotheses
- **Tech:** Python, MongoDB, integrations with SIEM/EDR tools: **CrowdStrike, Splunk, Microsoft Sentinel, Defender**
- **Timeline:** [GAP]
- **Team / ownership (what I built vs others):** [GAP]
- **Scale (tenants, hypotheses, steps):** [GAP]

## Context
Threat hunters start from a hypothesis ("an attacker may be doing X in our environment") and check it against their logs. This feature lets users manage hypotheses and run them across their SIEM/EDR tools without hand-writing every query each time. [GAP] what hunters did before, and why this was needed

## How it works
1. **Manage hypotheses:** users create and manage their hypotheses.
2. **Steps:** each hypothesis has steps. Each step holds **queries per query language**, one for each connected tool (e.g. SPL for Splunk, KQL for Sentinel/Defender, CrowdStrike's language).
3. **Run:** steps run against the connected tools using those queries, and **query results are retrieved**.
4. **Schedule:** users can put hypotheses on a **schedule**. A **batch of hypotheses runs together** and results are collected.
5. **AI findings:** the results are passed to **AI** (Claude via AWS Bedrock) to produce **findings**.

## Architecture and design
- **Per-tenant isolation:** each tenant is locked to a **specific thread pool for step runs**, so one tenant's heavy runs can't starve others. [GAP] pool sizing and what happens when it is full
- **Scheduled runs** execute in their **own worker**, separate from interactive runs, so they can't break anything else.
- Query handling per tool (how queries are stored and validated, time window limits): [GAP]
- Connector layer (auth, rate limits, pagination, timeouts per SIEM): [GAP]
- Large result sets and what is sent to AI (sampling, summarising, token limits): [GAP]
- Storage in Mongo (hypothesis, step, run, result and finding models): [GAP]

## Impact and results
[GAP] adoption, hunts run, findings surfaced, time saved vs manual hunting

## Challenges and how I handled them
- **Noisy neighbours and long-running queries:** solved with per-tenant thread pool isolation and a dedicated scheduled-run worker.
- [GAP] others (differences between SIEM query languages, slow queries, result size)

## Resume bullets (draft)
- Built a hypothesis-driven threat hunting feature (Python, MongoDB) integrated with CrowdStrike, Splunk, Microsoft Sentinel and Defender, letting users define multi-step hypotheses with per-platform queries, run them on schedules, and turn results into AI-generated findings.
- Isolated tenant workloads with per-tenant thread pools and a dedicated scheduled-run worker so heavy hunts never degrade other tenants or interactive use.

## Interview stories (STAR)
- **Situation:** Hunts across multiple SIEMs, run on schedules for many tenants, could easily overload shared resources.
- **Task:** Run hypotheses reliably without one tenant or one scheduled batch affecting others.
- **Action:** Locked each tenant to its own thread pool for step runs and moved scheduled hypothesis runs into their own worker.
- **Result:** [GAP]
