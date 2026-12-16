# Mitigata: Notification service

> Status: seeded from Akhil's notes (16 Dec 2026). **[GAP]** = still open.

## Overview
- **Company:** Mitigata (Bengaluru), SDE-1
- **What it is:** an **application-wide notification service**, usable across modules.
- **Timeline:** [GAP]
- **Ownership:** built by me. [GAP] confirm solo
- **Consumers:** the **alert service, connector service and cases**, with **more modules planned** to integrate.

## Context
Why it was needed and what existed before. [GAP]

## Key design points
- **Grouped notifications:** notifications can be **grouped as needed**, with the **grouping criteria defined per module and per use case** (e.g. all messages in a thread collapse into one group). [GAP] example
- **Central metadata storage, no duplication:** notification **metadata is stored once in a central place**, and only **mappings between notification threads and notification messages** are stored per recipient/thread, which **avoids massive duplication**.
- **Real-time delivery:** notifications are delivered in real time through a **socket** integration. **No message queue** was used; management decided one wasn't needed yet.
- **Tech stack:** Python, MongoDB, WebSocket, Redis
- **Unread state:** a user has an unread indicator when any thread has a new unread message. [GAP] optional: count details, preferences, retention
- **Offline users:** notifications are **stored in real time per user**, so offline users see them later.
- Scale (users, notifications per day): [GAP] unknown

## Impact and results
[GAP]

## Challenges and how I handled them
- **Data duplication:** avoided by storing metadata centrally and keeping only thread-to-message mappings.
- [GAP] others (real-time delivery at scale, grouping rules per module)

## Resume bullets (draft)
- Built an application-wide notification service (Python, MongoDB, Redis, WebSockets) for the alert, connector and case modules, with configurable per-module grouping, real-time delivery over sockets, and a centralised metadata store that keeps only thread-to-message mappings to avoid data duplication.

## Interview stories (STAR)
- **Situation:** Multiple modules needed notifications, each with its own grouping needs. [GAP]
- **Task:** Provide one shared service without duplicating notification data per recipient.
- **Action:** Centralised metadata, stored only thread and message mappings, made grouping criteria configurable per module and use case, and pushed real-time updates over a socket.
- **Result:** [GAP]
