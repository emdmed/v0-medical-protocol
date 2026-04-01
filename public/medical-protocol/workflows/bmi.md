# BMI Workflow

## Registry

```
https://v0-medical-protocol.vercel.app/medical-protocol/r/bmi-calculator.json
```

## Phase 1: Clinical Requirements

Ask the doctor about their BMI calculator needs:

- "Do you prefer metric (kg/m) or imperial (lbs/ft-in) units?" (Default: imperial, with a toggle to switch)

### Setting-Aware Questions (based on Initial Clarification)

- If **multiple patients**: Route to the dashboard workflow instead, offering BMI as one of the dashboard widgets
- If **persistence enabled**: Store last-entered weight/height in localStorage

Do NOT ask about:
- BMI formula details
- Display preferences (you decide)
- Technical preferences

---

## Phase 2: Build

Build a page that includes the BMI calculator. Use a clean layout with proper spacing.

All layout and architecture decisions are yours. Do not ask the doctor.

---

## Phase 3: Preview

1. Tell the doctor:
   > "Your BMI calculator is ready. Click to enter weight and height, and it will show the BMI with its category. You can switch between metric and imperial units. You can see it in the preview."
2. Ask: "Would you like to adjust anything?"
