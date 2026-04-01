# Timeline Workflow

## Registry

```
https://v0-medical-protocol.vercel.app/medical-protocol/r/timeline.json
```

## Phase 1: Clinical Requirements

Ask the doctor about their timeline needs:

- "What kind of events do you want to track on the timeline?" (Default: hospitalization milestones — admission, procedures, treatment changes, discharge)
- "Do you need to add detailed notes to each event?" (Default: yes, shown in a popup when clicking an event)

### Setting-Aware Questions (based on Initial Clarification)

- If **admitted patients**: "Should the timeline show the full hospitalization course from admission to discharge?" (Default: yes)
- If **multiple patients**: Route to the dashboard workflow instead, offering timeline as a per-patient view

Do NOT ask about:
- Visual design of the timeline (you decide)
- Technical preferences
- Data format

---

## Phase 2: Build

Build a page that includes the clinical timeline. Use a clean layout with proper spacing.

- The component accepts an `items` prop — start with empty data and let the doctor add events through the interface, or provide placeholder structure.
- The component also accepts `maxHeight` for scrollable containers (default: `"32rem"`).
- See `COMPOSITION.md` for patterns on combining timeline with other components.

All layout and architecture decisions are yours. Do not ask the doctor.

---

## Phase 3: Preview

1. Tell the doctor:
   > "Your clinical timeline is ready. It shows events in chronological order with the time between each one. Click any event to see its details. You can see it in the preview."
2. Ask: "Would you like to adjust what information appears on the timeline?"
