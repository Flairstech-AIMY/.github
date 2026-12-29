# Flairstech-AIMY

## Business, simplified with AiMY

AiMY is FlairsTech's suite of AI agents and tools for managed services and
internal operations. The agents share one intelligence backbone — AiMY
Knowledge — so answers, quality checks, routing, and support start from
the same company knowledge, not from disconnected silos.

## At a glance

| Agent | Status | What it does |
|---|---|---|
| [AiMY Knowledge](#aimy-knowledge) | Live | Knowledge retrieval over documents, tickets, and recordings |
| [AiMY QA](#aimy-qa) | Live | Quality assurance and KPI evaluation across channels |
| [AiMY for Support Operations](#aimy-for-support-operations) | In use | Support operations for AiMY customers through FlairsTech's support process |
| [AiMY Finance](#aimy-finance) | Live | Bank-to-GL and invoice/payment reconciliation |
| [AiMY Connect](#aimy-connect) | In development | Omnichannel operations centre between AI and human agents |
| [FlairsTech Origin](#flairstech-origin) | In development | Chat-first delivery workspace for teams, clients, and AI agents |
| [AiMY Chat](#aimy-chat) | Internal | All-employee AI workbench |
| [AiMY Talent](#aimy-talent) | Internal | Recruiting and candidate search |
| [AiMY Sales](#aimy-sales) | Internal | BDR operating system — lead to handoff |

Source repositories are private. No public code links are listed until a
repository is made public.

---

## Live

### AiMY Knowledge

The RAG-powered knowledge retrieval agent at the centre of AiMY — a
standalone product and the shared intelligence backbone every other
agent draws on.

- Conversational search with citations and confidence scores across
  Confluence, SharePoint, Zendesk, Freshdesk, databases, PDFs, Word
  documents, and web pages
- In-ticket Copilot panels for Freshdesk and Zendesk, with customer-ready
  reply composition and follow-up citations
- Role-based access control with enterprise SSO
- Knowledge enrichment loop: resolved tickets are evaluated for gaps and
  turned into source-attributed articles, always human-reviewed before
  publishing

### AiMY QA

Quality assurance and performance evaluation for calls, chats, emails,
and tickets. v1 is live; v2 is an AI-native rebuild in delivery.

- Automated quality scoring against configurable KPI criteria
- Multi-channel evaluation with sentiment analysis and compliance
  monitoring, with an audit trail
- Performance analytics dashboards and agent coaching insights
- Dispute management and KPI audit workspace with evidence-linked
  findings
- Ask AiMY: context-loaded questions over KPIs and interactions

### AiMY for Support Operations

How FlairsTech supports AiMY's customers: through the same support
process FlairsTech already offers its customers — for example, a
customer reaches AiMY on Teams and gets help there — with AiMY agents
working inside that process. Not a separate product.

- Chat front door for customer issues, with structured context capture
  and intent classification
- Direct Jira ticket creation, status read-back, and resolution
  write-back into the customer's conversation
- Support links to delivery items instead of duplicating tickets
- AiMY Knowledge, QA, and Connect working inside the customer's support
  process

### AiMY Finance

Financial operations for bank-to-GL and invoice/payment reconciliation,
partner identity management, exception review, and controlled period
outcomes. Client systems of record stay in place.

- Matching waterfall: exact matches before explainable ones, grouped
  matches, and no reuse of allocated amounts
- Review workspace with confidence, decision, and risk visible;
  routine matches approved automatically, exceptions kept pending
- Partner management with extraction, duplicate/alias handling, and
  review policy
- Ledger closing with variance review, tool-gated adjusting entries, and
  fail-closed auto-post controls

---

## In development

### AiMY Connect

The omnichannel operations centre — the dispatcher layer between
AI-driven resolution (Knowledge, Voice AI) and human agents, supervisors,
and clients.

- Intelligent call routing and omnichannel queue management across
  voice, tickets, chat, and email
- Bidirectional human/AI handover with full context preservation
- AI urgency detection and multi-level escalation with audit logging
- Real-time monitoring: live queue metrics, agent availability, and SLA
  status, with live supervisor takeover of Voice AI conversations
- Operations Hub unifying data from QA, Sales, and Talent

### FlairsTech Origin

A chat-first software development platform that brings teams, clients,
and AI agents into one shared engagement workspace — from first feature
conversation through delivery to support documentation. Non-developers
are the primary audience.

- One living engagement state: chat, specs, tasks, code progress,
  decisions, risks, and support handoff as views over the same context
- Team surface: collaborative chat with AI agents, persistent project
  context, voice input, and action-based commands (`/req`, `/decision`,
  `/status`, `/blockers`)
- Client surface: truth-labelled progress visibility, milestone
  sign-offs, and engagement health — not individual surveillance
- Org standards and pre-build guardrails enforced before work ships

---

## Internal

### AiMY Chat

FlairsTech's governed, all-employee AI workbench — the AI OS entry point
for the platform, replacing unmanaged individual chat tools.

- All-employee web access with admin-controlled model availability
- Model access governed through the LiteLLM gateway, with usage and
  cost visibility
- AiMY Knowledge as a shared, role-gated knowledge layer via MCP
- Cross-agent orchestration through a native control plane

### AiMY Talent

Internal recruiting and candidate search, used daily by the hiring team.

- AI-powered candidate search with compatibility scoring
- CV upload and profile management
- Job-position search with persistent candidate results
- HR requests and planning handled in chat

### AiMY Sales

FlairsTech's BDR operating system — an AI-native lead-to-handoff layer,
not a CRM.

- Lead sourcing, data hygiene (dedupe, DNC enforcement, ICP filtering),
  and 0–100 confidence scoring
- Lead state machine from Created to Handed Off, with reason-coded
  transitions
- Pre-call intelligence and structured briefs before the rep dials
- Bulk calling with dispositions, callbacks, and touchpoint write-back
- Campaign management and live-call coaching, with transcripts routed
  to AiMY QA

---

## Roadmap 2027

Direction for 2027 — planning targets, not delivery commitments.
Quarters are where work is being aimed, not dates promised.

- **Q1 — Foundations:** a shared knowledge graph across agents, agent
  sandboxes with plans, lower cost per successful task, clearer role,
  state, and permission separation, learning from agents' mistakes, and
  a management console for agent skills, instructions, and tools. AiMY
  Chat leads as the AI OS front door, with leave through Chat as the
  first end-to-end use case.
- **Q2 — Shared tools and agency:** shared agent tools, more MCP
  integrations, agent-to-agent communication, scoped agent agency, and
  self-evolving skills behind pause and rollback controls.
- **Q3 — Diagnosis and vision:** an AiMY Log Analyzer, support analysis
  of logs and interactions, and vision for agents.
- **Q4 — Investigated fixes:** support investigates reproducible issues
  and proposes pull requests for review.
- **Beyond 2027:** consolidation behind a single AiMY experience
  (the Super Agent horizon) — a direction, not a shutdown plan for any
  current agent.

Alongside the platform work: AiMY Finance broadens beyond reconciliation
into billing and receivables; AiMY reaches where work happens through
Teams, WhatsApp, the Comms public API/MCP, and support-system
integrations; intelligence is shared across products rather than
rebuilt per agent; and the existing agents mature toward v2.
Goal: 20 live customers by mid-2027.

## Why AiMY

AiMY accelerates data processing, improves decision-making, and enables
continuous innovation across the services FlairsTech delivers. The
agents are built to work together: Knowledge feeds every agent, QA
governs quality, Connect dispatches between AI and humans, and
Origin carries the work itself.

## Contact

For organisational inquiries, collaborations, or consultations, visit
[flairstech.com](https://flairstech.com).
