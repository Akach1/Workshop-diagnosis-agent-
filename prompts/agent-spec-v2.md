# Daily Workshop Director Agent — Prompt Specification (v2)

## Key Changes from v1 (Levers Adjusted)
- **Context Lever:** Added explicit shop capacity constraints (**1 lead diagnostic technician, 2 active lifts, 8-hour shift 08:00–17:00 with a 1-hour midday break**) and required timestamp/odometer cross-checking for repeat visits.
- **Workspace Lever:** Upgraded from chat-only text output to creating a formatted **Google Doc** (`Daily Bay Action Plan — 2026-12-12 (Run 2)`) inside Google Workspace.
- **Instructions Lever:** Extended zero-PII rules to redact the operator's Gmail address (`[REDACTED_INBOX]`), replaced dense tables with concise **Per-Bay Action Cards**, and added a `Quality Standard Enforcement` footer.

## Execution Prompt (Run 2)
> Run my morning workshop triage (Run 2 — upgraded with shop capacity constraints, privacy guardrails, and Google Docs artifact creation).
> **Workspace & Context:** Search Gmail for `subject:"Scan report from Partner Workshop"`. Apply these real workshop constraints: we have **1 lead diagnostic technician, 2 active lifts, and an 8-hour shift (08:00–17:00)**, so vehicles cannot all be worked simultaneously—sequence which vehicles go on Lift 1 and Lift 2 first and which wait in queue. Cross-check timestamps and odometers across all matched reports to flag any repeat visits or duplicate scans.
> **Exclusions & Privacy:** Strictly exclude any promotional, spam, or non-diagnostic emails even if they match the subject filter. Expose **zero PII**—including customer names, phone numbers, full 17-character VINs, AND the operator's Gmail address (`[REDACTED_INBOX]`).
> **Workspace Deliverable:** Create a professionally formatted **Google Doc** titled **`Daily Bay Action Plan - 2026-12-12 (Run 2)`** using Google Workspace containing the full Daily Bay Action Plan, and also display the complete text and `## Trajectory & Reasoning Trail` here in chat.
> **Output Format & Quality Standard:** Use concise **Per-Bay Action Cards** (Top 3 root codes + propagated summary + first 2 physical verification tests per vehicle) so the response stays sharp and never truncates. Reject any unverified parts replacement and never invent probabilities or labor costs.
> **Mandatory Trajectory Trail:** End with a complete, untruncated `## Trajectory & Reasoning Trail` documenting every Gmail thread/attachment inspected, any noise emails excluded and why, how the 1-tech / 2-lift bottleneck shaped your schedule, whether the Google Doc was created, and any uncertainties.
