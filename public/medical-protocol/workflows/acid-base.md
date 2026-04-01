# Acid-Base Workflow

## Registry

```
https://v0-medical-protocol.vercel.app/medical-protocol/r/acid-base.json
```

## Phase 1: Clinical Requirements

Ask the doctor about their blood gas analysis needs:

- "Will you be entering arterial blood gas values manually, or do you need to import them?" (Default: manual entry)
- "Do you need anion gap and delta ratio calculations?" (Default: yes, if Na and Cl are available)

### Setting-Aware Questions (based on Initial Clarification)

- If **admitted patients**: "Do you typically work with acute or chronic respiratory conditions?" (Default: chronic — affects compensation formulas)
- If **multiple patients**: Route to the dashboard workflow instead, offering acid-base as one of the dashboard widgets

Do NOT ask about:
- Technical integrations or lab interfaces
- Display preferences (you decide)
- Which formulas to use (use standard clinical formulas)

---

## Phase 2: Build

Build a page that includes the blood gas analyzer. Use a clean layout with proper spacing.

- Provide an `onData` callback that can be used to display or store results.
- See `COMPOSITION.md` for patterns on combining acid-base with other components.

All layout and architecture decisions are yours. Do not ask the doctor.

---

## Phase 3: Preview

1. Tell the doctor:
   > "Your blood gas analyzer is ready. Enter pH, pCO2, and HCO3 to get an acid-base interpretation. You can also add Na+, Cl-, and albumin for anion gap analysis. You can see it in the preview."
2. Ask: "Would you like to adjust anything about the analysis display?"
