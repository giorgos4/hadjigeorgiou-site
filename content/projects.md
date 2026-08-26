---
title: "Projects & Talks"
date: 2026-07-24
draft: false
---

## Worldline MCP Server — Agentic Commerce

Worldline's **Model Context Protocol (MCP) Server** bridges AI agents and payment infrastructure on the Global Collect platform. A translation layer between LLMs and payment APIs that enables:

- Creating hosted payment links via natural language
- Processing refunds and payment status checks
- Managing payment captures and workflows
- Agent-initiated transactions with full compliance and security

**Stack**: MCP Protocol, REST APIs, Global Collect Platform, LLM Integration

📺 [Watch on YouTube](https://youtu.be/SKKYEvaGzvA?si=xW-MR-BBM9iveW07)

---

## Connect API — Worldline

A suite of REST API tools, SDKs, and mobile-first interfaces for simple, fast, and secure integration with Worldline's payment platforms. Serving global e-commerce merchants.

📺 [Watch on YouTube](https://youtu.be/Pa41wLgku-M?si=YUdW_1EbY5SeDxwU)

---

## Conversational Agent for Engineering Operations (Worldline)

A self-built, Slack-native conversational agent for engineering operations, built in-house from the ground up as a Worldline equivalent to Claude Tag (Claude in Slack). In production with real users, and does more than answer questions:

- Detects incidents and announces them into the affected channel
- Runs root-cause investigation and automatically informs the tribe channels responsible for the affected systems
- Learns continuously from every channel it operates in, with nightly consolidation promoting channel-level memory into shared global knowledge

**Stack**: Python, FastAPI, Slack API, LLM Integration

---

## agent-sidecar

A personal security sidecar for AI coding agents, built solo in Python. Grounded in a "detective, not padlock" approach: no client-side tool can hard-enforce security on a device the user controls, so the goal is cryptographic proof of what an agent actually did. A bypass leaves no audit entries, and that absence is itself the evidence.

Six engines: a secrets vault with runtime injection and session TTLs, a four-layer prompt-injection detector, a policy engine (allow, block, approve, or rate-limit), a Merkle-chained tamper-evident audit trail, an MCP stdio proxy, and an HTTP reverse proxy for LLM APIs that strips blocked tool calls inline. Plus a CLI, a FastAPI dashboard, and support for Vault, 1Password, and AWS Secrets Manager as secret backends.

Self-audited: ran an adversarial security review against the codebase and fixed the resulting critical and high findings before calling v0.1.0 done.

**Stack**: Python, FastAPI, SQLite, MCP Protocol

---

## adoor

Mobile applications for iOS and Android built with Flutter SDK, backed by a Python API. Integrated ordering, inventory, and CRM with ERP software.

---

## Academic Research

Spatial and temporal consistency of brain networks using different Multi-Echo fMRI Combination Methods — Eindhoven University of Technology.
