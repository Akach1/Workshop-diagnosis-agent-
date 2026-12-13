# Iteration Log — Autonomous Daily Workshop Director Agent

## Overview

- **Goal:** Direct an AI agent connected to a live workshop Gmail inbox to read incoming diagnostic PDF reports, integrate live technician bay/drive-test findings, filter noise, separate primary root faults from propagated cascade codes, and generate safety- and turnaround-prioritized bay plans, structured Google Sheets trackers, and targeted customer updates with zero PII leakage.
- **Connected Workspace Surfaces:** Gmail (inbound scan PDFs), Google Docs (shift briefing, apprentice mentor cards & targeted customer updates), and Google Sheets (structured bay triage & live queue tracker).
- **Deliberate Exclusions:** Non-diagnostic inbox messages, promotional/spam emails, scanner serial numbers, Repair Order IDs, zero-DTC control module lines, unverified forum guesses, and all customer/operator PII.

## Run-by-Run Progression & Lever Analysis

| Dimension | Run 1 (Baseline) | Run 2 (Capacity + Google Docs) | Run 3 (Cross-App Docs + Sheets) | Run 4 (Multi-Bay Supervisor, Mentor & Targeted Customer Updates) |
| --- | --- | --- | --- | --- |
| **Output Artifact** | Single markdown table in chat only. | Formatted Google Doc (`Daily Bay Action Plan — 2026-12-12 (Run 2)`) + chat action cards. | Dual date-stamped Workspace deliverables: Google Doc + Google Sheet + Service Advisor updates. | Dual `2026-12-13` Workspace deliverables (`AutoIQ Bay Plan & Customer Updates` Doc + `AutoIQ Live Bay Tracker` Sheet) + targeted SMS/WhatsApp drafts. |
| **Bay Capacity & Prioritization** | Assumed unlimited bays; scheduled all 4 vehicles simultaneously without ordering logic. | Added **1 Lead Tech, 2 Active Lifts, 8-hour shift (08:00–17:00)** constraints; sequenced Wave 1 & Wave 2 lift slots. | Refined Wave 1 (`08:00–12:00`), midday break (`12:00–13:00`), Wave 2 (`13:00–15:30`), and `15:30–17:00` verification window. | Scaled to **unlimited concurrent AutoIQ bays (`Bay 01`–`Bay 04`)** sorted by **1. Urgency Tier** and **2. Shortest Turnaround Profile** (dynamically promoting `GLK 204` above `Accord`). |
| **Field Feedback & Source Provenance** | Static scan-only triage; no technician field loop or source tags. | Added timestamp/odometer repeat-visit audit across all 4 scan PDFs. | Added plain-English Service Advisor status summaries per vehicle. | Integrated **live bay & drive-test findings**, added **apprentice verification guides**, and enforced explicit `[VERIFIED FROM SCAN/BAY DATA]` vs. `[GENERAL DIAGNOSTIC PROCEDURE]` tags. |
| **PII & Privacy Guardrails** | Omitted customer names/full VINs, but leaked operator Gmail address twice. | Redacted operator email (`[REDACTED_INBOX]`) and added a `Quality Standard Enforcement` audit footer. | Masked all VINs to suffix-only (`...GBB46557`) and redacted `[REDACTED_INBOX]`. | Maintained masked VIN suffixes, `[REDACTED_INBOX]`, and restricted customer SMS/WhatsApp drafts strictly to operator-selected vehicles. |
| **Trajectory Audit Trail** | Cut off mid-sentence at Bay 2 due to dense table token bloat. | Completed attachment extraction and repeat-visit audit, but truncated on the final sentence. | Capped trajectory to **6 concise bullets (<180 words)**—completed all 6 steps cleanly. | Completed all **6 concise bullets** cleanly, logging dynamic re-ranking, provenance tags, and deliverable sync. |

## Levers Adjusted Between Runs (Feedback Loop)

### Run 1 to Run 2 Diagnosis & Adjustments

1. **Context Lever (Added Shop Capacity Constraints):** Run 1 scheduled 4 lifts simultaneously because no shop capacity context was provided. Added explicit operational constraints (*1 lead diagnostic technician, 2 active lifts, 08:00–17:00 shift with a 1-hour midday break*).
2. **Workspace Lever (Added Artifact Creation):** Upgraded the agent from read-only Gmail retrieval to creating a persistent **Google Doc** deliverable inside Google Workspace.
3. **Instructions Lever (Operator PII Redaction & Repeat-Visit Audit):** Added explicit redaction for the operator's Gmail address (`[REDACTED_INBOX]`), replaced dense tables with scannable **Per-Bay Action Cards**, and required timestamp/odometer cross-checking across all 4 scan PDFs.

### Run 2 to Run 3 Diagnosis & Adjustments

1. **Instructions Lever (Trajectory Budget Control):** Run 2's trajectory still truncated on its final sentence. Enforced a strict **6-bullet / 180-word cap** on `## Trajectory & Reasoning Trail`, producing a complete audit trail.
2. **Workspace + Instructions Lever (Cross-App Structured Output & Stakeholder Communication):** Raised the bar by requiring matching date-stamped (`2026-12-12`) deliverables across **both Google Docs and Google Sheets**, plus plain-English 1-sentence **Service Advisor status updates** per vehicle.

### Run 3 to Run 4 Diagnosis & Adjustments

1. **Context + Instructions Lever (Closed-Loop Field Observations & Dynamic Bay Ordering):** Scaled from a 2-lift bottleneck to **unlimited concurrent AutoIQ bays (`Bay 01`–`Bay N`)**, introduced a two-tier sort (**Urgency** -> **Shortest Turnaround Profile**), and fed live technician/drive-test findings back into the agent so it dynamically re-ranked `Bay 02` ahead of `Bay 03`.
2. **Instructions Lever (Apprentice Mentorship, Source Provenance & Selective Customer Updates):** Required explicit `[VERIFIED FROM SCAN/BAY DATA]` vs. `[GENERAL DIAGNOSTIC PROCEDURE — VERIFY WITH OEM MANUAL]` tags on every diagnostic step and added a **Customer Update Target Selector** to draft SMS/WhatsApp messages only for chosen vehicles.
