# Iteration Log — Autonomous Daily Workshop Director Agent

## Overview

- **Goal:** Direct an AI agent connected to a live workshop Gmail inbox to read incoming diagnostic PDF reports, filter noise, separate primary root faults from propagated cascade codes, and generate a safety-prioritized daily lift schedule and structured bay tracker with zero PII leakage.
- **Connected Workspace Surfaces:** Gmail (inbound scan PDFs), Google Docs (shift briefing & Service Advisor updates), and Google Sheets (structured bay triage & lift queue tracker).
- **Deliberate Exclusions:** Non-diagnostic inbox messages, promotional/spam emails, scanner serial numbers, Repair Order IDs, zero-DTC control module lines, unverified forum guesses, and all customer/operator PII.

## Run-by-Run Progression & Lever Analysis

| Dimension | Run 1 (Baseline) | Run 2 (Capacity + Google Docs) | Run 3 (Cross-App Docs + Sheets + Concise Trajectory) |
| --- | --- | --- | --- |
| **Output Artifact** | Single markdown table in chat only. | Formatted Google Doc (`Daily Bay Action Plan — 2026-12-12 (Run 2)`) + chat action cards. | Dual date-stamped Workspace deliverables: Google Doc (`Daily Bay Action Plan`) + Google Sheet (`Bay Triage & Lift Queue`) + Service Advisor updates. |
| **Shop Capacity & Scheduling** | Assumed unlimited bays; scheduled all 4 vehicles simultaneously. | Added **1 Lead Tech, 2 Active Lifts, 8-hour shift (08:00–17:00)** constraints; sequenced Wave 1 & Wave 2 lift slots. | Refined Wave 1 (`08:00–12:00`), mandatory midday break (`12:00–13:00`), Wave 2 (`13:00–15:30`), and a dedicated `15:30–17:00` post-repair verification/road-test window. |
| **PII & Privacy Guardrails** | Omitted customer names/full VINs, but leaked operator Gmail address twice. | Redacted operator email (`[REDACTED_INBOX]`) and added a `Quality Standard Enforcement` audit footer. | Masked all VINs to suffix-only (`...GBB46557`), redacted `[REDACTED_INBOX]`, and enforced zero-PII Service Advisor updates. |
| **Trajectory Audit Trail** | Cut off mid-sentence at Bay 2 due to dense table token bloat. | Completed full attachment extraction and timestamp/odometer repeat-visit check, but truncated on the final sentence. | Constrained trajectory to **6 concise bullets (<180 words)**—completed all 6 steps cleanly without truncation. |

## Levers Adjusted Between Runs (Feedback Loop)

### Run 1 to Run 2 Diagnosis & Adjustments

1. **Context Lever (Added Shop Capacity Constraints):** Run 1 scheduled 4 lifts simultaneously because no shop capacity context was provided. Added explicit operational constraints (*1 lead diagnostic technician, 2 active lifts, 08:00–17:00 shift with a 1-hour midday break*).
2. **Workspace Lever (Added Artifact Creation):** Upgraded the agent from read-only Gmail retrieval to creating a persistent **Google Doc** deliverable inside Google Workspace.
3. **Instructions Lever (Operator PII Redaction & Repeat-Visit Audit):** Added explicit redaction for the operator's Gmail address (`[REDACTED_INBOX]`), replaced dense tables with scannable **Per-Bay Action Cards**, and required timestamp/odometer cross-checking across all 4 scan PDFs.

### Run 2 to Run 3 Diagnosis & Adjustments

1. **Instructions Lever (Trajectory Budget Control):** Run 2's trajectory still truncated on its final sentence. Enforced a strict **6-bullet / 180-word cap** on `## Trajectory & Reasoning Trail`, producing a complete audit trail.
2. **Workspace + Instructions Lever (Cross-App Structured Output & Stakeholder Communication):** Raised the bar by requiring matching date-stamped (`2026-12-12`) deliverables across **both Google Docs and Google Sheets**, plus plain-English 1-sentence **Service Advisor status updates** per vehicle.
