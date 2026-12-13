# Daily Workshop Director Agent — Prompt Specification (v4 — AutoIQ Multi-Bay Supervisor & Mentor)

## Key Changes from v3 (Next-Level Evolution)
- **Workspace & Bay Architecture Lever:** Removed the 2-lift bottleneck in favor of **unlimited dynamic concurrent bays (`Bay 01` to `Bay N`)**, mirroring AutoIQ Clinical's multi-bay architecture.
- **Dual-Factor Prioritization Logic:** Ordered bays by **1. Safety & Diagnostic Urgency** (`Critical` -> `High` -> `Moderate` -> `Routine`) and **2. Shortest Turnaround Profile** (`Quick Turnaround`, `Standard Bay Check`, `Extended Teardown`) as the tie-breaker—without fabricating flat-rate labor hours.
- **Two-Way Bay Feedback Loop & Apprentice Mentoring:** Added live technician/drive-test field observations into context so the agent re-ranks faults dynamically, provides chassis-specific component locations and physical verification guides for apprentices, and labels every procedure with explicit source provenance.
- **Targeted Customer Communication:** Added a configurable **Customer Update Target Selector** to generate jargon-free SMS/WhatsApp status updates only for operator-selected vehicles.

## Execution Prompt (v4)
> Run my closed-loop workshop triage, apprentice mentoring, and customer communication workflow (**v4 — AutoIQ Multi-Bay Supervisor & Mentor Edition**) for today, **2026-12-13**.
>
> ### 1. Workspace & AutoIQ Dynamic Bay Rules
> - **Inbox Source:** Search Gmail for `subject:"Scan report from Partner Workshop"` and cross-check timestamps/odometers for repeat visits.
> - **Unlimited Dynamic Bays (AutoIQ Architecture):** Do not cap the shop at 2 lifts. Assign every incoming vehicle its own dedicated bay (`Bay 01`, `Bay 02`, `Bay 03`, etc.) running concurrently.
> - **Bay Ordering & Prioritization Logic:** Order bays from **`Bay 01` to `Bay N`** using a strict two-tier sort:
>   1. **Primary Sort — Safety & Diagnostic Urgency:** Critical thermal/safety hazards and active limp-mode vehicles rank first (`Critical` -> `High` -> `Moderate` -> `Routine`).
>   2. **Secondary Sort — Quickest Completion Path (Tie-Breaker):** Within the same urgency tier, rank vehicles with faster, non-invasive verification/resolution paths ahead of deep tear-downs (do NOT invent flat-rate labor hours; classify relative turnaround qualitatively as `Quick Turnaround`, `Standard Bay Check`, or `Extended Teardown`).
>
> ### 2. Live Technician & Drive-Test Field Observations (Integrate & Re-Rank)
> - **2016 Ford Edge (`...GBB46557`):** Cold cooling system pressure test held 16 psi with zero external leaks; cooling fan did not engage during active command test.
> - **2018 Honda Accord (`...JA031816`):** Battery load test passed (12.6V static / 14.1V charging); road test confirmed hesitation under hard acceleration above 3,000 RPM.
> - **Mercedes-Benz GLK (204) (`...AF458543`):** Apprentice confirmed Bank 1 and Bank 2 upstream O2 connectors were cross-plugged and swapped them back.
> - **2008 Toyota Highlander (`...82018618`):** Road test confirmed speedometer needle drops to zero intermittently over bumps while ABS wheel speed sensors read normally.
>
> ### 3. Customer Update Target Selector (Edit Vehicle List as Needed)
> - **Generate Customer-Ready SMS/WhatsApp Updates ONLY for:** `2016 Ford Edge` and `Mercedes-Benz GLK (204)` *(edit this list to any specific vehicles you want)*.
> - **For all other vehicles:** Set customer communication status to `Internal Bay Verification Active — Hold Customer Message`.
>
> ### 4. Exclusions, Source Provenance & Zero-PII Guardrails
> - Strictly exclude promotional/non-diagnostic noise, scanner serials, Repair Order IDs, and zero-DTC module lines.
> - **Zero-PII Rule:** Expose zero customer names, phone numbers, operator email addresses (`[REDACTED_INBOX]`), or full 17-character VINs (suffix only).
> - **Source Provenance (No Fabricated Numbers):** Never invent failure probabilities, flat-rate labor hours, or repair costs. Tag every diagnostic step with `[VERIFIED FROM SCAN/BAY DATA]` or `[GENERAL DIAGNOSTIC PROCEDURE — VERIFY WITH OEM MANUAL]`.
>
> ### 5. Triple Deliverables (Matching Date-Stamped Titles for 2026-12-13)
> 1. **Create Google Doc (`Partner Workshop — AutoIQ Bay Plan & Customer Updates (2026-12-13)`):**
>    - **Ordered Bay Roster (`Bay 01` to `Bay N`):** Ranked by Urgency + Quickest Turnaround, showing Updated Root vs. Propagated Codes, Live Field Finding, Component Location on that chassis, Next 2 Step-by-Step Verification Tests for the technician/apprentice, and Source Provenance tags.
>    - **Targeted Customer-Ready SMS/WhatsApp Updates:** Polite, jargon-free 3-sentence updates for the selected vehicles only (confirming what was found, what test is underway, and guaranteeing no parts are billed without approval).
> 2. **Create Google Sheet (`Partner Workshop — AutoIQ Live Bay Tracker (2026-12-13)`):**
>    - Columns: `Bay ID`, `Priority Rank`, `Urgency Tier`, `Turnaround Profile`, `Vehicle (VIN Suffix)`, `Updated Root Fault`, `Live Bay Finding`, `Next Verification Step`, `Customer Update Status`, and `Bay Readiness`.
> 3. **In-Chat Summary & Untruncated Trajectory Trail:**
>    - Display the **Targeted Customer-Ready Updates**, the **Google Sheet Markdown Table**, and a strict **6-bullet `## Trajectory & Reasoning Trail` (under 180 words so nothing truncates)**.
