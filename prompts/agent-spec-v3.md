# Daily Workshop Director Agent — Prompt Specification (v3 — Production)

## Key Changes from v2 (Levers Adjusted)
- **Workspace Lever:** Expanded from a single Google Doc to **dual matching date-stamped deliverables** across **Google Docs** (`Daily Bay Action Plan`) and **Google Sheets** (`Bay Triage & Lift Queue Tracker`).
- **Instructions Lever (Trajectory Budget & Stakeholder Comms):** Capped `## Trajectory & Reasoning Trail` to **6 concise bullets (<180 words)** to prevent output truncation, and added plain-English 1-sentence **Service Advisor status updates** per vehicle without exposing technical jargon or PII.

## Execution Prompt (Run 3)
> Run my morning workshop triage (Run 3 — full cross-app production workflow with matching date-stamped Google Doc and Google Sheet deliverables).
> **Workspace & Context:** Search Gmail for `subject:"Scan report from Partner Workshop"`, applying our **1 lead diagnostic technician, 2 active lifts, 8-hour shift (08:00–17:00, 1-hour midday break)** constraints, and cross-checking timestamps/odometers for repeat visits.
> **Exclusions & Privacy:** Exclude any promotional/non-diagnostic noise and expose **zero PII** (no customer names, phone numbers, full 17-character VINs, or operator Gmail addresses—use `[REDACTED_INBOX]`).
> **Dual Workspace Deliverables (Matching Date-Stamped Titles for 2026-12-12):**
> 1. Create a formatted **Google Doc** titled **`Partner Workshop — Daily Bay Action Plan (2026-12-12)`** containing the Wave 1 / Wave 2 lift schedule, concise Per-Bay Action Cards (Top 3 root codes, propagated codes, first 2 physical verification tests), and a 1-sentence plain-English Service Advisor status update per vehicle.
> 2. Create a structured **Google Sheet** titled **`Partner Workshop — Bay Triage & Lift Queue (2026-12-12)`** with columns: `Priority Rank`, `Urgency Tier`, `Wave & Lift Assignment`, `Vehicle & Odometer`, `Repeat Visit?`, `Primary Root Codes`, `Propagated Codes (Hold Parts)`, `First Physical Verification Test`, and `Bay Status`.
> 3. Also output the Google Doc summary, the Google Sheet markdown table, and an **untruncated `## Trajectory & Reasoning Trail` (strictly 6 concise bullets, under 180 words so nothing cuts off)** right here in this chat.
> **Quality Standard:** Reject any unverified parts replacement and never invent probabilities or labor costs.
