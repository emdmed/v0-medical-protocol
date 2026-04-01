# Clinical Notes Workflow

## Registry

```
https://v0-medical-protocol.vercel.app/medical-protocol/r/clinical-notes.json
```

## Phase 1: Clinical Requirements

Ask the doctor about their encounter note needs:

- "What patient information do you need at the top of each note?" (Default: name, age, date)
- "Do you need to review previous notes/evolutions?" (Default: yes)
- "Do you need a reference section for clinical guidelines or drug references?" (Default: yes)

### Setting-Aware Questions (based on Initial Clarification)

- If **persistence enabled**: Ask "Should notes be organized by visit date?" (Default: yes)

Do NOT ask about:
- Database setup (use localStorage for MVP)
- Authentication (not in MVP scope)
- Layout or design preferences (you decide)
- Technical integrations

---

## Phase 2: Build

Build a page that includes the clinical notes editor. The clinical-notes component includes its own page structure.

- Ensure all imports resolve correctly.
- See `COMPOSITION.md` for patterns on combining clinical notes with other components.

All layout and architecture decisions are yours. Do not ask the doctor.

---

## Phase 3: Preview

1. Tell the doctor:
   > "Your clinical notes editor is ready. It includes patient details, encounter notes with highlighting, previous evolutions, and a reference section. You can see it in the preview."
2. Ask: "Would you like to adjust what information appears in your notes, or add any clinical tools alongside them?"
