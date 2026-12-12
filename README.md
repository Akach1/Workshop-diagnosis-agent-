# Autonomous Workshop Director Agent

An evidence-led AI agent workflow built to act as a **Daily Workshop Director** for an automotive service bay. Connected directly to Google Workspace (**Gmail**, **Google Docs**, and **Google Sheets**), the agent ingests incoming OBD-II/DoIP PDF scan reports, filters non-diagnostic noise, separates primary root faults from downstream propagated codes, and schedules vehicles across constrained shop lifts without leaking customer or operator PII.

## Architecture & Cross-App Workflow

```mermaid
flowchart LR
    Gmail["Gmail Inbox<br/>Inbound Diagnostic PDF Reports"] --> Filter["Scope & Noise Filter<br/>Exclude Spam, Serials & Zero-DTC Lines"]
    Filter --> Redact["PII Redaction & Repeat-Visit Check<br/>Mask VINs, Strip Emails/Names, Compare Odometers"]
    Redact --> Triage["Causal Fault Triage Engine<br/>Primary Root Faults vs. Propagated Codes"]
    Triage --> Schedule["Capacity-Aware Lift Scheduler<br/>1 Lead Tech | 2 Active Lifts | 08:00-17:00 Shift"]
    Schedule --> Doc["Google Doc<br/>Daily Bay Action Plan & Advisor Updates"]
    Schedule --> Sheet["Google Sheet<br/>Bay Triage & Lift Queue Tracker"]
```

## Key Capabilities & Guardrails

- **Live Workspace Connectivity:** Searches targeted inbox threads, hydrates message bodies, and extracts text from attached multi-system diagnostic PDFs.
- **Root vs. Propagated Fault Isolation:** Separates primary mechanical, thermal, fuel, and circuit faults from downstream CAN bus (`U0401`, `U0415`) or voltage-drop adaptation codes so technicians verify faults physically before replacing parts.
- **Capacity-Aware Shift Sequencing:** Allocates vehicles into **Wave 1** and **Wave 2** lift slots around real shop constraints (1 lead technician, 2 lifts, mandatory midday break, and an afternoon post-repair verification window).
- **Strict Zero-PII & Anti-Hallucination Policy:** Redacts customer names, phone numbers, operator email addresses (`[REDACTED_INBOX]`), and full 17-character VINs (`...GBB46557`), and prohibits fabricated failure probabilities, labor hours, or repair costs.
- **Auditable Trajectory Trail:** Every run outputs a structured `## Trajectory & Reasoning Trail` documenting search queries, excluded noise, repeat-visit checks, and scheduling decisions.

## Repository Structure

```text
├── README.md                  # Project overview, architecture diagram & guardrails
├── ITERATION-LOG.md           # Run 1 -> Run 2 -> Run 3 comparison & lever analysis
├── prompts/
│   ├── agent-spec-v1.md       # Initial v1 system instructions
│   └── agent-spec-v3.md       # Final production instructions (Docs + Sheets + PII rules)
└── runs/
    ├── run1-daily-plan.md     # Run 1 baseline output & trajectory
    ├── run2-daily-plan.md     # Run 2 Google Doc output & capacity scheduling
    └── run3-daily-plan.md     # Run 3 dual Google Doc + Google Sheet output
```
