# Vital Signs Workflow

## Registry

```
https://v0-medical-protocol.vercel.app/medical-protocol/r/vital-signs.json
```

## Phase 1: Clinical Requirements

Ask the doctor which vital signs they need to monitor. Present as a clinical checklist:

- Blood pressure (systolic/diastolic)
- Heart rate (pulse)
- Blood oxygen saturation (SpO2)
- Body temperature
- Respiratory rate

**Default: all five.** If the doctor says "vital signs" without specifying, include all.

Ask: "Would you like alerts when readings fall outside normal ranges?" (Default: yes)

### Setting-Aware Questions (based on Initial Clarification)

- If **admitted patients**: Ask "Do you need continuous monitoring with alerts, or manual entry during rounds?" (Default: manual entry during rounds)
- If **private practice**: Ask "Do you just need to record vitals during the visit, or also review past readings?" (Default: record during visit only)

**FHIR support**: Include silently. Do not ask the doctor.

Do NOT ask about:
- Layout preferences (you decide)
- Color schemes (use clinical defaults)
- Data storage (use local state for MVP)

---

## Phase 2: Build

Build a page that includes the vital signs monitor. Use a clean layout with proper spacing.

- If the doctor only wants specific vital signs (not all five), conditionally render only the requested signs.
- See `COMPOSITION.md` for patterns on combining vital signs with other components.

All layout and architecture decisions are yours. Do not ask the doctor.

---

## Phase 3: Preview

1. Tell the doctor:
   > "Your vital signs monitor is ready. It tracks [list the signs they requested]. You can see it in the preview."
2. Ask: "Would you like to adjust which vital signs are shown, or change how any of them are displayed?"
